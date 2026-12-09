---
title: "06. 웹 계층과 내장 웹서버"
description: "요청 하나가 Tomcat 커넥터에서 컨트롤러까지 거치는 경로, 요청당 스레드 모델, Tomcat 기본값과 타임아웃, 오류 응답 계약, WebFlux 선택 기준을 아키텍트 관점에서 정리한다"
date: 2026-12-09T09:30:00+09:00
weight: 60
tags: ["spring-boot-for-architects", "spring-boot", "spring-mvc", "tomcat", "webflux", "timeout"]
math: false
draft: false
---

결제 서비스 응답이 평소 200ms에서 5초로 느려진 날, 주문 API는 결제와 무관한 주문 조회까지 응답하지 못했다. CPU는 20%였고 Heap도 여유가 있었다. 스레드 덤프를 뜨자 Tomcat 워커 스레드 200개가 모두 `PaymentClient`의 소켓 읽기에서 대기 중이었다. 조회 요청은 처리할 스레드가 없어 큐에서 기다렸다. 요청 하나가 스레드 하나를 처음부터 끝까지 쥐고 있는 모델에서는 가장 느린 하위 호출이 서버 전체의 처리량을 정한다. 아키텍트는 요청이 거치는 경로와 각 단계의 대기 지점을 알아야 스레드 수, 커넥션 풀, 하위 호출 타임아웃을 함께 정할 수 있다.

## 1. 요청 하나가 거치는 경로

`spring-boot-starter-web`을 넣으면 자동 구성([04. 자동 구성](/docs/tech/spring-boot-for-architects/04-auto-configuration/))이 내장 Tomcat과 `DispatcherServlet`을 등록한다. `POST /orders` 요청은 다음 경로를 지난다.

```text
클라이언트/Gateway
   │ TCP 연결
   ▼
[Tomcat 커넥터]
   Acceptor 스레드 ── 연결 수락(최대 max-connections, 넘치면 OS backlog accept-count)
   Poller 스레드   ── 소켓에 읽을 데이터가 생기면 워커에 넘김
   ▼
[워커 스레드 http-nio-8080-exec-N]  ← 여기서부터 응답 완료까지 이 스레드 하나가 처리
   ▼
Filter 체인        (인코딩, 추적, Spring Security, 멱등 키 필터 등)
   ▼
DispatcherServlet
   ├─ HandlerMapping       어떤 컨트롤러 메서드인지 결정
   ├─ HandlerInterceptor   preHandle
   ├─ HandlerAdapter       인자 바인딩, HttpMessageConverter로 JSON 읽기, 검증
   ├─ OrderController ─▶ OrderService ─▶ PaymentClient(HTTP), OrderRepository(JDBC)
   ├─ HttpMessageConverter 반환값을 JSON으로 쓰기
   ├─ HandlerInterceptor   postHandle, afterCompletion
   └─ 예외 발생 시 HandlerExceptionResolver(@ControllerAdvice)
   ▼
Filter 체인 복귀 ─▶ 응답 전송 ─▶ 워커 스레드 반납
```

| 단계 | 구성 요소 | 아키텍트가 볼 점 |
| --- | --- | --- |
| 연결 | Acceptor, Poller | 연결 수와 처리 중 요청 수는 다르다. keep-alive 연결은 요청이 없어도 연결 수를 차지한다 |
| 필터 | 서블릿 `Filter` | `DispatcherServlet` 밖이라 `@ControllerAdvice`가 필터 예외를 잡지 못한다 |
| 디스패치 | `DispatcherServlet` | 컨트롤러 선택, 인자 변환, 예외 처리를 한곳에서 한다 |
| 인터셉터 | `HandlerInterceptor` | 어떤 핸들러가 선택됐는지 알고 실행된다. 인증, 감사 로그 위치를 필터와 나눠 정한다 |
| 변환 | `HttpMessageConverter` | 요청 JSON 역직렬화 실패는 400, 응답 직렬화 중 지연 로딩은 DB 연결을 잡는다([09. 트랜잭션과 JPA](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/)) |

