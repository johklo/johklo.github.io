---
title: "13. Kubernetes에서 실행하기"
description: "컨테이너 안 JVM의 메모리와 CPU, 프로브, 종료 시간 예산, 이미지 구성, 배치와 확장, 기동 시간을 주문 API 기준으로 정하는 방법"
date: 2026-12-09T09:30:00+09:00
weight: 130
tags: ["spring-boot-for-architects", "spring-boot", "kubernetes", "aks", "jvm", "container"]
math: false
draft: false
---

주문 API를 AKS에 올리면서 메모리 limit 2Gi, CPU limit 1을 주었다. 첫 주에는 Heap이 512MB까지만 쓰여 메모리가 남았고, 다음 주에 `-Xmx1900m`로 올리자 트래픽이 몰린 시간에 Pod가 `OOMKilled`로 재시작됐다. 같은 시기에 GC 로그를 보니 G1이 아니라 Serial GC가 돌고 있었다. 세 현상은 모두 JVM이 컨테이너 한도를 읽어 기본값을 정하는 방식에서 나온다.

## 1. 컨테이너 안의 JVM 메모리

JDK는 cgroup의 메모리 한도를 읽어 "물리 메모리"로 쓴다. Heap 최대 크기는 그 값에 `-XX:MaxRAMPercentage`를 곱해 정해지고, 기본값은 25%다([JDK 21 `java` 명령 문서](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)). limit 2Gi에 옵션이 없으면 Heap 상한은 약 512MB다.

컨테이너가 쓰는 메모리는 Heap만이 아니다.

```text
컨테이너 메모리 limit (예: 2Gi)
├─ Heap                       MaxRAMPercentage 또는 -Xmx
└─ 비Heap
   ├─ Metaspace               로드한 클래스 수에 비례
   ├─ 코드 캐시               JIT 컴파일 결과
   ├─ 스레드 스택             스레드 수 × 스택 크기(-Xss)
   ├─ Direct buffer           NIO, 네트워크 라이브러리
   ├─ GC 자료구조             G1은 Heap 크기에 비례해 추가 사용
   └─ 기타 native             JNI, 압축 라이브러리, malloc 단편화
```

| 현상 | 원인 | 남는 흔적 |
| --- | --- | --- |
| `OOMKilled` | 컨테이너 전체 사용량이 limit을 넘어 커널이 SIGKILL | Pod 상태의 종료 사유 `OOMKilled`, 종료 코드 137. JVM 로그에는 아무것도 없다 |
| `java.lang.OutOfMemoryError` | JVM 안의 특정 영역(Heap, Metaspace, Direct buffer, 스레드 생성)이 한도에 도달 | 애플리케이션 로그의 예외와 영역 이름. 프로세스는 살아 있을 수 있다 |

처음 장면의 `-Xmx1900m`은 비Heap에 100MB 남짓만 남겨 `OOMKilled`를 불렀다. 주문 API처럼 Tomcat 스레드 200개, Hikari, 메시지 클라이언트를 쓰는 서비스는 비Heap이 수백 MB가 된다. 보통 `-XX:MaxRAMPercentage=70` 안팎에서 시작하고, 부하 시험에서 `jvm.memory.used{area="nonheap"}`와 컨테이너 working set의 차이를 보고 조정한다. 정확한 비Heap 내역은 `-XX:NativeMemoryTracking=summary`와 `jcmd <pid> VM.native_memory summary`로 본다.

`OutOfMemoryError` 뒤에 프로세스가 반쯤 고장 난 채로 요청을 받는 것을 피하려면 `-XX:+ExitOnOutOfMemoryError`로 종료시키고 Kubernetes가 재시작하게 하는 선택지가 있다. 힙 덤프가 필요하면 `-XX:+HeapDumpOnOutOfMemoryError`와 덤프를 쓸 볼륨을 함께 정한다.

### GC 선택과 서버급 판단

