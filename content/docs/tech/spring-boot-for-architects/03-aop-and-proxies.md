---
title: "03. AOP와 프록시"
description: "Spring이 트랜잭션, 비동기, 캐시, 재시도를 프록시로 붙이는 방식과, 적용되지 않는 경우, 어드바이스 순서를 아키텍트 관점에서 정리"
date: 2026-12-09T09:30:00+09:00
weight: 30
tags: ["spring-boot-for-architects", "spring-boot", "spring", "aop", "proxy", "transactions"]
math: false
draft: false
---

결제 승인 후 주문 상태를 바꾸는 `OrderService.completePayment()`에 `@Transactional`이 붙어 있는데, 중간에 예외가 나도 앞서 저장한 행이 롤백되지 않았다. 호출 경로를 보니 컨트롤러가 부른 `placeOrder()`가 같은 클래스의 `completePayment()`를 `this`로 직접 불렀다. 애너테이션은 있지만 트랜잭션은 없었다. Spring의 트랜잭션, 비동기, 캐시, 재시도는 모두 같은 장치인 프록시로 동작하고, 프록시를 거치지 않는 호출에는 아무것도 적용되지 않는다.

## 1. 프록시를 쓰는 이유

트랜잭션 시작과 커밋, 재시도, 캐시 조회는 여러 서비스에 반복되는 공통 관심사다. Spring은 이를 비즈니스 코드에 넣지 않고, 빈을 감싼 대리 객체(프록시)가 메서드 호출 앞뒤에서 처리하게 한다.

```text
OrderController
    │ orderService.placeOrder()     (주입받은 것은 프록시)
    ▼
OrderService 프록시
    ├─ 트랜잭션 시작
    ├─▶ OrderService 원본 객체.placeOrder()
    └─ 커밋 또는 롤백
```

[02. 빈 수명 주기와 이벤트](/docs/tech/spring-boot-for-architects/02-bean-lifecycle-and-events/)에서 본 것처럼, 프록시는 빈 초기화가 끝난 뒤 `BeanPostProcessor.postProcessAfterInitialization` 단계에서 만들어진다. 컨테이너는 원본 대신 프록시를 등록하고, 다른 빈은 프록시를 주입받는다. 원본 객체는 프록시 안에 숨어 있다.

Spring AOP는 런타임 프록시 방식이다. 바이트코드를 컴파일 시점이나 클래스 로딩 시점에 바꾸는 AspectJ 위빙과 달리 설정이 간단하지만, 프록시를 거치는 외부 호출만 가로챌 수 있다는 제약이 있다. 이 글의 함정은 대부분 이 제약에서 나온다.

## 2. JDK 동적 프록시와 CGLIB

| 방식 | 만드는 법 | 대상 | 제약 |
| --- | --- | --- | --- |
| JDK 동적 프록시 | 대상이 구현한 인터페이스를 구현하는 새 클래스 | 인터페이스 메서드 | 구현 클래스 타입으로 주입받을 수 없다. 인터페이스에 없는 메서드는 가로채지 않는다 |
| CGLIB | 대상 클래스를 상속한 하위 클래스 | 오버라이드 가능한 메서드 | `final` 클래스는 프록시를 만들 수 없고, `final`, `private` 메서드는 가로채지 않는다 |

Spring Framework 자체 규칙은 "인터페이스가 하나라도 있으면 JDK 동적 프록시, 없으면 CGLIB"이다. Spring Boot는 `spring.aop.proxy-target-class` 기본값이 `true`라서 인터페이스가 있어도 CGLIB를 쓴다. 그래서 Spring Boot에서는 `PaymentClient` 인터페이스를 구현한 `HttpPaymentClient`도 구현 클래스 타입으로 주입받을 수 있다. 이 값을 `false`로 바꾸면 구현 클래스 타입으로 주입받는 코드가 기동 시 실패할 수 있다.

CGLIB 프록시를 쓰면 다음을 알아 둔다.

- Kotlin 클래스는 기본이 `final`이다. Spring 프로젝트에서는 `kotlin-spring`(all-open) 플러그인으로 열어 둔다.
- `final` 메서드는 프록시 객체에서 그대로 실행된다. 프록시 객체의 필드는 채워져 있지 않으므로 `final` 메서드 안에서 주입된 필드를 쓰면 `NullPointerException`이 날 수 있다.
- 클래스 이름이 바뀐다. 예: `OrderService$$SpringCGLIB$$0`. 로그나 `getClass()` 비교에 원래 클래스 이름이 나오지 않는다.

