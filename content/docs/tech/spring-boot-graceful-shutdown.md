---
title: "Spring Boot graceful shutdown: Kubernetes에서 요청을 끊지 않고 Pod 내리기"
description: "Spring Boot graceful shutdown의 동작 순서, 웹서버별 차이, 컴포넌트 종료 순서, Kubernetes preStop과 종료 시간 예산, 검증 방법을 공식 문서와 소스 기준으로 정리"
date: 2026-12-08T08:00:00+09:00
tags: ["spring-boot", "kubernetes", "aks", "graceful-shutdown", "resilience"]
math: false
draft: false
---

배포, 스케일 인, 노드 업그레이드처럼 계획된 이유로 Pod를 내릴 때 처리 중이던 요청이 502, 503, connection reset으로 끝나는 경우가 있다. Spring Boot의 graceful shutdown은 이 문제의 절반만 다룬다. 애플리케이션 안에서 새 요청을 막고 처리 중인 요청을 기다리는 일은 Spring Boot가 하지만, Kubernetes가 그 Pod로 트래픽을 그만 보내는 시점은 Spring Boot가 정하지 못한다. 이 글은 두 쪽의 동작과 둘을 맞추는 설정을 정리했다.

기준 버전은 Spring Boot 3.4~4.2(Spring Framework 6.2~7.1), Kubernetes 1.30 이상이다. 동작 설명은 Spring Boot·Spring Framework 공식 문서와 `main` 브랜치 소스를 2026-12-08에 확인한 내용이고, 이 글을 위한 별도 부하 실험은 하지 않았다. 측정 방법은 8장에 정리했다.

## 1. Spring Boot graceful shutdown의 동작

### 기본값과 버전 차이

| 항목 | Spring Boot 2.3~3.3 | Spring Boot 3.4~3.5 | Spring Boot 4.x |
| --- | --- | --- | --- |
| `server.shutdown` 기본값 | `immediate` | `graceful` | `graceful` |
| 지원 내장 웹서버 | Tomcat, Jetty, Reactor Netty, Undertow | 같음 | Tomcat, Jetty, Reactor Netty(Undertow 지원 제거) |
| `spring.lifecycle.timeout-per-shutdown-phase` 기본값 | 30s | 30s | 30s |

- 3.4 릴리스 노트에 "내장 웹서버의 graceful shutdown이 기본으로 켜졌다"는 항목이 있고, 이전 동작이 필요하면 `server.shutdown=immediate`로 되돌린다. 3.3 이하에서는 `server.shutdown=graceful`을 직접 넣어야 한다.
- Spring Boot 4.0은 Servlet 6.1을 기준으로 삼으면서 Undertow 지원을 뺐다(4.0 Migration Guide).
- `timeout-per-shutdown-phase`의 30초는 Spring Boot `LifecycleProperties`의 기본값이다. Spring Framework 자체(`DefaultLifecycleProcessor`)의 기본값은 10초인데, Spring Boot가 30초로 덮어쓴다.

### 종료가 시작되는 경로

1. 컨테이너의 PID 1 프로세스(JVM)가 SIGTERM을 받는다.
2. JVM이 shutdown hook을 실행하고, Spring Boot가 등록한 `SpringApplicationShutdownHook`이 `ApplicationContext.close()`를 호출한다(`spring.main.register-shutdown-hook` 기본값 `true`).
3. 웹 애플리케이션 컨텍스트는 `doClose()` 첫머리에서 readiness 상태를 `REFUSING_TRAFFIC`으로 바꾸는 이벤트를 발행한다(`ServletWebServerApplicationContext` 소스).
4. `ContextClosedEvent`가 발행되고, `SmartLifecycle` 빈들이 phase 단위로 멈춘다. 웹서버 graceful shutdown은 이 단계에서 일어난다.
5. 싱글턴 빈이 소멸된다(`@PreDestroy`, `DisposableBean`, `close()` 추론). DataSource(HikariCP)도 이때 닫힌다(3장).

SIGKILL에는 shutdown hook이 돌지 않는다. OOMKill이나 grace period 초과로 강제 종료되면 위 과정 전체가 생략된다.

### 웹서버 phase에서 일어나는 일

`WebServerGracefulShutdownLifecycle`의 phase는 `SmartLifecycle.DEFAULT_PHASE - 1024`이고, 실제 웹서버를 멈추는 `WebServerStartStopLifecycle`은 그보다 1024 낮은 phase다. graceful shutdown phase에서 웹서버별 `shutDownGracefully()`가 호출된다.

| 웹서버 | 새 연결 | 기존 keep-alive 연결의 새 요청 | 근거 |
| --- | --- | --- | --- |
| Tomcat | 거부(네트워크 계층) | 쉬고 있던 연결의 요청도 거부 | `TomcatWebServer.shutDownGracefully` Javadoc. 소스는 connector를 `pause()`하고 서버 소켓을 닫는다 |
| Jetty | 거부 | 받아서 처리하고 응답에 `Connection: close`를 붙인다 | `JettyWebServer.shutDownGracefully` Javadoc |
| Reactor Netty | 거부 | 쉬고 있던 연결의 요청도 거부 | `NettyWebServer.shutDownGracefully` Javadoc |
| Undertow(3.x만) | 연결은 받음 | 새 요청과 기존 연결 모두 503 | `UndertowWebServer.shutDownGracefully` Javadoc(3.5) |

