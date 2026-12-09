---
title: "09. 트랜잭션과 JPA"
description: "@Transactional의 프록시 동작, 전파와 롤백 규칙, 커넥션을 잡는 구간, JPA 영속성 컨텍스트와 open-in-view, 동시 수정과 멱등성을 아키텍트 관점에서 정리"
date: 2026-12-09T09:30:00+09:00
weight: 90
tags: ["spring-boot-for-architects", "spring-boot", "transaction", "jpa", "hibernate", "consistency"]
math: false
draft: false
---

결제 서비스가 평소 200ms에서 5초로 느려지자 주문 API의 HikariCP `pending`이 치솟았고, 결제와 상관없는 주문 조회까지 `Connection is not available`로 실패했다. 원인은 `OrderService.placeOrder()` 한 메서드에 있었다. `@Transactional` 안에서 주문을 저장하고, 결제 서비스를 호출하고, 주문 상태를 바꿨다. 결제 응답을 기다리는 5초 동안 DB 커넥션과 주문 행 잠금이 함께 묶여 있었다. 트랜잭션 경계는 정합성 단위이면서 동시에 커넥션 점유 구간이다. 이 둘을 함께 보지 않으면 [08. DataSource와 HikariCP](/docs/tech/spring-boot-for-architects/08-datasource-and-hikaricp/)에서 정한 풀 크기가 의미를 잃는다.

## 1. @Transactional의 동작

`@Transactional`은 프록시가 메서드 호출을 가로채서 트랜잭션을 시작하고 끝낸다. [03. AOP와 프록시](/docs/tech/spring-boot-for-architects/03-aop-and-proxies/)에서 본 것처럼, 같은 객체 안에서 메서드를 직접 호출하면 프록시를 거치지 않으므로 트랜잭션 설정이 적용되지 않는다([Using @Transactional](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)).

```text
OrderController ─▶ [프록시] ─▶ OrderService.placeOrder()
                      │ 1. 트랜잭션 시작: HikariCP에서 커넥션 대여, autocommit off
                      │ 2. 메서드 실행 (같은 스레드의 모든 JDBC/JPA 호출이 이 커넥션 사용)
                      │ 3. 정상 종료 ▶ commit / 롤백 대상 예외 ▶ rollback
                      └ 4. 커넥션 반납
```

트랜잭션은 스레드에 묶인다. 커넥션과 `EntityManager`가 `ThreadLocal`로 현재 스레드에 바인딩되므로, `@Async`나 `CompletableFuture`로 넘긴 작업은 호출한 트랜잭션에 참여하지 않는다([07. 동시성과 가상 스레드](/docs/tech/spring-boot-for-architects/07-concurrency-and-virtual-threads/)).

### 기본 설정

| 속성 | 기본값 |
| --- | --- |
| `propagation` | `REQUIRED` |
| `isolation` | `DEFAULT`(DB 기본 격리 수준) |
| `readOnly` | `false` |
| `timeout` | 하부 트랜잭션 시스템의 기본값. 지원하지 않으면 없음. Boot는 `spring.transaction.default-timeout`으로 지정 가능 |
| 롤백 대상 | `RuntimeException`과 `Error`. checked 예외는 롤백하지 않는다 |

## 2. 롤백 규칙

checked 예외가 롤백하지 않는다는 기본 규칙은 자주 놓친다([Rolling Back a Declarative Transaction](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)).

```java
@Transactional
public void placeOrder(OrderCommand cmd) throws PaymentDeclinedException {
    orderRepository.save(Order.pending(cmd));
    paymentClient.authorize(cmd);   // PaymentDeclinedException(checked)을 던지면
}                                   // 주문 행은 커밋된다
```

| 상황 | 결과 | 대응 |
| --- | --- | --- |
| checked 예외를 던짐 | 커밋 | `rollbackFor = PaymentDeclinedException.class` 지정, 또는 도메인 예외를 unchecked로 |
| 예외를 catch하고 삼킴 | 커밋 | 롤백이 필요하면 다시 던진다 |
| 안쪽 `REQUIRED` 메서드가 롤백 대상 예외를 던지고 바깥이 catch | 바깥 커밋 시 `UnexpectedRollbackException` | 안쪽에서 이미 rollback-only로 표시됐다. 바깥에서 삼키지 않는다 |

## 3. 전파 속성과 커넥션 수

