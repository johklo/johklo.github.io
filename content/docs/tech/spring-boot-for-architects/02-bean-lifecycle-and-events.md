---
title: "02. 빈 수명 주기와 이벤트"
description: "빈이 만들어지고 초기화되고 소멸되는 순서, SmartLifecycle과 가용성 상태, 애플리케이션 이벤트가 기동과 종료 장애에 주는 영향"
date: 2026-12-09T09:30:00+09:00
weight: 20
tags: ["spring-boot-for-architects", "spring-boot", "spring", "lifecycle", "events", "graceful-shutdown"]
math: false
draft: false
---

주문 API를 배포할 때마다 몇 건씩 `HikariDataSource (HikariPool-1) has been closed.` 오류가 로그에 남는다. HTTP 요청은 graceful shutdown으로 모두 끝났는데, 오류를 낸 스레드는 `OrderEventPublisher`가 직접 만든 재전송 스레드였다. 이 스레드는 Spring이 모르는 작업이라 종료 단계에서 아무도 기다려 주지 않았고, 컨테이너가 DataSource를 닫은 뒤에도 DB를 읽으려 했다. 같은 일을 막으려면 빈이 언제 만들어지고, 언제 시작하고, 어떤 순서로 멈추고 소멸되는지 알아야 한다.

## 1. 컨텍스트 refresh 단계

[01. IoC 컨테이너와 의존성 주입](/docs/tech/spring-boot-for-architects/01-ioc-container-and-di/)에서 본 컨테이너는 `refresh()` 한 번으로 준비된다. 아키텍트에게 필요한 수준으로 나누면 다음과 같다.

```text
SpringApplication.run()
  ├─ Environment 준비 (설정 파일, 환경 변수, 프로필)
  ├─ ApplicationContext 생성, 빈 정의 로딩
  ├─ refresh()
  │    ├─ BeanFactoryPostProcessor 실행     빈 정의 수정 (예: 설정 자리표시자 해석)
  │    ├─ BeanPostProcessor 등록           이후 만들어지는 모든 빈에 적용
  │    ├─ 내장 웹서버 생성 (아직 요청을 받지 않음)
  │    ├─ 싱글턴 빈 생성과 초기화            2장
  │    ├─ SmartLifecycle start (phase 낮은 순)  웹서버 시작, 메시지 리스너 시작
  │    └─ ContextRefreshedEvent
  ├─ ApplicationStartedEvent, LivenessState.CORRECT
  ├─ ApplicationRunner, CommandLineRunner 실행
  └─ ApplicationReadyEvent, ReadinessState.ACCEPTING_TRAFFIC
```

싱글턴 생성 중 예외가 나면 refresh가 실패하고, 이미 만든 빈을 소멸시킨 뒤 프로세스가 끝난다. 설정 오류를 기동 시점에 드러내려면 무거운 검증(필수 설정 값, 외부 엔드포인트 형식)을 빈 초기화 단계에 둔다.

## 2. 빈 하나가 만들어지는 순서

`OrderEventPublisher` 빈 하나를 기준으로 컨테이너가 하는 일이다.

```text
1. 인스턴스 생성        생성자 호출, 생성자 주입
2. 의존성 주입          세터, 필드 주입
3. Aware 콜백          BeanNameAware, BeanFactoryAware, ApplicationContextAware 등
4. BeanPostProcessor   postProcessBeforeInitialization
5. 초기화 콜백          @PostConstruct  →  InitializingBean.afterPropertiesSet()  →  init-method
6. BeanPostProcessor   postProcessAfterInitialization (AOP 프록시가 여기서 만들어진다)
7. 사용 가능
```

| 단계 | 할 일 | 하지 말 일 |
| --- | --- | --- |
| 생성자 | 의존 객체 받기, 불변 필드 설정 | 외부 호출, 스레드 시작 |
| `@PostConstruct` | 설정 값 검증, 메모리 안의 초기 구조 만들기 | 오래 걸리는 외부 호출, 백그라운드 스레드 시작. 이 시점에는 프록시가 아직 없어 자기 객체의 `@Transactional` 메서드를 불러도 트랜잭션이 걸리지 않는다 |
| `SmartLifecycle.start()` | 스레드 시작, 소비 시작, 연결 열기 | 실패를 삼키기. 시작 실패는 기동 실패로 드러나야 한다 |
| `ApplicationReadyEvent` 리스너 | 캐시 예열처럼 트래픽 받기 전 마무리 | 리스너 안에서 몇 분 걸리는 작업. readiness가 그만큼 늦어진다 |

