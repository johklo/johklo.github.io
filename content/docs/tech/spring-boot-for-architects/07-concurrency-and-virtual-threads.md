---
title: "07. 동시성과 가상 스레드"
description: "Spring Boot 애플리케이션 안의 스레드 풀 종류와 기본값, @Async와 @Scheduled의 동작, 가상 스레드를 켰을 때 바뀌는 상한을 아키텍트 관점에서 정리"
date: 2026-12-09T09:30:00+09:00
weight: 70
tags: ["spring-boot-for-architects", "spring-boot", "concurrency", "virtual-threads", "async", "scheduling"]
math: false
draft: false
---

주문 API는 주문을 저장한 뒤 `@Async`로 알림 메일을 보낸다. 평소에는 문제가 없다가 메일 서버가 느려진 날, Pod 메모리가 계속 오르더니 OOMKilled로 재시작됐다. 같은 날 새벽에는 미결제 주문을 정리하는 `@Scheduled` 작업이 Pod 3개에서 동시에 돌아 같은 주문을 세 번 취소하려 했다. 두 문제 모두 코드 버그가 아니라 Spring Boot가 기본으로 만드는 스레드 풀의 크기, 큐, 실행 위치를 모른 채 운영한 결과다. 가상 스레드를 켜면 이 그림이 다시 바뀐다.

## 1. 한 Pod 안의 스레드 풀

[06. 웹 계층과 내장 웹서버](/docs/tech/spring-boot-for-architects/06-web-mvc-and-embedded-server/)에서 요청 하나가 Tomcat 작업자 스레드에서 처리되는 경로를 봤다. 주문 API 한 Pod 안에는 그 외에도 여러 풀이 있고, 각 풀은 따로 포화된다.

```text
                     ┌─────────────── 주문 API Pod ────────────────┐
HTTP 요청 ─▶ Tomcat 작업자 (http-nio-*)                                │
              │  OrderService                                       │
              ├─▶ HikariCP 커넥션 풀 ─────────────────────────▶ 주문 DB
              ├─▶ HTTP 클라이언트 커넥션 풀 (PaymentClient) ──▶ 결제 서비스
              └─▶ @Async ─▶ applicationTaskExecutor (task-*) ─▶ 메일, 이벤트
@Scheduled ─▶ taskScheduler (scheduling-*) ─▶ 미결제 주문 정리
CompletableFuture.supplyAsync() ─▶ ForkJoinPool.commonPool
                     └─────────────────────────────────────────────┘
```

| 풀 | 만드는 곳 | 크기를 정하는 설정 | 포화될 때 증상 |
| --- | --- | --- | --- |
| Tomcat 작업자 | 내장 웹서버 | `server.tomcat.threads.max` | 요청이 accept 대기열에서 기다리고 응답 지연이 커진다 |
| `applicationTaskExecutor` | Boot 자동 구성 | `spring.task.execution.pool.*` | 큐에 작업이 쌓이고 메모리가 오른다 |
| `taskScheduler` | Boot 자동 구성(`@EnableScheduling`일 때) | `spring.task.scheduling.pool.size` | 예정 시각에 작업이 시작되지 않는다 |
| HikariCP | Boot 자동 구성 | `spring.datasource.hikari.maximum-pool-size` | `connection-timeout` 뒤 `SQLTransientConnectionException` |
| HTTP 클라이언트 커넥션 풀 | 사용하는 클라이언트 라이브러리 | 라이브러리별 설정 | 연결 획득 대기, 클라이언트 타임아웃 |
| `ForkJoinPool.commonPool()` | JVM | CPU 수에 맞춰 JVM이 정한다 | 병렬 스트림, 비동기 작업 전체가 느려진다 |

스레드 덤프에서 스레드 이름 접두사(`http-nio-`, `task-`, `scheduling-`, `ForkJoinPool.commonPool-worker-`)로 어느 풀이 막혔는지 구분한다. 커넥션 풀은 [08. DataSource와 HikariCP](/docs/tech/spring-boot-for-architects/08-datasource-and-hikaricp/)에서, HTTP 클라이언트 풀은 [10. 외부 호출과 복원력](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/)에서 다룬다.

