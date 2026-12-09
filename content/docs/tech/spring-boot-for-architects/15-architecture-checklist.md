---
title: "15. 아키텍처 점검표: Spring Boot와 JVM"
description: "컨테이너 위 Spring Boot 서비스를 설계할 때 판단해야 하는 JVM 메모리, GC, 스레드, 커넥션 풀, 트랜잭션, 종료 수명 주기, 관측성 항목과 점검 기준"
date: 2026-12-09T09:00:00+09:00
weight: 150
tags: ["spring-boot-for-architects", "spring-boot", "jvm", "kubernetes", "architecture", "resilience"]
aliases: ["/docs/tech/spring-boot-jvm-for-application-architects/"]
math: false
draft: false
---

시리즈 앞 글들에서 다룬 내용을 설계 점검 항목으로 모았다. 각 영역의 동작 원리는 해당 글에 있고, 이 글은 설계 리뷰나 운영 전환 전에 한 번에 확인하는 용도다.

애플리케이션 아키텍트에게 필요한 것은 Spring Boot 사용법보다 런타임이 어떻게 움직이는지에 대한 이해다. 타임아웃, 풀 크기, 메모리 한도, 종료 시간은 서로 맞물려 있고, 하나를 정하면 다른 값의 범위가 정해진다. 이 글은 Kubernetes(AKS) 위에서 Spring Boot 서비스를 설계하고 장애 원인을 판단할 때 알아야 하는 항목을 영역별로 정리했다.

기준은 Java 21, Spring Boot 3.x, Kubernetes 1.30 이상이다. 기본값은 버전마다 바뀌므로 적용 전에 사용하는 버전의 문서로 다시 확인해야 한다. 이 글의 기본값은 2026-12-09에 JDK 21 `java` 명령 문서, HotSpot 소스(`os::is_server_class_machine`), Spring Boot 공통 애플리케이션 속성 문서와 Actuator 문서로 확인했다. 종료 수명 주기와 커넥션 복구는 별도 글에 자세히 정리했다.

- [Spring Boot graceful shutdown: Kubernetes에서 요청을 끊지 않고 Pod 내리기](/docs/tech/spring-boot-graceful-shutdown/)
- [HikariCP 연결 복구: 끊긴 연결이 풀에 남을 때](/docs/tech/hikaricp-rapid-recovery/)

## 1. JVM 런타임

| 주제 | 알아야 할 것 | 설계에서 판단할 일 |
| --- | --- | --- |
| 메모리 구조 | Heap(Young, Old), Metaspace, 스레드 스택, Direct buffer, 코드 캐시 | 컨테이너 메모리 한도는 Heap에 비Heap을 더한 값으로 잡는다 |
| 컨테이너 인식 | JVM은 cgroup의 메모리, CPU 한도를 읽는다. `-XX:MaxRAMPercentage` 기본값은 25% | 옵션 없이 띄우면 한도의 1/4만 Heap으로 쓴다. 보통 70~75%로 지정한다 |
| GC 선택 | 기본은 G1이지만, JVM이 서버급이 아니라고 판단하면(활성 프로세서 2개 미만 또는 메모리 1792MB 미만) Serial GC를 고른다. 컨테이너에서는 CPU, 메모리 한도가 이 판단에 쓰인다 | 작은 Pod에서 GC 멈춤이 길면 GC 로그로 어떤 GC가 선택됐는지 먼저 본다 |
| CPU 한도 | `availableProcessors`가 CPU limit을 따른다. GC, JIT, 공용 스레드 풀 크기가 이 값으로 정해진다 | limit이 낮으면 CFS 스로틀링으로 응답 지연이 튄다. 지연 목표가 엄격한 서비스는 limit과 request를 함께 검토한다 |
| 스레드 | 플랫폼 스레드, 가상 스레드(Java 21), 스레드 덤프 읽는 법 | 스레드가 무엇을 기다리는지(DB, 외부 API, 잠금) 덤프로 구분할 수 있어야 한다 |
| 신호와 종료 | SIGTERM은 shutdown hook을 실행하고, SIGKILL은 아무 코드도 실행하지 않는다 | Java가 컨테이너의 PID 1이 되도록 exec 형식 ENTRYPOINT를 쓴다 |
| 기동 시간 | 클래스 로딩, JIT 워밍업. CDS, AOT, GraalVM Native Image로 줄일 수 있다 | 스케일 아웃, 노드 drain, 재배치 때 새 Pod가 Ready가 되는 시간이 곧 복구 시간이다 |
| 진단 | 힙 덤프, 스레드 덤프, JFR(Java Flight Recorder) | 운영 환경에서 덤프를 뜰 권한, 저장 위치, 반출 절차를 미리 정해 둔다 |