6단계에서 프록시가 생긴다는 점은 [03. AOP와 프록시](/docs/tech/spring-boot-for-architects/03-aop-and-proxies/)의 전제다. 다른 빈이 주입받는 것은 원본이 아니라 프록시다.

공식 문서는 초기화 콜백 세 가지가 함께 있으면 `@PostConstruct`, `afterPropertiesSet()`, init-method 순으로 부른다고 적는다. 애플리케이션 코드는 `@PostConstruct` 하나만 쓰고, `InitializingBean`은 프레임워크 코드에 남겨 두는 편이 읽기 쉽다.

## 3. SmartLifecycle의 시작과 정지

초기화 콜백은 "객체를 쓸 수 있게 만드는 일"이고, `SmartLifecycle`은 "일을 시작하고 멈추는 일"이다. 메시지 리스너, 스케줄러, 내장 웹서버가 이 계약으로 움직인다.

```java
@Component
class OutboxRelay implements SmartLifecycle {
    private final ExecutorService executor = Executors.newSingleThreadExecutor();
    private volatile boolean running;

    @Override public void start() {
        running = true;
        executor.submit(this::relayLoop);
    }

    @Override public void stop(Runnable callback) {
        running = false;
        executor.shutdown();
        CompletableFuture.runAsync(() -> {
            awaitQuietly(executor, Duration.ofSeconds(20));
            callback.run();
        });
    }

    @Override public void stop() { stop(() -> {}); }
    @Override public boolean isRunning() { return running; }
    @Override public int getPhase() { return SmartLifecycle.DEFAULT_PHASE; }
}
```

| 규칙 | 내용 | 근거 |
| --- | --- | --- |
| 시작 순서 | phase 낮은 값부터 높은 값 순으로 `start()` | `SmartLifecycle.getPhase()` Javadoc |
| 정지 순서 | 시작의 역순. phase 높은 값부터 `stop()` | 같은 Javadoc |
| 기본 phase | `SmartLifecycle.DEFAULT_PHASE` = `Integer.MAX_VALUE` | 가장 늦게 시작하고 가장 먼저 멈춘다 |
| phase별 대기 상한 | 같은 phase의 `stop(Runnable)` 콜백을 phase마다 따로 기다린다 | `DefaultLifecycleProcessor` |
| 상한 값 | Spring Boot: `spring.lifecycle.timeout-per-shutdown-phase` 기본 30s | Spring Framework 자체 기본은 6.2부터 10초이고 Boot가 덮어쓴다 |

정지 순서 때문에 의존 방향과 phase를 맞춰야 한다. B가 A가 시작된 상태를 전제로 한다면 B의 phase를 A보다 높게 둔다. 그러면 B가 A보다 늦게 시작하고 먼저 멈춘다. 위 `OutboxRelay`는 기본 phase라 웹서버보다 먼저 멈춘다. 마지막 HTTP 요청이 outbox에 쓴 행까지 보내야 한다면 phase를 웹서버 graceful shutdown phase보다 낮춰 더 늦게 멈추게 한다.

같은 phase의 대기는 병렬이고, phase마다 상한이 따로 걸린다. 그래서 전체 종료 시간은 상한 하나가 아니라 실제로 쓰인 phase 시간의 합이다. Spring Boot가 쓰는 phase 값(웹서버, Kafka, RabbitMQ, 실행기)과 Kubernetes 종료 시간 예산은 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)에 정리했다.

## 4. ContextRefreshedEvent와 ApplicationReadyEvent