## 2. 자동 구성 TaskExecutor

컨텍스트에 `Executor` 빈이 없으면 Boot가 `applicationTaskExecutor`라는 이름의 `AsyncTaskExecutor`를 만든다. 가상 스레드를 켜지 않았으면 `ThreadPoolTaskExecutor`, 켰으면 가상 스레드를 쓰는 `SimpleAsyncTaskExecutor`다. 이 빈은 `@Async`뿐 아니라 Spring MVC 비동기 요청 처리, JPA 부트스트랩 등에도 쓰인다([Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)).

`ThreadPoolTaskExecutor`의 기본값에는 함정이 있다. 코어 스레드는 8개이고 큐 용량은 제한이 없다. JDK `ThreadPoolExecutor`는 큐가 가득 찰 때만 코어 수를 넘어 스레드를 늘리므로, 큐가 무제한이면 `max-size`는 의미가 없고 스레드는 8개에서 멈춘다. 처리 속도보다 작업이 빨리 들어오면 큐가 끝없이 길어진다. 도입부의 메일 서버 장애가 이 경우다. 8개 스레드가 느린 메일 서버를 기다리는 동안 알림 작업이 힙에 쌓였다.

```yaml
spring:
  task:
    execution:
      thread-name-prefix: "task-"
      pool:
        core-size: 8
        max-size: 16
        queue-capacity: 200        # 예: 제한을 둔다
        keep-alive: 60s
      shutdown:
        await-termination: true
        await-termination-period: 10s
```

큐를 제한하면 큐와 최대 스레드가 모두 찼을 때 작업이 거부된다. 기본 거부 정책은 JDK의 abort 정책이고, Spring은 이를 `TaskRejectedException`으로 던진다. 거부를 오류로 볼지, 호출 스레드에서 직접 실행할지(`CallerRunsPolicy`), 버릴지는 작업의 성격으로 정한다. 알림처럼 유실돼도 되는 작업과 주문 이벤트처럼 유실되면 안 되는 작업을 같은 풀에 두면 이 판단을 할 수 없다.

### 용도별 Executor 분리

한 풀을 모든 비동기 작업이 공유하면 느린 의존성 하나가 다른 작업까지 막는다. 의존성별로 풀을 나누는 것이 벌크헤드다.

```java
@Configuration(proxyBeanMethods = false)
class AsyncConfig {

    @Bean(defaultCandidate = false)
    ThreadPoolTaskExecutor notificationExecutor(ThreadPoolTaskExecutorBuilder builder) {
        return builder.threadNamePrefix("notify-")
                .corePoolSize(4).maxPoolSize(4).queueCapacity(100)
                .build();
    }
}

@Service
class OrderNotificationService {

    @Async("notificationExecutor")
    public CompletableFuture<Void> sendOrderConfirmed(long orderId) {
        // 메일 발송
        return CompletableFuture.completedFuture(null);
    }
}
```

`ThreadPoolTaskExecutorBuilder`는 Boot가 제공하는 빌더라서 `spring.task.execution.*`의 기본값과 `TaskDecorator` 빈을 그대로 이어받는다. `Executor` 빈을 직접 등록하면 Boot의 자동 구성 executor는 만들어지지 않는다. 위 예처럼 `@Bean(defaultCandidate = false)`(Spring Framework 6.2, Boot 3.4 이상)로 등록하면 자동 구성 executor를 유지한 채 이름으로만 골라 쓸 수 있다. 그렇지 않으면 MVC 비동기 처리와 다른 `@Async`가 어느 풀을 쓰는지 다시 확인해야 한다.

## 3. @Async 반환 타입과 예외

`@Async`는 프록시로 동작한다. 같은 클래스 안에서 호출하면 비동기로 실행되지 않고 호출 스레드에서 그대로 돈다. 원리는 [03. AOP와 프록시](/docs/tech/spring-boot-for-architects/03-aop-and-proxies/)에서 다뤘다.