OOMKilled와 `java.lang.OutOfMemoryError`는 다른 문제다. 앞은 컨테이너 전체 메모리가 한도를 넘어 커널이 프로세스를 죽인 것이고, 뒤는 JVM 안의 특정 영역이 가득 찬 것이다. OOMKilled는 Heap 외 메모리(스레드 수, Direct buffer, Metaspace)를 고려하지 않고 Heap 비율을 너무 높게 잡았을 때 자주 생긴다.

## 2. Spring Boot의 구조

### 빈 수명 주기

Spring은 빈을 생성하고 초기화한 뒤 `SmartLifecycle` 빈을 phase 순서로 시작한다. 종료는 그 역순이다. 웹서버의 graceful shutdown, 메시지 리스너 정지, Executor 정지가 `SmartLifecycle` 단계에서 일어나고, 그 뒤 싱글턴 빈이 소멸되면서 DataSource가 닫힌다. 종료 중에 요청이 실패하는 문제 대부분이 이 순서와 단계별 timeout에서 나온다.

### 자동 구성과 기본값

자동 구성은 클래스패스와 설정을 보고 빈을 만든다. 아키텍트는 어떤 기본값이 적용되는지 알아야 한다. 예를 들어 `server.shutdown`은 Spring Boot 3.4부터 `graceful`이 기본이고, 3.3 이하는 `immediate`다. 같은 설정 파일이라도 버전이 바뀌면 동작이 달라진다.

### 외부 설정

설정 우선순위(명령행 인자, 환경 변수, 프로필별 yml, 기본 yml)를 알아야 환경별 값이 어디서 덮어써지는지 추적할 수 있다. Kubernetes에서는 ConfigMap과 환경 변수로 값을 넣는 경우가 많아, 이미지 안의 yml 값과 다를 수 있다.

### 버전 조합

Spring Boot, Spring Framework, Java LTS, 내장 웹서버 버전은 함께 움직인다. 오픈소스 지원 종료일을 기준으로 업그레이드 일정을 세우는 일은 아키텍트의 몫이다.

## 3. 요청 처리와 동시성

| 주제 | 기본 동작 | 판단할 일 |
| --- | --- | --- |
| Tomcat 스레드 | `server.tomcat.threads.max` 기본 200, 대기열 `accept-count` 기본 100 | 스레드 수, 커넥션 풀 크기, 하위 호출 타임아웃을 같이 정한다. 하위 호출이 느려지면 스레드가 먼저 고갈된다 |
| keep-alive | 클라이언트, LB, 프록시가 연결을 재사용한다 | 서버의 keep-alive 타임아웃을 앞단(LB, 프록시) 유휴 타임아웃보다 길게 잡는다. 서버가 먼저 연결을 닫으면 앞단이 닫힌 연결에 요청을 보내 502가 난다 |
| 가상 스레드 | `spring.threads.virtual.enabled=true`(Spring Boot 3.2 이상, Java 21), 기본값 `false` | 블로킹 I/O가 많은 서비스에 유리하다. 켜면 `server.tomcat.threads.max`가 적용되지 않으므로 커넥션 풀과 하위 시스템이 실제 상한이 된다. `synchronized` 안의 블로킹이 캐리어 스레드를 붙잡는 문제(pinning)는 Java 21~23에 있고, JDK 24(JEP 491)에서 대부분 해소됐다 |
| MVC와 WebFlux | WebFlux는 논블로킹 드라이버와 함께 써야 이점이 있다 | JDBC처럼 블로킹 드라이버를 쓰면 WebFlux보다 MVC와 가상 스레드가 단순하다 |
| `@Async`, `@Scheduled` | Spring Boot가 기본 Executor를 만든다 | 풀 크기, 큐 크기, 거부 정책, 종료 대기(`spring.task.*.shutdown.await-termination`)를 명시한다 |

