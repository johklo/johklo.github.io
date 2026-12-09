---
title: "10. 외부 호출과 복원력"
description: "주문 API가 결제 서비스를 호출할 때 HTTP 클라이언트, 커넥션 풀, 계층별 타임아웃 예산, 재시도, Resilience4j, 멱등 키와 결과불명 처리를 어떻게 정하는지"
date: 2026-12-09T09:30:00+09:00
weight: 100
tags: ["spring-boot-for-architects", "spring-boot", "resilience", "http-client", "resilience4j", "timeout"]
math: false
draft: false
---

결제 서비스가 응답을 주지 않자 주문 API의 Tomcat 스레드가 모두 `PaymentClient` 호출에서 멈췄다. Gateway는 10초 뒤 클라이언트에게 504를 돌려줬지만 주문 API는 결제 응답을 계속 기다렸다. 클라이언트 앱은 504를 받고 주문을 다시 보냈고, 결제 서비스가 회복된 뒤 같은 주문이 두 번 결제됐다. 원인은 타임아웃 미설정 하나가 아니다. 클라이언트 라이브러리 기본값, 커넥션 풀 크기, 계층별 타임아웃 순서, 재시도 위치, 멱등 키 부재가 함께 만든 결과다.

## 1. HTTP 클라이언트 선택

Spring Boot 3.x에서 쓸 수 있는 HTTP 클라이언트는 네 가지다.

| 클라이언트 | 모델 | 상태 | 쓰는 곳 |
| --- | --- | --- | --- |
| `RestClient` | 동기, 블로킹 | Spring Framework 6.1에서 추가 | MVC 애플리케이션의 기본 선택. 가상 스레드와 잘 맞는다 |
| `WebClient` | 논블로킹, 리액티브 | WebFlux 모듈 | WebFlux 애플리케이션, 스트리밍 |
| `RestTemplate` | 동기, 블로킹 | 7.0에서 폐기 예정 발표, 7.1에서 `@Deprecated`, 8.0에서 제거 예정 | 기존 코드 유지 |
| HTTP interface 클라이언트 | 인터페이스 선언 | Framework 6.0부터 `@HttpExchange` | 호출 계약을 인터페이스로 고정하고 싶을 때. 실제 전송은 `RestClient`나 `WebClient`가 맡는다 |