JDK는 G1을 기본으로 쓰지만, HotSpot의 `os::is_server_class_machine()`이 서버급이 아니라고 판단하면 Serial GC를 고른다. 기준은 활성 프로세서 2개 미만 또는 메모리 1792MB 미만이고, 컨테이너에서는 CPU limit과 메모리 limit이 이 판단의 입력이다. CPU limit 1인 Pod는 메모리와 상관없이 Serial GC가 된다. Serial GC는 GC 중 애플리케이션 스레드를 모두 멈추고 GC 스레드 하나로 일한다. Heap이 큰데 Serial GC가 선택되면 멈춤이 길어진다.

```text
-XX:+UseG1GC                 GC를 명시해 판단에 기대지 않는다
-XX:MaxRAMPercentage=70
-XX:+ExitOnOutOfMemoryError
-Xlog:gc*:stdout             (선택) GC 로그
```

## 2. CPU request, limit과 availableProcessors

| 설정 | JVM에 미치는 영향 |
| --- | --- |
| CPU limit(cgroup quota) | `Runtime.availableProcessors()`가 이 값을 따른다. GC 스레드 수, JIT 컴파일러 스레드 수, `ForkJoinPool.commonPool()` 크기, 서버급 판단이 여기서 나온다 |
| CPU request(cgroup shares) | JDK 19부터 프로세서 수 계산에 쓰지 않는다(JDK-8281181). 스케줄링과 경합 시 CPU 배분에만 쓰인다 |
| limit 없음 | 노드 전체 코어 수가 보인다. GC, JIT 스레드가 노드 코어 수만큼 만들어진다 |
| `-XX:ActiveProcessorCount=N` | 위 계산을 덮어쓴다 |

CPU limit은 CFS quota라서 짧은 주기(기본 100ms) 안에 할당량을 다 쓰면 남은 시간 동안 멈춘다. JIT 컴파일이 몰리는 기동 직후, GC 스레드가 여러 개 도는 순간에 스로틀링이 생기고 응답 지연이 튄다. 컨테이너 지표의 throttled 시간(`container_cpu_cfs_throttled_periods_total` 등)으로 확인한다.

선택지는 두 가지다. limit을 request보다 넉넉하게 두거나 없애고 `-XX:ActiveProcessorCount`로 JVM이 보는 코어 수를 고정하는 방식, 또는 limit을 request와 같게 두어 예측 가능한 Guaranteed QoS를 얻는 방식이다. 어느 쪽이든 CPU limit 1 이하는 Serial GC 선택과 스로틀링을 함께 부르므로 주문 API 같은 동기 API에는 피하고, 불가피하면 GC를 명시한다.

## 3. 프로브

| 프로브 | 실패하면 | 주문 API 구성(예) |
| --- | --- | --- |
| startupProbe | 성공 전까지 liveness, readiness 검사를 미룬다. 기간 안에 성공하지 못하면 재시작 | `/livez`, `periodSeconds: 5`, `failureThreshold: 24`(최대 120초) |
| readinessProbe | Service endpoint에서 빠진다. 재시작하지 않는다 | `/readyz`, `periodSeconds: 5`, `failureThreshold: 3` |
| livenessProbe | 컨테이너 재시작 | `/livez`, `periodSeconds: 10`, `failureThreshold: 3` |

Spring Boot 문서는 readiness가 기동 작업이 끝날 때까지 실패하므로 startupProbe가 꼭 필요하지는 않다고 적는다. 다만 기동이 liveness 허용 시간보다 길면 기동 중에 재시작되므로, 그런 서비스는 liveness 경로를 쓰는 startupProbe를 둔다. `initialDelaySeconds`를 길게 잡는 방식은 기동이 빨라도 그만큼 기다리게 만든다.

liveness에 외부 의존성을 넣지 않는 이유와 관리 포트를 분리했을 때 `/livez`, `/readyz`를 쓰는 이유는 [12. 관측성](/docs/tech/spring-boot-for-architects/12-observability/)에 정리했다. GC 멈춤이 liveness timeout(`timeoutSeconds` 기본 1초)보다 길면 정상 Pod도 실패로 보일 수 있으므로, liveness는 timeout과 실패 횟수를 넉넉하게 잡는다.

## 4. 종료 시간 예산

Pod 삭제 시 endpoint 제거와 SIGTERM 전달이 병렬로 일어나므로, preStop 대기로 라우팅이 정리될 시간을 벌고 그 뒤 Spring Boot graceful shutdown이 처리 중 요청을 마무리한다.

