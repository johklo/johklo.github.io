---
title: "01. IoC 컨테이너와 의존성 주입"
description: "Spring 컨테이너가 빈을 만들고 연결하는 방식과, 그 방식이 모듈 경계, 스레드 안전성, 테스트 용이성에 주는 영향"
date: 2026-12-09T09:30:00+09:00
weight: 10
tags: ["spring-boot-for-architects", "spring-boot", "spring", "ioc", "dependency-injection", "architecture"]
math: false
draft: false
---

주문 API 부하 테스트에서 가끔 다른 고객의 주문 번호가 응답에 섞여 나왔다. 원인은 `OrderService`에 있던 `private String currentOrderId` 필드였다. `OrderService`는 싱글턴 빈이라 모든 요청 스레드가 같은 객체를 공유하고, 한 요청이 쓴 필드 값을 다른 요청이 읽었다. 코드 리뷰에서 이 필드를 잡으려면 Spring이 객체를 몇 개 만들고 누구에게 나눠 주는지 알아야 한다. 이 시리즈의 나머지 글도 전부 이 모델 위에 서 있다.

## 1. 컨테이너가 맡는 일

Spring 애플리케이션에서 `new OrderService(...)`를 호출하는 쪽은 개발자 코드가 아니라 컨테이너다. 컨테이너는 빈 정의를 읽고, 객체를 만들고, 의존 객체를 넣고, 초기화 콜백을 부르고, 종료 때 정리한다. 이 제어권 이동을 IoC(Inversion of Control)라 하고, 의존 객체를 넣어 주는 방식을 DI(Dependency Injection)라 한다.

| 인터페이스 | 역할 | 비고 |
| --- | --- | --- |
| `BeanFactory` | 빈 정의 등록, 빈 생성과 의존성 주입, 조회 | 가장 낮은 수준의 컨테이너 계약 |
| `ApplicationContext` | `BeanFactory`에 이벤트 발행, 메시지 국제화, 리소스 로딩, 환경(`Environment`) 추가 | 기동 시 싱글턴을 미리 만들고, `BeanPostProcessor`를 자동 등록한다 |

Spring Boot 웹 애플리케이션은 서블릿 웹서버를 품은 `ApplicationContext` 구현을 쓴다. 아키텍트가 `BeanFactory`를 직접 다룰 일은 거의 없지만, 두 가지 차이는 알아야 한다.

- `ApplicationContext`는 기동 중에 싱글턴 빈을 모두 만든다. 설정 오류, 순환 의존, 연결할 빈이 없는 문제가 첫 요청이 아니라 기동 시점에 드러난다. `spring.main.lazy-initialization=true`로 지연 생성을 켜면 이 검증이 첫 사용 시점으로 밀린다.
- 트랜잭션, 비동기 같은 부가 기능은 `BeanPostProcessor`가 빈을 프록시로 바꿔서 붙인다. 이 내용은 [03. AOP와 프록시](/docs/tech/spring-boot-for-architects/03-aop-and-proxies/)에서 다룬다.

```text
기동
  빈 정의 수집 (컴포넌트 스캔, @Configuration, 자동 구성)
    └─ 빈 정의 = 클래스, 스코프, 의존 관계, 초기화/소멸 메서드
  싱글턴 생성
    ├─ OrderRepository 생성
    ├─ PaymentClient 생성
    └─ OrderService 생성 (OrderRepository, PaymentClient 주입)
  애플리케이션 준비 완료
```

빈 생성 순서와 콜백 단계는 [02. 빈 수명 주기와 이벤트](/docs/tech/spring-boot-for-architects/02-bean-lifecycle-and-events/)에서 이어서 본다.

## 2. 빈 정의의 두 경로

빈 정의를 등록하는 길은 크게 두 가지다.

| 방식 | 쓰는 곳 | 특징 |
| --- | --- | --- |
| 컴포넌트 스캔(`@Component`, `@Service`, `@Repository`, `@Controller`) | 직접 작성한 애플리케이션 클래스 | 클래스에 애너테이션만 붙이면 등록된다. 스캔 범위 밖에 있으면 조용히 빠진다 |
| `@Configuration` 클래스의 `@Bean` 메서드 | 외부 라이브러리 객체, 생성 로직이 있는 객체, 조건부 등록 | 생성 코드를 한곳에 모은다. 설정 값과 객체 조립을 명시적으로 보여 준다 |

