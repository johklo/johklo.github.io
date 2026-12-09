---
title: "11. 메시징"
description: "주문 이벤트를 Kafka로 주고받을 때 프로듀서 설정, 커밋 시점, 중복 처리, 오류 처리와 DLT, 순서, 리밸런스와 종료, transactional outbox를 어떻게 정하는지"
date: 2026-12-09T09:30:00+09:00
weight: 110
tags: ["spring-boot-for-architects", "spring-boot", "kafka", "messaging", "outbox", "idempotency"]
math: false
draft: false
---

주문 API는 주문을 DB에 저장한 뒤 `OrderEventPublisher`로 `OrderCreated` 이벤트를 보낸다. 배포 중에 한 Pod가 DB 커밋 직후, 이벤트를 보내기 전에 종료됐다. 주문은 있는데 배송 서비스는 그 주문을 모른다. 같은 날 포인트 서비스에서는 리밸런스 뒤 같은 이벤트가 두 번 처리돼 포인트가 이중 적립됐다. 앞의 문제는 DB와 브로커에 나눠 쓰는 이중 쓰기(dual write)에서, 뒤의 문제는 최소 한 번 전달을 전제하지 않은 소비자에서 나온다.

## 1. 주문 이벤트 흐름과 전달 보장

```text
주문 API ──▶ order-events 토픽 (key = orderId, 파티션 0..N)
                 ├──▶ 배송 서비스   (consumer group: shipping)
                 └──▶ 포인트 서비스 (consumer group: point)
```

| 보장 | 의미 | 만드는 방법 |
| --- | --- | --- |
| 최대 한 번(at-most-once) | 유실될 수 있고 중복은 없다 | 처리 전에 오프셋 커밋 |
| 최소 한 번(at-least-once) | 유실은 없고 중복될 수 있다 | 처리 후 오프셋 커밋. Spring Kafka 기본 동작 |
| 정확히 한 번(exactly-once) | Kafka 안에서 읽고 쓰는 범위만 해당 | Kafka 트랜잭션. DB 쓰기나 외부 API 호출은 포함되지 않는다 |

업무 시스템에서 현실적인 목표는 최소 한 번 전달과 멱등한 소비자의 조합이다. Kafka 트랜잭션은 "토픽에서 읽어 다른 토픽에 쓰기"를 묶을 뿐, 포인트 DB 갱신과 오프셋 커밋을 하나로 묶지 못한다.