## 3. 프록시로 적용되는 기능

| 애너테이션 | 활성화 | 하는 일 | 관련 글 |
| --- | --- | --- | --- |
| `@Transactional` | Spring Boot 자동 구성 | 트랜잭션 시작, 커밋, 롤백 | [09](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/) |
| `@Async` | `@EnableAsync` | 다른 스레드의 실행기로 넘김 | [07](/docs/tech/spring-boot-for-architects/07-concurrency-and-virtual-threads/) |
| `@Cacheable`, `@CacheEvict` | `@EnableCaching` | 캐시 조회, 저장, 삭제 | |
| `@Retryable`(Spring Retry) | `@EnableRetry` | 예외 시 재호출 | [10](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/) |
| `@Retryable`(Spring Framework 7) | `@EnableResilientMethods` | 7.0부터 Framework 핵심에 재시도와 `@ConcurrencyLimit`이 들어왔다 | [10](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/) |
| `@PreAuthorize` 등 메서드 보안 | `@EnableMethodSecurity` | 호출 전 권한 검사 | |
| `@Observed`, `@Timed` | 관측 애스펙트 빈 등록 | 메서드 단위 관측 | [12](/docs/tech/spring-boot-for-architects/12-observability/) |
| 사용자 `@Aspect` | `spring.aop.auto=true`(기본) | 임의 공통 로직 | |

이 기능들은 모두 같은 프록시 규칙을 따른다. 아래 4장과 5장의 제약은 `@Transactional`만이 아니라 표의 모든 애너테이션에 해당한다.

## 4. 자기 호출 문제

```java
@Service
public class OrderService {

    public OrderResult placeOrder(PlaceOrder cmd) {
        PaymentResult result = paymentClient.approve(cmd.toPayment());
        return completePayment(cmd, result);      // this.completePayment()
    }

    @Transactional
    public OrderResult completePayment(PlaceOrder cmd, PaymentResult result) {
        orderRepository.save(Order.paid(cmd, result));
        ledgerRepository.save(LedgerEntry.of(result));   // 여기서 예외
        return OrderResult.ok();
    }
}
```

```text
OrderController ─▶ [프록시] placeOrder()     placeOrder에는 @Transactional 없음, 그냥 통과
                       └─▶ 원본.placeOrder()
                               └─▶ this.completePayment()   프록시를 거치지 않음
                                                           트랜잭션 없음
```

`this`는 원본 객체를 가리킨다. 프록시를 거치지 않으므로 `completePayment()`의 `@Transactional`은 무시되고, 두 `save()`는 각자 따로 커밋된다. 공식 문서도 프록시 모드에서는 외부 호출만 가로채며, 자기 호출은 `@Transactional`이 있어도 트랜잭션을 만들지 않는다고 적는다. 같은 이유로 같은 클래스 안에서 부르는 `@Async` 메서드는 호출 스레드에서 동기로 실행되고, `@Cacheable`은 캐시를 보지 않는다.

해결 방법은 다음 순서로 고른다.

| 방법 | 내용 | 판단 |
| --- | --- | --- |
| 클래스 분리 | `completePayment()`를 `OrderCompletionService`로 옮기고 주입받아 호출 | 가장 단순하다. 트랜잭션 경계가 클래스 경계로 드러난다 |
| 바깥 메서드에 경계 | 호출 진입점인 `placeOrder()`에 `@Transactional` | 이 예에서는 결제 HTTP 호출까지 트랜잭션에 들어가므로 맞지 않는다 |
| 자기 프록시 주입 | `ObjectProvider<OrderService>`나 `@Lazy`로 자기 자신을 주입 | 동작은 하지만 의도가 숨는다 |
| `AopContext.currentProxy()` | `exposeProxy=true` 설정 후 현재 프록시 조회 | 코드가 AOP 구현에 묶인다 |
| AspectJ 위빙 | 컴파일 시점이나 로드 시점 위빙 | 빌드, 운영 복잡도가 늘어난다. 꼭 필요할 때만 |

이 예는 클래스 분리가 맞다. 결제 HTTP 호출은 트랜잭션 밖에 두고, DB 쓰기만 별도 빈의 트랜잭션 메서드로 묶는다. 트랜잭션 안에서 외부 호출을 피하는 이유는 [09. 트랜잭션과 JPA](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/)에서 다룬다.