```java
@Service
public class OrderService {
    private final OrderRepository orderRepository;
    private final PaymentClient paymentClient;

    public OrderService(OrderRepository orderRepository, PaymentClient paymentClient) {
        this.orderRepository = orderRepository;
        this.paymentClient = paymentClient;
    }
}
```

```java
@Configuration(proxyBeanMethods = false)
class PaymentClientConfig {

    @Bean
    PaymentClient paymentClient(RestClient.Builder builder, PaymentProperties props) {
        RestClient restClient = builder.baseUrl(props.baseUrl()).build();
        return new HttpPaymentClient(restClient);
    }
}
```

`OrderService`처럼 애플리케이션 고유 클래스는 스캔으로, `HttpPaymentClient`처럼 외부 설정 값과 클라이언트 조립이 필요한 객체는 `@Bean`으로 등록하는 편이 읽기 쉽다. `@Bean` 메서드끼리 서로 호출하지 않는다면 `proxyBeanMethods = false`로 설정 클래스의 CGLIB 프록시 생성을 끈다. Spring Boot의 자동 구성 클래스도 이 방식을 쓴다. 자동 구성이 어떤 빈을 넣는지는 [04. 자동 구성](/docs/tech/spring-boot-for-architects/04-auto-configuration/)에서 다룬다.

같은 이름의 빈 정의가 두 번 등록되면 Spring Boot는 기동을 실패시킨다(`spring.main.allow-bean-definition-overriding` 기본값 `false`). 덮어쓰기를 허용하면 어느 정의가 이겼는지 추적하기 어려워지므로 기본값을 유지한다.

## 3. 생성자 주입과 필드 주입

| 방식 | 예 | 판단 |
| --- | --- | --- |
| 생성자 주입 | 생성자 매개변수 | 기본으로 쓴다. 필드를 `final`로 둘 수 있고, 필수 의존성이 빠지면 객체가 만들어지지 않는다 |
| 세터 주입 | `@Autowired` 세터 | 선택적 의존성에만 쓴다 |
| 필드 주입 | `@Autowired private PaymentClient paymentClient;` | 테스트에서 컨테이너 없이 객체를 만들 수 없다. 의존성 개수가 생성자에 드러나지 않는다 |

생성자가 하나뿐이면 `@Autowired`를 붙이지 않아도 된다. 생성자 주입을 쓰면 의존성이 많은 클래스가 눈에 띈다. 매개변수가 7개, 8개로 늘어난 `OrderService`는 주입 방식의 문제가 아니라 책임이 너무 많다는 신호다. 필드 주입은 이 신호를 숨긴다.

생성자 주입은 단위 테스트에도 유리하다.

```java
var payment = new FakePaymentClient();
var repository = new InMemoryOrderRepository();
var service = new OrderService(repository, payment);
```

Spring 컨텍스트를 띄우지 않고 `OrderService`의 규칙을 검증할 수 있다. 테스트 계층 구분은 [14. 테스트 전략](/docs/tech/spring-boot-for-architects/14-testing-strategy/)에서 다룬다.

## 4. 싱글턴 스코프와 스레드 안전성

빈의 기본 스코프는 싱글턴이다. 컨테이너 하나에 객체가 하나 있고, 모든 요청 스레드가 그 객체를 함께 쓴다. Tomcat 요청 스레드가 200개면 200개 스레드가 같은 `OrderService` 인스턴스의 메서드를 동시에 실행한다.

```text
요청 스레드 1 ─┐
요청 스레드 2 ─┼─▶ OrderService (인스턴스 1개)
요청 스레드 N ─┘      ├─ orderRepository  (불변 참조, 안전)
                      ├─ paymentClient    (불변 참조, 안전)
                      └─ currentOrderId   (요청마다 바뀌는 값, 경쟁 상태)
```

도입부의 사고는 이 구조에서 나왔다. 싱글턴 빈에 둘 수 있는 필드는 다음 셋 정도다.

- 생성 시 주입받고 바뀌지 않는 의존 객체(`final` 필드)
- 불변 설정 값
- 스레드 안전한 공유 객체(`ConcurrentHashMap` 기반 캐시, `AtomicLong` 카운터, 커넥션 풀)

