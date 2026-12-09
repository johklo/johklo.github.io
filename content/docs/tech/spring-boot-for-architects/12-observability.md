---
title: "12. 관측성"
description: "Actuator, Micrometer 지표, 추적, 구조화 로그로 주문 API의 장애 원인을 커넥션 풀 고갈, 하위 호출 지연, GC로 나누는 방법"
date: 2026-12-09T09:30:00+09:00
weight: 120
tags: ["spring-boot-for-architects", "spring-boot", "observability", "actuator", "micrometer", "opentelemetry"]
math: false
draft: false
---

금요일 저녁, 주문 API의 p99 응답 시간이 300ms에서 8초로 뛰었다. 결제 서비스 팀은 자기 쪽 지표가 정상이라고 하고, DBA는 DB 세션이 한도에 붙어 있다고 하고, 운영 팀은 Pod CPU가 높다고 한다. 세 말이 모두 맞을 수 있다. 결제 호출이 느려져 트랜잭션이 연결을 오래 잡았을 수도 있고, 풀이 작아 대기가 쌓였을 수도 있고, Full GC가 모든 스레드를 멈췄을 수도 있다. 이 셋을 5분 안에 가르려면 어떤 지표를 어떤 이름으로 모을지 장애 전에 정해 두어야 한다.

## 1. Actuator 엔드포인트와 노출 범위

Actuator는 애플리케이션 상태를 HTTP나 JMX로 내보내는 엔드포인트 모음이다. 엔드포인트가 쓸 수 있으려면 접근이 허용되고(access) 노출되어야(exposure) 한다.

| 속성 | 기본값 | 의미 |
| --- | --- | --- |
| `management.endpoints.web.exposure.include` | `health` | HTTP로 노출할 엔드포인트 |
| `management.endpoints.jmx.exposure.include` | `health` | JMX로 노출할 엔드포인트 |
| `management.endpoint.health.show-details` | `never` | health 응답에 구성 요소별 상세를 넣을지 |
| `management.endpoints.web.base-path` | `/actuator` | 엔드포인트 경로 접두사 |