| 반환 타입 | 예외 전달 | 호출자가 할 일 |
| --- | --- | --- |
| `void` | 호출자에게 전달되지 않는다. `AsyncUncaughtExceptionHandler`로 가고, 기본 동작은 로그만 남긴다 | 실패를 알아야 하는 작업이면 `void`를 쓰지 않는다 |
| `CompletableFuture<T>` | 결과 future가 예외로 완료된다 | `exceptionally`, `whenComplete`로 처리하거나 `join` 시점에 받는다 |
| `Future<T>` | `get()` 호출 때 `ExecutionException`으로 받는다 | `get(timeout)`으로 기다리는 시간을 제한한다 |

`void` `@Async`에서 난 예외는 로그 한 줄로 끝난다. 주문 확정 이벤트 발행처럼 실패 시 재처리가 필요한 작업이라면 `@Async`보다 outbox나 메시지 브로커가 맞다. 이 내용은 [11. 메시징](/docs/tech/spring-boot-for-architects/11-messaging/)에서 다룬다.

`@Async` 메서드는 호출한 요청의 트랜잭션 밖에서 실행된다. 호출 시점에 커밋되지 않은 데이터를 읽으면 못 찾을 수 있다. 커밋 뒤에 실행해야 하면 `@TransactionalEventListener`를 쓴다([09. 트랜잭션과 JPA](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/)).

## 4. @Scheduled 단일 스레드와 다중 Pod

`@EnableScheduling`을 쓰면 Boot가 `ThreadPoolTaskScheduler`를 만든다. 기본 스레드 수는 1이다. 모든 `@Scheduled` 메서드가 이 스레드 하나를 나눠 쓰므로, 한 작업이 오래 걸리면 다른 작업은 예정 시각을 놓친다.

| 상황 | 동작 |
| --- | --- |
| 같은 작업의 실행 시간이 `fixedRate` 주기보다 김 | 다음 실행이 늦게 시작한다. 같은 작업이 겹쳐 돌지는 않는다(JDK `ScheduledExecutorService` 의미) |
| 서로 다른 두 작업, 스레드 1개 | 앞 작업이 끝날 때까지 뒤 작업이 기다린다 |
| `spring.task.scheduling.pool.size` 증가 | 서로 다른 작업이 병렬로 돈다 |
| 가상 스레드 사용(`SimpleAsyncTaskScheduler`) | 실행마다 새 스레드를 만들고 완료를 추적하지 않는다. `fixedDelay`만 단일 스레드로 실행한다 |

마지막 줄은 [SimpleAsyncTaskScheduler Javadoc](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/concurrent/SimpleAsyncTaskScheduler.html)에 있는 내용이다. 플랫폼 스레드에서 겹치지 않던 `fixedRate` 작업이 가상 스레드로 바꾼 뒤 겹칠 수 있으므로, 작업 자체가 겹침을 견디는지 확인한다.

### 다중 Pod 중복 실행

스케줄러는 JVM 안의 기능이다. 주문 API가 Pod 3개로 돌면 같은 `@Scheduled` 작업이 3번 실행된다. 막는 방법은 세 가지다.

| 방법 | 내용 | 고려 사항 |
| --- | --- | --- |
| 분산 잠금 | ShedLock 같은 라이브러리로 DB나 Redis에 잠금 행을 두고 한 Pod만 실행 | 잠금 유지 시간을 작업 최대 시간보다 길게 잡는다 |
| 리더 선출 | Kubernetes Lease나 Spring Integration의 리더 선출로 한 Pod만 스케줄러를 켠다 | 리더 교체 중 공백과 중복 구간을 허용할지 정한다 |
| 실행 위치 분리 | Kubernetes CronJob이나 별도 배치 Deployment(replica 1)로 옮긴다 | 배포 단위가 늘지만 API Pod 스케일과 무관해진다 |