## 4. 데이터 접근

### HikariCP

- 풀 크기는 요청 스레드 수가 아니라 DB가 동시에 처리할 수 있는 수와 Pod 수를 곱한 총량으로 정한다. Pod 20개에 풀 20이면 DB 세션은 400이다.
- `connection-timeout`은 풀에서 연결을 기다리는 시간이다. 이 값이 요청 타임아웃보다 길면 풀 고갈이 응답 지연으로만 보이고 오류로 드러나지 않는다.
- `max-lifetime`은 방화벽, LB, DB의 유휴 타임아웃보다 짧게 잡는다. `keepalive-time`은 쉬는 연결이 중간 장비에서 버려지는 것을 막는다.
- 연결 누수 감지(`leak-detection-threshold`)는 개발, 검증 환경에서 켜 둔다.

끊긴 연결이 풀에 남는 경우의 감지 지점과 설정별 실험 결과는 [HikariCP 연결 복구 글](/docs/tech/hikaricp-rapid-recovery/)에 정리했다.

### JDBC 드라이버 타임아웃

여러 JDBC 드라이버에서 소켓 읽기 타임아웃 기본값이 0(무제한)이다. 네트워크가 RST 없이 끊기면 스레드가 응답을 끝없이 기다린다. 커넥션 풀 설정만으로는 이 대기를 끊지 못하므로 드라이버 속성(Oracle의 `oracle.jdbc.ReadTimeout`, MySQL의 `socketTimeout` 등)과 쿼리 타임아웃을 함께 지정한다.

### 트랜잭션

- `@Transactional`은 프록시로 동작한다. 같은 클래스 안에서 메서드를 직접 호출하면 트랜잭션이 적용되지 않는다.
- 트랜잭션 안에서 외부 API를 호출하면 응답을 기다리는 동안 DB 연결과 잠금을 잡고 있다. 외부 호출은 트랜잭션 밖으로 빼거나, outbox로 분리한다.
- 전파 속성(`REQUIRED`, `REQUIRES_NEW`)과 격리 수준이 실제로 어떤 SQL과 잠금을 만드는지 확인한다.

### JPA

- `spring.jpa.open-in-view` 기본값은 `true`다. 이 상태에서는 뷰 렌더링이나 응답 직렬화가 끝날 때까지 연결을 잡고 있다. API 서버는 `false`로 두고 필요한 데이터를 서비스 계층에서 읽는 편이 연결 사용 시간을 예측하기 쉽다.
- 지연 로딩으로 생기는 N+1 쿼리는 테스트 데이터가 적을 때 드러나지 않는다. SQL 로그나 Hibernate 통계로 쿼리 수를 확인한다.

## 5. 복원력

| 항목 | 알아야 할 것 |
| --- | --- |
| 타임아웃 계층 | 연결, 읽기, 전체 요청 타임아웃을 구분하고, 바깥 계층의 타임아웃이 안쪽 합보다 길게 잡는다 |
| 재시도 | 일시 오류에만, 백오프와 지터를 넣고, 멱등한 요청에만 적용한다. 계층마다 재시도하면 호출 수가 곱으로 늘어난다 |
| 서킷 브레이커, 벌크헤드 | Resilience4j로 장애가 난 하위 시스템 호출을 빨리 실패시키고, 기능별로 스레드와 연결을 나눈다 |
| 멱등 키와 결과불명 | 타임아웃이 났지만 처리됐을 수 있는 요청은 멱등 키로 중복을 막고, 결과 조회나 대사로 확정한다 |
| 메시지 | 최소 한 번 전달을 전제로 소비자를 멱등하게 만들고, 처리 위치 커밋 시점을 정한다. DB와 메시지 발행을 함께 보장하려면 outbox를 쓴다 |

## 6. 종료와 기동