필터 순서는 필터 클래스에 `@Order`를 붙이거나 `FilterRegistrationBean`으로 정한다. [공식 문서](https://docs.spring.io/spring-boot/3.5/reference/web/servlet.html)는 `@Bean` 메서드에 `@Order`를 붙이는 방식으로는 필터 순서를 정할 수 없다고 명시한다. Spring Security 필터 체인의 순서는 `spring.security.filter.order`(기본 `-100`)로 정해지므로, 인증 전에 실행할 필터인지 후에 실행할 필터인지 순서 값으로 결정한다.

## 2. 요청당 스레드 모델

Spring MVC와 Tomcat의 기본 모델은 요청 하나에 워커 스레드 하나다. 스레드는 필터부터 응답 전송까지 요청을 쥐고 있고, 그동안 DB나 결제 서비스 응답을 기다리는 시간도 스레드를 점유한다.

이 모델의 장점은 단순함이다. 코드가 위에서 아래로 실행되고, 스택 트레이스가 요청 흐름과 일치하며, `ThreadLocal`에 담긴 트랜잭션, 보안 컨텍스트, MDC 로그 값이 요청 전체에 유지된다. [03. AOP와 프록시](/docs/tech/spring-boot-for-architects/03-aop-and-proxies/)에서 본 `@Transactional`도 현재 스레드에 연결을 묶어 동작한다.

단점은 대기 시간이 스레드 수를 소모한다는 점이다. 필요한 동시 처리 수는 처리량과 응답 시간의 곱으로 추정한다(리틀의 법칙).

```text
동시 처리 요청 수 = 초당 요청 수 × 평균 응답 시간

예: 초당 100건 × 0.2초 = 동시 20건     → 워커 200개 중 20개 사용
예: 결제 지연으로 초당 100건 × 5초 = 동시 500건 → 워커 200개 고갈, 300건은 대기
```

## 3. Tomcat 설정과 기본값

다음은 [Spring Boot 3.5 속성 문서](https://docs.spring.io/spring-boot/3.5/appendix/application-properties/index.html)와 [Tomcat 10.1 HTTP 커넥터 문서](https://tomcat.apache.org/tomcat-10.1-doc/config/http.html)로 확인한 값이다. Boot 속성 문서에 기본값이 없는 항목은 Tomcat 문서의 값을 적었다.

| 속성 | 기본값 | 의미 |
| --- | --- | --- |
| `server.tomcat.threads.max` | 200 | 워커 스레드 최대 수. 가상 스레드를 켜면 적용되지 않는다 |
| `server.tomcat.threads.min-spare` | 10 | 항상 유지하는 워커 수. 가상 스레드를 켜면 적용되지 않는다 |
| `server.tomcat.threads.max-queue-capacity` | 2147483647 | 워커가 모두 바쁠 때 작업이 기다리는 큐 크기 |
| `server.tomcat.max-connections` | 8192 | 동시에 수락하고 처리하는 연결 수 |
| `server.tomcat.accept-count` | 100 | 연결 수가 한도에 이르렀을 때 OS가 대기시키는 연결 큐 길이 |
| `server.tomcat.connection-timeout` | Boot 미지정, Tomcat 기본 60000ms | 연결 수락 뒤 요청 줄이 도착하기를 기다리는 시간 |
| `server.tomcat.keep-alive-timeout` | 미지정 시 connection-timeout 사용 | 다음 요청을 기다리다 연결을 닫는 시간. `-1`이면 무제한 |
| `server.tomcat.max-keep-alive-requests` | 100 | 연결 하나에서 처리할 최대 요청 수. 넘으면 연결을 닫는다 |
| `server.max-http-request-header-size` | 8KB | 요청 줄과 헤더 전체 크기 한도(Tomcat 기준) |
| `spring.threads.virtual.enabled` | `false` | 켜면 요청을 가상 스레드로 처리 |

`accept-count`의 의미는 두 문서의 표현이 다르다. Boot 속성 설명은 "모든 처리 스레드가 사용 중일 때 들어오는 연결 요청의 최대 큐 길이"라 하고, Tomcat 문서는 "`maxConnections`에 도달했을 때 OS가 제공하는 큐의 최대 길이"라 한다. NIO 커넥터에서는 Tomcat 문서의 설명대로 동작한다. 워커가 모두 바빠도 연결 수가 8192 미만이면 연결은 수락되고, 요청은 워커 큐에서 기다린다.

## 4. 워커 스레드가 모두 바쁠 때

```text
상태 1: 워커 200개 모두 사용 중, 연결 수 < 8192
  └─ 새 요청은 연결이 수락되고 워커 큐(max-queue-capacity)에서 대기
     클라이언트에게는 오류 없이 응답 지연으로 보인다

상태 2: 연결 수 = 8192
  └─ 새 연결은 OS backlog(accept-count 100)에서 대기
     backlog가 차면 OS가 연결을 거부하거나 연결 시도가 타임아웃된다
```

기본값에서 큐는 사실상 무제한이므로 과부하가 거부가 아니라 지연으로 나타난다. 앞단 Gateway의 타임아웃이 먼저 끝나면 클라이언트는 504를 받지만, 주문 API는 큐에 쌓인 요청을 뒤늦게 처리한다. 클라이언트가 이미 포기한 주문을 서버가 처리하는 상황이 생기고, 재시도와 겹치면 중복 주문 위험이 생긴다(8절 멱등 키).

readiness 프로브가 같은 워커 풀을 쓰면 과부하 때 프로브도 큐에서 기다린다. 프로브 실패로 Pod가 Service 엔드포인트에서 빠지면 남은 Pod에 부하가 몰린다. 관리 포트(`management.server.port`)를 분리하면 Actuator 요청이 별도 커넥터로 들어오지만, 프로브 설계는 [13. Kubernetes에서 실행하기](/docs/tech/spring-boot-for-architects/13-running-on-kubernetes/)에서 함께 본다.

## 5. keep-alive와 앞단 유휴 타임아웃

Gateway, Ingress 컨트롤러, LB는 주문 API Pod로 가는 연결을 재사용한다. 연결 양 끝이 각자 유휴 타임아웃을 갖고 있어서, 한쪽이 연결을 닫는 순간 다른 쪽이 그 연결로 요청을 보내면 요청이 실패한다.

```text
Gateway(연결 재사용 측)                     Tomcat(서버 측)
  유휴 타임아웃 G                              keep-alive-timeout T

T < G 인 경우:
  t=T   Tomcat이 유휴 연결 종료(FIN)
  t≈T   Gateway가 같은 연결로 요청 전송 ─▶ RST ─▶ Gateway가 502 반환

T > G 인 경우:
  t=G   Gateway가 먼저 연결을 버림 ─▶ 다음 요청은 새 연결 사용
```

연결을 재사용하는 쪽(Gateway)이 먼저 닫아야 경쟁 상태가 생기지 않는다. 서버의 `keep-alive-timeout`을 앞단 프록시의 업스트림 유휴 타임아웃보다 길게 둔다. 예: Gateway 업스트림 유휴 타임아웃이 60초이고 Tomcat이 기본값(connection-timeout을 따라 60초)이면 두 값이 같아 경계에서 502가 간헐적으로 난다. 이때 `server.tomcat.keep-alive-timeout`을 그보다 길게 잡는다. 앞단 제품의 기본값은 제품과 버전마다 다르므로 사용하는 Gateway와 Ingress 문서에서 확인한다.

`max-keep-alive-requests`(기본 100)도 연결을 닫는 지점이다. 요청 100건마다 서버가 연결을 닫으므로 같은 경쟁이 드물게 생긴다. 앞단이 멱등하지 않은 요청을 자동 재시도하지 않는다면, 이 값을 `-1`로 두는 선택도 검토한다. 다만 연결이 한 Pod에 오래 붙어 있으면 스케일 아웃 뒤 부하 분산이 느려진다.

## 6. 요청 타임아웃

Tomcat에는 요청 처리 전체 시간을 제한하는 기본 타임아웃이 없다. 이름이 비슷한 설정들이 무엇을 제한하는지 구분해야 한다.

| 설정 | 제한하는 구간 | 요청 처리 시간을 끊는가 |
| --- | --- | --- |
| `server.tomcat.connection-timeout` | 연결 수락 뒤 요청 줄 도착까지(요청 본문 읽기에도 쓰일 수 있음) | 아니다 |
| `server.tomcat.keep-alive-timeout` | 요청과 요청 사이 유휴 시간 | 아니다 |
| `spring.mvc.async.request-timeout` | 비동기 요청(`Callable`, `DeferredResult`, `SseEmitter` 등) 처리 시간. 미지정 시 하위 구현 기본값(Tomcat `asyncTimeout` 30000ms) | 비동기 요청만 |
| Tomcat `StuckThreadDetectionValve` | 오래 걸리는 요청을 감지해 로그 출력, 선택적으로 인터럽트 | 감지 위주. 인터럽트가 스레드를 풀어 준다는 보장은 없다 |
| 하위 호출 타임아웃(HTTP 클라이언트, JDBC) | 결제 호출, 쿼리 각각 | 실제로 대기를 끊는 수단 |
| Gateway, Ingress 타임아웃 | 클라이언트 쪽 응답 대기 | 클라이언트 연결만 끊는다. 서버 처리는 계속된다 |

일반 동기 컨트롤러는 `spring.mvc.async.request-timeout`의 영향을 받지 않는다. 동기 요청의 처리 시간 상한은 그 요청이 부르는 하위 호출의 타임아웃 합으로 정해진다. 결제 서비스 읽기 타임아웃이 없거나 JDBC 소켓 타임아웃이 0이면 워커 스레드는 무기한 기다린다. 하위 호출 타임아웃 설계는 [10. 외부 호출과 복원력](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/), JDBC 쪽은 [HikariCP 연결 복구 글](/docs/tech/hikaricp-rapid-recovery/)에서 다룬다.

```text
Gateway 타임아웃(예: 10s)
 > 주문 API 처리 상한 = 풀 대기 + 쿼리 + 결제 호출 + 여유
   = connection-timeout(풀, 예: 1s) + 쿼리 타임아웃(예: 2s) + 결제 읽기 타임아웃(예: 3s) + 여유
```

바깥 타임아웃이 안쪽 합보다 짧으면 클라이언트는 실패로 알고 재시도하는데, 서버는 첫 요청을 끝까지 처리한다.

## 7. 오류 응답과 예외 처리

예외가 어디서 났느냐에 따라 처리 주체가 다르다.

| 예외 위치 | 처리 주체 | 응답 형식 |
| --- | --- | --- |
| 컨트롤러, 서비스 | `@ControllerAdvice`의 `@ExceptionHandler` | 직접 정의 |
| Spring MVC 내부(바인딩, 미지원 메서드 등) | `ResponseEntityExceptionHandler`를 상속한 advice 또는 기본 resolver | ProblemDetail 지원 |
| 필터, `DispatcherServlet` 밖 | 서블릿 컨테이너 오류 페이지, Boot의 `/error`(`BasicErrorController`) | `ErrorAttributes` 기반 JSON |

Spring Framework 6.0부터 RFC 9457 Problem Details를 지원하고, Boot에서는 `spring.mvc.problemdetails.enabled=true`로 켠다(기본 `false`). 켜면 Spring MVC 내부 예외가 `application/problem+json` 형식으로 나간다. 업무 예외는 직접 매핑한다.

```java
@RestControllerAdvice
class OrderApiExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(PaymentTimeoutException.class)
    ProblemDetail paymentTimeout(PaymentTimeoutException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
                HttpStatus.SERVICE_UNAVAILABLE, "결제 결과를 확인하지 못했다");
        pd.setType(URI.create("https://errors.example.com/payment-timeout"));
        pd.setProperty("orderId", ex.orderId());
        pd.setProperty("retryable", false);
        return pd;
    }
}
```

오류 응답 계약에서 정할 것은 형식보다 의미다. 결제 타임아웃은 "실패"가 아니라 "결과 불명"이므로 클라이언트가 같은 요청을 재시도해도 되는지 응답에 담아야 한다. 필터에서 난 예외는 위 advice를 거치지 않으므로, 필터가 직접 같은 형식으로 응답을 쓰거나 `/error` 처리를 같은 계약에 맞춘다. 스택 트레이스와 내부 메시지가 응답에 실리지 않는지(`server.error.include-stacktrace` 등)도 함께 확인한다.

## 8. 멱등 키 필터

주문 생성처럼 멱등하지 않은 요청은 클라이언트나 Gateway가 재시도하면 중복 처리될 수 있다. 4절과 6절에서 본 대로 클라이언트가 포기한 요청도 서버는 끝까지 처리하므로, 재시도는 정상 경로에서도 생긴다. 클라이언트가 보내는 `Idempotency-Key` 헤더(IETF 초안)로 중복을 막는다.

```java
@Component
@Order(Ordered.LOWEST_PRECEDENCE - 10)   // 인증 필터 뒤
class IdempotencyKeyFilter extends OncePerRequestFilter {

    private final IdempotencyStore store;   // 예: Redis 또는 주문 DB 테이블

    IdempotencyKeyFilter(IdempotencyStore store) { this.store = store; }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest req) {
        return !("POST".equals(req.getMethod()) && req.getRequestURI().equals("/orders"));
    }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res,
                                    FilterChain chain) throws ServletException, IOException {
        String key = req.getHeader("Idempotency-Key");
        if (key == null) { writeProblem(res, 400, "Idempotency-Key 헤더가 필요하다"); return; }

        switch (store.tryStart(key)) {                 // 원자적 선점
            case COMPLETED -> { store.replay(key, res); return; }   // 저장된 응답 재전송
            case IN_PROGRESS -> { writeProblem(res, 409, "같은 키로 처리 중이다"); return; }
            case STARTED -> { }
        }
        var wrapped = new ContentCachingResponseWrapper(res);
        try {
            chain.doFilter(req, wrapped);
            store.complete(key, wrapped.getStatus(), wrapped.getContentAsByteArray());
        } catch (Exception e) {
            store.release(key);                        // 실패 시 재시도 허용
            throw e;
        } finally {
            wrapped.copyBodyToResponse();
        }
    }
}
```

| 결정 사항 | 고려할 점 |
| --- | --- |
| 필터와 인터셉터 중 위치 | 필터는 응답 본문을 감싸 저장하기 쉽다. 인터셉터는 핸들러 정보를 알지만 응답 본문을 다루기 어렵다 |
| 키 범위 | 사용자 ID와 키를 함께 저장해 다른 사용자의 키와 충돌하지 않게 한다 |
| 같은 키, 다른 본문 | 요청 본문 해시를 함께 저장해 다르면 422 등으로 거부한다 |
| 저장소 | Pod가 여러 개이므로 Pod 메모리가 아닌 공유 저장소. 주문 DB에 두면 주문 저장과 같은 트랜잭션으로 묶을 수 있다 |
| 보관 기간 | 클라이언트 재시도 기간보다 길게 |
| 처리 중 상태의 만료 | Pod가 처리 중 종료되면 `IN_PROGRESS`가 남는다. 만료 시간을 둔다 |

## 9. HTTP/2와 응답 압축

| 속성 | 기본값 | 비고 |
| --- | --- | --- |
| `server.http2.enabled` | `false` | SSL이 없으면 h2c(평문 HTTP/2)를 쓴다. Tomcat 10.1은 h2와 h2c를 지원 |
| `server.compression.enabled` | `false` | 응답 압축 |
| `server.compression.min-response-size` | 2KB | 이보다 작은 응답은 압축하지 않는다 |
| `server.compression.mime-types` | `text/html`, `text/xml`, `text/plain`, `text/css`, `text/javascript`, `application/javascript`, `application/json`, `application/xml` | 압축 대상 |

AKS에서는 TLS를 Ingress나 Application Gateway에서 종료하고 Pod까지 HTTP/1.1로 보내는 구성이 흔하다. 이 경우 Pod의 HTTP/2 설정은 의미가 없고, 앞단이 업스트림으로 h2c를 쓰는지가 기준이다. 압축도 앞단에서 할 수 있다. 앞단과 앱이 모두 압축하면 CPU만 쓰고, 둘 다 하지 않으면 큰 JSON 목록 응답이 그대로 나간다. 압축을 어느 계층에서 할지 한 곳으로 정한다.

## 10. WebFlux와 이벤트 루프 모델

Spring WebFlux는 Reactor Netty 위에서 적은 수의 이벤트 루프 스레드로 요청을 처리한다. [Spring Framework 문서](https://docs.spring.io/spring-framework/reference/web/webflux/new-framework.html)는 기본 WebFlux 서버에서 요청 처리 스레드가 대개 CPU 코어 수만큼이라고 설명한다. 스레드는 I/O를 기다리지 않고 다른 요청으로 넘어가며, 응답이 오면 콜백으로 이어서 처리한다.

```text
Spring MVC(요청당 스레드)            WebFlux(이벤트 루프)
요청 A ── 스레드 1 ── 대기 ── 응답     요청 A ┐
요청 B ── 스레드 2 ── 대기 ── 응답     요청 B ├─ 루프 스레드 몇 개가 번갈아 처리
요청 C ── 스레드 3 ── 대기 ── 응답     요청 C ┘  대기 중에는 스레드를 놓는다
```

이 모델은 경로 전체가 논블로킹일 때만 이점이 있다. 이벤트 루프 스레드에서 JDBC 쿼리 같은 블로킹 호출을 하면 그 스레드가 맡은 모든 요청이 멈춘다. 스레드 수가 코어 수 정도라 몇 건의 블로킹으로 서버 전체가 멈출 수 있다.

| 기준 | Spring MVC | WebFlux |
| --- | --- | --- |
| DB 접근 | JDBC, JPA | R2DBC 등 리액티브 드라이버 |
| 외부 호출 | `RestClient`, 블로킹 클라이언트 | `WebClient` |
| 코드와 디버깅 | 순차 코드, 읽기 쉬운 스택 트레이스 | 리액티브 연산자, 디버깅 도구 필요 |
| `ThreadLocal` 기반 기능 | 그대로 동작 | 컨텍스트 전파 별도 처리 |
| 적합한 경우 | 대부분의 업무 API | 스트리밍, 대량 동시 연결, 게이트웨이 |

Spring Framework 문서도 잘 동작하는 Spring MVC 애플리케이션을 바꿀 필요는 없다고 한다. 주문 API처럼 JDBC와 JPA를 쓰는 서비스는 MVC를 유지하고, 대기 시간 때문에 스레드가 부족하다면 가상 스레드를 검토한다. 가상 스레드는 [07. 동시성과 가상 스레드](/docs/tech/spring-boot-for-architects/07-concurrency-and-virtual-threads/)에서 다룬다.

## 11. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 워커 수, 커넥션 풀, 하위 타임아웃의 관계 | 목표 처리량 × 하위 호출 최대 대기 시간으로 필요한 동시 수를 계산하고, 하위 타임아웃으로 대기 상한을 먼저 정한다 | 스레드 수만 늘려 지연을 흡수하려다 커넥션 풀 대기와 메모리가 함께 늘어난다 |
| 스레드 대비 커넥션 풀 | 워커 200개에 풀 10개면 DB를 쓰는 요청은 풀에서 기다린다. 풀 대기 타임아웃을 짧게 두어 빨리 실패시킨다 | 풀 대기가 응답 지연으로만 보여 원인을 웹 계층에서 찾는다 |
| 과부하 시 동작 | 무제한 큐 대신 `max-queue-capacity`나 앞단 동시 요청 제한으로 빨리 거부할지 정한다 | 클라이언트가 포기한 요청을 서버가 뒤늦게 처리한다 |
| keep-alive 정합 | 서버 keep-alive를 앞단 업스트림 유휴 타임아웃보다 길게 | 두 값이 같거나 서버가 짧아 간헐 502가 난다 |
| 요청 처리 상한 | 하위 호출마다 타임아웃을 두고, 합이 Gateway 타임아웃보다 작게 | Tomcat 설정에 전체 요청 타임아웃이 있다고 가정한다 |
| 오류 응답 계약 | ProblemDetail 형식, 오류 type 목록, 재시도 가능 여부를 API 명세에 넣는다. 필터 오류도 같은 형식 | 필터 예외만 다른 형식으로 나가고 스택 트레이스가 노출된다 |
| 멱등 키 | 상태를 바꾸는 POST에 필수로, 공유 저장소와 처리 중 상태 만료를 함께 설계 | Pod 메모리에 키를 저장해 다른 Pod로 간 재시도가 중복 처리된다 |
| 압축, HTTP/2 위치 | 앞단과 앱 중 한 곳에서만 | 이중 압축 또는 아무도 압축하지 않는다 |
| MVC와 WebFlux | 블로킹 드라이버가 하나라도 있으면 MVC | 일부만 리액티브로 바꿔 이벤트 루프에서 블로킹 호출이 난다 |

## 12. 확인 방법

- 스레드 덤프(`jcmd <pid> Thread.print`)에서 `http-nio-8080-exec-*` 스레드가 어디서 대기하는지 본다. 소켓 읽기면 하위 호출, `HikariPool.getConnection`이면 커넥션 풀이다.
- `server.tomcat.mbeanregistry.enabled=true`로 Tomcat 지표(`tomcat.threads.busy`, `tomcat.threads.config.max` 등 `tomcat.` 접두사)를 수집한다. 기본은 `false`라 켜지 않으면 Tomcat 지표가 없다.
- `http.server.requests` 지표의 p99와 상태 코드 분포로 지연과 오류를 본다. 앞단 502 비율과 Pod 쪽 오류 수가 다르면 keep-alive 경쟁을 의심한다.
- 부하 테스트에서 결제 서비스 모의 서버에 지연을 넣어 워커 고갈 시점, 큐 대기, Gateway 504 발생 순서를 확인한다.
- 일부러 잘못된 JSON, 지원하지 않는 메서드, 필터 단계 오류를 보내 모든 오류가 같은 ProblemDetail 형식으로 나오는지 테스트한다.
- 같은 `Idempotency-Key`로 동시 요청 두 건과 순차 요청 두 건을 보내 주문이 한 건만 생기는지 통합 테스트로 검증한다.
- `logging.level.web=debug`로 web 로깅 그룹을 켜면 기동 시 등록된 필터의 순서와 URL 패턴이 로그에 나온다. 멱등 키 필터가 인증 필터 뒤에 있는지 여기서 확인한다.

다음 글: [07. 동시성과 가상 스레드](/docs/tech/spring-boot-for-architects/07-concurrency-and-virtual-threads/)