어느 방법이든 작업 자체를 멱등하게 만든다. 미결제 주문 정리라면 `UPDATE orders SET status = 'CANCELLED' WHERE id = ? AND status = 'PENDING'`처럼 상태 조건을 걸어 두 번 실행돼도 결과가 같게 한다.

## 5. 컨텍스트 전파: ThreadLocal과 MDC

trace ID, 로그 MDC, 보안 컨텍스트, 트랜잭션은 `ThreadLocal`에 들어 있다. `@Async`로 다른 스레드에 넘어가면 이 값들이 사라진다. 비동기 작업 로그에 trace ID가 빠지는 이유다.

| 버전 | 방법 |
| --- | --- |
| Spring Framework 6.1 이상(Boot 3.2 이상) | `ContextPropagatingTaskDecorator`를 `TaskDecorator` 빈으로 등록한다. Boot 자동 구성 executor는 유일한 `TaskDecorator` 빈을 적용한다 |
| Boot 4.1 이상 | `spring.task.execution.propagate-context=true`(기본 `false`) |

```java
@Bean
TaskDecorator contextPropagatingTaskDecorator() {
    return new ContextPropagatingTaskDecorator();
}
```

`ContextPropagatingTaskDecorator`는 Micrometer Context Propagation 라이브러리로 등록된 컨텍스트(로그 MDC, Observation)를 복사한다. 트랜잭션과 영속성 컨텍스트는 전파 대상이 아니다. 비동기 작업은 항상 새 트랜잭션에서 시작한다고 보고 설계한다. 직접 만든 `ExecutorService`나 `CompletableFuture.supplyAsync()`에는 이 데코레이터가 적용되지 않는다.

## 6. CompletableFuture와 공용 풀

```java
// 피할 코드: executor 없이 블로킹 호출
CompletableFuture<PaymentStatus> status =
        CompletableFuture.supplyAsync(() -> paymentClient.getStatus(orderId));
```

executor를 주지 않은 `*Async` 메서드는 `ForkJoinPool.commonPool()`에서 실행된다([CompletableFuture Javadoc](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)). 공용 풀은 CPU 수에 맞춘 작은 풀이고 JVM 전체가 공유한다. 여기서 결제 서비스 같은 블로킹 호출을 하면 병렬 스트림을 포함한 다른 작업이 함께 멈춘다. CPU 한도가 작아 공용 풀의 병렬 수준이 2 미만이면 작업마다 새 스레드를 만든다. 블로킹 작업에는 항상 executor를 넘긴다.

```java
CompletableFuture.supplyAsync(() -> paymentClient.getStatus(orderId), paymentExecutor)
        .orTimeout(2, TimeUnit.SECONDS);
```

## 7. 가상 스레드