요청별 값(주문 번호, 사용자 ID, 요청 시각)은 메서드 매개변수와 지역 변수로 전달한다. 로그 상관 ID 같은 요청 문맥은 MDC나 관측성 컨텍스트에 둔다([12. 관측성](/docs/tech/spring-boot-for-architects/12-observability/)). `ThreadLocal`을 직접 쓰면 스레드 풀이 스레드를 재사용할 때 값이 남거나, 비동기 실행으로 스레드가 바뀔 때 값이 사라진다. 가상 스레드와의 관계는 [07. 동시성과 가상 스레드](/docs/tech/spring-boot-for-architects/07-concurrency-and-virtual-threads/)에서 다룬다.

Spring 공식 문서도 상태가 있는 빈은 prototype, 상태가 없는 빈은 singleton으로 두라고 권한다. 실무에서는 서비스, 리포지토리, 클라이언트를 상태 없이 설계하고 싱글턴으로 두는 것이 기본이다.

## 5. 다른 스코프

| 스코프 | 인스턴스 수 | 쓰는 경우 | 주의 |
| --- | --- | --- | --- |
| singleton(기본) | 컨테이너당 1개 | 서비스, 리포지토리, 클라이언트 | 요청 상태를 필드에 두지 않는다 |
| prototype | 조회할 때마다 새로 생성 | 상태를 가진 짧은 작업 객체 | 싱글턴에 주입하면 주입 시점에 한 번만 만들어진다. 컨테이너가 소멸 콜백을 부르지 않는다 |
| request | HTTP 요청당 1개 | 요청 범위 문맥 객체 | 싱글턴에 주입하려면 스코프 프록시가 필요하다. `@RequestScope`는 기본으로 클래스 기반 프록시를 쓴다 |
| session, application | 세션당, 서블릿 컨텍스트당 1개 | 세션 상태 | 여러 Pod 구조에서는 세션 상태를 Pod 메모리에 두지 않는다 |

prototype 빈을 싱글턴에 생성자로 주입하면 결국 객체 하나를 계속 쓴다. 매번 새 객체가 필요하면 `ObjectProvider<T>`를 주입받아 `getObject()`를 호출한다. request 스코프는 HTTP 요청 스레드 밖(`@Async`, 메시지 리스너)에서 접근하면 실패한다. 주문 API처럼 수평 확장하는 서비스에서는 request, session 스코프 빈을 거의 쓰지 않고, 요청 문맥은 매개변수로 넘기는 편이 단순하다.

## 6. 같은 타입의 빈이 여럿일 때

결제 서비스가 두 곳(기본 PG사와 예비 PG사)이면 `PaymentClient` 빈이 둘 생긴다. 생성자에 `PaymentClient`를 요청하면 컨테이너는 하나를 고를 수 없어 기동을 실패시킨다(`NoUniqueBeanDefinitionException`).

```java
@Bean
@Primary
PaymentClient primaryPaymentClient(...) { ... }

@Bean
@Qualifier("fallback")
PaymentClient fallbackPaymentClient(...) { ... }
```

```java
public OrderService(OrderRepository orderRepository,
                    PaymentClient paymentClient,
                    @Qualifier("fallback") PaymentClient fallbackPaymentClient) { ... }
```

| 수단 | 의미 | 쓰는 경우 |
| --- | --- | --- |
| `@Primary` | 후보가 여럿일 때 기본으로 고를 빈 | 대부분의 주입 지점이 같은 구현을 원할 때 |
| `@Qualifier` | 주입 지점이 이름이나 한정자로 빈을 지정 | 특정 지점만 다른 구현이 필요할 때 |
| `List<PaymentClient>`, `Map<String, PaymentClient>` | 같은 타입 빈을 모두 주입 | 전략 패턴, 라우팅 |

`@Primary`가 자동 구성의 기본 빈과 겹치면 의도와 다른 빈이 선택될 수 있다. 예를 들어 DataSource를 직접 두 개 만들면 Spring Boot의 DataSource 자동 구성이 물러나고, JPA와 트랜잭션 매니저가 어느 DataSource를 쓰는지 직접 정해야 한다([08. DataSource와 HikariCP](/docs/tech/spring-boot-for-architects/08-datasource-and-hikaricp/)).

## 7. 순환 의존

`OrderService`가 `PaymentService`를 쓰고, `PaymentService`가 결제 완료 후 주문 상태를 바꾸려고 `OrderService`를 쓰면 순환이 생긴다.

```text
OrderService ──▶ PaymentService
     ▲                 │
     └─────────────────┘
```