## 5. 가로채지 않는 메서드

| 대상 | CGLIB 프록시 | JDK 프록시 |
| --- | --- | --- |
| `public` 메서드 | 가로챈다 | 인터페이스에 선언된 경우만 |
| `protected`, package-private 메서드 | `@Transactional`은 Spring Framework 6.0부터 클래스 기반 프록시에서 적용된다 | 적용되지 않는다 |
| `private` 메서드 | 가로채지 않는다 | 가로채지 않는다 |
| `final` 메서드 | 가로채지 않는다 | 해당 없음 |
| `final` 클래스 | 프록시 생성 실패 | 인터페이스가 있으면 가능 |
| `static` 메서드 | 가로채지 않는다 | 가로채지 않는다 |

`private` 메서드에 `@Transactional`을 붙여도 컴파일 오류나 기동 오류가 나지 않는다. 애너테이션이 아무 일도 하지 않을 뿐이다. 이런 실수는 정적 분석 규칙이나 IDE 검사로 잡는다.

## 6. 프록시와 빈 식별

프록시는 원본과 다른 객체다. 다음 상황에서 차이가 드러난다.

- 원본이 `this`를 밖으로 넘기면(예: 리스너 등록, 콜백 전달) 받은 쪽은 프록시가 아닌 원본을 호출한다. 그 경로로 들어오는 호출에는 트랜잭션이 없다.
- `getClass()`는 프록시 클래스를 돌려준다. 클래스 이름으로 분기하거나 로그를 남기는 코드는 `AopUtils.getTargetClass()`나 `ClassUtils.getUserClass()`를 쓴다.
- JDK 동적 프록시를 쓰는 환경에서 구현 클래스 타입으로 주입받으면 `BeanNotOfRequiredTypeException`이 난다.
- 프록시는 원본을 감싼 빈 하나다. 두 번 감싸지지 않는다. 여러 기능(`@Transactional`, `@Retryable`, `@Cacheable`)은 한 프록시 안에 어드바이스 체인으로 쌓인다.

## 7. 어드바이스 순서

한 메서드에 여러 기능이 걸리면 순서가 결과를 바꾼다. 우선순위가 높은(order 값이 작은) 어드바이스가 바깥에서 먼저 실행된다.

```text
@Retryable + @Transactional 이 같은 메서드에 있을 때

권장: 재시도가 바깥                       위험: 트랜잭션이 바깥
[Retry]                                 [Transaction]
  └─ [Transaction]                        └─ [Retry]
       └─ 메서드                                └─ 메서드
시도마다 새 트랜잭션                        한 트랜잭션 안에서 재시도
실패 시 해당 시도만 롤백                    첫 실패가 rollback-only로 표시되거나
                                          JPA 영속성 컨텍스트에 실패한 상태가 남는다
```

재시도는 트랜잭션 바깥에 둔다. 낙관적 잠금 충돌이나 일시적 DB 오류로 재시도할 때, 같은 트랜잭션 안에서 다시 시도하면 이미 실패한 상태를 이어받는다.

| 어드바이스 | 기본 order | 근거 |
| --- | --- | --- |
| 트랜잭션(`@EnableTransactionManagement`) | `Ordered.LOWEST_PRECEDENCE` | Spring Framework 참조 문서 |
| Spring Retry(`@EnableRetry`) | `Ordered.LOWEST_PRECEDENCE - 1` | `EnableRetry` 소스 주석: `@Transactional` 같은 최저 우선순위 어드바이스보다 먼저 적용되도록 |
| Spring Framework 7 `@Retryable` | 재시도가 트랜잭션, 캐시보다 바깥. `@Async`보다는 안쪽 | Spring Framework 참조 문서 Resilience Features |
| 사용자 `@Aspect` | `@Order` 미지정 시 최저 우선순위 | 순서가 중요하면 `@Order`를 명시한다 |

Spring Retry 기본값과 Spring Framework 7 `@Retryable` 모두 재시도가 바깥이 되도록 맞춰져 있다. 그래도 사용자 애스펙트를 추가하거나 order 값을 바꾸면 깨진다. 아키텍처 기준으로는 재시도와 트랜잭션을 같은 메서드에 두지 않고, 재시도를 호출하는 쪽 빈에 두는 편이 순서에 기대지 않아 안전하다. 외부 호출 재시도 설계는 [10. 외부 호출과 복원력](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/)에서 다룬다.