| 이벤트 | 발행 시점 | 쓰임 |
| --- | --- | --- |
| `ContextRefreshedEvent` | refresh 완료. 싱글턴 생성과 lifecycle start가 끝난 뒤 | Spring Framework 이벤트. 컨텍스트가 여럿이거나 다시 refresh되면 여러 번 올 수 있다 |
| `ApplicationStartedEvent` | refresh 후, runner 실행 전 | 직후 `LivenessState.CORRECT` |
| `ApplicationReadyEvent` | runner 실행 후 | 직후 `ReadinessState.ACCEPTING_TRAFFIC`. "트래픽 받기 전 마지막 작업"을 둘 곳 |
| `ApplicationFailedEvent` | 기동 실패 | 실패 알림 |

refresh 단계에서 웹서버는 이미 포트를 열었다. 그러나 readiness는 `ApplicationReadyEvent` 뒤에야 `ACCEPTING_TRAFFIC`이 되므로, readiness 프로브를 쓰면 runner가 끝나기 전에는 Kubernetes가 트래픽을 보내지 않는다. 기동 직후 실행할 작업은 `ContextRefreshedEvent`가 아니라 `ApplicationReadyEvent`나 runner에 둔다.

## 5. 애플리케이션 가용성 상태

Spring Boot는 `ApplicationAvailability`로 두 상태를 관리한다.

| 상태 | 값 | 의미 | 연결되는 프로브 |
| --- | --- | --- | --- |
| `LivenessState` | `CORRECT`, `BROKEN` | 내부 상태가 망가져 재시작이 필요한지 | `/actuator/health/liveness` |
| `ReadinessState` | `ACCEPTING_TRAFFIC`, `REFUSING_TRAFFIC` | 지금 트래픽을 받을 수 있는지 | `/actuator/health/readiness` |

상태는 `AvailabilityChangeEvent`로 바뀐다. 기동 때는 위 4장 순서로, 종료 때는 웹 애플리케이션 컨텍스트가 닫히기 시작하면서 readiness를 `REFUSING_TRAFFIC`으로 바꾼다. 애플리케이션이 직접 상태를 바꿀 수도 있다.

```java
@Component
class BrokerConnectionWatcher {
    private final ApplicationEventPublisher publisher;

    BrokerConnectionWatcher(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    void onLocalStateCorrupted() {
        AvailabilityChangeEvent.publish(publisher, this, LivenessState.BROKEN);
    }
}
```

liveness를 `BROKEN`으로 바꾸는 조건은 재시작으로 회복되는 내부 고장(예: 복구 불가능한 로컬 상태)으로 한정한다. Spring Boot 문서도 liveness를 외부 검사에 기대지 말라고 적는다. 메시지 브로커나 DB가 끊겼다고 liveness를 깨면 모든 Pod가 동시에 재시작된다. 프로브 구성은 [13. Kubernetes에서 실행하기](/docs/tech/spring-boot-for-architects/13-running-on-kubernetes/)에서 다룬다.

## 6. 종료 순서

SIGTERM을 받은 뒤의 흐름이다.

```text
SIGTERM
  └─ JVM shutdown hook (spring.main.register-shutdown-hook=true)
      └─ ApplicationContext.close()
          ├─ ReadinessState.REFUSING_TRAFFIC (웹 컨텍스트)
          ├─ ContextClosedEvent 발행
          ├─ Lifecycle stop: phase 높은 순, phase마다 timeout-per-shutdown-phase
          │     메시지 리스너, 웹서버 graceful shutdown, 실행기 ...
          └─ 싱글턴 소멸: 의존하는 빈 먼저, 의존 대상 나중
                @PreDestroy  →  DisposableBean.destroy()  →  destroy-method
                ...
                HikariDataSource.close()
```

소멸 콜백 순서는 초기화와 같은 모양이다. `@PreDestroy`, `DisposableBean.destroy()`, 지정한 destroy-method 순이다. `@Bean`으로 만든 객체는 destroy-method를 지정하지 않아도 public 무인자 `close()`나 `shutdown()`이 있으면 컨테이너가 소멸 메서드로 추론해 등록한다. Spring Boot가 만드는 `HikariDataSource`가 이 방식으로 닫힌다.

소멸은 의존 관계의 역순이다. `OrderRepository`가 DataSource에 의존하면 `OrderRepository` 쪽이 먼저 소멸되고 DataSource가 나중에 닫힌다. 이 순서 덕분에 정상적인 빈은 자기 `@PreDestroy`에서 DB를 쓸 수 있다. 반대로 컨테이너가 의존 관계를 모르는 코드는 보호받지 못한다.