생성자 주입끼리 순환하면 컨테이너는 어느 쪽도 먼저 만들 수 없고 `BeanCurrentlyInCreationException`을 던진다. 필드나 세터 주입이면 반쯤 만든 객체를 먼저 넘겨 순환을 풀 수 있었는데, Spring Boot 2.6부터는 이것도 기본으로 금지한다. `spring.main.allow-circular-references` 기본값이 `false`라서 기동 시 순환을 오류로 보고한다.

이 속성을 `true`로 바꾸면 기동은 되지만 설계 문제는 그대로다. 순환은 보통 책임 경계가 잘못 잘렸다는 뜻이다. 해결 방법은 다음 순서로 검토한다.

1. 공통으로 필요한 로직을 세 번째 빈으로 뽑는다(예: `OrderStatusUpdater`).
2. 역방향 호출을 이벤트로 바꾼다. `PaymentService`는 `PaymentCompleted` 이벤트를 발행하고, 주문 쪽 리스너가 상태를 바꾼다([02. 빈 수명 주기와 이벤트](/docs/tech/spring-boot-for-architects/02-bean-lifecycle-and-events/)).
3. 마지막 수단으로 `ObjectProvider`나 `@Lazy`로 한쪽 주입을 지연한다.

## 8. DI가 만드는 모듈 경계

DI의 설계상 가치는 경계 지점에 인터페이스를 두고 구현을 바꿔 끼울 수 있다는 데 있다. 주문 API에서 경계는 외부 시스템과 만나는 곳이다.

| 경계 | 인터페이스 | 운영 구현 | 테스트 구현 |
| --- | --- | --- | --- |
| 결제 서비스 | `PaymentClient` | `HttpPaymentClient`(RestClient) | `FakePaymentClient`, WireMock |
| 주문 DB | `OrderRepository` | Spring Data JPA 리포지토리 | Testcontainers DB |
| 메시지 브로커 | `OrderEventPublisher` | 브로커 클라이언트 기반 발행기 | 메모리 기록 구현 |

```java
public interface PaymentClient {
    PaymentResult approve(PaymentRequest request);
}
```

`OrderService`는 `PaymentClient`만 알고 HTTP 라이브러리, 타임아웃, 재시도 설정은 모른다. 결제 연동 방식이 바뀌어도 `OrderService`는 그대로다. 반대로 모든 클래스에 인터페이스를 만들 필요는 없다. 구현이 하나뿐이고 바뀔 이유가 없는 내부 서비스는 클래스 그대로 주입해도 된다. 인터페이스는 외부 시스템 경계, 구현이 둘 이상인 지점, 테스트에서 대체해야 하는 지점에 둔다.

## 9. 패키지 구조와 컴포넌트 스캔 범위

`@SpringBootApplication`은 자기 패키지와 하위 패키지를 스캔한다. 메인 클래스 위치가 스캔 범위를 정한다.

```text
com.example.order               ← OrderApplication (@SpringBootApplication)
  ├─ order                      주문 도메인: OrderService, Order
  ├─ payment                    PaymentClient, HttpPaymentClient, PaymentClientConfig
  ├─ persistence                OrderRepository
  ├─ messaging                  OrderEventPublisher
  └─ web                        OrderController, 예외 처리
```

| 구조 | 장점 | 단점 |
| --- | --- | --- |
| 계층별 패키지(`controller`, `service`, `repository`) | 익숙하다 | 기능 하나를 고치려면 여러 패키지를 오간다. 패키지 접근 제한을 쓸 수 없어 모든 클래스가 `public`이 된다 |
| 기능별 패키지(`order`, `payment`) | 기능 단위로 응집한다. 내부 구현을 package-private으로 숨길 수 있다 | 기능 사이 의존 규칙을 따로 지켜야 한다 |

메인 클래스를 하위 패키지에 두면 형제 패키지의 빈이 스캔에서 빠진다. 반대로 공용 라이브러리 jar가 같은 루트 패키지를 쓰면 의도하지 않은 빈이 스캔된다. 공용 라이브러리는 스캔에 기대지 말고 자동 구성이나 명시적 `@Import`로 빈을 제공한다.

기능 사이 의존 방향(예: `order`는 `payment`를 쓰지만 `payment`는 `order`를 쓰지 않음)은 컴파일러가 막아 주지 않는다. ArchUnit 같은 아키텍처 테스트나 Spring Modulith의 모듈 검증으로 규칙을 테스트에 넣는다.

## 10. 공통 관심사와 설정 클래스 배치