## 8. 프록시 여부 확인

```java
@SpringBootTest
class ProxyCheckTest {
    @Autowired OrderService orderService;

    @Test
    void orderServiceIsProxied() {
        assertThat(AopUtils.isAopProxy(orderService)).isTrue();
        assertThat(AopUtils.isCglibProxy(orderService)).isTrue();
    }
}
```

| 도구 | 용도 |
| --- | --- |
| `AopUtils.isAopProxy()`, `isCglibProxy()`, `isJdkDynamicProxy()` | 프록시 여부와 방식 |
| `AopUtils.getTargetClass()` | 원본 클래스 |
| `AopTestUtils.getTargetObject()` | 테스트에서 원본 객체 꺼내기 |
| `TransactionSynchronizationManager.isActualTransactionActive()` | 메서드 안에서 트랜잭션이 실제로 열려 있는지 |

## 9. 기본값과 버전 차이

| 항목 | 기본값 | 비고 |
| --- | --- | --- |
| `spring.aop.auto` | `true` | `@EnableAspectJAutoProxy`를 자동 적용 |
| `spring.aop.proxy-target-class` | `true` | Spring Boot. Framework 단독 규칙은 인터페이스가 있으면 JDK 프록시 |
| `@Transactional` 모드 | 프록시 | AspectJ 모드는 별도 설정 |
| non-public `@Transactional` | 6.0부터 클래스 기반 프록시에서 `protected`, package-private 적용 | 인터페이스 기반 프록시는 `public`만 |
| `@Retryable` 핵심 지원 | Spring Framework 7.0부터 | 그 전에는 Spring Retry 라이브러리 |

## 10. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 트랜잭션 경계 위치 | 서비스 계층의 공개 메서드. 외부 호출을 포함하지 않는 단위 | 컨트롤러나 리포지토리 메서드마다 붙여 경계가 흩어진다 |
| 자기 호출 | 경계가 다른 메서드는 다른 빈으로 분리 | 같은 클래스 안 호출에 `@Transactional`, `@Async`를 기대한다 |
| 재시도와 트랜잭션 | 재시도가 바깥, 가능하면 다른 빈 | 같은 메서드에 두고 order를 확인하지 않는다 |
| 사용자 애스펙트 | 로깅, 관측, 감사처럼 비즈니스와 무관한 일만 | 할인 규칙, 상태 전이 같은 비즈니스 로직을 애스펙트에 숨긴다 |
| 관측 방식 | 기본은 Micrometer의 HTTP, JDBC, 클라이언트 자동 계측. 메서드 단위가 필요한 곳만 `@Observed` | 모든 서비스 메서드에 시간 측정 애스펙트를 걸어 지표 카디널리티가 커진다 |
| 클래스 설계 | 프록시 대상 클래스와 메서드를 `final`로 두지 않는다 | Kotlin 기본 `final`, `final` 메서드의 NPE |
| 프록시 방식 | Spring Boot 기본(CGLIB) 유지 | `proxy-target-class=false`로 바꿔 구현 클래스 주입이 깨진다 |

## 11. 확인 방법

- 통합 테스트에서 `AopUtils.isAopProxy()`로 트랜잭션, 캐시, 재시도가 걸린 빈이 프록시인지 확인한다.
- `logging.level.org.springframework.transaction.interceptor=TRACE`로 트랜잭션 시작, 커밋 로그가 기대한 메서드에서 찍히는지 본다. JPA를 쓰면 `org.springframework.orm.jpa.JpaTransactionManager`를 DEBUG로 올린다.
- 롤백 테스트: 트랜잭션 메서드 중간에 예외를 내고, 앞서 저장한 행이 남지 않았는지 확인한다.
- `@Async` 메서드 안에서 `Thread.currentThread().getName()`을 기록해 호출 스레드와 다른지 본다.
- 재시도 테스트: 첫 시도에서 예외를 내고, 시도마다 새 트랜잭션이 열리는지(트랜잭션 로그 횟수) 확인한다.
- 스택 트레이스에서 `CglibAopProxy`, `TransactionInterceptor`, `RetryOperationsInterceptor` 프레임의 위치로 어드바이스 순서를 읽는다.

다음 글: [04. 자동 구성](/docs/tech/spring-boot-for-architects/04-auto-configuration/)