| 상황 | 결과 |
| --- | --- |
| 빈이 직접 만든 `Thread`, `ExecutorService`가 DB를 쓰고, 빈의 소멸 콜백이 이 스레드를 기다리지 않음 | 스레드가 계속 돌다가 DataSource가 닫힌 뒤 `has been closed` 오류 |
| `@Async` 작업이 웹서버 phase보다 오래 걸림 | 실행기 종료 설정에 따라 interrupt되거나 DataSource 소멸 시 연결이 끊김 |
| 정적 필드로 잡아 둔 `DataSource`를 다른 스레드가 사용 | 컨테이너가 의존 관계를 모르므로 순서 보장 없음 |
| `@PreDestroy`에서 외부 API를 길게 호출 | 소멸 단계에는 phase 상한이 없다. Kubernetes grace 시간을 넘기면 SIGKILL |

도입부의 재전송 스레드는 첫 줄에 해당한다. 해결은 두 가지 중 하나다. 스레드를 `SmartLifecycle`로 감싸 stop 단계에서 멈추고 기다리게 하거나, Spring이 관리하는 실행기(`ThreadPoolTaskExecutor`)에 작업을 넘겨 종료 대기 설정을 적용받게 한다. DataSource가 닫힐 때 사용 중 연결이 어떻게 끊기는지와 실행기 종료 설정은 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/) 3장에 정리했다.

## 7. 애플리케이션 이벤트

빈 사이의 직접 호출을 이벤트로 바꾸면 [01편](/docs/tech/spring-boot-for-architects/01-ioc-container-and-di/)의 순환 의존을 끊을 수 있다. 주문이 생성되면 `OrderService`가 이벤트를 발행하고, 알림, 포인트 적립, 브로커 발행은 각자 리스너로 받는다.

```java
public record OrderPlaced(long orderId) {}

@Service
public class OrderService {
    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher events;
    // 생성자 생략

    @Transactional
    public Order place(PlaceOrder cmd) {
        Order order = orderRepository.save(Order.from(cmd));
        events.publishEvent(new OrderPlaced(order.id()));
        return order;
    }
}
```

```java
@Component
class OrderPlacedHandlers {

    @EventListener
    void audit(OrderPlaced e) { ... }               // 발행 스레드, 같은 트랜잭션 안

    @TransactionalEventListener                     // 기본 phase: AFTER_COMMIT
    void publishToBroker(OrderPlaced e) { ... }     // 커밋이 끝난 뒤 실행
}
```

| 리스너 | 실행 시점 | 실패 영향 |
| --- | --- | --- |
| `@EventListener` | `publishEvent()` 호출 안에서 동기 실행 | 리스너 예외가 발행자에게 전파되어 트랜잭션이 롤백될 수 있다. 리스너가 느리면 요청이 느려진다 |
| `@EventListener` + `@Async` | 별도 스레드 | 발행자와 트랜잭션, 예외가 분리된다. 실행기 크기와 종료 설정이 필요하다 |
| `@TransactionalEventListener(phase = AFTER_COMMIT)` | 커밋 후. 기본 phase | 커밋 후라 리스너 실패가 주문을 되돌리지 않는다. 트랜잭션이 없으면 기본으로 실행되지 않는다(`fallbackExecution`) |
| `BEFORE_COMMIT` | 커밋 직전 | 리스너 실패가 커밋을 막는다 |
| `AFTER_ROLLBACK`, `AFTER_COMPLETION` | 롤백 후, 완료 후 | 보상, 정리 작업 |

기본은 동기다. 공식 문서도 `publishEvent()`는 모든 리스너가 끝날 때까지 막힌다고 적는다. 이벤트를 쓴다고 비동기나 장애 격리가 생기지 않는다.