| 전파 | 동작 | 커넥션 |
| --- | --- | --- |
| `REQUIRED` | 진행 중 트랜잭션이 있으면 참여, 없으면 새로 시작 | 1개 |
| `REQUIRES_NEW` | 항상 독립된 물리 트랜잭션. 바깥 트랜잭션은 보류 | 바깥 1 + 안쪽 1 = 동시에 2개 |
| `NESTED` | 같은 물리 트랜잭션 안의 savepoint | 1개(JDBC savepoint 지원 필요) |
| `SUPPORTS`, `NOT_SUPPORTED`, `MANDATORY`, `NEVER` | 참여 여부만 다르다 | 0~1개 |

`REQUIRES_NEW`는 감사 로그처럼 바깥 트랜잭션이 롤백돼도 남겨야 하는 기록에 쓴다. 문제는 바깥 트랜잭션의 커넥션을 쥔 채 새 커넥션을 하나 더 빌린다는 점이다. Spring 문서는 여러 스레드가 바깥 트랜잭션을 쥐고 안쪽 커넥션을 기다리면 풀이 고갈되고 교착에 빠질 수 있다며, 풀 크기가 동시 스레드 수보다 최소 1 이상 크지 않으면 쓰지 말라고 경고한다([Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)).

```text
풀 크기 20, Tomcat 스레드 200
스레드 1~20: 바깥 트랜잭션 커넥션 보유 ─▶ REQUIRES_NEW 커넥션 대기
스레드 21~200: 바깥 커넥션 대기
반납할 스레드가 없음 ▶ connection-timeout까지 전원 대기 후 실패
```

대안은 안쪽 기록을 바깥 트랜잭션 커밋 뒤로 미루는 것(4장의 `AFTER_COMMIT`), 또는 같은 트랜잭션에 넣고 실패 정보를 별도 경로로 남기는 것이다.

### 격리 수준과 readOnly