그 뒤 웹서버는 처리 중인 요청 수를 짧은 주기(Tomcat·Jetty 구현은 50ms)로 확인하며 기다린다. 모두 끝나면 `Graceful shutdown complete`, phase timeout이 먼저 끝나면 `Graceful shutdown aborted with one or more requests still active`를 INFO 로그로 남기고 다음 단계로 넘어간다. 시작 시점에는 `Commencing graceful shutdown. Waiting for active requests to complete`가 찍힌다. 남은 요청은 다음 phase에서 웹서버가 멈출 때 끊긴다.

HTTP/2에서 스트림과 GOAWAY를 어떻게 다루는지는 Spring Boot 문서에 웹서버별 설명이 없다. HTTP/2를 쓰면 해당 웹서버 문서와 실제 측정으로 확인해야 한다(미확인).

## 2. 나머지 컴포넌트의 종료 순서

`SmartLifecycle`은 phase가 높은 쪽부터 멈춘다(`DefaultLifecycleProcessor`가 phase를 역순으로 정렬). 같은 phase의 빈은 함께 멈추고, phase마다 `timeout-per-shutdown-phase`가 따로 적용된다. 그래서 전체 종료 시간은 timeout 하나가 아니라 사용된 phase 시간의 합이다.

| 순서 | phase | 대상 | 기본 동작 |
| --- | --- | --- | --- |
| 1 | `Integer.MAX_VALUE` | phase를 지정하지 않은 사용자 `SmartLifecycle`, RabbitMQ listener container | Rabbit container는 처리 중 메시지를 `shutdownTimeout`(기본 5초)까지 기다린다 |
| 2 | `Integer.MAX_VALUE - 100` | Kafka listener container | `ContainerProperties.shutdownTimeout`(기본 10초)까지 consumer 종료를 기다린다 |
| 3 | `MAX_VALUE - 1024` | 웹서버 graceful shutdown | 위 1장 |
| 4 | `MAX_VALUE - 2048` | 웹서버 stop | 남은 연결 종료 |
| 5 | `Integer.MAX_VALUE / 2` | `ThreadPoolTaskExecutor`, `ThreadPoolTaskScheduler` 등 | 실행 중인 작업이 끝나기를 phase timeout까지 기다린다(Spring Framework 6.1+) |
| 6 | 0 | `SmartLifecycle`이 아닌 `Lifecycle` 빈 | |
| 7 | 소멸 단계 | `@PreDestroy`, `DisposableBean`, DataSource `close()` | 의존 관계 역순 |

메시지 소비자가 웹서버보다 먼저 멈추므로, HTTP 요청이 끝나기 전에 Kafka·RabbitMQ 소비가 먼저 멈춘다. 비동기 실행기는 웹서버 뒤에 멈추므로, 마지막 HTTP 요청이 넘긴 `@Async` 작업도 phase 5에서 기다릴 수 있다.

### TaskExecutor와 @Scheduled

Spring Framework 6.1부터 `ExecutorConfigurationSupport`(`ThreadPoolTaskExecutor`, `ThreadPoolTaskScheduler`의 부모)가 lifecycle에 참여한다. 소스와 Javadoc 기준 동작은 다음과 같다.

- `ContextClosedEvent`에서 scheduler는 새 작업을 받지 않는 조기 종료를 시작한다. `ThreadPoolTaskExecutor`는 6.1.4부터 기본으로 뒤늦은 작업도 받고(`strictEarlyShutdown=false`), lifecycle stop 단계에서 실행 중인 작업이 끝나기를 기다린다.
- 소멸 단계의 `shutdown()`은 기본값에서 실행 중 작업을 interrupt하고 대기열을 비운다(`shutdownNow`).
- `waitForTasksToCompleteOnShutdown=true`를 주면 lifecycle stop 단계를 건너뛰고, 소멸 단계에서 대기열의 작업까지 모두 실행한다. 컨테이너가 이를 기다리게 하려면 `awaitTerminationSeconds`(또는 millis)도 함께 준다.

Spring Boot 프로퍼티는 이 값에 그대로 대응한다.

| 프로퍼티 | 기본값 | 대응 |
| --- | --- | --- |
| `spring.task.execution.shutdown.await-termination` | `false` | `waitForTasksToCompleteOnShutdown` |
| `spring.task.execution.shutdown.await-termination-period` | 없음 | `awaitTerminationMillis` |
| `spring.task.execution.pool.shutdown.accept-tasks-after-context-close` | `false` | `acceptTasksAfterContextClose` |
| `spring.task.scheduling.shutdown.await-termination` / `-period` | `false` / 없음 | scheduler에 같은 방식으로 적용 |

`spring.threads.virtual.enabled=true`이면 Spring Boot가 자동 구성하는 실행기는 `SimpleAsyncTaskExecutor`(virtual thread)로 바뀐다. 이때 `await-termination=true`일 때만 `await-termination-period`가 `taskTerminationTimeout`으로 들어간다(`TaskExecutorConfigurations` 소스). virtual thread를 켰다면 종료 시 작업 대기 설정을 따로 확인해야 한다.