`AFTER_COMMIT` 리스너에서 DB를 쓰면 원래 트랜잭션 자원에 참여하지만 그 변경은 커밋되지 않는다(`TransactionalEventListener` Javadoc 경고). 리스너에서 DB에 써야 하면 `@Transactional(propagation = REQUIRES_NEW)`로 새 트랜잭션을 연다. 또 애플리케이션 이벤트는 JVM 메모리 안에만 있다. 커밋 직후 Pod가 SIGKILL되면 `publishToBroker`는 실행되지 않고 이벤트는 사라진다. 브로커 발행을 보장해야 하면 outbox 테이블에 같은 트랜잭션으로 기록한다([11. 메시징](/docs/tech/spring-boot-for-architects/11-messaging/)). 트랜잭션 경계 자체는 [09. 트랜잭션과 JPA](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/)에서 다룬다.

## 8. 기본값과 버전 차이

| 항목 | 기본값 | 출처 |
| --- | --- | --- |
| `spring.lifecycle.timeout-per-shutdown-phase` | `30s` | Spring Boot 애플리케이션 속성 |
| `DefaultLifecycleProcessor` phase별 상한(Framework 단독) | 10초(6.2부터) | `DefaultLifecycleProcessor` Javadoc. 참조 문서 본문에는 30초로 남아 있다 |
| `SmartLifecycle.DEFAULT_PHASE` | `Integer.MAX_VALUE` | `SmartLifecycle` Javadoc |
| `spring.main.register-shutdown-hook` | `true` | Spring Boot 애플리케이션 속성 |
| `@TransactionalEventListener` phase | `AFTER_COMMIT` | Spring Framework 참조 문서 |
| `@EventListener` 실행 | 동기 | Spring Framework 참조 문서 |
| `@Bean` destroy-method 추론 | public 무인자 `close`, `shutdown` | `@Bean` Javadoc |

## 9. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 백그라운드 작업 위치 | `SmartLifecycle`이나 Spring 관리 실행기 안 | 빈 생성자나 `@PostConstruct`에서 `new Thread()`를 시작하고 멈추지 않는다 |
| 기동 작업 위치 | 검증은 `@PostConstruct`, 예열은 `ApplicationReadyEvent`나 runner | `ContextRefreshedEvent`에 두어 여러 번 실행되거나 readiness 전후가 섞인다 |
| `SmartLifecycle` phase | 의존 대상보다 높은 phase. 웹 요청 뒤에도 일해야 하면 웹서버보다 낮은 phase | phase 미지정으로 웹서버보다 먼저 멈춘다 |
| 종료 시간 | 사용하는 phase 상한의 합과 소멸 단계 시간이 Kubernetes grace 안 | `timeout-per-shutdown-phase` 하나만 보고 grace를 정한다 |
| liveness 조건 | 재시작으로 회복되는 내부 고장만 | 외부 의존성 장애로 liveness를 깬다 |
| 이벤트 동기성 | 기본 동기임을 전제로 설계 | 이벤트를 쓰면 비동기라고 가정한다 |
| 커밋 후 처리 | `AFTER_COMMIT`, 유실 불가면 outbox | `@EventListener`로 커밋 전에 브로커로 보내 롤백된 주문이 발행된다 |

## 10. 확인 방법

- 기동 로그에서 `Started OrderApplication in ... seconds`와 readiness 전환 시점을 비교한다. `/actuator/health/readiness`가 `UP`이 되는 시점이 runner 뒤인지 본다.
- `/actuator/startup`(`BufferingApplicationStartup` 등록 필요)으로 빈별 생성 시간을 본다. 기동이 느린 원인이 특정 빈 초기화인지 가린다.
- 종료 로그에서 `Commencing graceful shutdown`, `Graceful shutdown complete`, HikariCP `Shutdown initiated...`, `Shutdown completed.`의 순서와 시간 간격을 확인한다. `has been closed`가 그 뒤에 찍히면 Spring이 모르는 작업이 남아 있다는 뜻이다.
- `org.springframework.context.support.DefaultLifecycleProcessor` 로거를 DEBUG로 올려 phase별 시작, 정지 순서를 본다.
- 테스트에서 `ConfigurableApplicationContext.close()`를 호출하고, 백그라운드 스레드가 모두 끝났는지 스레드 덤프로 확인한다.
- `@TransactionalEventListener` 리스너는 커밋, 롤백 두 경우를 통합 테스트로 확인한다.

다음 글: [03. AOP와 프록시](/docs/tech/spring-boot-for-architects/03-aop-and-proxies/)