```text
terminationGracePeriodSeconds
  ≥ preStop sleep
  + 사용되는 SmartLifecycle phase 시간의 합(phase마다 최대 spring.lifecycle.timeout-per-shutdown-phase)
  + 빈 소멸과 JVM 종료 여유
```

| 항목 | 기본값 | 출처 |
| --- | --- | --- |
| `server.shutdown` | 3.4부터 `graceful`, 3.3 이하 `immediate` | Spring Boot 3.4 릴리스 노트 |
| `spring.lifecycle.timeout-per-shutdown-phase` | 30s | Spring Boot 애플리케이션 속성 |
| `terminationGracePeriodSeconds` | 30 | Kubernetes Pod 수명 주기 문서 |
| preStop `sleep` 동작 | 1.30 beta(기본 활성), 1.34 GA | Kubernetes feature gate 표 |

기본값끼리도 맞지 않는다. grace 30초와 phase 30초가 같아서 preStop을 넣는 순간 SIGKILL 여지가 생긴다. 주문 API의 예시는 다음과 같다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-api
spec:
  template:
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: app
          image: acr.example.io/order-api:1.4.2
          env:
            - name: SPRING_LIFECYCLE_TIMEOUT_PER_SHUTDOWN_PHASE
              value: "20s"
          lifecycle:
            preStop:
              sleep:
                seconds: 10
          startupProbe:
            httpGet: { path: /livez, port: 8080 }
            periodSeconds: 5
            failureThreshold: 24
          readinessProbe:
            httpGet: { path: /readyz, port: 8080 }
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /livez, port: 8080 }
            periodSeconds: 10
            timeoutSeconds: 3
          resources:
            requests: { cpu: "1", memory: 2Gi }
            limits:   { cpu: "2", memory: 2Gi }