`RestTemplate`의 일정은 Spring 팀 블로그 [The state of HTTP clients in Spring](https://spring.io/blog/2025/09/30/the-state-of-http-clients-in-spring/)에 나와 있다. Spring Boot 3.x(Framework 6.x)에서는 아직 폐기 표시가 없지만, 새 코드는 `RestClient`로 쓰는 편이 이후 업그레이드 비용이 적다. `RestClient`는 `RestTemplate`과 같은 `ClientHttpRequestFactory`와 인터셉터를 재사용한다.

Boot는 프로토타입 범위의 `RestClient.Builder` 빈을 만들어 메시지 컨버터, 요청 팩토리, 관측(observation) 설정을 넣어 둔다. `RestClient.create()`로 직접 만들면 이 자동 구성이 적용되지 않아 전역 타임아웃과 `http.client.requests` 지표가 빠진다.

```java
@Component
public class PaymentClient {

    private final RestClient restClient;

    public PaymentClient(RestClient.Builder builder,
                         @Value("${payment.base-url}") String baseUrl) {
        this.restClient = builder.baseUrl(baseUrl).build();
    }

    public PaymentResult approve(String idempotencyKey, PaymentRequest request) {
        return restClient.post()
                .uri("/payments")
                .header("Idempotency-Key", idempotencyKey)
                .body(request)
                .retrieve()
                .body(PaymentResult.class);
    }
}
```

HTTP interface 클라이언트는 같은 호출을 인터페이스로 선언한다. Boot 3.x에서는 프록시를 직접 만들고, Boot 4.0은 `@ImportHttpServices`와 `spring.http.serviceclient.<그룹>.*` 속성으로 그룹별 base URL과 타임아웃을 자동 구성한다.

```java
@HttpExchange("/payments")
public interface PaymentApi {
    @PostExchange
    PaymentResult approve(@RequestHeader("Idempotency-Key") String key,
                          @RequestBody PaymentRequest request);
}

// Boot 3.x
@Bean
PaymentApi paymentApi(RestClient.Builder builder) {
    RestClient client = builder.baseUrl("https://payment.internal").build();
    return HttpServiceProxyFactory.builderFor(RestClientAdapter.create(client))
            .build().createClient(PaymentApi.class);
}
```

## 2. 요청 팩토리와 타임아웃이 설정되는 위치

`RestClient`와 `RestTemplate`은 HTTP를 직접 처리하지 않는다. 실제 소켓을 여는 것은 아래 라이브러리이고, 타임아웃과 커넥션 풀도 그 라이브러리에 있다.

```text
PaymentClient
  └─ RestClient
       └─ ClientHttpRequestFactory   (Boot가 클래스패스를 보고 선택)
            ├─ Apache HttpClient 5    커넥션 풀, connect/socket timeout
            ├─ Jetty HttpClient
            ├─ Reactor Netty          커넥션 풀, responseTimeout
            ├─ JDK HttpClient         connectTimeout, 요청별 timeout
            └─ HttpURLConnection      풀 없음(JDK keep-alive 캐시)
```

Boot 3.5 문서 기준으로 `RestClient`, `RestTemplate`의 요청 팩토리 선택 우선순위는 Apache HttpClient, Jetty HttpClient, Reactor Netty, JDK `HttpClient`, `HttpURLConnection` 순이다. `WebClient`의 커넥터는 Reactor Netty, Jetty, Apache, JDK 순이다. MVC 애플리케이션에 `WebClient`를 쓰려고 `spring-boot-starter-webflux`를 추가하면 Reactor Netty가 들어온다. Apache와 Jetty가 없으면 그때부터 `RestClient`도 Reactor Netty로 바뀐다. 의존성 하나로 커넥션 풀 구현이 바뀌므로 `spring.http.client.factory`로 고정해 두는 편이 안전하다.

타임아웃은 종류가 다르다.

| 타임아웃 | 의미 | 지정하지 않았을 때 |
| --- | --- | --- |
| 연결(connect) | TCP 연결 수립 대기 | Apache HttpClient 5 `ConnectionConfig` 기본 3분, JDK `HttpClient`는 지정하지 않으면 상한 없음 |
| 읽기(read, socket) | 응답 데이터를 기다리는 시간. 대부분 구현에서 전체 호출 시간이 아니라 읽기 사이 대기 상한이다 | Apache `SocketConfig` 기본 3분, JDK `HttpRequest`는 무한 대기, Reactor Netty `responseTimeout`은 미지정 |
| 커넥션 획득 | 풀에서 빈 연결을 기다리는 시간 | Reactor Netty 기본 45초, Apache는 요청 설정의 connection request timeout(미확인) |
| 전체 호출 | 재시도와 대기를 포함한 상한 | 라이브러리에 없다. 호출하는 쪽(TimeLimiter, 마감 시각 계산)에서 정한다 |

읽기 타임아웃을 2초로 잡아도 서버가 1초마다 몇 바이트씩 보내면 호출은 2초를 넘는다. 전체 시간 상한이 필요하면 호출 단위로 따로 둔다.

## 3. Boot 3.4 이후 전역 HTTP 클라이언트 속성

Boot 3.4부터 요청 팩토리 종류와 타임아웃을 속성으로 정할 수 있다. 이름은 버전마다 바뀌었다.

| Boot 버전 | 블로킹(`RestClient`, `RestTemplate`) | 리액티브(`WebClient`) |
| --- | --- | --- |
| 3.3 이하 | 전역 속성 없음. `RestTemplateBuilder`나 `ClientHttpRequestFactorySettings`로 코드에서 지정 | 코드에서 지정 |
| 3.4 | `spring.http.client.factory`, `spring.http.client.connect-timeout`, `spring.http.client.read-timeout`, `spring.http.client.redirects`, `spring.http.client.ssl.bundle` | 속성 없음 |
| 3.5 | 3.4와 같음 | `spring.http.reactiveclient.connector`, `spring.http.reactiveclient.connect-timeout`, `spring.http.reactiveclient.read-timeout`, `spring.http.reactiveclient.redirects`, `spring.http.reactiveclient.ssl.bundle` |
| 4.0 | 공통: `spring.http.clients.connect-timeout`, `spring.http.clients.read-timeout`, `spring.http.clients.redirects`, `spring.http.clients.ssl.bundle`. 블로킹 구현 선택: `spring.http.clients.imperative.factory` | 구현 선택: `spring.http.clients.reactive.connector` |

`spring.http.client.settings.*` 형태의 속성은 3.4, 3.5, 4.0 속성 목록 어디에도 없다. 다른 글에서 이 이름을 보면 실제 버전 문서와 대조한다.

```yaml
# Boot 3.5 예
spring:
  http:
    client:
      factory: http-components
      connect-timeout: 1s
      read-timeout: 3s
```

전역 값은 모든 클라이언트에 적용된다. 결제 서비스처럼 따로 정해야 하는 대상은 클라이언트별로 `ClientHttpRequestFactorySettings`를 만들어 `RestClient.Builder.requestFactory(...)`에 넣는다. 전역 기본값은 짧게 두고 긴 값이 필요한 호출만 늘리는 편이, 반대보다 장애 반경이 작다.

## 4. 커넥션 풀과 keep-alive

HTTP 클라이언트 커넥션 풀도 [08. DataSource와 HikariCP](/docs/tech/spring-boot-for-architects/08-datasource-and-hikaricp/)의 커넥션 풀과 같은 문제를 가진다. 풀이 작으면 요청 스레드가 연결을 기다리고, 오래 쉰 연결은 중간 장비에서 이미 끊겼을 수 있다.

| 구현 | 풀 기본값(확인한 출처) |
| --- | --- |
| Apache HttpClient 5 | `PoolingHttpClientConnectionManager` 전체 25, 경로(호스트)당 5 |
| Reactor Netty | 최대 연결 수 `2 × 프로세서 수`(최소 16), 획득 대기 45초, 유휴 시간 상한 미지정 |
| JDK `HttpClient` | 유휴 연결 보관 `jdk.httpclient.keepalive.timeout` 기본 30초(JDK 21) |

Apache 기본값에서 결제 서비스 한 곳으로 가는 동시 연결은 5개다. Tomcat 스레드가 200개여도 결제 호출은 동시에 5건만 나가고 나머지는 풀에서 기다린다. 지연이 결제 서비스가 아니라 주문 API 안에서 생기므로, 결제 서비스 지표만 보면 원인을 찾지 못한다.

```java
@Bean
ClientHttpRequestFactoryBuilder<?> clientHttpRequestFactoryBuilder() {
    return ClientHttpRequestFactoryBuilder.httpComponents()
            .withConnectionManagerCustomizer(cm -> cm
                    .setMaxConnTotal(100)          // 예: 100
                    .setMaxConnPerRoute(50))       // 예: 50
            .withConnectionConfigCustomizer(cc -> cc
                    .setTimeToLive(TimeValue.ofMinutes(5)))
            .withHttpClientCustomizer(hc -> hc
                    .evictIdleConnections(TimeValue.ofSeconds(60)));
}
```

이 빈을 선언하면 Boot의 기본 빌더 선택은 물러나지만, `spring.http.client.connect-timeout`, `read-timeout`으로 만든 설정 빈은 별도라 계속 적용된다(Boot 3.4 `HttpClientAutoConfiguration` 소스 기준).

keep-alive는 서버, LB, NAT 장비의 유휴 타임아웃과 맞아야 한다. Azure Load Balancer의 유휴 타임아웃 기본값은 4분이다([Azure 문서](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-tcp-idle-timeout)). 클라이언트가 연결을 그보다 오래 쉬게 두면, 장비는 연결을 조용히 버리고 다음 요청이 그 연결로 나가 `NoHttpResponseException`, `Connection reset`, `Connection prematurely closed` 같은 오류를 낸다. 기준은 하나다. 클라이언트의 유휴 연결 정리 시간은 경로상 가장 짧은 유휴 타임아웃보다 짧게 잡는다. 이 오류는 요청이 상대에게 도달했는지 알 수 없는 경우가 있으므로, 6장의 재시도 조건과 함께 판단한다.

## 5. 계층별 타임아웃 예산

타임아웃은 바깥 계층이 안쪽 계층보다 길어야 한다. 안쪽이 더 길면 바깥은 이미 실패를 응답했는데 안쪽은 계속 일하고, 그 결과는 아무도 받지 않는다.

```text
클라이언트 앱 ── Gateway(10s) ── 주문 API ──┬── 주문 DB (쿼리 타임아웃)
                                             └── 결제 서비스
                                                  시도 1: connect 0.5s + read 2.5s
                                                  대기:   0.2~0.4s (지터)
                                                  시도 2: connect 0.5s + read 2.5s
                                                  최대 약 6.4s
```

| 계층 | 예 | 조건 |
| --- | --- | --- |
| Gateway 상위 타임아웃 | 10s | 주문 API 최악 처리 시간보다 길다 |
| 주문 API 처리 상한 | 8s | DB 작업 + 결제 호출 최악값의 합보다 길다 |
| 결제 호출 전체 | 약 6.4s | (connect + read) × 시도 수 + 백오프 합 |
| 커넥션 풀 대기 | 0.5s | 풀이 마르면 기다리지 말고 빨리 실패한다 |

Spring MVC의 동기 핸들러에는 요청 처리 시간 상한이 없다. 주문 API의 처리 상한은 그 안에서 부르는 하위 호출 타임아웃의 합으로만 지켜진다. 그래서 하위 호출 하나라도 타임아웃이 비어 있으면 예산 전체가 무의미해진다. Tomcat 스레드와 커넥션 풀이 얼마나 빨리 고갈되는지는 [06. 웹 계층과 내장 웹서버](/docs/tech/spring-boot-for-architects/06-web-mvc-and-embedded-server/)와 [07. 동시성과 가상 스레드](/docs/tech/spring-boot-for-architects/07-concurrency-and-virtual-threads/)에서 다뤘다.

## 6. 재시도

재시도는 일시 오류를 흡수하지만, 잘못 두면 장애를 키운다.

| 실패 유형 | 재시도 여부 |
| --- | --- |
| 연결 실패(`ConnectException`), 커넥션 획득 실패 | 요청이 나가지 않았으므로 재시도할 수 있다 |
| 503, 429 | 상대가 거절한 것이므로 백오프 뒤 재시도할 수 있다. `Retry-After`가 있으면 따른다 |
| 읽기 타임아웃, 연결 끊김 | 상대가 처리했을 수 있다. GET이나 멱등 키가 있는 요청만 재시도한다 |
| 400, 401, 404, 409, 422 | 다시 보내도 결과가 같다. 재시도하지 않는다 |

백오프는 지수로 늘리고 지터(무작위 편차)를 섞는다. 지터가 없으면 같은 순간 실패한 Pod들이 같은 순간 다시 호출해 회복 중인 서버를 다시 넘어뜨린다.

재시도는 계층마다 곱해진다. Gateway가 3번, 주문 API의 `PaymentClient`가 3번, 결제 서비스가 PG사 호출을 3번 시도하면 클라이언트 요청 1건이 PG사에 최대 27번 도달한다. 재시도는 한 계층, 보통 실패 원인에 가장 가까운 계층에만 둔다. 나머지 계층은 재시도 대신 빠른 실패와 명확한 오류 코드를 돌려준다.

## 7. Resilience4j

Spring Boot에서 Resilience4j를 쓰는 방법은 두 가지다.

| 방식 | 의존성 | 특징 |
| --- | --- | --- |
| 직접 연동 | `io.github.resilience4j:resilience4j-spring-boot3` (+ `spring-boot-starter-actuator`, `spring-boot-starter-aop`) | `@CircuitBreaker`, `@Retry`, `@Bulkhead`, `@TimeLimiter`, `@RateLimiter` 애노테이션, `resilience4j.*` 속성 |
| Spring Cloud CircuitBreaker | `org.springframework.cloud:spring-cloud-starter-circuitbreaker-resilience4j` (리액티브는 `...-reactor-resilience4j`) | `CircuitBreakerFactory` 추상화. 구현 교체를 고려할 때 |

애노테이션은 AOP 프록시로 동작하므로 같은 클래스 안에서 호출하면 적용되지 않는다([03. AOP와 프록시](/docs/tech/spring-boot-for-architects/03-aop-and-proxies/)). 애노테이션을 여러 개 붙이면 Resilience4j 문서에 정의된 순서로 감싼다.

```text
Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( 메서드 ) ) ) ) )
```

Retry가 가장 바깥이므로 시도 하나하나가 서킷 브레이커에 실패로 기록된다. 서킷이 열리면 `CallNotPermittedException`이 나는데, Retry가 모든 예외를 재시도하는 기본 설정이면 열린 서킷을 상대로 재시도를 반복한다. 이 예외는 Retry의 `ignore-exceptions`에 넣는다. 순서를 바꾸려면 `resilience4j.retry.retryAspectOrder` 같은 aspect 순서 속성을 쓰거나 함수형 조합으로 바꾼다.

```java
@Retry(name = "payment")
@CircuitBreaker(name = "payment")
@Bulkhead(name = "payment")
public PaymentResult approve(String idempotencyKey, PaymentRequest request) {
    return paymentApi.approve(idempotencyKey, request);
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      payment:
        sliding-window-size: 50              # 예
        minimum-number-of-calls: 20          # 예
        failure-rate-threshold: 50
        slow-call-duration-threshold: 2s     # 예: read timeout보다 짧게
        slow-call-rate-threshold: 50
        wait-duration-in-open-state: 30s     # 예
  retry:
    instances:
      payment:
        max-attempts: 2                      # 첫 호출 포함
        wait-duration: 200ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        enable-randomized-wait: true
        ignore-exceptions:
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException
          - org.springframework.web.client.HttpClientErrorException
  bulkhead:
    instances:
      payment:
        max-concurrent-calls: 30             # 예
        max-wait-duration: 0
```

구성 요소별로 아키텍트가 볼 점은 다음과 같다.

- CircuitBreaker: 기본 `minimum-number-of-calls`가 100이라 트래픽이 적은 서비스는 서킷이 거의 열리지 않는다. 느린 호출 기준(`slow-call-duration-threshold`) 기본값은 60초라 실제 장애 형태인 "느려짐"을 잡지 못한다. 둘 다 서비스 트래픽에 맞춰 낮춘다.
- Retry: `max-attempts`는 첫 호출을 포함한다. Spring Framework 7.0의 `@Retryable`은 `maxRetries`가 첫 호출을 빼고 센다(기본 3, 지연 1초). 같은 숫자 3이 시도 3번과 4번으로 다르다.
- Bulkhead: 결제 호출의 동시 실행 수를 제한해, 결제 지연이 주문 조회 같은 다른 기능의 Tomcat 스레드까지 잡아먹지 않게 한다. HTTP 커넥션 풀의 경로당 최대 연결 수 이하로 맞추고 `max-wait-duration`을 0으로 두면, 넘친 호출은 풀에서 기다리지 않고 즉시 거절된다.
- TimeLimiter: 애노테이션은 `CompletableFuture`나 리액티브 반환형에만 쓴다(Resilience4j 문서는 동기 반환형 지원을 RateLimiter, Retry, CircuitBreaker, Bulkhead에만 명시한다). 동기 `RestClient`는 클라이언트 타임아웃으로 상한을 정한다.

## 8. 멱등 키와 결과불명 처리

결제 호출이 읽기 타임아웃으로 끝나면 결과는 세 가지 중 하나다. 결제 서비스가 요청을 받지 못했거나, 처리 중이거나, 처리를 끝냈는데 응답만 잃었다. 주문 API는 이 셋을 구분할 수 없다. 이 상태를 결과불명(unknown outcome)으로 따로 다룬다.

```text
OrderService                      주문 DB                결제 서비스
  │ 1. 주문 저장, paymentKey 생성 ─▶ PAYMENT_PENDING
  │    (트랜잭션 커밋)
  │ 2. approve(paymentKey) ───────────────────────────▶ 같은 key면 같은 결과 반환
  │    ├ 성공 ─────────────────▶ PAID
  │    ├ 명확한 거절(4xx) ─────▶ PAYMENT_FAILED
  │    └ 타임아웃, 연결 끊김 ──▶ PAYMENT_UNKNOWN
  │ 3. 상태 조회 GET /payments?key=paymentKey ────────▶
  │    └ 조회도 실패 ──────────▶ PAYMENT_UNKNOWN 유지, 대사 배치가 확정
```

- 멱등 키는 호출 전에 만들어 DB에 저장한다. 재시도할 때마다 새 키를 만들면 키가 없는 것과 같다.
- 결제 호출은 DB 트랜잭션 밖에서 한다. 트랜잭션 안에서 부르면 결제 응답을 기다리는 동안 DB 연결을 잡는다([09. 트랜잭션과 JPA](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/)).
- 결제 서비스는 같은 키의 요청에 처음 결과를 그대로 돌려줘야 한다. 이 계약이 없으면 클라이언트 쪽 재시도는 모두 중복 결제 위험이 있다. 키 보관 기간과 키는 같은데 본문이 다른 요청의 처리 방식도 계약에 넣는다.
- `PAYMENT_UNKNOWN`은 사용자에게 실패로 보여주지 않는다. "결제 확인 중"으로 응답하고, 상태 조회와 정기 대사(결제 서비스나 PG사 거래 내역과 주문 상태 비교)로 확정한다.

## 9. fallback 설계의 함정

fallback은 실패를 다른 응답으로 바꾸는 장치다. 바꾼 응답이 사실과 다르면 장애보다 나쁜 결과를 만든다.

| 함정 | 결과 | 대안 |
| --- | --- | --- |
| 결제 타임아웃에 "결제 실패" fallback | 실제로 결제가 됐으면 사용자는 재주문하고 이중 결제가 된다 | 결과불명 상태로 두고 확정 절차를 탄다 |
| 모든 예외를 받는 fallback | 400, 직렬화 오류 같은 버그가 정상 응답 뒤에 숨는다 | 예외 타입별로 fallback을 나누고 4xx는 그대로 올린다 |
| fallback 안에서 다른 원격 호출 | 1차 장애가 2차 시스템으로 번진다 | fallback은 로컬 캐시, 기본값, 큐 적재처럼 실패하지 않는 동작만 한다 |
| 쓰기 호출에 캐시 응답 | 상태 변경이 일어나지 않았는데 성공으로 보인다 | 캐시 fallback은 조회(배송비, 상품 정보)에만 쓴다 |
| fallback 결과를 지표에서 성공으로 집계 | 서킷이 열려 있어도 대시보드는 정상이다 | fallback 호출 수를 별도 지표로 남긴다 |

## 10. 기본값과 버전 차이

| 항목 | 값 | 출처 |
| --- | --- | --- |
| `spring.http.client.*` 도입 | Boot 3.4 | [Boot 3.4 속성 목록](https://docs.spring.io/spring-boot/3.4.0/appendix/application-properties/index.html) |
| `spring.http.reactiveclient.*` 도입 | Boot 3.5 | [Boot 3.5 속성 목록](https://docs.spring.io/spring-boot/3.5.0/appendix/application-properties/index.html) |
| `spring.http.clients.*`로 통합 | Boot 4.0 | [Boot 4.0 속성 목록](https://docs.spring.io/spring-boot/4.0.0/appendix/application-properties/index.html) |
| 블로킹 클라이언트 선택 순서 | Apache, Jetty, Reactor Netty, JDK, `HttpURLConnection` | [Boot 3.5 Calling REST Services](https://docs.spring.io/spring-boot/3.5/reference/io/rest-client.html) |
| Apache 풀 기본 | 전체 25, 경로당 5 | Apache HttpClient 5 `PoolingHttpClientConnectionManager` 소스 |
| Apache 연결, 소켓 타임아웃 기본 | 3분, 3분 | `ConnectionConfig`, `SocketConfig` 소스 |
| JDK 요청 타임아웃 미지정 | 무한 대기 | [JDK 21 `HttpRequest.Builder`](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpRequest.Builder.html) |
| JDK keep-alive | 30초 | [JDK 21 `java.net.http` 모듈](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/module-summary.html) |
| Reactor Netty 풀 | 최대 `2 × 프로세서`(최소 16), 획득 대기 45초 | [Reactor Netty HTTP Client](https://projectreactor.io/docs/netty/release/reference/http-client.html) |
| CircuitBreaker 기본 | 실패율 50%, 창 100, 최소 호출 100, open 유지 60초, 느린 호출 60초 | [Resilience4j CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker) |
| Retry 기본 | 최대 3회(첫 호출 포함), 고정 500ms, 모든 예외 재시도 | [Resilience4j Retry](https://resilience4j.readme.io/docs/retry) |
| Bulkhead 기본 | 동시 25, 대기 0 | [Resilience4j Bulkhead](https://resilience4j.readme.io/docs/bulkhead) |
| `RestTemplate` | Framework 7.1 `@Deprecated`, 8.0 제거 예정 | [Spring 블로그](https://spring.io/blog/2025/09/30/the-state-of-http-clients-in-spring/) |

## 11. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 클라이언트 종류 | MVC는 `RestClient`, WebFlux는 `WebClient`. 계약을 고정하려면 HTTP interface | `RestClient.create()`로 만들어 전역 설정과 지표가 빠진다 |
| 요청 팩토리 | `spring.http.client.factory`로 명시 | 의존성 추가로 구현이 바뀌고 타임아웃 동작도 바뀐다 |
| 타임아웃 | 모든 외부 호출에 connect, read, 풀 대기를 지정 | 하나만 비어도 라이브러리 기본값(무한 또는 3분)으로 스레드가 묶인다 |
| 타임아웃 예산 | Gateway > 주문 API 처리 상한 > 하위 호출 최악값 합 | 재시도와 백오프 시간을 합에 넣지 않는다 |
| 커넥션 풀 | 경로당 최대 연결 수를 동시 호출 목표에 맞춘다 | Apache 경로당 5를 모른 채 Tomcat 스레드만 늘린다 |
| 유휴 연결 | 경로상 가장 짧은 유휴 타임아웃보다 짧게 정리 | Azure LB 4분보다 오래 쉬게 두고 간헐 `Connection reset`을 겪는다 |
| 재시도 위치 | 한 계층에서만, 지수 백오프와 지터 | Gateway, 서비스, 클라이언트가 각각 재시도해 호출이 곱으로 늘어난다 |
| 재시도 대상 | 연결 실패, 503, 429. 읽기 타임아웃은 멱등 키가 있을 때만 | POST를 무조건 재시도해 중복 처리 |
| 서킷 브레이커 | 트래픽에 맞는 최소 호출 수, 느린 호출 기준 | 기본값(최소 100건, 60초)이라 실제로 열리지 않는다 |
| aspect 순서 | Retry가 바깥임을 전제로 `CallNotPermittedException` 제외 | 열린 서킷을 상대로 재시도 |
| 멱등 키 | 호출 전 생성, DB 저장, 상대 서비스와 계약 | 재시도마다 새 키 생성 |
| 결과불명 | 별도 상태, 상태 조회, 대사 | 타임아웃을 실패로 확정해 이중 결제 |
| fallback | 조회만, 로컬 동작만, 별도 지표 | 쓰기 호출에 성공 응답을 만들어낸다 |

## 12. 확인 방법

- 선택된 요청 팩토리: 기동 후 `RestClient`에 주입된 요청 팩토리 클래스를 로그로 남기거나, `/actuator/beans`에서 `ClientHttpRequestFactoryBuilder` 타입 빈을 찾는다. 적용된 속성은 `/actuator/configprops`에서 `spring.http.client` 접두사로 찾는다.
- 호출 지연: `http.client.requests` 지표를 `uri`, `outcome`, `status` 태그로 나눠 p99를 본다. `RestClient.Builder`로 만든 클라이언트에만 붙는다.
- 풀 대기: 결제 서비스 응답 시간은 정상인데 `http.client.requests`만 느리면 풀 대기를 의심한다. 스레드 덤프에서 많은 스레드가 커넥션 매니저의 lease 대기에 있으면 풀 크기 문제다.
- 서킷과 재시도: `/actuator/circuitbreakers`, `/actuator/circuitbreakerevents`, `/actuator/retries`, `/actuator/retryevents`(Resilience4j가 제공, 노출 설정 필요)와 `resilience4j.circuitbreaker.state`, `resilience4j.retry.calls` 지표를 본다.
- 타임아웃 예산: 결제 서비스 앞에 지연을 주입(WireMock 지연 응답, Toxiproxy)해 Gateway가 504를 내기 전에 주문 API가 먼저 실패하는지 본다. 방법은 [14. 테스트 전략](/docs/tech/spring-boot-for-architects/14-testing-strategy/)에서 다룬다.
- 유휴 연결: 결제 서비스 호출이 몇 분 없다가 첫 호출에서만 `Connection reset`이 나면 유휴 타임아웃 불일치다. 호출 간격별 오류 비율로 확인한다.
- 결과불명: `PAYMENT_UNKNOWN` 건수와 확정까지 걸린 시간을 지표로 두고, 대사 배치가 남긴 불일치 건수를 매일 본다.

다음 글: [11. 메시징](/docs/tech/spring-boot-for-architects/11-messaging/)