기본으로는 HTTP와 JMX 모두 `health`만 노출된다. `shutdown`과 `heapdump`는 기본 접근도 막혀 있다([Endpoints 문서](https://docs.spring.io/spring-boot/3.5/reference/actuator/endpoints.html)). `env`, `configprops`, `heapdump`, `threaddump`는 비밀값이나 메모리 내용을 드러낼 수 있으므로 노출하려면 인증이나 네트워크 분리가 먼저다.

주문 API에서 운영에 필요한 최소 구성은 다음 정도다.

```yaml
management:
  server:
    port: 8081                 # 관리 포트 분리(예)
  endpoints:
    web:
      exposure:
        include: "health,info,prometheus"
  endpoint:
    health:
      probes:
        enabled: true
        add-additional-paths: true   # 주 포트에 /livez, /readyz 추가
```

### 관리 포트 분리

`management.server.port`를 지정하면 Actuator가 별도 포트에서 뜬다. Ingress나 Service가 주 포트(8080)만 열면 외부에서 `/actuator/prometheus`에 닿지 않고, Prometheus는 Pod IP의 8081로 직접 수집한다([Monitoring 문서](https://docs.spring.io/spring-boot/3.5/reference/actuator/monitoring.html)).

대가도 있다. 관리 포트는 주 애플리케이션과 웹 인프라(포트, 스레드, 커넥션)를 공유하지 않으므로, 주 포트가 새 연결을 받지 못하는 상황에서도 관리 포트의 프로브는 성공할 수 있다. Spring Boot 문서는 이 경우 `management.endpoint.health.probes.add-additional-paths=true`로 liveness, readiness 그룹을 주 포트의 `/livez`, `/readyz`에도 두라고 안내한다. 프로브는 주 포트 경로로, 지표 수집은 관리 포트로 나누는 구성이 된다.

## 2. Health 그룹과 프로브

Spring Boot는 애플리케이션 가용성 상태(`LivenessState`, `ReadinessState`)를 관리하고, Kubernetes 환경에서는 이를 health 그룹 `/actuator/health/liveness`, `/actuator/health/readiness`로 내보낸다. Kubernetes가 아닌 곳에서는 `management.endpoint.health.probes.enabled=true`로 켠다(기본값 `false`, Kubernetes 환경에서는 자동 활성).

```text
기동 중        Liveness=BROKEN   Readiness=REFUSING_TRAFFIC
컨텍스트 준비  Liveness=CORRECT  Readiness=REFUSING_TRAFFIC
기동 완료      Liveness=CORRECT  Readiness=ACCEPTING_TRAFFIC
종료 시작      Liveness=CORRECT  Readiness=REFUSING_TRAFFIC
```

종료 시점에 readiness가 바뀌는 순서와 preStop의 관계는 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)에 있다.

### liveness에 넣지 말아야 할 것

liveness가 실패하면 kubelet은 컨테이너를 재시작한다. 재시작으로 고칠 수 없는 원인을 liveness에 넣으면 장애가 커진다.

| 넣지 말 것 | 이유 |
| --- | --- |
| DB, 결제 서비스, 메시지 브로커 health | 의존 시스템이 한 번 흔들리면 모든 Pod가 동시에 재시작되고, 재기동 폭주가 DB를 다시 누른다 |
| 커넥션 풀 고갈 | 재시작하면 요청 처리 중이던 트랜잭션만 잃는다. 원인은 풀 크기나 하위 지연이다 |
| 느린 응답 | GC나 부하로 느린 Pod를 죽이면 남은 Pod 부하가 더 커진다 |

Spring Boot도 liveness, readiness 그룹에 다른 health indicator를 기본으로 넣지 않는다. readiness에 외부 시스템을 넣을지는 판단할 일이다. 모든 Pod가 공유하는 주문 DB를 readiness에 넣으면 DB 장애 때 모든 Pod가 빠지고, ClusterIP Service는 연결 자체를 받지 않는다. 사용자는 503 대신 연결 실패를 본다. 주문 API에서는 DB를 readiness에서 빼고, 실패는 응답 코드와 서킷 브레이커로 처리하는 편이 대개 예측하기 쉽다([10. 외부 호출과 복원력](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/)).

반대로 앱이 스스로 회복 불가능하다고 판단할 때는 `AvailabilityChangeEvent.publish(context, LivenessState.BROKEN)`으로 liveness를 내릴 수 있다. 예를 들어 필수 로컬 캐시 로딩이 영구 실패한 경우다.

## 3. Micrometer 지표 모델

Spring Boot의 지표는 Micrometer가 맡는다. 애플리케이션은 Micrometer API로 기록하고, 클래스패스에 있는 `micrometer-registry-*`가 그 값을 각 모니터링 시스템 형식으로 내보낸다.

| 개념 | 설명 | 예 |
| --- | --- | --- |
| Meter | 이름과 태그로 식별되는 측정 단위 | `http.server.requests{uri="/orders",status="200"}` |
| Counter | 단조 증가 값 | 주문 생성 건수 |
| Gauge | 현재 값 | 활성 연결 수 |
| Timer | 횟수, 합계, 최댓값, 선택적 히스토그램 | 요청 처리 시간 |
| Tag | 차원. 이름과 태그 값 조합마다 시계열이 하나 생긴다 | `method`, `status`, `uri` |

### 카디널리티 위험

태그 값의 조합 수만큼 시계열이 생긴다. 주문 ID, 사용자 ID, 원본 URL처럼 값이 끝없이 늘어나는 것을 태그로 쓰면 Prometheus 메모리와 Azure Monitor 비용이 함께 늘어난다.

- `http.server.requests`의 `uri` 태그는 `/orders/{orderId}` 같은 템플릿 값이다. 컨트롤러 매핑을 거치지 않는 경로는 템플릿이 없다.
- `http.client.requests`도 `RestClient`를 URI 템플릿(`.uri("/payments/{id}", id)`)으로 호출해야 템플릿 값이 태그가 된다. 문자열을 이어 붙여 완성된 URL을 넘기면 결제 ID마다 시계열이 생길 수 있다.
- 업무 지표(`order.created`)에 붙이는 태그는 결제 수단, 채널처럼 값의 개수가 정해진 것만 쓴다.
- 공통 태그(`management.metrics.tags.*`)로 서비스, 환경, 리전을 붙인다. Pod 이름은 수집기가 붙이는 라벨을 쓰는 편이 중복이 없다.

### 주문 API의 핵심 지표

| 영역 | 지표 이름 | 확인한 출처 |
| --- | --- | --- |
| 수신 요청 | `http.server.requests`(Timer. 태그 `method`, `uri`, `status`, `outcome`, `exception`) | Spring Boot Metrics 문서 |
| 발신 요청 | `http.client.requests`(자동 구성된 `RestClient.Builder` 등으로 만든 클라이언트만) | Spring Boot Metrics 문서 |
| 커넥션 풀 | `hikaricp.connections.active`, `.idle`, `.pending`, `.max`, `.min`, `.timeout`, `.acquire`, `.usage`, `.creation` | HikariCP `MicrometerMetricsTracker` 소스 |
| 웹서버 스레드 | `tomcat.threads.busy`, `tomcat.threads.config.max`(`server.tomcat.mbeanregistry.enabled=true` 필요, 기본 `false`) | Spring Boot Metrics 문서, Micrometer `TomcatMetrics` 소스 |
| GC | `jvm.gc.pause`(Timer. 태그 `action`, `cause`, `gc`) | Micrometer `JvmGcMetrics` 소스 |
| 메모리 | `jvm.memory.used`, `jvm.memory.committed`, `jvm.memory.max`(태그 `area`=heap/nonheap, `id`) | Micrometer JVM 메모리 convention 소스 |
| CPU | `process.cpu.usage`, `system.cpu.usage` | Micrometer `ProcessorMetrics` 소스 |
| 실행기 | `executor.active`, `executor.queued`, `executor.pool.size`, `executor.pool.max`, `executor.completed`, `executor.queue.remaining` | Micrometer `ExecutorServiceMetrics` 소스 |

`executor.*`는 `ThreadPoolTaskExecutor`, `ThreadPoolTaskScheduler` 빈에 자동으로 붙고 빈 이름이 `name` 태그가 된다. [07. 동시성과 가상 스레드](/docs/tech/spring-boot-for-architects/07-concurrency-and-virtual-threads/)에서 만든 `OrderEventPublisher`용 실행기를 이름으로 구분해 두면 큐 적체를 바로 볼 수 있다. 가상 스레드를 켜면 Tomcat 스레드 지표는 요청 동시성을 나타내지 못하므로 `hikaricp.connections.pending`과 하위 호출 지표가 더 중요해진다.

p95, p99를 여러 Pod에 걸쳐 합산하려면 앱 안에서 계산한 백분위 대신 히스토그램을 내보낸다.

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
        http.client.requests: true
```

## 4. 지표 내보내기 경로

| 경로 | 구성 | 맞는 경우 |
| --- | --- | --- |
| Prometheus 수집 | `micrometer-registry-prometheus` 추가, `/actuator/prometheus` 노출. AKS에서는 Azure Monitor managed service for Prometheus가 수집할 수 있다 | Grafana 기반 대시보드와 PromQL 경보를 쓰는 팀 |
| OTLP 푸시 | `micrometer-registry-otlp`, `management.otlp.metrics.export.url`로 OpenTelemetry Collector에 보낸다 | 지표, 추적, 로그를 Collector 하나로 모아 여러 백엔드로 보내는 구성 |
| Application Insights Java 에이전트 | `-javaagent:applicationinsights-agent-<버전>.jar`와 연결 문자열. Microsoft 문서는 Java용 "Azure Monitor OpenTelemetry Distro"라고 부른다 | 코드 변경 없이 요청, 의존성 호출, 로그, Micrometer 지표를 Application Insights로 보내는 경우 |
| Spring Cloud Azure Starter Monitor | GraalVM Native Image로 만든 Spring Boot 앱용 | Native Image를 쓰는 경우 |

Application Insights Java 에이전트는 기본으로 초당 5건 요청 비율로 샘플링한다([Microsoft Learn: Enable OpenTelemetry in Application Insights](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable?tabs=java)). Micrometer Tracing의 기본 샘플링 10%와는 별개의 설정이므로, 두 방식을 함께 쓰면 trace가 어느 쪽 기준으로 남는지 정해야 한다. 둘을 같은 범위에 겹쳐 쓰면 span이 중복되거나 끊길 수 있으므로 추적은 한쪽으로 정한다.

## 5. 추적과 로그 상관관계

Spring Boot 3.x는 Micrometer Observation API로 요청, 클라이언트 호출, 메시지 처리를 관측하고, Micrometer Tracing이 이를 span으로 바꾼다. OpenTelemetry를 쓰려면 다음 의존성을 넣는다([Tracing 문서](https://docs.spring.io/spring-boot/3.5/reference/actuator/tracing.html)).

```text
spring-boot-starter-actuator
io.micrometer:micrometer-tracing-bridge-otel     Observation → OpenTelemetry
io.opentelemetry:opentelemetry-exporter-otlp     OTLP로 내보내기(management.otlp.tracing.endpoint)
```

Spring Boot 4.x 문서는 이 조합 대신 `spring-boot-starter-opentelemetry` 스타터와 `management.opentelemetry.tracing.export.otlp.*` 속성을 쓴다. 업그레이드 때 속성 이름이 바뀌는 부분이다.

```text
주문 API: POST /orders            traceId=803b..., spanId=a1
  ├─ JDBC(OrderRepository.save)   (DataSource 관측 계측이 있을 때)
  ├─ PaymentClient: POST /payments  spanId=b2  ── traceparent 헤더 ──▶ 결제 서비스
  └─ OrderEventPublisher.send      spanId=c3  ── 메시지 헤더 ──▶ 소비자
```

전파가 되려면 클라이언트를 자동 구성된 `RestClient.Builder`, `WebClient.Builder`, `RestTemplateBuilder`로 만들어야 한다. `RestClient.create()`로 직접 만든 클라이언트는 trace 헤더도, `http.client.requests` 지표도 남기지 않는다. `PaymentClient` 코드 리뷰에서 확인할 항목이다.

```java
@Configuration
class PaymentClientConfig {
    @Bean
    RestClient paymentRestClient(RestClient.Builder builder) {   // 자동 구성된 빌더 주입
        return builder.baseUrl("http://payment-service").build();
    }
}
```

| 항목 | 값 | 비고 |
| --- | --- | --- |
| `management.tracing.sampling.probability` | `0.1` | 기본 10% 샘플링 |
| `logging.pattern.correlation` | 로깅 시스템별 기본값 | Spring Boot 3.2부터 있는 속성 |
| 로그 상관 ID 형식 | `[traceId-spanId]` | Micrometer Tracing이 있으면 기본으로 로그에 붙는다 |

샘플링 10%는 장애 분석에 모자랄 수 있다. 오류 응답이나 느린 요청을 반드시 남기려면 Collector의 tail sampling 같은 별도 수단이 필요하다. 샘플링되지 않은 요청도 로그에는 traceId가 찍히므로, 로그로 요청 하나를 따라가는 일은 샘플링과 무관하게 된다.

## 6. 구조화 로그

Spring Boot 3.4부터 JSON 로그를 설정 하나로 켤 수 있다. 지원 형식은 `ecs`, `gelf`, `logstash`다([Logging 문서](https://docs.spring.io/spring-boot/3.5/reference/features/logging.html)).

```yaml
logging:
  structured:
    format:
      console: ecs
```

컨테이너 stdout을 Azure Monitor Container insights나 Collector가 수집하면, JSON 필드로 traceId, 로거, 레벨을 검색할 수 있다. 텍스트 로그는 여러 줄 스택 트레이스가 줄마다 다른 레코드로 쪼개지기 쉽다. 3.3 이하에서는 Logback 인코더를 직접 구성해야 한다.

로그에 넣지 않을 것도 정한다. 카드 번호, 결제 토큰, 개인정보는 MDC나 메시지에 넣지 않는다. 구조화 로그는 검색이 쉬운 만큼 유출도 쉽다.

## 7. 원인을 가르는 대시보드와 경보

처음 장면의 세 가지 원인은 지표 조합으로 구분된다.

| 지표 | 풀 고갈 | 결제 서비스 지연 | GC 문제 |
| --- | --- | --- | --- |
| `http.server.requests` p99 | 상승(DB 쓰는 API) | 상승(결제 경로 API) | 모든 API 상승, health 포함 |
| `hikaricp.connections.pending` | 0보다 큰 값이 지속 | 정상(트랜잭션 밖 호출일 때) | 짧게 튐 |
| `hikaricp.connections.active` | `max`에 붙음 | 정상 또는 상승 | 짧게 튐 |
| `hikaricp.connections.acquire`, `.timeout` | 획득 시간 증가, timeout 증가 | 정상 | 짧게 튐 |
| `http.client.requests{client.name="payment-service"}` | 정상 | p99 상승, 타임아웃 오류 증가 | 상승(측정 시간이 GC를 포함) |
| `tomcat.threads.busy` | 최대 근처 | 최대 근처 | 순간 적체 |
| `jvm.gc.pause` 최댓값, 합계 | 정상 | 정상 | 상승 |
| `jvm.memory.used{area="heap"}` | 정상 | 정상 | GC 후에도 높게 유지 |
| `process.cpu.usage` | 낮거나 보통 | 낮음 | 높음 |

결제 호출이 `@Transactional` 안에 있으면 결제 지연이 풀 고갈로 번진다. 이때는 두 열의 증상이 함께 나타나고, `http.client.requests`가 먼저 오르고 `hikaricp.connections.pending`이 뒤따른다. 시간 순서를 보려면 같은 대시보드에 겹쳐 놓는다([09. 트랜잭션과 JPA](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/)).

주문 API에 둘 경보 예시는 다음과 같다. 임곗값은 부하 시험 결과로 정한다.

| 경보 | 조건(예) | 대응 담당 |
| --- | --- | --- |
| 사용자 영향 | `http.server.requests` 5xx 비율, p99가 SLO를 5분 이상 넘음 | 서비스 팀 |
| 풀 대기 | `hikaricp.connections.pending` > 0이 5분 지속 | 서비스 팀, DBA |
| 하위 지연 | 결제 `http.client.requests` p99 또는 오류율 상승 | 결제 팀 연락 |
| GC | `jvm.gc.pause` 1분 합계가 일정 비율 초과 | 서비스 팀(메모리 설정, 13장) |
| 재시작 | 컨테이너 재시작 횟수, OOMKilled 사유 | 플랫폼 팀 |

증상 경보(5xx, 지연)는 호출 대상으로, 원인 지표(풀, GC)는 대시보드와 낮은 우선순위 경보로 두면 경보 피로가 줄어든다.

## 8. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 엔드포인트 노출 | `health`, `info`, `prometheus` 정도만, 관리 포트나 인증으로 보호 | `include: "*"`를 운영에 그대로 둔다 |
| 관리 포트 | 분리한다면 프로브는 `/livez`, `/readyz`로 주 포트를 본다 | 관리 포트 프로브가 성공해 주 포트 장애를 못 본다 |
| liveness 구성 | 가용성 상태만. 외부 의존성 제외 | DB health를 liveness에 넣어 전체 재시작 |
| readiness 구성 | 공유 의존성은 넣지 않는 쪽이 기본 | 모든 Pod가 함께 빠져 연결 실패로 보인다 |
| 지표 태그 | 값 개수가 정해진 것만 | 주문 ID, 완성된 URL이 태그로 들어간다 |
| 내보내기 경로 | Prometheus, OTLP, Application Insights 중 하나를 주 경로로 | 에이전트와 Micrometer 추적을 겹쳐 span 중복 |
| 샘플링 | 기본 10%가 충분한지, 오류 trace를 남길 방법 | 장애 시각의 trace가 없다 |
| 로그 형식 | 구조화 로그, traceId 포함, 민감정보 제외 | 결제 토큰이 로그에 남는다 |
| 원인 구분 지표 | 풀, 하위 호출, GC를 한 화면에 | 요청 지연 하나만 보고 원인을 추측 |

## 9. 확인 방법

- `curl localhost:8081/actuator`로 노출된 엔드포인트 목록을 보고, 주 포트(8080)에서 `/actuator/env`가 404인지 확인한다.
- `curl localhost:8080/livez`, `/readyz`가 200을 반환하고, 종료 시작 후 `/readyz`가 503으로 바뀌는지 확인한다.
- `/actuator/metrics/hikaricp.connections.pending`, `/actuator/metrics/http.client.requests`로 지표가 실제로 생기는지 본다. `http.client.requests`가 없으면 `PaymentClient`가 자동 구성 빌더를 쓰지 않는 것이다.
- `/actuator/prometheus` 출력에서 `uri` 태그 값 개수를 세어 카디널리티를 점검한다.
- 로그 한 줄의 traceId로 결제 서비스 로그까지 같은 trace를 찾을 수 있는지 확인한다.
- 부하 시험 중 결제 서비스 모의 서버에 지연을 넣고, 위 표대로 지표가 움직이는지 확인한다([14. 테스트 전략](/docs/tech/spring-boot-for-architects/14-testing-strategy/)).

다음 글: [13. Kubernetes에서 실행하기](/docs/tech/spring-boot-for-architects/13-running-on-kubernetes/)