`@Scheduled` 작업은 컨텍스트가 닫힐 때 다음 실행이 취소된다(`ScheduledAnnotationBeanPostProcessor`). 이미 실행 중인 작업이 끝날 때까지 기다리는지는 scheduler의 위 설정을 따른다.

## 3. 종료 중 HikariCP와 DataSource

### DataSource가 닫히는 시점

Spring Boot는 HikariCP가 classpath에 있으면 `DataSourceConfiguration.Hikari`에서 `HikariDataSource`를 `@Bean`으로 만든다. `@Bean`은 destroy method를 지정하지 않으면 public 무인자 `close()`나 `shutdown()`을 찾아 소멸 메서드로 등록한다(`@Bean` Javadoc의 destroy method inference). 그래서 컨텍스트가 닫힐 때 `HikariDataSource.close()`가 호출된다.

전체 순서 안에서 DataSource는 마지막 쪽에 닫힌다.

```text
SIGTERM
  └ JVM shutdown hook (SpringApplicationShutdownHook)
      └ ApplicationContext.close()
          ├ readiness REFUSING_TRAFFIC 이벤트, ContextClosedEvent 발행
          │    (scheduler 조기 종료 신호, @Scheduled 다음 실행 취소)
          ├ SmartLifecycle stop: phase 높은 순서, phase마다 timeout-per-shutdown-phase
          │    MAX_VALUE          RabbitMQ listener, phase 미지정 사용자 빈
          │    MAX_VALUE - 100    Kafka listener
          │    MAX_VALUE - 1024   웹서버 graceful shutdown (처리 중 요청 대기)
          │    MAX_VALUE - 2048   웹서버 stop
          │    MAX_VALUE / 2      lifecycle 참여 실행기·scheduler (Spring Framework 6.1+, 실행 중 작업 대기)
          └ 싱글턴 소멸: 의존하는 빈을 먼저, 의존 대상을 나중에
               JPA EntityManagerFactory, JdbcTemplate 사용 빈 등
               HikariDataSource.close()
```

웹서버 graceful shutdown phase가 HTTP 쪽에서 가장 먼저 기다리는 단계다. 메시지 listener는 그보다 앞서 멈춘다. DataSource는 이를 쓰는 빈(EntityManagerFactory 등)이 소멸된 뒤 닫힌다. 서로 의존 관계가 없는 빈끼리는 등록 역순으로 소멸되므로, 소멸 단계에서 작업을 기다리는 실행기(`await-termination=true`)와 DataSource 중 어느 쪽이 먼저 정리되는지는 빈 등록 순서에 달려 있다. 이 부분은 소스 구조로 추론한 내용이고 직접 확인하지 않았다. 순서가 중요하면 해당 실행기 빈에 `@DependsOn("dataSource")`를 주거나, 실행 중 작업을 lifecycle stop 단계(DataSource 소멸 전)에서 기다리는 기본 동작을 활용한다.

### HikariDataSource.close()가 하는 일