- 종료: preStop 대기, `server.shutdown=graceful`, `spring.lifecycle.timeout-per-shutdown-phase`, `terminationGracePeriodSeconds`를 하나의 시간 예산으로 맞춘다. preStop과 앱 마무리 상한, 정리 여유를 더한 값이 grace 시간 안에 들어가야 한다. 동작 순서와 설정 예시는 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)에 정리했다.
- 프로브: startup, readiness, liveness를 분리한다. liveness에 DB 같은 외부 의존성을 넣으면 DB 순단 한 번에 모든 Pod가 재시작된다. Spring Boot의 `/actuator/health/liveness`, `/actuator/health/readiness`를 쓰면 애플리케이션 가용성 상태와 연동된다.
- 기동: 새 Pod가 Ready가 되기까지의 시간을 측정해 둔다. 노드 drain, 예정된 유지보수, 스케일 아웃의 복구 시간이 이 값에 달려 있다.

## 7. 관측성

| 영역 | 확인할 지표, 기능 |
| --- | --- |
| Actuator | HTTP와 JMX 모두 기본적으로 `health`만 노출된다. 노출 범위를 늘릴 때는 별도 포트나 인증으로 보호한다 |
| JVM | GC 멈춤 시간과 횟수, Heap 사용량, 스레드 수, CPU 스로틀링 |
| 요청 | HTTP 응답 시간 분포(p95, p99), 상태 코드별 건수, Tomcat 사용 중 스레드 수 |
| 커넥션 풀 | `hikaricp.connections.active`, `hikaricp.connections.pending`, 연결 획득 시간 |
| 추적 | Micrometer Tracing 또는 OpenTelemetry로 trace ID를 로그와 연결한다 |

장애가 났을 때 원인을 나눌 지표를 미리 정해 둔다. 예를 들어 pending 연결이 쌓이면 풀 고갈, Tomcat 스레드가 모두 사용 중이면 하위 호출 지연, GC 멈춤이 길면 메모리 문제로 좁힐 수 있다.

## 8. 빌드, 배포, 보안

- 이미지: 레이어드 jar나 Cloud Native Buildpacks로 의존성 레이어를 분리해 배포 크기를 줄인다. 비루트 사용자로 실행한다.
- 슬림 이미지: distroless 이미지에는 셸과 `sleep` 명령이 없다. preStop은 Kubernetes 내장 `sleep` 동작을 쓴다.
- 비밀: 비밀번호와 키는 이미지나 yml에 넣지 않고 Key Vault 같은 저장소에서 받는다.
- 의존성: Spring Boot BOM으로 버전을 맞추고, CVE 패치 주기를 정한다.

## 9. 설계 점검표

| 구분 | 확인 항목 | 기준 |
| --- | --- | --- |
| 메모리 | `MaxRAMPercentage`와 컨테이너 메모리 한도 | Heap 외 메모리를 남겼는지 |
| CPU | CPU limit과 선택된 GC | 작은 Pod에서 Serial GC가 선택되지 않았는지 |
| 스레드 | Tomcat 최대 스레드, 비동기 Executor 크기 | 커넥션 풀, 하위 호출 타임아웃과 맞는지 |
| 커넥션 풀 | Pod 수 × 풀 크기, `max-lifetime` | DB 세션 한도, 중간 장비 유휴 타임아웃보다 작은지 |
| 드라이버 | 소켓 읽기 타임아웃 | 0(무제한)이 아닌지 |
| 트랜잭션 | 트랜잭션 안 외부 호출, `open-in-view` | 연결을 오래 잡는 구간이 없는지 |
| 복원력 | 계층별 타임아웃과 재시도 | 재시도가 멱등 요청에만 있고, 곱으로 늘지 않는지 |
| 종료 | preStop, 단계 상한, grace | 합이 grace 안에 들어가는지, Java가 SIGTERM을 받는지 |
| 프로브 | liveness 구성 | 외부 의존성을 넣지 않았는지 |
| 관측성 | 풀, 스레드, GC 지표 | 장애 원인을 구분할 수 있는지 |

처음 공부한다면 타임아웃과 커넥션 풀, 종료와 기동 수명 주기, JVM 메모리와 컨테이너 리소스 순서로 보는 편이 운영 장애와 가장 직접 연결된다.