| 대상 | 둘 곳 | 이유 |
| --- | --- | --- |
| 트랜잭션, 재시도, 캐시 | 서비스 메서드의 애너테이션 | 프록시가 적용한다. 적용 조건은 [03. AOP와 프록시](/docs/tech/spring-boot-for-architects/03-aop-and-proxies/) |
| 인증, 요청 로깅, 상관 ID | 서블릿 필터, Spring Security 필터 체인 | 컨트롤러 진입 전에 처리한다 |
| 예외를 응답으로 바꾸기 | `@RestControllerAdvice` | 웹 계층에 모은다 |
| 외부 클라이언트 조립 | 경계별 `@Configuration`(예: `PaymentClientConfig`) | 설정 값과 생성 코드를 경계 패키지 안에 둔다 |

설정 클래스 하나에 DataSource, RestClient, 메시지 클라이언트, 스레드 풀, 보안 설정을 모두 넣은 god-config는 피한다. 한 경계의 설정을 바꿀 때 다른 경계의 빈 정의까지 건드리게 되고, 테스트 슬라이스(`@WebMvcTest` 등)에서 필요 없는 빈까지 끌려온다. 설정 클래스는 경계별로 나누고 해당 패키지에 둔다.

## 11. 기본값과 버전 차이

| 항목 | 기본값 | 비고 |
| --- | --- | --- |
| 빈 스코프 | singleton | Spring Framework |
| `spring.main.allow-circular-references` | `false` | Spring Boot 2.6부터 순환 참조 기본 금지 |
| `spring.main.allow-bean-definition-overriding` | `false` | 같은 이름의 빈 정의 덮어쓰기 금지 |
| `spring.main.lazy-initialization` | `false` | 기동 시 싱글턴을 모두 생성 |
| 단일 생성자 주입 | `@Autowired` 생략 가능 | 생성자가 여럿이면 하나에 `@Autowired`를 붙인다 |
| `@RequestScope` 프록시 | `proxyMode = TARGET_CLASS` | 싱글턴에 주입하면 클래스 기반 프록시가 요청별 객체로 위임한다 |

## 12. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 주입 방식 | 생성자 주입, `final` 필드 | 필드 주입으로 의존성 개수가 숨고 단위 테스트가 컨테이너에 묶인다 |
| 싱글턴 빈의 상태 | 요청별 값은 매개변수와 지역 변수로만 전달 | 서비스 필드에 요청 값이나 가변 컬렉션을 둔다 |
| 인터페이스 위치 | 외부 시스템 경계와 대체 구현이 필요한 곳 | 모든 클래스에 인터페이스를 만들어 추적만 어려워진다 |
| 같은 타입 빈 | `@Primary` 하나와 필요한 지점만 `@Qualifier` | 빈을 직접 추가해 자동 구성이 물러난 것을 모른다 |
| 순환 의존 | 기본 금지 유지, 책임 분리나 이벤트로 해소 | `allow-circular-references=true`로 덮는다 |
| 패키지 구조 | 기능별 패키지, 메인 클래스는 루트 | 공용 jar가 같은 루트 패키지를 써서 빈이 섞인다 |
| 설정 클래스 | 경계별로 나눠 해당 패키지에 둔다 | 설정 클래스 하나가 모든 인프라 빈을 만든다 |

## 13. 확인 방법

- `/actuator/beans`로 등록된 빈, 스코프, 의존 관계를 본다. 기본으로 노출되지 않으므로 검증 환경에서만 `management.endpoints.web.exposure.include`에 추가한다.
- `/actuator/conditions`로 자동 구성이 물러난 이유를 확인한다.
- 기동 실패 로그의 `APPLICATION FAILED TO START` 블록에서 순환 의존 경로와 후보 빈 목록을 읽는다.
- 서비스 클래스에서 `final`이 아닌 인스턴스 필드를 정적 분석이나 ArchUnit 규칙으로 찾는다.
- 동시 요청 테스트(같은 엔드포인트에 서로 다른 입력으로 병렬 호출)에서 응답이 섞이지 않는지 확인한다.
- `@SpringBootTest` 없이 생성자로 `OrderService`를 만들어 테스트할 수 있는지 본다. 만들 수 없다면 의존 구조를 다시 본다.

다음 글: [02. 빈 수명 주기와 이벤트](/docs/tech/spring-boot-for-architects/02-bean-lifecycle-and-events/)