HikariCP `dev` 브랜치 소스([HikariDataSource](https://github.com/brettwooldridge/HikariCP/blob/dev/src/main/java/com/zaxxer/hikari/HikariDataSource.java), [HikariPool](https://github.com/brettwooldridge/HikariCP/blob/dev/src/main/java/com/zaxxer/hikari/pool/HikariPool.java)) 기준이다.

1. `close()`는 `isShutdown` 플래그를 먼저 `true`로 바꾸고 `Shutdown initiated...` 로그를 남긴 뒤 `HikariPool.shutdown()`을 호출한다. 이 시점부터 `getConnection()`은 `SQLException("HikariDataSource HikariDataSource (풀이름) has been closed.")`을 던진다.
2. `shutdown()`은 풀 상태를 `POOL_SHUTDOWN`으로 바꾸고 housekeeper 작업을 취소한다.
3. 모든 연결을 soft evict한다. 쉬는 연결은 닫히고, 사용 중인 연결은 evict 표시만 된다.
4. 연결 추가 실행기를 멈추고 `loginTimeout`초까지 종료를 기다린다.
5. 사용 중(`STATE_IN_USE`)인 연결 모두에 즉시 `Connection.abort()`를 호출한다(실패하면 `close()`). 이 abort와 soft evict를 전체 연결 수가 0이 되거나 10초가 지날 때까지 반복한다. 사용 중 연결이 반납되기를 기다리는 단계는 없다. 반복은 abort가 끝나기를 기다리는 것이다.
6. abort용 실행기, 연결 종료 실행기를 각각 최대 10초 기다리며 정리하고 `Shutdown completed.`를 남긴다.

정상 상태에서는 사용 중 연결이 없으므로 close는 짧게 끝난다. 사용 중 연결이 남아 있으면 HikariCP는 이를 기다리지 않고 끊는다. 소스상 대기 상한은 여러 단계에 각각 10초가 있어, 드라이버가 abort에 늦게 반응하는 경우 close가 수 초 이상 걸릴 수 있다.

### 시간 안에 끝나지 않은 작업이 겪는 일

| 상황 | 발생 시점 | 결과 |
| --- | --- | --- |
| HTTP 요청이 phase timeout을 넘김 | 웹서버 phase 종료 후 | `Graceful shutdown aborted ...` 로그. 웹서버 stop에서 연결이 끊긴다. 요청 처리 스레드가 그 자리에서 멈추는지는 웹서버 구현에 따르며 확인하지 않았다 |
| 위 요청 스레드나 `@Async` 작업이 DB 연결을 쓰는 중 | DataSource close | 연결이 abort되고, 다음 JDBC 호출에서 드라이버별 `SQLException`(연결 종료)이 난다. 커밋 전 트랜잭션은 DB가 롤백한다 |
| 그 뒤 새 연결을 얻으려 함 | DataSource close 이후 | `HikariDataSource ... has been closed.` |
| 커밋 요청을 보낸 직후 연결이 끊김 | DataSource close | 커밋 여부를 애플리케이션이 알 수 없다 |
| 웹 요청이 아닌 작업자(직접 만든 `Thread`, `ExecutorService`, 폴링 루프)가 연결을 쥐고 있음 | DataSource close | Spring lifecycle이 이 작업자를 모르므로 기다리지 않는다. 위와 같이 연결이 끊긴다 |

롤백된 트랜잭션은 데이터 정합성 문제를 남기지 않지만, 클라이언트는 응답을 받지 못한다. 커밋 결과가 불명확한 경우와 외부 시스템 호출이 섞인 거래는 [HikariCP 연결 복구 글](/docs/tech/hikaricp-rapid-recovery/)의 멱등 키와 대사 방식으로 다룬다.

### 권장 설정

| 설정 | 값 | 이유 |
| --- | --- | --- |
| `server.shutdown` | `graceful` | 3.4+ 기본값. 3.3 이하는 명시해야 한다 |
| `spring.lifecycle.timeout-per-shutdown-phase` | 가장 긴 정상 요청보다 길게(예: 20s) | 요청이 끝나야 DB 연결이 반납된다 |
| `spring.task.execution.shutdown.await-termination`, `-period` | `true`, 예: 10s | 대기열 작업까지 끝내려면 켠다. 끄면(기본) 실행 중 작업만 lifecycle stop에서 기다리고 대기열은 버린다 |
| `spring.task.scheduling.shutdown.await-termination`, `-period` | `true`, 예: 10s | 실행 중인 `@Scheduled` 작업 대기 |
| 직접 만든 작업자 | `SmartLifecycle`로 감싸거나 Spring 관리 실행기로 옮긴다 | lifecycle 밖 스레드는 아무도 기다리지 않는다 |
| `spring.main.register-shutdown-hook` | `true`(기본값) | 끄면 SIGTERM에 컨텍스트가 닫히지 않는다 |
| 컨테이너 진입점 | exec form `ENTRYPOINT`, JVM이 PID 1 | JVM이 SIGTERM을 받아야 위 과정이 시작된다(7장) |

### Kubernetes 종료 시간 예산 예시

preStop 동안 애플리케이션은 아직 SIGTERM을 받지 않았으므로 요청을 정상 처리하고, readiness probe도 UP을 반환한다. 이 구간은 endpoint 제거가 kube-proxy, ingress, load balancer로 전파되기를 기다리는 시간이다. 컨텍스트 종료는 SIGTERM 뒤에 시작된다.

```text
t=0s    Pod 삭제. grace period(45s) 시작, endpoint terminating 전파 시작
        preStop sleep 10s ........ 앱은 정상 처리, readiness UP
t=10s   SIGTERM. readiness REFUSING_TRAFFIC
        웹서버 graceful phase ..... 처리 중 요청 대기, 최대 20s
t≤30s   웹서버 stop
        실행기 phase, 빈 소멸, HikariCP close ..... 예산 10s
t≤40s   프로세스 종료 (exit 143)
        여유 5s
t=45s   grace period 종료. 아직 살아 있으면 SIGKILL (exit 137)
```

| 구간 | 값 |
| --- | --- |
| preStop sleep | 10s |
| `timeout-per-shutdown-phase`(웹서버 phase 상한) | 20s |
| 실행기 phase + `await-termination-period` + HikariCP close | 10s |
| 여유 | 5s |
| `terminationGracePeriodSeconds` | 45s |

실행기 phase도 phase timeout(20s)까지 갈 수 있으므로, 10초 예산은 비동기 작업이 짧다는 전제다. Kafka나 RabbitMQ listener가 있으면 웹서버 phase 앞에 그 `shutdownTimeout`(기본 10초, 5초)을 더한다. 일반식은 5장에 정리했다.

## 4. Actuator와 readiness

Spring Boot는 `ApplicationAvailability`로 liveness와 readiness 상태를 관리하고, Actuator가 `/actuator/health/liveness`, `/actuator/health/readiness` health group으로 노출한다. 이 group은 기본으로 켜져 있고 `management.endpoint.health.probes.enabled=false`로 끌 수 있다. 관리 포트를 분리했다면 `management.endpoint.health.probes.add-additional-paths=true`로 메인 포트에 `/livez`, `/readyz`를 함께 노출하는 방법을 문서가 권한다.

종료 중 상태는 문서 표 기준으로 다음과 같다.

| 단계 | LivenessState | ReadinessState | HTTP 서버 |
| --- | --- | --- | --- |
| 실행 중 | CORRECT | ACCEPTING_TRAFFIC | 요청 처리 |
| graceful shutdown | CORRECT | REFUSING_TRAFFIC | 새 요청 거부, 처리 중 요청 완료 |
| 종료 완료 | N/A | N/A | 서버 종료 |

readiness가 `REFUSING_TRAFFIC`으로 바뀌어도 Kubernetes가 그 값을 곧바로 보지는 않는다. 같은 시점에 웹서버가 새 연결을 받지 않으므로 probe 요청 자체가 실패하고, kubelet은 다음 probe 주기에야 이를 기록한다. 더 중요한 점은 종료 중인 Pod를 EndpointSlice에서 빼는 계기가 readiness probe가 아니라 Pod 삭제 자체라는 것이다(5장). readiness 변경은 종료 흐름에서 보조 신호로 보는 편이 정확하다.

`/actuator/shutdown` 엔드포인트는 기본으로 접근이 막혀 있다. 3.4 이상에서는 `management.endpoint.shutdown.access=unrestricted`와 web exposure 설정으로 연다. Kubernetes에서는 Pod 삭제가 SIGTERM을 보내므로 이 엔드포인트가 필요한 경우는 드물다.

## 5. Kubernetes 종료 흐름과 맞추기

### Pod 삭제 시 동시에 일어나는 일

Kubernetes 문서의 Pod termination flow는 다음과 같다.

- Pod가 Terminating으로 표시되면 kubelet은 `preStop` hook을 실행하고, hook이 끝나면 각 컨테이너의 PID 1에 SIGTERM을 보낸다.
- 같은 시점에 control plane은 이 Pod의 endpoint를 EndpointSlice에서 terminating 상태(`ready=false`)로 바꾼다. kube-proxy, ingress controller, 외부 load balancer는 이 변경을 각자 비동기로 받아 반영한다.
- grace period(`terminationGracePeriodSeconds`, 기본 30초)는 `preStop` 실행 전에 시작된다. 기간이 끝나도 컨테이너가 살아 있으면 SIGKILL을 보낸다. `preStop`이 grace period를 넘기면 kubelet이 2초를 한 번 더 준다.

두 흐름이 병렬이라 SIGTERM을 받은 뒤에도 잠시 새 요청이 들어올 수 있다. Spring Boot 문서도 이 구간을 이유로 `preStop`에 sleep을 넣으라고 안내하고, sleep은 "새 요청이 이 Pod로 오지 않게 될 만큼" 길어야 하며 graceful shutdown 기간만 믿지 말라고 적고 있다. preStop 없이 바로 SIGTERM을 받으면 Tomcat·Netty는 새 연결을 거부하므로, 아직 라우팅이 바뀌지 않은 경로에서 connection refused나 reset이 난다.

```mermaid
sequenceDiagram
    accTitle: Kubernetes Pod 종료와 Spring Boot graceful shutdown 순서
    accDescr: Pod 삭제와 동시에 endpoint 제거가 전파되고, preStop sleep 동안 라우팅이 정리된 뒤 SIGTERM으로 Spring graceful shutdown이 시작된다. grace period가 끝나면 SIGKILL이 온다.
    participant API as API server
    participant EP as EndpointSlice / kube-proxy / Ingress / LB
    participant K as kubelet
    participant App as Spring Boot (PID 1)
    API->>EP: Pod Terminating, endpoint ready=false
    API->>K: Pod Terminating (grace period 시작)
    K->>App: preStop sleep N초
    Note over EP: 라우팅 정보 전파 (구간 길이는 환경마다 다름)
    Note over App: sleep 동안 SIGTERM 전이라 요청을 정상 처리, readiness UP
    K->>App: SIGTERM
    App->>App: readiness REFUSING_TRAFFIC
    App->>App: listener 정지, 웹서버 graceful shutdown (phase timeout)
    App->>App: 실행기 정지, 빈 소멸, HikariCP close
    App-->>K: 프로세스 종료 (exit 143)
    K-->>App: grace period 초과 시 SIGKILL (exit 137)
```

### preStop sleep

Kubernetes는 `preStop`에 `sleep` 동작을 직접 지원한다. feature gate 표 기준으로 `PodLifecycleSleepAction`은 1.29 alpha, 1.30 beta(기본 활성), 1.34 GA다. Spring Boot 문서는 1.32 이상에서 이 방식을 쓰라고 적고 있다. 그보다 낮은 버전이거나 기능을 끈 클러스터에서는 `exec`로 `sleep`을 호출하며, 이때는 이미지에 shell과 `sleep`이 있어야 한다. distroless 이미지라면 `sleep` 동작을 써야 한다.

```yaml
lifecycle:
  preStop:
    sleep:
      seconds: 10
# 1.30 미만 또는 sleep 동작을 쓸 수 없을 때
#   preStop:
#     exec:
#       command: ["sh", "-c", "sleep 10"]
```

sleep 길이는 라우팅 계층이 terminating endpoint를 반영하는 시간에 따라 정한다. kube-proxy만 거치는 ClusterIP 경로와, ingress controller나 Application Gateway for Containers처럼 Pod IP로 직접 보내는 경로, Azure Load Balancer health probe를 거치는 `externalTrafficPolicy: Local` 경로는 반영 시간이 다르다. 이 글은 경로별 수치를 확인하지 않았으므로 8장의 방법으로 측정해서 정한다. Spring Boot 문서는 예시로 10초를 쓴다.

### 종료 시간 예산

grace period는 preStop을 포함한 전체 시간이다. 다음 조건을 맞춰야 SIGKILL 전에 종료가 끝난다.

```text
terminationGracePeriodSeconds
  ≥ preStop sleep
  + 사용되는 phase 시간의 합 (listener, 웹서버 graceful, 실행기 등. phase마다 최대 timeout-per-shutdown-phase)
  + 소멸 단계 시간 (await-termination-period, HikariCP close 등)
  + 여유
```

기본값끼리 조합하면 이미 맞지 않는다. Kubernetes grace period 기본 30초와 Spring phase timeout 기본 30초가 같으므로, preStop 10초를 넣으면 웹서버 phase가 timeout까지 가는 경우 SIGKILL을 받는다. Spring Boot 문서도 phase timeout을 늘렸다면 `terminationGracePeriodSeconds`를 함께 늘리라고 적고 있다.

| 항목 | 예시 값 | 기준 |
| --- | --- | --- |
| preStop sleep | 10s | 라우팅 반영 시간 측정값 |
| `timeout-per-shutdown-phase` | 20s | 정상 요청 p99.9보다 길게 |
| `await-termination-period` | 10s | 비동기 작업 길이 |
| Kafka/Rabbit `shutdownTimeout` | 10s / 5s(기본) | 메시지 1건 처리 시간 |
| `terminationGracePeriodSeconds` | 60s | Kafka listener가 있는 경우: 10 + 10 + 20 + 10 + 여유 10. listener가 없으면 3장 예시처럼 45s. 모든 phase가 timeout까지 가는 경우는 드물지만 상한으로 계산한다 |

### Deployment, PDB, 노드 drain

- Deployment rolling update의 기본값은 `maxSurge: 25%`, `maxUnavailable: 25%`다. 복제본이 적은 서비스는 `maxUnavailable: 0`, `maxSurge: 1`처럼 새 Pod가 Ready가 된 뒤 옛 Pod를 내리게 한다.
- `kubectl drain`과 AKS 노드 업그레이드는 Eviction API로 Pod를 내리고, Eviction API는 PodDisruptionBudget을 지킨다. evict된 Pod도 일반 삭제와 같은 종료 흐름(preStop, SIGTERM, grace period)을 거친다.
- AKS 노드 풀 업그레이드는 기본으로 surge 노드 1개를 추가한 뒤 기존 노드를 cordon·drain하고 reimage한다. 노드 drain timeout 기본값은 30분이다. PDB가 `maxUnavailable: 0`처럼 evict를 허용하지 않으면 drain이 막히며, AKS는 업그레이드 전 검사에서 이런 PDB를 찾아낸다.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: app
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: app
```

### keep-alive 연결과 Azure Load Balancer

endpoint가 제거돼도 이미 맺어진 TCP 연결은 Pod로 계속 이어진다. kube-proxy는 새 연결의 목적지만 바꾸므로, 클라이언트나 ingress가 keep-alive로 붙잡은 연결은 서버가 닫을 때까지 그 Pod로 요청을 보낸다. preStop sleep 동안에는 이 요청도 정상 처리된다. SIGTERM 뒤 Tomcat·Netty는 쉬고 있던 연결의 요청을 거부하므로, 클라이언트가 그 연결을 막 재사용하는 순간과 겹치면 connection reset이나 EOF를 받는다. 클라이언트 쪽에서 오래된 연결 검증, 멱등 요청에 한한 재시도가 필요하다.

Azure Standard Load Balancer는 유휴 흐름을 기본 4분(설정 범위 4~100분) 뒤 조용히 버린다. TCP reset 옵션을 켜지 않으면 클라이언트는 이를 알지 못한다. 클라이언트 연결 풀의 유휴 timeout을 4분보다 짧게 두면 종료 때와 평상시 모두 끊긴 연결 재사용이 줄어든다.

### graceful shutdown이 다루지 못하는 종료

| 사건 | 신호 | 결과 |
| --- | --- | --- |
| OOMKill | SIGKILL | shutdown hook 없음. 처리 중 요청과 트랜잭션이 바로 끊긴다 |
| grace period 초과 | SIGKILL | 남은 phase 생략 |
| 노드 장애, 강제 삭제(`--grace-period=0 --force`) | 없음 또는 짧은 유예 | 종료 처리 기대 불가 |
| 호스트 유지보수로 VM 일시 정지, 네트워크 순단 | 신호 없음 | 프로세스는 살아 있으나 연결이 소리 없이 끊길 수 있다 |

이런 경우는 클라이언트 timeout, 재시도, 멱등성, 연결 풀 복구 설정으로 대응한다. 연결이 RST 없이 사라질 때의 HikariCP 동작은 [HikariCP 연결 복구: 끊긴 연결이 풀에 남을 때](/docs/tech/hikaricp-rapid-recovery/)에 정리했다.

## 6. 설정 예시

### application.yml

```yaml
server:
  shutdown: graceful            # 3.4+ 기본값. 3.3 이하는 명시한다
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
  task:
    execution:
      shutdown:
        await-termination: true
        await-termination-period: 10s
    scheduling:
      shutdown:
        await-termination: true
        await-termination-period: 10s
management:
  endpoints:
    web:
      exposure:
        include: health
  endpoint:
    health:
      probes:
        enabled: true           # 기본값. 명시만 한 것
```

`await-termination: true`는 대기열에 남은 작업까지 실행한다. 대기열이 길면 `await-termination-period` 동안 끝나지 않을 수 있으므로 큐 크기도 함께 본다.

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: app
  template:
    metadata:
      labels:
        app: app
    spec:
      terminationGracePeriodSeconds: 45   # 3장 예산 예시: 10 + 20 + 10 + 여유 5
      containers:
        - name: app
          image: myregistry.azurecr.io/app:1.0.0
          ports:
            - containerPort: 8080
          lifecycle:
            preStop:
              sleep:
                seconds: 10
          startupProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 5
            failureThreshold: 30
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            periodSeconds: 10
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            periodSeconds: 5
            failureThreshold: 3
```

liveness group에는 DB 같은 외부 시스템 검사를 넣지 않는다. Spring Boot 문서는 외부 시스템 장애 때 모든 인스턴스가 재시작되는 연쇄 장애를 이유로 든다.

## 7. 자주 생기는 문제

### JVM이 SIGTERM을 받지 못함

Kubernetes는 컨테이너의 PID 1에 SIGTERM을 보낸다. Dockerfile의 shell form `ENTRYPOINT java -jar app.jar`는 `/bin/sh -c`의 하위 프로세스로 실행되고, Docker 문서대로 shell이 신호를 넘기지 않아 JVM이 SIGTERM을 받지 못한다. 그러면 grace period가 끝날 때 SIGKILL로 죽는다.

```dockerfile
# 신호가 JVM에 전달된다 (exec form)
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

```sh
#!/bin/sh
# 시작 스크립트를 써야 한다면 마지막에 exec로 JVM이 PID 1을 넘겨받게 한다
export JAVA_OPTS="..."
exec java $JAVA_OPTS -jar /app/app.jar
```

- Jib의 기본 entrypoint는 exec form의 `java` 직접 실행이다(Jib FAQ).
- Cloud Native Buildpacks(Spring Boot `bootBuildImage`/`spring-boot:build-image`)의 launcher는 앱 프로세스를 exec로 실행한다(lifecycle `launcher.go`). 이미지마다 `kubectl exec <pod> -- ps -o pid,args` 등으로 PID 1이 `java`인지 확인하는 편이 확실하다.
- JVM 하나만 실행하는 컨테이너라면 `tini`나 `dumb-init`이 필수는 아니다. 셸 스크립트가 자식 프로세스를 여럿 띄우거나 좀비 프로세스 회수가 필요하면 쓴다.

### 로컬에서는 되는데 운영에서 안 됨

IDE의 정지 버튼은 SIGTERM이 아닌 강제 종료일 수 있다고 Spring Boot 문서가 적고 있다. 로컬 확인은 `kill -TERM <pid>`나 `docker stop`으로 한다.

### 오래 열린 요청: long polling, SSE, WebSocket

graceful shutdown은 처리 중인 요청이 끝나기를 기다리므로, 끝나지 않는 요청이 있으면 phase timeout을 모두 쓰고 강제로 끊긴다. 업그레이드된 WebSocket 연결을 웹서버별로 "처리 중 요청"으로 세는지는 문서에 명시가 없다(미확인). `ContextClosedEvent`나 `SmartLifecycle` 빈에서 서버가 먼저 close 프레임이나 종료 이벤트를 보내 클라이언트가 다른 Pod로 다시 붙게 하는 편이 예측 가능하다. WebSocket 연결 동작은 [WebSocket 글](/docs/tech/websocket/)에 정리했다.

### 재시도와 비멱등 요청

connection reset을 받은 클라이언트는 요청이 서버에서 처리됐는지 알 수 없다. ingress나 클라이언트 라이브러리가 연결 오류에 자동 재시도하도록 설정돼 있으면 POST 같은 비멱등 요청이 두 번 처리될 수 있다. 자동 재시도는 멱등 요청이나 멱등 키가 있는 요청으로 제한한다.

### 확인할 로그와 상태

| 위치 | 확인 내용 |
| --- | --- |
| 애플리케이션 로그 | `Commencing graceful shutdown`, `Graceful shutdown complete` 또는 `aborted`, `Shutdown phase ... ends with N bean(s) still running`(phase timeout 초과 경고) |
| `kubectl describe pod` / events | `Killing`, `FailedPreStopHook` |
| 컨테이너 종료 코드 | 143(SIGTERM으로 정상 종료), 137(SIGKILL: grace period 초과 또는 OOMKill. `reason: OOMKilled`로 구분) |

Pod가 삭제되면 `kubectl logs`로 볼 수 없으므로, 종료 로그는 Container Insights 같은 로그 수집으로 남겨 둔다.

## 8. 검증 방법

부하를 건 상태에서 rolling restart를 하고 오류를 센다.

```javascript
// shutdown-test.js
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  scenarios: {
    steady: {
      executor: 'constant-arrival-rate',
      rate: 200,
      timeUnit: '1s',
      duration: '5m',
      preAllocatedVUs: 100,
    },
  },
};

export default function () {
  const res = http.get(`${__ENV.TARGET}/api/ping`);
  check(res, { 'status is 200': (r) => r.status === 200 });
}
```

```sh
k6 run -e TARGET=https://app.example.com shutdown-test.js &
sleep 30
kubectl rollout restart deployment/app
kubectl rollout status deployment/app
```

- `http_req_failed`, 상태 코드 0(연결 오류), 502/503/504 수를 본다. k6는 연결 오류를 상태 코드 0으로 기록한다.
- 처리 시간이 긴 엔드포인트(예: 5초 sleep)를 섞어 graceful 대기를 확인한다.
- preStop 없음, preStop 5초, 10초를 바꿔 가며 오류가 0이 되는 최소값을 찾고, 그 값에 여유를 더해 정한다.
- `kubectl drain`으로 노드 drain도 같은 방식으로 시험한다. AKS 노드 풀 업그레이드는 drain과 같은 경로를 탄다.
- `hey -z 5m -q 50 -c 20 <URL>`이나 `wrk`로도 같은 시험을 할 수 있다.

## 참고

- [Spring Boot Reference: Graceful Shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html)
- [Spring Boot 3.3 Reference: Graceful Shutdown](https://docs.spring.io/spring-boot/3.3/reference/web/graceful-shutdown.html): 3.3까지의 opt-in 설정과 Undertow 503 동작
- [Spring Boot 3.4 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.4-Release-Notes): graceful shutdown 기본 활성
- [Spring Boot 4.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide): Undertow 지원 제거
- [Spring Boot How-to: Kubernetes Container Lifecycle](https://docs.spring.io/spring-boot/how-to/deployment/cloud.html#howto.deployment.cloud.kubernetes.container-lifecycle)
- [Spring Boot Reference: Kubernetes Probes](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes)
- [Spring Boot API: TomcatWebServer](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/tomcat/TomcatWebServer.html), [JettyWebServer](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/jetty/JettyWebServer.html), [NettyWebServer](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/reactor/netty/NettyWebServer.html)
- Spring Boot 소스: [WebServerApplicationContext](https://github.com/spring-projects/spring-boot/blob/main/module/spring-boot-web-server/src/main/java/org/springframework/boot/web/server/context/WebServerApplicationContext.java)(phase 상수), [ServletWebServerApplicationContext](https://github.com/spring-projects/spring-boot/blob/main/module/spring-boot-web-server/src/main/java/org/springframework/boot/web/server/servlet/context/ServletWebServerApplicationContext.java)(`doClose`), [LifecycleProperties](https://github.com/spring-projects/spring-boot/blob/main/core/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/context/LifecycleProperties.java), [TaskExecutorConfigurations](https://github.com/spring-projects/spring-boot/blob/main/core/spring-boot-autoconfigure/src/main/java/org/springframework/boot/autoconfigure/task/TaskExecutorConfigurations.java), [Tomcat GracefulShutdown](https://github.com/spring-projects/spring-boot/blob/main/module/spring-boot-tomcat/src/main/java/org/springframework/boot/tomcat/GracefulShutdown.java)
- Spring Framework 소스: [SmartLifecycle](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/SmartLifecycle.java), [DefaultLifecycleProcessor](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/context/support/DefaultLifecycleProcessor.java), [ExecutorConfigurationSupport](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/scheduling/concurrent/ExecutorConfigurationSupport.java), [ThreadPoolTaskExecutor](https://github.com/spring-projects/spring-framework/blob/main/spring-context/src/main/java/org/springframework/scheduling/concurrent/ThreadPoolTaskExecutor.java)
- [Spring Kafka ContainerProperties](https://github.com/spring-projects/spring-kafka/blob/main/spring-kafka/src/main/java/org/springframework/kafka/listener/ContainerProperties.java), [Spring AMQP AbstractMessageListenerContainer](https://github.com/spring-projects/spring-amqp/blob/main/spring-rabbit/src/main/java/org/springframework/amqp/rabbit/listener/AbstractMessageListenerContainer.java)
- [HikariCP HikariPool 소스](https://github.com/brettwooldridge/HikariCP/blob/dev/src/main/java/com/zaxxer/hikari/pool/HikariPool.java)(`shutdown()`)
- [Kubernetes: Termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)
- [Kubernetes: Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)
- [Kubernetes: Feature Gates (removed)](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/): `PodLifecycleSleepAction` 단계별 버전
- [Kubernetes: Pods And Endpoints Termination Flow](https://kubernetes.io/docs/tutorials/services/pods-and-endpoint-termination-flow/)
- [Kubernetes: Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), [Safely Drain a Node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/), [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Microsoft: Upgrade AKS node pools with rolling upgrades](https://learn.microsoft.com/azure/aks/upgrade-aks-node-pools-rolling), [Upgrade options for AKS clusters](https://learn.microsoft.com/azure/aks/upgrade-cluster)
- [Microsoft: Load Balancer TCP Reset and idle timeout](https://learn.microsoft.com/azure/load-balancer/load-balancer-tcp-reset)
- [Docker: Dockerfile reference, ENTRYPOINT](https://docs.docker.com/reference/dockerfile/#entrypoint)
- [Jib FAQ](https://github.com/GoogleContainerTools/jib/blob/master/docs/faq.md), [Buildpacks lifecycle launcher](https://github.com/buildpacks/lifecycle/blob/main/launch/launcher.go)