RabbitMQ를 쓴다면 Spring AMQP가 같은 역할을 한다. 컨테이너 기본 확인 모드는 `AUTO`(리스너가 예외 없이 끝나면 ack)이고, 예외로 거절된 메시지는 `defaultRequeueRejected` 기본값 `true` 때문에 큐로 돌아간다([Spring AMQP 컨테이너 속성](https://docs.spring.io/spring-amqp/reference/amqp/containerAttributes.html)). 처리할 수 없는 메시지가 무한히 재전달되므로 dead letter exchange와 재시도 횟수 제한을 함께 둔다. 발행 쪽은 `spring.rabbitmq.publisher-confirm-type`으로 브로커 확인을 받는다. 이후 내용은 Kafka 기준이지만 멱등 소비자, DLQ 운영, outbox는 RabbitMQ에도 그대로 적용된다.

## 2. 프로듀서 설정

Kafka 3.0부터 프로듀서 기본값이 바뀌었다.

| 속성 | Kafka 2.8 | Kafka 3.0 이후 | 의미 |
| --- | --- | --- | --- |
| `acks` | `1` | `all` | 리더만 기록하면 성공인지, 동기화된 복제본까지 기록해야 성공인지 |
| `enable.idempotence` | `false` | `true` | 프로듀서 재시도로 같은 레코드가 두 번 기록되는 것을 브로커가 막는다 |
| `max.in.flight.requests.per.connection` | | `5` | 멱등 프로듀서는 5 이하에서 순서를 유지한다 |
| `delivery.timeout.ms` | | `120000`(2분) | `send()` 뒤 성공, 실패를 확정하기까지의 상한 |

Kafka 문서에 따르면 멱등성 설정과 충돌하는 값(예: `acks=1`)을 주고 `enable.idempotence`를 명시하지 않으면 멱등성이 조용히 꺼진다. 의도를 분명히 하려면 명시한다. `acks=all`은 토픽의 `min.insync.replicas`와 함께 봐야 의미가 있다. 이 값이 1이면 `all`이어도 복제본 하나만 기록하고 성공한다.

```yaml
spring:
  kafka:
    producer:
      acks: all
      properties:
        enable.idempotence: true
        delivery.timeout.ms: 30000   # 예: 요청 타임아웃 예산에 맞춘다
```

프로듀서 멱등성은 한 프로듀서 세션 안의 재시도 중복만 막는다. 애플리케이션이 `send()`를 두 번 부르거나, Pod가 재시작돼 같은 이벤트를 다시 보내면 중복이 생긴다. 이 중복은 4장의 소비자에서 막는다.

`KafkaTemplate.send()`는 비동기다. Spring Kafka 3.0부터 `CompletableFuture`를 돌려주는데, 결과를 보지 않으면 발행 실패가 로그 한 줄로 끝난다. 키는 `orderId`로 준다. 같은 키는 같은 파티션으로 가고, 순서는 파티션 안에서만 보장된다.

```java
@Component
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderEvent> kafkaTemplate;

    public OrderEventPublisher(KafkaTemplate<String, OrderEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(OrderEvent event) throws Exception {
        kafkaTemplate.send("order-events", event.orderId(), event)
                .get(10, TimeUnit.SECONDS);   // 예: 실패를 호출자에게 올린다
    }
}
```

## 3. 컨슈머와 커밋 시점

```java
@Component
public class OrderEventListener {

    private final PointService pointService;

    public OrderEventListener(PointService pointService) {
        this.pointService = pointService;
    }

    @KafkaListener(topics = "order-events", groupId = "point")
    public void onEvent(OrderEvent event) {
        pointService.accrue(event);
    }
}
```

리스너 컨테이너는 `poll()`로 레코드 묶음을 받아 리스너에 하나씩 넘기고, AckMode에 따라 오프셋을 커밋한다. Spring Kafka 2.3부터 프레임워크가 `enable.auto.commit`을 `false`로 두므로, 커밋은 Kafka 클라이언트가 아니라 컨테이너가 한다([Message Listener Containers](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/message-listener-container.html)).

| AckMode | 커밋 시점 |
| --- | --- |
| `RECORD` | 레코드 하나를 처리하고 리스너가 반환할 때 |
| `BATCH`(기본) | `poll()`로 받은 레코드를 모두 처리했을 때 |
| `TIME`, `COUNT`, `COUNT_TIME` | `BATCH`와 같되 시간이나 건수 조건을 넘었을 때 |
| `MANUAL` | 리스너가 `acknowledge()`를 부른 뒤 `BATCH`와 같은 방식으로 |
| `MANUAL_IMMEDIATE` | `acknowledge()`를 부르는 즉시 |

`BATCH`에서 500건 중 300건을 처리하고 Pod가 죽으면, 300건은 새 소유 Pod에서 다시 처리된다. 중복 폭은 `max.poll.records`(기본 500)만큼이다. 또 한 묶음 처리가 `max.poll.interval.ms`(기본 5분)를 넘으면 브로커는 소비자가 죽었다고 보고 파티션을 다른 소비자에게 넘긴다. 레코드당 처리 시간이 1초인 리스너에 500건이 오면 이 한도를 넘는다. 처리 시간이 긴 리스너는 `spring.kafka.consumer.max-poll-records`를 줄인다.

## 4. 중복 처리: 멱등 소비자

최소 한 번 전달에서 중복은 정상 동작이다. 소비자는 같은 이벤트를 두 번 받아도 결과가 한 번 처리한 것과 같아야 한다.

| 방법 | 적용 | 주의 |
| --- | --- | --- |
| 처리 기록 테이블 | 포인트 적립처럼 누적되는 처리 | 업무 데이터 변경과 같은 DB 트랜잭션에서 기록한다 |
| 자연 멱등 | 상태를 덮어쓰는 처리(배송 상태 = 준비) | 늦게 도착한 옛 이벤트가 새 상태를 덮지 않도록 버전이나 상태 전이 규칙을 확인한다 |
| 업무 키 고유 제약 | 주문당 적립 1건 같은 규칙 | 제약 위반을 중복으로 해석해 성공 처리한다 |

```sql
CREATE TABLE processed_message (
    consumer_group VARCHAR(100) NOT NULL,
    event_id       VARCHAR(64)  NOT NULL,
    processed_at   TIMESTAMP    NOT NULL,
    PRIMARY KEY (consumer_group, event_id)
);
```

```java
@Transactional
public void accrue(OrderEvent event) {
    // 예: PostgreSQL INSERT ... ON CONFLICT DO NOTHING, 반환값은 삽입된 행 수
    int inserted = processedMessageRepository.insertIfAbsent("point", event.eventId());
    if (inserted == 0) {
        return;   // 이미 처리한 이벤트
    }
    pointRepository.add(event.customerId(), event.pointAmount());
}
```

처리 기록과 포인트 적립은 한 트랜잭션 안에서 함께 커밋돼야 한다. 기록만 남고 적립이 롤백되거나, 그 반대가 되면 중복 방지가 깨진다. `event_id`는 프로듀서가 이벤트를 만들 때 정한 값이어야 하고, Kafka 오프셋을 쓰면 안 된다. 같은 이벤트가 다시 발행되면 오프셋은 달라진다. 처리 기록 테이블의 보관 기간은 재전달이 생길 수 있는 최대 기간(DLT 재처리 기간 포함)보다 길게 잡는다.

## 5. 오류 처리: DefaultErrorHandler와 DLT

리스너가 예외를 던지면 컨테이너의 `DefaultErrorHandler`가 처리한다. Boot는 `CommonErrorHandler` 빈이 있으면 기본 컨테이너 팩토리에 자동으로 연결한다.

| 항목 | 기본 동작 |
| --- | --- |
| 재시도 | `FixedBackOff(0L, 9)`. 대기 없이 9번 재시도, 총 10번 전달 |
| 재시도 방식 | 실패한 레코드와 그 뒤 레코드를 다시 seek해 같은 파티션에서 다시 받는다. 그 동안 해당 파티션 처리가 멈춘다 |
| 재시도하지 않는 예외 | `DeserializationException`, `MessageConversionException`, `ConversionException`, `MethodArgumentResolutionException`, `NoSuchMethodException`, `ClassCastException` |
| 재시도 소진 후 | recoverer가 없으면 로그만 남기고 다음 레코드로 넘어간다 |

기본값으로는 처리에 실패한 주문 이벤트가 로그 한 줄만 남기고 사라진다. `DeadLetterPublishingRecoverer`를 붙여 DLT(dead letter topic)로 보낸다.

```java
@Bean
DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template);
    var backOff = new ExponentialBackOffWithMaxRetries(3);   // 예: 3번 재시도
    backOff.setInitialInterval(1_000);
    backOff.setMultiplier(2.0);
    backOff.setMaxInterval(10_000);
    var handler = new DefaultErrorHandler(recoverer, backOff);
    handler.addNotRetryableExceptions(InvalidOrderEventException.class);
    return handler;
}
```

- DLT 이름 기본값은 Spring Kafka 버전에 따라 다르다. 3.2까지는 `<원래 토픽>.DLT`, 3.3부터는 `<원래 토픽>-dlt`다(`DeadLetterPublishingRecoverer` 소스 기준). Boot 3.3은 Spring Kafka 3.2를, Boot 3.4와 3.5는 3.3을 쓴다. Boot 3.3에서 3.4로 올리면 실패 레코드가 새 이름의 토픽으로 간다. 운영 토픽 이름은 destination resolver로 명시한다.
- 기본 resolver는 원래 레코드와 같은 파티션 번호로 보낸다. DLT의 파티션 수는 원래 토픽 이상이어야 한다.
- 블로킹 재시도 대기 시간의 합은 `max.poll.interval.ms`보다 짧아야 한다. 넘으면 재시도 중에 리밸런스가 일어난다.

## 6. 재시도 토픽

`@RetryableTopic`은 실패한 레코드를 재시도 토픽으로 보내고 원래 파티션은 계속 처리한다. 블로킹 재시도와 달리 한 레코드의 실패가 뒤 레코드를 막지 않는다.

```java
@RetryableTopic(attempts = "4",
        backoff = @Backoff(delay = 1_000, multiplier = 2.0, maxDelay = 10_000))
@KafkaListener(topics = "order-events", groupId = "point")
public void onEvent(OrderEvent event) {
    pointService.accrue(event);
}
```

| 항목 | 기본값(Spring Kafka 3.3) |
| --- | --- |
| `attempts` | 3(첫 시도 포함) |
| 백오프 | 고정 1000ms |
| 재시도 대상 | 모든 예외(전역 치명 예외 목록 제외) |
| 토픽 이름 | `order-events-retry...`, `order-events-dlt` |
| `autoCreateTopics` | `true`, `numPartitions` 기본 1, 복제 계수 -1(브로커 기본) |

Spring Kafka 4.0(Boot 4.0)에서는 애노테이션 속성이 `backOff = @BackOff(...)`로 바뀌었다. Boot 자동 구성으로 쓰려면 `spring.kafka.retry.topic.enabled`(기본 `false`) 계열 속성을 본다.

재시도 토픽은 순서를 깬다. 주문 1의 `OrderCreated`가 재시도 토픽으로 가 있는 동안 같은 주문의 `OrderCancelled`가 원래 토픽에서 먼저 처리된다. 상태 전이가 있는 이벤트에는 블로킹 재시도를 쓰거나, 소비자가 순서 역전을 견디도록 만든다. 자동 생성되는 토픽의 파티션 수 기본값 1도 운영 환경에 맞지 않으므로 토픽은 미리 만들어 둔다.

## 7. 순서와 동시성

- 순서는 파티션 안에서만 보장된다. 같은 주문의 이벤트는 같은 키(`orderId`)로 보낸다.
- `spring.kafka.listener.concurrency`는 컨테이너 안의 소비자 스레드 수다. 파티션 하나는 그룹 안에서 소비자 하나에만 할당되므로, Pod 수 × concurrency가 파티션 수를 넘으면 남는 소비자는 논다. 처리량 상한은 파티션 수가 정한다.
- 리스너 안에서 처리를 다른 실행기로 넘기면 순서와 커밋 의미가 모두 깨진다. 리스너가 반환하는 순간 컨테이너는 처리가 끝났다고 보고 오프셋을 커밋한다.
- 기본 파티셔너는 키 해시를 파티션 수로 나눈 나머지로 파티션을 정한다. 파티션을 늘리면 같은 키가 다른 파티션으로 가고, 전환 시점에 같은 주문의 이벤트가 두 파티션에 나뉜다.
- 가상 스레드를 켜도 소비 병렬성은 파티션 수에 묶인다([07. 동시성과 가상 스레드](/docs/tech/spring-boot-for-architects/07-concurrency-and-virtual-threads/)).

## 8. 리밸런스와 종료

배포, 스케일 아웃, Pod 재시작마다 소비자 그룹이 리밸런스한다. 커밋되지 않은 레코드는 새 소유자가 다시 처리하므로 4장의 멱등 소비자가 전제다.

종료 순서는 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)에서 다뤘다. Kafka 리스너 컨테이너는 phase `Integer.MAX_VALUE - 100`에서 웹서버보다 먼저 멈춘다.

| 항목 | 기본값 | 의미 |
| --- | --- | --- |
| `ContainerProperties.shutdownTimeout` | 10000ms | 컨테이너 stop 때 소비자 스레드 종료를 기다리는 상한 |
| `spring.kafka.listener.immediate-stop` | `false` | `false`면 이전 `poll()`로 받은 레코드를 모두 처리한 뒤 멈춘다. `true`면 현재 레코드 뒤에 멈춘다 |

`immediate-stop=false`에 `max-poll-records`가 크고 레코드 처리가 느리면, 남은 묶음을 처리하는 데 `shutdownTimeout`을 넘긴다. 그 뒤 컨텍스트 종료가 진행돼 DataSource가 닫히면 처리 중이던 레코드가 DB 오류로 실패한다. 처리 시간 × `max-poll-records`가 `shutdownTimeout` 안에 들어오게 하거나 `immediate-stop`을 켠다. 리스너 정지 시간은 `terminationGracePeriodSeconds` 예산에 더한다.

## 9. Transactional outbox

이중 쓰기를 처리하는 방법은 세 가지가 흔하다.

| 방법 | 실패하는 경우 |
| --- | --- |
| 트랜잭션 안에서 `send()` | 전송은 성공했는데 DB가 롤백되면 존재하지 않는 주문의 이벤트가 나간다. 브로커 지연이 트랜잭션과 DB 연결을 붙잡는다 |
| 커밋 후 전송(`@TransactionalEventListener(phase = AFTER_COMMIT)`) | 커밋과 전송 사이에 Pod가 죽으면 이벤트가 사라진다. 첫 장면의 장애다 |
| Transactional outbox | 릴레이가 같은 이벤트를 두 번 보낼 수 있다. 소비자 멱등성으로 흡수한다 |

outbox는 이벤트를 업무 데이터와 같은 DB 트랜잭션으로 outbox 테이블에 쓰고, 별도 릴레이가 테이블을 읽어 브로커로 보낸다. DB 커밋이 곧 이벤트 발행 확정이 된다.

```text
OrderService (트랜잭션 1개)
  ├─ INSERT orders
  └─ INSERT outbox(event_id, aggregate_id, type, payload, created_at)
          │ 커밋
          ▼
릴레이 ── 미발행 행 조회 ──▶ Kafka send(key = aggregate_id) ──▶ 발행 표시 또는 삭제
```

```java
@Transactional
public Order placeOrder(PlaceOrderCommand command) {
    Order order = orderRepository.save(Order.create(command));
    outboxRepository.save(OutboxEvent.of(
            UUID.randomUUID().toString(), "Order", order.getId(),
            "OrderCreated", toJson(order)));
    return order;
}
```

릴레이 구현은 두 가지다.

| 방식 | 동작 | 판단 기준 |
| --- | --- | --- |
| 폴링 발행기 | 애플리케이션 스케줄러가 미발행 행을 주기적으로 읽어 보낸다 | 구현이 단순하다. 주기만큼 지연이 생기고, 여러 Pod가 동시에 돌면 같은 행을 두 번 보낸다 |
| CDC(change data capture) | DB 트랜잭션 로그를 읽는 별도 프로세스가 outbox 삽입을 이벤트로 바꾼다 | 지연이 짧고 애플리케이션 부하가 없다. 운영할 컴포넌트와 DB 로그 설정 권한이 늘어난다 |

폴링 발행기를 여러 Pod에서 돌릴 때 확인할 점은 다음과 같다.

- 행 잠금으로 나눈다(예: `SELECT ... FOR UPDATE SKIP LOCKED`). 잠금을 잡은 채 브로커 전송을 기다리면 트랜잭션이 길어지므로, 묶음 크기와 전송 타임아웃을 작게 둔다.
- 같은 집합체(주문)의 이벤트를 서로 다른 Pod가 동시에 보내면 순서가 뒤바뀐다. 순서가 중요하면 릴레이를 하나만 활성화하거나 집합체 단위로 나눠 맡긴다.
- 발행된 행은 지운다. 남겨 두면 outbox 테이블이 커지고 조회가 느려진다.
- `event_id`는 outbox 행을 만들 때 정하고, 소비자의 처리 기록 키로 그대로 쓴다.

Spring Kafka의 Kafka 트랜잭션(`spring.kafka.producer.transaction-id-prefix`)은 outbox를 대신하지 못한다. DB 트랜잭션과 Kafka 트랜잭션을 차례로 커밋하는 방식은 두 커밋 사이 장애에서 여전히 어긋난다.

## 10. 스키마 진화

이벤트는 서비스 사이의 공개 계약이다. 생산자와 소비자는 따로 배포되므로, 한동안 옛 형식과 새 형식이 섞여 흐른다.

- 필드 추가는 선택 필드로만 한다. 이름 변경과 삭제는 새 이벤트 타입이나 새 버전 필드로 한다.
- 소비자는 모르는 필드를 무시한다(tolerant reader). Jackson이면 알 수 없는 속성에 실패하지 않도록 설정을 확인한다.
- Spring Kafka의 JSON 직렬화기는 기본으로 프로듀서 클래스 이름을 타입 헤더에 넣는다. 소비자가 이 헤더로 역직렬화하면 프로듀서의 패키지 이동이 소비자 장애가 된다. 소비자는 고정 타입으로 역직렬화한다.
- 스키마 레지스트리(Avro, Protobuf, JSON Schema)를 쓰면 호환성 규칙을 브로커 앞에서 강제할 수 있다. 쓰지 않는다면 계약 테스트로 대신한다.
- DLT에 쌓인 옛 형식 이벤트를 몇 주 뒤 재처리할 수 있으므로, 소비자는 보관 기간 안의 모든 형식을 읽을 수 있어야 한다.

## 11. 기본값과 버전 차이

| 항목 | 값 | 출처 |
| --- | --- | --- |
| `acks`, `enable.idempotence` | Kafka 3.0부터 `all`, `true`(2.8은 `1`, `false`) | [Kafka 3.0 프로듀서 설정](https://kafka.apache.org/30/generated/producer_config.html), [Kafka 2.8](https://kafka.apache.org/28/generated/producer_config.html) |
| `max.in.flight.requests.per.connection`, `delivery.timeout.ms` | 5, 120000ms | [Kafka 3.9 프로듀서 설정](https://kafka.apache.org/39/generated/producer_config.html) |
| `max.poll.records`, `max.poll.interval.ms` | 500, 300000ms | [Kafka 3.9 컨슈머 설정](https://kafka.apache.org/39/generated/consumer_config.html) |
| AckMode | `BATCH` | [Spring Kafka 컨테이너 문서](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages/message-listener-container.html) |
| `enable.auto.commit` | Spring Kafka 2.3부터 프레임워크가 `false`로 설정 | 같은 문서 |
| `DefaultErrorHandler` 백오프 | `FixedBackOff(0L, 9)` | [Spring Kafka 오류 처리](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html) |
| DLT 이름 | Spring Kafka 3.2까지 `.DLT`, 3.3부터 `-dlt` | `DeadLetterPublishingRecoverer` 소스(3.2.x, 3.3.x 브랜치) |
| `@RetryableTopic` | 3회, 고정 1000ms, `numPartitions` 1 | [Spring Kafka 재시도 토픽](https://docs.spring.io/spring-kafka/reference/3.3/retrytopic/features.html), `RetryableTopic` 소스 |
| `shutdownTimeout` | 10000ms | `ContainerProperties` 소스 |
| `spring.kafka.listener.immediate-stop` | `false` | [Boot 3.5 속성 목록](https://docs.spring.io/spring-boot/3.5.0/appendix/application-properties/index.html) |
| Boot와 Spring Kafka | Boot 3.3: 3.2, Boot 3.4와 3.5: 3.3, Boot 4.0: 4.0 | Boot 의존성 버전 문서 |
| Spring AMQP 거절 메시지 | `defaultRequeueRejected` 기본 `true` | [Spring AMQP 컨테이너 속성](https://docs.spring.io/spring-amqp/reference/amqp/containerAttributes.html) |

## 12. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 전달 보장 | 최소 한 번 + 멱등 소비자 | Kafka 트랜잭션이면 DB 처리까지 정확히 한 번이라고 믿는다 |
| 프로듀서 내구성 | `acks=all`, 멱등성 명시, 토픽 `min.insync.replicas` 2 이상(예) | `acks=all`인데 `min.insync.replicas=1` |
| 발행 실패 처리 | `send()` 결과 확인 | 비동기 결과를 버려 발행 실패를 모른다 |
| DB와 이벤트 정합성 | outbox(폴링 또는 CDC) | 커밋 후 전송으로 충분하다고 보고 Pod 종료 때 이벤트를 잃는다 |
| 멱등성 | 프로듀서가 정한 `event_id`, 업무 변경과 같은 트랜잭션에 처리 기록 | 오프셋을 키로 쓰거나 기록을 별도 트랜잭션에 쓴다 |
| 커밋 단위 | `max-poll-records` × 처리 시간 < `max.poll.interval.ms` | 느린 리스너가 리밸런스를 반복한다 |
| 오류 처리 | 백오프 + DLT, 치명 예외는 즉시 DLT | 기본값으로 10번 재시도 뒤 로그만 남기고 유실 |
| DLT 소유 | 토픽별 담당 팀, 알림 기준, 보관 기간, 재처리 도구와 절차 | DLT는 있는데 아무도 보지 않는다 |
| 재처리(replay) | 원래 토픽으로 재발행, 소비자 멱등성 전제, 순서 영향 검토 | 재처리로 이미 처리된 이벤트가 다시 적용된다 |
| 순서 | 키 = 집합체 ID, 순서 민감 이벤트는 블로킹 재시도 | `@RetryableTopic`으로 상태 전이 이벤트 순서가 뒤집힌다 |
| 파티션 수 | 목표 병렬성 기준으로 처음부터 넉넉히 | 운영 중 파티션 증설로 키 매핑이 바뀐다 |
| 종료 | `shutdownTimeout`, `immediate-stop`, grace 예산 | 남은 묶음 처리 중 DataSource가 닫힌다 |
| 스키마 | 추가만 허용, 소비자는 모르는 필드 무시 | 타입 헤더에 묶여 패키지 이동이 장애가 된다 |
| 버전 업그레이드 | DLT 이름, 기본값 변경 확인 | Boot 3.4 업그레이드 뒤 DLT가 새 토픽으로 간다 |

## 13. 확인 방법

- 소비 지연: `kafka-consumer-groups.sh --describe --group point`로 파티션별 lag을 보거나, Micrometer Kafka 지표의 `records-lag-max` 계열을 대시보드에 둔다. lag이 특정 파티션에만 쌓이면 키 쏠림이나 그 파티션의 블로킹 재시도를 의심한다.
- 리밸런스: 컨테이너 로그의 partitions assigned, revoked 메시지 빈도를 배포 시점과 비교한다. 배포가 없는데 잦으면 `max.poll.interval.ms` 초과다.
- 프로듀서: 기동 로그에 출력되는 `ProducerConfig values`에서 `acks`, `enable.idempotence` 실제 값을 확인한다.
- DLT: DLT별 유입 건수 지표와 알림을 둔다. DLT 레코드 헤더(`kafka_dlt-exception-fqcn`, `kafka_dlt-exception-message` 등)로 원인을 분류한다.
- 중복 처리: 처리 중 Pod를 강제 종료하는 시험을 하고, 처리 기록 테이블이 중복을 걸러냈는지 업무 데이터로 확인한다.
- outbox: 미발행 행 수와 가장 오래된 미발행 행의 나이를 지표로 둔다. 이 값이 늘면 릴레이 장애다.
- 종료: 롤링 배포 중 `DataSource` 종료 뒤 리스너 오류 로그가 없는지 본다. 계층별 시험 방법은 [14. 테스트 전략](/docs/tech/spring-boot-for-architects/14-testing-strategy/)에서 다룬다.

다음 글: [12. 관측성](/docs/tech/spring-boot-for-architects/12-observability/)