Java 21의 가상 스레드는 블로킹 I/O를 만나면 캐리어 스레드(플랫폼 스레드)에서 내려오고, I/O가 끝나면 다시 올라간다. 스레드를 수천, 수만 개 만들어도 메모리 부담이 작다. Boot는 `spring.threads.virtual.enabled=true`(기본 `false`, Boot 3.2 이상, Java 21 이상)로 켠다. Boot 3.5 문서는 Java 24 이상을 강하게 권장한다([SpringApplication, Virtual threads](https://docs.spring.io/spring-boot/3.5/reference/features/spring-application.html)).

### 켰을 때 바뀌는 것

| 구성 요소 | 가상 스레드 끔 | 가상 스레드 켬 |
| --- | --- | --- |
| Tomcat 요청 처리 | 플랫폼 스레드 풀, `server.tomcat.threads.max` 기본 200 | 요청마다 가상 스레드. `server.tomcat.threads.max`는 효과가 없다 |
| `applicationTaskExecutor` | `ThreadPoolTaskExecutor` | `SimpleAsyncTaskExecutor`. `spring.task.execution.pool.*`는 효과가 없다 |
| `taskScheduler` | `ThreadPoolTaskScheduler`, 스레드 1개 | `SimpleAsyncTaskScheduler`. 풀 관련 속성을 무시한다 |
| JVM 종료 | 플랫폼 스레드가 JVM을 유지 | 가상 스레드는 데몬 스레드다. 스케줄러만 있는 앱은 `spring.main.keep-alive=true`가 필요하다 |

### 상한이 옮겨 가는 곳

플랫폼 스레드일 때는 Tomcat 200개가 동시 처리의 상한이었다. 가상 스레드를 켜면 이 상한이 사라지고, 다음으로 좁은 자원이 상한이 된다. 주문 API에서는 HikariCP 커넥션 풀이다.

```text
가상 스레드 끔:  요청 ─▶ [Tomcat 200] ─▶ [Hikari 20] ─▶ DB
                         여기서 먼저 대기

가상 스레드 켬:  요청 ─▶ (제한 없음) ─▶ [Hikari 20] ─▶ DB
                                         수천 개가 여기서 대기
                                         connection-timeout 뒤 일제히 실패
```

결제 서비스가 느려지면 가상 스레드는 계속 늘어나 결제 서비스에 동시 요청을 더 많이 보낸다. 하위 시스템을 보호하던 스레드 풀이 사라졌으므로 동시 호출 수를 명시적으로 제한해야 한다. 방법은 의존성별 `Semaphore`, Resilience4j의 semaphore 벌크헤드, `spring.task.execution.simple.concurrency-limit`이다. 커넥션 풀을 가상 스레드 수에 맞춰 키우는 것은 답이 아니다. DB가 처리할 수 있는 동시 쿼리 수는 그대로다.

### pinning

가상 스레드가 캐리어에서 내려오지 못하는 상태가 pinning이다. Java 21~23에서는 `synchronized` 블록 안에서 블로킹하면 pinning이 생긴다. 캐리어 스레드 수는 기본적으로 CPU 수와 같으므로, 이런 지점이 몇 개만 있어도 전체 처리량이 떨어진다. JDK 24의 [JEP 491](https://openjdk.org/jeps/491)이 `synchronized`로 인한 pinning을 없앴다. 네이티브 메서드에서 다시 Java로 돌아와 블로킹하는 경우, 클래스 초기화 중 블로킹하는 경우는 JDK 24 이후에도 남는다.

| 점검 대상 | 이유 |
| --- | --- |
| JDBC 드라이버, HTTP 클라이언트 버전 | 오래된 버전은 내부에서 `synchronized`로 I/O를 감싼다 |
| 애플리케이션 코드의 `synchronized` | 안에서 DB나 HTTP를 호출하면 Java 21~23에서 pinning |
| JFR `jdk.VirtualThreadPinned` 이벤트 | pinning이 실제로 일어나는 위치를 찾는다 |

### ThreadLocal 캐시

가상 스레드는 풀링하지 않으므로 요청마다 새로 만들어진다. `ThreadLocal`에 비싼 객체(포매터, 버퍼)를 캐시하던 코드는 캐시 효과가 사라지고 생성 비용만 남는다. 반대로 요청마다 `ThreadLocal`이 새로 시작하므로 이전 요청 값이 남는 문제는 줄어든다.

## 8. 기본값과 버전 차이

| 속성 | 기본값 | 비고 |
| --- | --- | --- |
| `spring.task.execution.pool.core-size` | 8 | 가상 스레드 켜면 효과 없음 |
| `spring.task.execution.pool.queue-capacity` | 제한 없음(Boot 3.5 소스 `Integer.MAX_VALUE`) | 무제한이면 `max-size` 무시 |
| `spring.task.execution.pool.max-size` | 제한 없음(Boot 3.5 소스 `Integer.MAX_VALUE`) | 큐가 제한될 때만 의미 |
| `spring.task.execution.pool.keep-alive` | 60s | |
| `spring.task.execution.pool.allow-core-thread-timeout` | `true` | |
| `spring.task.execution.thread-name-prefix` | `task-` | |
| `spring.task.execution.shutdown.await-termination` | `false` | |
| `spring.task.execution.simple.concurrency-limit` | 없음(-1이면 무제한) | 가상 스레드 executor에 적용 |
| `spring.task.execution.mode` | `auto` | Boot 3.5부터 |
| `spring.task.execution.propagate-context` | `false` | Boot 4.1부터 |
| `spring.task.scheduling.pool.size` | 1 | 가상 스레드 켜면 효과 없음 |
| `spring.task.scheduling.thread-name-prefix` | `scheduling-` | |
| `spring.task.scheduling.shutdown.await-termination` | `false` | |
| `spring.threads.virtual.enabled` | `false` | Java 21 이상 |
| `server.tomcat.threads.max` | 200 | 가상 스레드 켜면 효과 없음 |

종료 시 `await-termination`이 어떤 순서로 적용되는지는 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)과 [02. 빈 수명 주기와 이벤트](/docs/tech/spring-boot-for-architects/02-bean-lifecycle-and-events/)에 정리했다.

## 9. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 비동기 executor 큐 | 큐 용량을 제한하고 최대 대기 작업 수를 메모리로 환산한다 | 기본 무제한 큐로 운영해 하위 장애 때 OOMKilled |
| 거부 정책 | 작업 유실 허용 여부로 abort, caller-runs, discard를 고른다 | caller-runs로 요청 스레드가 느린 작업을 직접 실행해 응답까지 느려짐 |
| 벌크헤드 | 결제, 알림처럼 의존성별로 executor나 동시 호출 제한을 나눈다 | 하나의 공유 풀에서 느린 의존성이 전체를 막음 |
| `@Async` 반환 타입 | 실패를 알아야 하면 `CompletableFuture`, 유실 불가면 outbox | `void` `@Async`의 예외가 로그로만 남음 |
| 스케줄링 | 작업 수에 맞춰 `pool.size`를 정하고, 다중 Pod 중복을 잠금이나 CronJob으로 막는다 | 기본 스레드 1개에서 작업끼리 밀림, Pod 수만큼 중복 실행 |
| 컨텍스트 전파 | `TaskDecorator`로 MDC, Observation을 전파한다 | 비동기 로그에 trace ID가 없어 장애 추적 불가 |
| 가상 스레드 도입 | 블로킹 I/O 위주이고 하위 동시성 제한을 별도로 둘 수 있을 때 | Tomcat 200 상한이 사라져 DB와 결제 서비스로 부하가 그대로 전달 |
| JDK 버전 | 가상 스레드를 켜면 JDK 24 이상을 우선 검토한다 | Java 21에서 `synchronized` 안 블로킹으로 pinning |
| 종료 대기 | `await-termination`과 기간을 종료 시간 예산에 넣는다 | 큐에 남은 작업이 Pod 종료와 함께 사라짐 |

## 10. 확인 방법

- `GET /actuator/threaddump`에서 스레드 이름 접두사별 수와 상태(`WAITING`, `BLOCKED`)를 센다. 가상 스레드는 이 덤프에 나오지 않으므로 `jcmd <pid> Thread.dump_to_file -format=json <파일>`을 쓴다.
- `GET /actuator/metrics/executor.active`, `executor.queued`, `executor.pool.size`로 executor 사용량과 큐 길이를 본다(Micrometer executor 지표, `name` 태그로 executor 구분).
- 가상 스레드 사용 여부는 `GET /actuator/env/spring.threads.virtual.enabled`와 요청 처리 로그의 스레드 이름으로 확인한다.
- pinning은 JFR을 켜고(`-XX:StartFlightRecording`) `jdk.VirtualThreadPinned` 이벤트를 찾는다.
- 다중 Pod 중복 실행은 스케일을 2 이상으로 올린 검증 환경에서 스케줄 작업 로그의 Pod 이름을 비교한다.
- 큐 포화 시나리오는 하위 의존성에 지연을 주입하고 `executor.queued`와 힙 사용량이 함께 오르는지, 거부가 의도한 정책대로 나는지 본다.

다음 글: [08. DataSource와 HikariCP](/docs/tech/spring-boot-for-architects/08-datasource-and-hikaricp/)