`isolation`을 지정하지 않으면 DB 기본값을 따르고, 기본값은 DB 제품마다 다르다(예: PostgreSQL은 [READ COMMITTED](https://www.postgresql.org/docs/current/transaction-iso.html)). 같은 코드가 DB를 바꾸면 다른 동시성 결과를 낸다. 격리 수준을 올리는 대신 8장의 낙관적 잠금이나 조건부 UPDATE로 필요한 행만 보호하는 편이 처리량을 덜 깎는다.

`readOnly = true`는 Spring과 Hibernate 조합에서 JDBC 커넥션에 read-only 힌트를 주고, Hibernate의 flush를 생략하게 한다. 변경 감지 비용이 줄지만 DB가 쓰기를 막아 준다는 보장은 DB와 드라이버마다 다르다. 읽기 전용 복제본으로 라우팅하는 기준으로 쓰는 경우 라우팅 DataSource 구현을 함께 검증한다.

## 4. 트랜잭션 경계와 커넥션 점유 시간

트랜잭션 하나의 커넥션 점유 시간은 그 안에서 일어나는 모든 일의 합이다. 풀 처리량은 대략 `풀 크기 ÷ 평균 점유 시간`이므로, 점유 시간이 10배가 되면 같은 풀이 처리하는 초당 트랜잭션도 1/10이 된다.

### 트랜잭션 안 외부 호출

```java
// 피할 구조
@Transactional
public OrderResult placeOrder(OrderCommand cmd) {
    Order order = orderRepository.save(Order.pending(cmd));
    PaymentResult pr = paymentClient.authorize(order);   // 커넥션과 잠금을 쥔 채 대기
    order.markPaid(pr.paymentId());
    return OrderResult.of(order);
}
```

결제 서비스가 느려지면 커넥션이 묶이고, 주문 행 잠금 때문에 같은 주문을 건드리는 다른 요청도 기다린다. 결제가 성공했는데 그 뒤 커밋이 실패하면 결제만 남는다. 경계를 나누는 방법은 두 가지다.

| 방법 | 흐름 | 고려 사항 |
| --- | --- | --- |
| 트랜잭션 분리 | 트랜잭션 1: 주문 PENDING 저장, 커밋. 외부 호출. 트랜잭션 2: 결과 반영 | 두 트랜잭션 사이 실패 시 PENDING 주문이 남는다. 상태 조회나 정리 작업으로 확정한다 |
| outbox | 주문 저장과 같은 트랜잭션에 `order_outbox` 행을 쓴다. 별도 발행기가 커밋된 행을 읽어 결제 요청 이벤트를 보낸다 | 최소 한 번 전달이므로 소비자가 멱등해야 한다. [11. 메시징](/docs/tech/spring-boot-for-architects/11-messaging/)에서 다룬다 |

```java
public OrderResult placeOrder(OrderCommand cmd) {          // 트랜잭션 없음
    Order order = orderTx.createPending(cmd);               // @Transactional, 짧게
    PaymentResult pr = paymentClient.authorize(order);      // 커넥션 없이 대기
    return orderTx.applyPayment(order.getId(), pr);         // @Transactional, 짧게
}
```

`orderTx`는 다른 빈이어야 한다. 같은 클래스의 메서드를 부르면 1장의 자기 호출 문제로 트랜잭션이 적용되지 않는다.

### @TransactionalEventListener

커밋된 뒤에만 해야 하는 일(알림, 캐시 무효화, 이벤트 발행 트리거)은 `@TransactionalEventListener`로 옮긴다. 기본 단계는 `AFTER_COMMIT`이고, 진행 중 트랜잭션이 없으면 `fallbackExecution = true`가 아닌 한 리스너가 호출되지 않는다([Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)).

```java
@Transactional
public void confirm(long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    order.confirm();
    events.publishEvent(new OrderConfirmed(orderId));
}

@Component
class OrderConfirmedListener {
    @Async("notificationExecutor")
    @TransactionalEventListener   // phase = AFTER_COMMIT
    public void on(OrderConfirmed e) { /* 메일 발송 */ }
}
```

두 가지를 주의한다.

- `AFTER_COMMIT` 리스너는 커밋 직후 같은 스레드에서 실행되고, 이때 원래 트랜잭션의 자원이 아직 바인딩돼 있을 수 있다. 여기서 DB에 쓰려면 `REQUIRES_NEW`가 필요하다([TransactionSynchronization#afterCommit Javadoc](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html)). 리스너에서 느린 작업을 동기로 하면 응답도 그만큼 늦어지므로 `@Async`로 넘긴다.
- 커밋 뒤 리스너 실행 전에 Pod가 죽으면 이벤트는 사라진다. 유실되면 안 되는 이벤트는 outbox로 보낸다.

## 5. JPA 영속성 컨텍스트

`EntityManager`는 트랜잭션 동안 읽은 엔티티를 1차 캐시에 두고, 커밋 시점에 변경된 필드를 찾아 UPDATE를 만든다(변경 감지). `orderRepository.save()`를 부르지 않아도 관리 중인 엔티티의 변경은 저장된다.

| 개념 | 아키텍트가 볼 점 |
| --- | --- |
| 1차 캐시 | 한 트랜잭션에서 엔티티를 수만 건 읽으면 모두 메모리에 남는다. 대량 처리는 페이지 단위로 `flush()`, `clear()` |
| flush 시점 | 커밋 직전, JPQL 실행 직전. 제약 조건 위반 예외가 `save()` 줄이 아니라 커밋 시점에 난다 |
| 지연 로딩 | 연관 엔티티를 실제로 접근할 때 SELECT. 영속성 컨텍스트가 닫힌 뒤 접근하면 `LazyInitializationException` |

### N+1

```java
List<Order> orders = orderRepository.findByCustomerId(customerId);   // 쿼리 1번
orders.forEach(o -> o.getItems().size());                             // 주문마다 1번씩 N번
```

테스트 데이터가 주문 3건이면 쿼리 4번이라 눈에 띄지 않는다. 운영 고객의 주문이 500건이면 501번이고, 그동안 커넥션을 잡고 있다. 필요한 연관만 fetch join이나 `@EntityGraph`로 한 번에 읽거나, `hibernate.default_batch_fetch_size`로 IN 절 묶음 조회를 쓴다. 컬렉션 fetch join과 페이징을 함께 쓰면 Hibernate가 메모리에서 페이징하므로 피한다.

## 6. open-in-view

`spring.jpa.open-in-view` 기본값은 `true`다. 웹 애플리케이션에서 Boot는 `OpenEntityManagerInViewInterceptor`를 등록해 요청 전체 동안 `EntityManager`를 스레드에 묶는다. 값을 명시하지 않으면 기동 시 다음 경고가 찍힌다.

```text
spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed
during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning
```

커넥션 점유에 주는 영향이 크다. Spring의 `HibernateJpaVendorAdapter`는 JTA가 아닌 환경에서 Hibernate 커넥션 처리 방식을 `DELAYED_ACQUISITION_AND_HOLD`로 둔다(Spring Framework 6.2 소스). 처음 커넥션을 얻은 뒤 `EntityManager`가 닫힐 때까지 반납하지 않는다는 뜻이다. open-in-view가 켜져 있으면 `EntityManager`는 요청이 끝날 때 닫힌다.

```text
open-in-view=true
요청 시작 ─▶ 서비스 트랜잭션(커넥션 획득) ─▶ 커밋 ─▶ 결제 호출, JSON 직렬화 ─▶ 요청 끝(커넥션 반납)
             └──────────────────── 커넥션 점유 ────────────────────────────┘

open-in-view=false
요청 시작 ─▶ 서비스 트랜잭션(커넥션 획득) ─▶ 커밋(커넥션 반납) ─▶ 결제 호출, JSON 직렬화 ─▶ 요청 끝
             └──── 커넥션 점유 ────┘
```

4장에서 트랜잭션을 나눠 결제 호출을 밖으로 뺐더라도, open-in-view가 켜져 있으면 같은 요청 안에서 앞서 쓴 커넥션이 결제 호출 동안 그대로 묶일 수 있다. API 서버는 `false`로 두고, 응답에 필요한 연관 데이터는 서비스 계층에서 DTO로 읽는다. 끄고 나서 `LazyInitializationException`이 나는 곳이 영속성 컨텍스트 밖에서 지연 로딩하던 곳이다.

## 7. 쓰기 성능: JDBC 배치

엔티티 1,000건을 `saveAll()`해도 기본으로는 INSERT 1,000번이 각각 왕복한다. `hibernate.jdbc.batch_size`를 지정하면 Hibernate가 문장을 묶어 보낸다. 0 이하이면 배치를 쓰지 않는다([Hibernate User Guide, Batching](https://docs.jboss.org/hibernate/orm/6.6/userguide/html_single/Hibernate_User_Guide.html#batch)).

```yaml
spring:
  jpa:
    open-in-view: false
    properties:
      hibernate.jdbc.batch_size: 50          # 예
      hibernate.order_inserts: true          # 기본 false
      hibernate.order_updates: true          # 기본 false
      hibernate.default_batch_fetch_size: 100  # 예: 지연 로딩 묶음 조회
```

식별자를 `GenerationType.IDENTITY`로 만들면 INSERT 직후 키를 받아야 하므로 Hibernate가 INSERT 배치를 끈다. 대량 적재가 있는 테이블은 시퀀스 기반 식별자를 쓴다. 수십만 건 단위 적재는 JPA보다 `JdbcTemplate.batchUpdate`나 DB 적재 도구가 맞다.

## 8. 동시 수정과 멱등성

### 낙관적 잠금

주문 상태는 결제 콜백, 사용자 취소, 정리 배치가 동시에 바꿀 수 있다. `@Version`을 두면 UPDATE에 버전 조건이 붙고, 그 사이 다른 트랜잭션이 먼저 바꿨으면 갱신 행이 0이 되어 예외가 난다.

```java
@Entity
class Order {
    @Id Long id;
    @Enumerated(EnumType.STRING) OrderStatus status;
    @Version long version;

    void cancel() {
        if (status != OrderStatus.PENDING) throw new IllegalOrderStateException(id, status);
        status = OrderStatus.CANCELLED;
    }
}
```

```sql
UPDATE orders SET status = 'CANCELLED', version = 8 WHERE id = ? AND version = 7
```

충돌하면 Spring이 `ObjectOptimisticLockingFailureException`(`OptimisticLockingFailureException` 하위)으로 바꿔 던진다. 이 예외를 받았을 때 재시도할지, 409로 돌려줄지를 유스케이스마다 정한다. 재시도할 때는 트랜잭션 전체를 새로 시작해야 한다. 같은 영속성 컨텍스트 안에서 다시 시도하면 오래된 엔티티를 그대로 쓴다.

비관적 잠금(`SELECT ... FOR UPDATE`, `@Lock(PESSIMISTIC_WRITE)`)은 충돌이 잦고 재시도 비용이 클 때 쓴다. 잠금을 쥔 동안 커넥션도 잡고 있으므로 4장의 원칙(트랜잭션 안에서 외부 호출 금지)이 더 엄격하게 적용된다.

### 멱등 키

클라이언트가 타임아웃 뒤 같은 주문 요청을 재시도하면 주문이 두 번 생긴다. 애플리케이션에서 "먼저 조회하고 없으면 INSERT"로 막으면 두 요청이 동시에 조회해 둘 다 INSERT한다. DB의 유일 제약이 최종 방어선이다.

```sql
CREATE TABLE orders (
    id              BIGINT PRIMARY KEY,
    idempotency_key VARCHAR(64) NOT NULL,
    ...
    CONSTRAINT uk_orders_idem UNIQUE (idempotency_key)
);
```

유일 제약 위반은 Spring에서 `DataIntegrityViolationException`으로 온다. 이때 기존 주문을 조회해 같은 응답을 돌려준다. 제약 위반이 난 트랜잭션은 롤백 대상이므로, 기존 주문 조회는 새 트랜잭션에서 한다. JPA에서는 flush 시점에 예외가 나므로 `saveAndFlush()`로 위치를 당기거나 커밋 예외를 서비스 바깥에서 처리한다. 결제 서비스 호출 쪽의 멱등 키는 [10. 외부 호출과 복원력](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/)에서 다룬다.

## 9. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 트랜잭션 경계 | DB 작업만 포함하고 외부 호출은 경계 밖으로 | 트랜잭션 안에서 결제 호출로 커넥션과 잠금 점유 |
| 롤백 규칙 | 도메인 예외를 unchecked로 통일하거나 `rollbackFor`를 명시 | checked 예외에서 부분 커밋 |
| `REQUIRES_NEW` | 요청 경로에서 쓰지 않는다. 필요하면 풀 크기 조건을 계산 | 작은 풀에서 동시 요청 시 교착 |
| 자기 호출 | 트랜잭션 경계 메서드는 다른 빈에 둔다 | 같은 클래스 안 호출로 트랜잭션 미적용 |
| 커밋 후 작업 | `@TransactionalEventListener` + `@Async`, 유실 불가면 outbox | 커밋 전 이벤트 발행으로 롤백된 주문의 알림 발송 |
| open-in-view | API 서버는 `false` | 기본 `true`로 요청 전체 동안 커넥션 점유 |
| N+1 | 주요 조회의 쿼리 수를 테스트로 고정 | 소량 데이터 테스트에서만 확인 |
| 배치 쓰기 | `hibernate.jdbc.batch_size`와 시퀀스 식별자 | IDENTITY 식별자로 배치가 꺼진 것을 모름 |
| 동시 수정 | 상태가 있는 엔티티에 `@Version` | 마지막 쓰기가 이기는 덮어쓰기 |
| 중복 요청 | 멱등 키에 DB 유일 제약 | 조회 후 INSERT로만 막아 동시 요청에서 중복 생성 |

## 10. 확인 방법

- 기동 로그에서 `spring.jpa.open-in-view is enabled by default` 경고가 있는지 본다. 있으면 값을 명시하지 않은 것이다.
- `hikaricp.connections.usage` 분포를 엔드포인트별 응답 시간과 비교한다. 커넥션 사용 시간이 DB 쿼리 시간보다 훨씬 길면 트랜잭션 안에 외부 호출이나 직렬화가 있다.
- 검증 환경에서 `logging.level.org.springframework.transaction.interceptor=TRACE`로 트랜잭션 시작과 종료 지점을, `org.springframework.orm.jpa.JpaTransactionManager=DEBUG`로 커넥션 바인딩과 커밋을 확인한다.
- `spring.jpa.properties.hibernate.generate_statistics=true`(검증 환경)로 요청당 쿼리 수와 배치 실행 수를 본다. 주요 조회는 쿼리 수를 단언하는 테스트로 고정한다.
- 결제 서비스에 지연을 주입하고 `hikaricp.connections.active`가 오르는지 본다. 오르지 않아야 외부 호출이 트랜잭션 밖에 있는 것이다.
- 같은 멱등 키로 동시 요청을 보내 주문이 한 건만 생기는지, 두 번째 응답이 첫 응답과 같은지 확인한다.

다음 글: [10. 외부 호출과 복원력](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/)