```

phase별 순서, 메시지 리스너와 실행기 종료, sleep 길이를 정하는 측정 방법은 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)에 있다.

### PID 1과 exec 형식

SIGTERM은 컨테이너의 PID 1에 전달된다. Dockerfile의 ENTRYPOINT를 셸 형식(`ENTRYPOINT java -jar app.jar`)으로 쓰면 `/bin/sh`가 PID 1이 되고, 셸은 SIGTERM을 Java에 전달하지 않는다. Java는 shutdown hook을 실행하지 못한 채 grace 시간 뒤 SIGKILL을 받는다.

```dockerfile
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=70", "-jar", "application.jar"]
```

시작 스크립트가 꼭 필요하면 스크립트 마지막 줄을 `exec java ...`로 써서 Java가 셸을 대체하게 한다.

## 5. 이미지

| 방식 | 내용 | 주의 |
| --- | --- | --- |
| 레이어드 jar + Dockerfile | `java -Djarmode=tools -jar app.jar extract --layers --destination extracted`(3.3부터 `tools` jarmode)로 `dependencies`, `spring-boot-loader`, `snapshot-dependencies`, `application` 레이어를 나눈다 | 코드만 바뀌면 `application` 레이어만 다시 받는다 |
| Cloud Native Buildpacks | `mvn spring-boot:build-image` 또는 `gradle bootBuildImage`. Paketo 빌더가 JRE, 레이어, 실행 설정을 정한다 | Paketo 메모리 계산기가 `-Xmx`를 직접 계산한다. 기본 스레드 수 250을 기준으로 비Heap을 빼므로 `MaxRAMPercentage` 설정과 겹치지 않게 한다 |
| distroless 등 최소 이미지 | 셸, 패키지 관리자가 없다 | preStop에 `exec`로 `sleep`을 부를 수 없다. Kubernetes `sleep` 동작(1.30 이상)을 쓴다. 장애 때 `kubectl exec`로 셸에 들어갈 수 없으므로 `kubectl debug` 절차를 정한다 |

실행 사용자는 비루트로 둔다. Paketo 스택 이미지는 전용 비루트 사용자로 실행된다([Paketo stacks](https://paketo.io/docs/concepts/stacks/)). Dockerfile을 직접 쓰면 `USER`를 지정하고, Pod에 `securityContext.runAsNonRoot: true`와 `readOnlyRootFilesystem: true`를 둔다. 읽기 전용 루트 파일 시스템이면 Tomcat 임시 디렉터리, 힙 덤프 경로에 `emptyDir`를 붙인다.

## 6. 설정과 비밀

ConfigMap과 환경 변수가 이미지 안 `application.yml`을 덮어쓰는 순서, Key Vault와 Workload Identity로 비밀을 받는 방식은 [05. 외부 설정과 프로필](/docs/tech/spring-boot-for-architects/05-externalized-configuration/)에서 다뤘다. 이 장에서 덧붙일 것은 두 가지다.

- JVM 옵션은 `JAVA_TOOL_OPTIONS` 환경 변수로 넣을 수 있다. 이미지 ENTRYPOINT의 옵션과 겹치면 어느 쪽이 이기는지 헷갈리므로 한 곳에서만 지정한다.
- ConfigMap 변경은 이미 떠 있는 Pod의 환경 변수를 바꾸지 않는다. 롤링 재시작이 필요하고, 그 재시작이 앞의 종료 시간 예산을 따른다.

## 7. 배치와 확장

| 수단 | 목적 | 주문 API 구성(예) |
| --- | --- | --- |
| PodDisruptionBudget | 노드 drain, 클러스터 업그레이드 같은 자발적 중단 때 동시에 내려가는 Pod 수 제한 | `minAvailable: 2` 또는 `maxUnavailable: 1` |
| topologySpreadConstraints | 가용 영역, 노드에 Pod 분산 | `topologyKey: topology.kubernetes.io/zone`, `maxSkew: 1` |
| HPA | 부하에 따라 Pod 수 조정 | 아래 표 |

PDB는 drain을 막을 수 있다. replicas 2에 `minAvailable: 2`면 노드 업그레이드가 멈춘다.

HPA 지표 선택은 병목이 어디인지에 달려 있다.

| 지표 | 맞는 경우 | 함정 |
| --- | --- | --- |
| CPU 사용률(request 대비) | CPU가 실제 병목인 계산형 서비스 | 결제 지연으로 스레드가 대기만 하면 CPU는 낮아 확장되지 않는다. 기동 직후 JIT로 CPU가 높아 불필요하게 확장된다 |
| 요청 수, 처리 중 요청 수 | I/O 대기가 많은 주문 API | 사용자 정의 지표 어댑터(예: AKS의 KEDA)가 필요하다 |
| 메모리 | 대개 맞지 않는다 | JVM은 Heap을 잘 돌려주지 않아 축소가 일어나지 않는다 |

확장에는 DB 한도라는 천장이 있다. Pod 수 × `maximum-pool-size`가 DB 세션 한도를 넘지 않도록 HPA `maxReplicas`를 정한다([08. DataSource와 HikariCP](/docs/tech/spring-boot-for-architects/08-datasource-and-hikaricp/)). 하위 호출 지연이 원인일 때 Pod를 늘리면 결제 서비스와 DB 부하만 늘어난다.

## 8. 기동 시간

새 Pod가 Ready가 되는 시간이 노드 장애, drain, 확장의 복구 시간이다.

| 방법 | 효과 | 대가 |
| --- | --- | --- |
| CDS | 클래스 로딩 결과를 아카이브로 재사용 | 학습 실행이 필요하고, 앱이 바뀌면 다시 만든다. 같은 JDK로 실행해야 한다 |
| AOT cache(JEP 483) | CDS의 후속. Spring Boot 문서는 Java 25 이상에서 이것을 권장한다 | 위와 같다 |
| Spring AOT on JVM(`spring.aot.enabled=true`) | 빈 정의를 빌드 시 생성해 기동 중 처리를 줄인다 | 빌드 단계 추가, 조건부 빈이 빌드 시 고정된다 |
| GraalVM Native Image | 기동이 크게 빠르고 메모리가 작다 | 빌드가 오래 걸리고, 리플렉션 힌트가 필요하고, 프로필별 빈 구성이 빌드 시 고정된다. JIT가 없어 장시간 처리량은 JVM보다 낮을 수 있다. JFR, 에이전트 기반 도구 지원이 다르다 |

CDS 학습 실행은 Spring Boot가 지원하는 `spring.context.exit=onRefresh`로 컨텍스트 갱신 직후 종료하게 해서 만든다([Class Data Sharing 문서](https://docs.spring.io/spring-boot/3.5/reference/packaging/class-data-sharing.html)).

```bash
java -Djarmode=tools -jar order-api.jar extract --destination application
cd application
java -XX:ArchiveClassesAtExit=application.jsa -Dspring.context.exit=onRefresh -jar order-api.jar
# 실행
java -XX:SharedArchiveFile=application.jsa -jar order-api.jar
```

Buildpacks를 쓰면 `BP_JVM_CDS_ENABLED=true`로 빌드 중 학습 실행을 맡길 수 있다. 학습 실행은 컨텍스트를 실제로 띄우므로 빌드 환경에서 DB 연결을 시도하지 않게 해야 한다.

기동 시간의 대부분이 JVM이 아니라 앱 작업(Flyway 마이그레이션, 캐시 예열, 원격 설정 조회)인 경우도 많다. `/actuator/startup`(`BufferingApplicationStartup` 필요)으로 단계별 시간을 먼저 본다.

## 9. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| Heap 비율 | `MaxRAMPercentage`로 지정하고 비Heap을 측정해 남긴다 | 기본 25%로 메모리 낭비, 또는 `-Xmx`를 limit에 붙여 `OOMKilled` |
| 메모리 request와 limit | 같게 둔다 | request가 작아 노드 메모리 압박 때 먼저 축출된다 |
| CPU limit | 2 미만이면 GC를 명시하고, 스로틀링 측정 후 결정 | limit 0.5로 Serial GC와 스로틀링이 함께 온다 |
| GC | 명시 지정 | 작은 Pod에서 자동으로 Serial GC가 선택된다 |
| 프로브 | startup, readiness, liveness 분리, liveness는 가용성 상태만 | `initialDelaySeconds`로 기동 시간을 때운다 |
| 종료 예산 | preStop + phase 합 + 여유 ≤ grace | 기본값끼리 조합해 SIGKILL |
| ENTRYPOINT | exec 형식, Java가 PID 1 | 셸 형식으로 SIGTERM이 전달되지 않는다 |
| 이미지 | 레이어 분리, 비루트, 최소 이미지면 `sleep` 동작 | distroless에 `exec sleep` preStop |
| PDB, 분산 | 영역 분산과 drain 가능한 PDB | PDB가 노드 업그레이드를 막는다 |
| HPA | 병목에 맞는 지표, `maxReplicas`는 DB 한도로 | CPU 기준이라 I/O 대기형 장애에 확장되지 않는다 |
| 기동 시간 | 측정하고 목표를 둔다. CDS부터 검토 | Native Image를 측정 없이 도입 |

## 10. 확인 방법

- `kubectl exec`(또는 `kubectl debug`)로 `java -XX:+PrintFlagsFinal -version | grep -E "MaxHeapSize|UseSerialGC|UseG1GC|ActiveProcessorCount"`를 실행해 실제 적용값을 본다. 실행 중 프로세스는 `jcmd 1 VM.flags`로 본다.
- 기동 로그나 `-Xlog:gc` 첫 줄에서 `Using G1`인지 확인한다.
- `kubectl describe pod`에서 `Last State: Terminated, Reason: OOMKilled`인지, 애플리케이션 로그에 `OutOfMemoryError`가 있는지 구분한다.
- 컨테이너 CPU throttled 지표와 `http.server.requests` p99를 같은 시간축에 놓는다.
- `kubectl delete pod` 중 부하를 걸어 5xx, connection reset이 없는지, 로그에 `Graceful shutdown complete`가 찍히는지 본다.
- `kubectl drain`을 시험 환경에서 실행해 PDB가 drain을 막지 않는지 확인한다.
- 새 Pod의 생성부터 Ready까지 시간을 배포 이벤트로 기록한다.

다음 글: [14. 테스트 전략](/docs/tech/spring-boot-for-architects/14-testing-strategy/)
