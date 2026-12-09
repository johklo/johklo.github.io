---
title: "14. 테스트 전략"
description: "주문 API의 계층별 테스트, 슬라이스 테스트와 컨텍스트 캐시, Testcontainers, 계약 테스트, 타임아웃과 장애 주입, 종료와 부하 시험, 아키텍처 규칙 테스트를 정하는 기준"
date: 2026-12-09T09:30:00+09:00
weight: 140
tags: ["spring-boot-for-architects", "spring-boot", "testing", "testcontainers", "resilience"]
math: false
draft: false
---

주문 API는 테스트 커버리지 85%로 운영에 나갔다. 첫 장애는 결제 서비스가 응답 없이 30초를 끈 날 생겼다. 단위 테스트는 `PaymentClient`를 Mockito로 바꿔 즉시 예외를 던지게 했고, 통합 테스트는 H2를 썼고, 타임아웃 설정은 어디서도 실행된 적이 없었다. 커버리지는 코드가 실행됐는지를 말할 뿐, 앞 글들에서 정한 타임아웃, 풀 크기, 종료 예산이 실제로 그렇게 동작하는지는 말하지 않는다. 테스트 전략은 그 설정을 검증할 자리를 정하는 일이다.

## 1. 주문 API의 테스트 계층

| 계층 | 대상 | Spring 컨텍스트 | 검증하는 것 | 실행 시점 |
| --- | --- | --- | --- | --- |
| 단위 | `OrderService`의 규칙, 금액 계산, 상태 전이 | 없음 | 도메인 규칙 | 모든 빌드 |
| 슬라이스 | 컨트롤러, 리포지토리, JSON, HTTP 클라이언트 | 일부 | 매핑, 직렬화, 쿼리, 오류 응답 | 모든 빌드 |
| 통합 | 주문 생성 흐름 전체 | 전체 + Testcontainers | 트랜잭션 경계, 실제 DB와 브로커 | 모든 빌드 또는 PR |
| 계약 | 주문 API와 결제 서비스 사이 요청, 응답 | 선택 | 양쪽이 같은 형식을 기대하는지 | PR, 양쪽 배포 전 |
| 복원력 | 타임아웃, 재시도, 서킷 브레이커, DB 순단 | 전체 + 장애 주입 | 08~10장에서 정한 값 | PR 또는 야간 |
| 종료 | SIGTERM 중 진행 요청 | 실제 이미지 | 13장의 종료 예산 | 배포 파이프라인 |
| 부하 | 스레드, 커넥션 풀 크기 | 실제 이미지, 운영과 같은 리소스 | 07~08장의 크기 산정 | 릴리스 전, 설정 변경 시 |
| 아키텍처 | 계층 의존 규칙 | 없음 | 모듈 경계 | 모든 빌드 |

아래로 갈수록 느리고 비싸지만, 운영 장애와 직접 닿는 설정은 아래 계층에서만 검증된다. 위 계층의 개수를 늘려 아래 계층을 대신할 수 없다.

## 2. @SpringBootTest와 슬라이스 테스트

`@SpringBootTest`는 애플리케이션 컨텍스트 전체를 띄운다. 슬라이스 테스트는 특정 계층에 필요한 자동 구성만 켜고 스캔 대상을 줄인다([Testing Spring Boot Applications](https://docs.spring.io/spring-boot/3.5/reference/testing/spring-boot-applications.html)).

| 애너테이션 | 올라오는 것 | 주문 API에서 쓰는 곳 |
| --- | --- | --- |
| `@WebMvcTest(OrderController.class)` | MVC 인프라, `@Controller`, `@ControllerAdvice`, `Filter` 등. 일반 `@Component`는 스캔하지 않는다 | 요청 검증, 결제 타임아웃 예외를 503/504로 바꾸는 오류 매핑 |
| `@DataJpaTest` | 엔티티, Spring Data 리포지토리. 테스트마다 트랜잭션을 롤백한다 | `OrderRepository` 쿼리, 잠금, N+1 확인 |
| `@JsonTest` | Jackson 등 JSON 매퍼 | `OrderCreatedEvent` 직렬화 형식. 소비자가 읽는 필드가 바뀌지 않았는지 |
| `@RestClientTest(PaymentClient.class)` | `RestClient.Builder`, `RestTemplateBuilder`, `MockRestServiceServer` | 결제 요청 본문, 헤더(멱등 키), 응답 매핑 |

슬라이스에서 빠진 빈은 목으로 채운다. Spring Boot 3.4부터 `@MockBean`은 폐기 예정이고 Spring Framework의 `@MockitoBean`을 쓴다.

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean OrderService orderService;

    @Test
    void 결제_타임아웃은_504로_응답한다() throws Exception {
        given(orderService.place(any())).willThrow(new PaymentTimeoutException("payment"));
        mvc.perform(post("/orders").contentType(APPLICATION_JSON).content("""
                {"productId":"P-1","quantity":1}"""))
           .andExpect(status().isGatewayTimeout());
    }
}
```

`@RestClientTest`의 `MockRestServiceServer`는 네트워크를 거치지 않는다. 요청 형식 확인에는 충분하지만 연결 타임아웃, 읽기 타임아웃, 커넥션 풀 동작은 검증하지 못한다. 그 부분은 5장의 WireMock 시험이 맡는다.

### 컨텍스트 캐시와 비용

Spring TestContext는 같은 구성의 테스트 클래스끼리 컨텍스트를 재사용한다. 캐시 키는 설정 클래스, 활성 프로필, 테스트 속성, 목 빈 구성 등으로 만들어진다. 하나라도 다르면 새 컨텍스트가 뜬다. 캐시 최대 크기는 기본 32개이고 넘으면 가장 오래 안 쓴 컨텍스트를 닫는다(`spring.test.context.cache.maxSize`, [Context Caching](https://docs.spring.io/spring-framework/reference/testing/testcontext-framework/ctx-management/caching.html)).

| 캐시를 깨는 원인 | 결과 |
| --- | --- |
| 클래스마다 다른 `@MockitoBean` 조합 | 컨텍스트가 클래스 수만큼 뜬다 |
| 클래스마다 다른 `@TestPropertySource`, `properties` | 같다 |
| `@DirtiesContext` | 해당 컨텍스트를 버리고 다시 만든다 |
| Surefire가 테스트 클래스마다 JVM을 새로 띄우는 설정 | 캐시가 전혀 쓰이지 않는다 |

컨텍스트가 하나 뜰 때마다 Hikari 풀과 브로커 연결도 새로 생긴다. 캐시에 살아 있는 컨텍스트들이 각자 풀을 들고 있으므로, 테스트 DB의 `max_connections`에 걸려 테스트가 무작위로 실패하기도 한다. 통합 테스트용 기본 클래스를 하나 두고 목과 속성 조합을 통일하는 것이 시간과 연결을 함께 줄인다.

## 3. Testcontainers와 @ServiceConnection

운영과 다른 DB 엔진(H2)으로 테스트하면 잠금, 격리 수준, 시퀀스, 방언 차이를 놓친다. Testcontainers로 운영과 같은 엔진과 주 버전을 띄운다.

Spring Boot 3.1부터 `@ServiceConnection`이 컨테이너의 접속 정보를 `ConnectionDetails` 빈으로 만들어 자동 구성에 넘긴다. `spring.datasource.url` 같은 속성을 손으로 연결할 필요가 없다([Testcontainers 문서](https://docs.spring.io/spring-boot/3.5/reference/testing/testcontainers.html)). `spring-boot-testcontainers`를 테스트 의존성으로 넣는다.

```java
@Testcontainers
@SpringBootTest
abstract class IntegrationTestBase {
    @Container @ServiceConnection
    static PostgreSQLContainer<?> db = new PostgreSQLContainer<>("postgres:16");   // 예: 운영과 같은 주 버전

    @Container @ServiceConnection
    static KafkaContainer broker = new KafkaContainer(DockerImageName.parse("apache/kafka:3.8.0"));   // 예: 브로커가 Kafka인 경우
}
```

| 항목 | 동작 | 버전 |
| --- | --- | --- |
| `@ServiceConnection` | 컨테이너 정보로 `ConnectionDetails` 빈 생성, 연결 관련 속성보다 우선 | 3.1부터 |
| `@AutoConfigureTestDatabase(replace)` 기본값 | `NON_TEST`: `@ServiceConnection` 컨테이너 등 테스트 DB면 교체하지 않는다 | 3.4부터. 이전에는 `@DataJpaTest`에서 `replace = NONE`을 지정해야 컨테이너 DB를 썼다 |
| 컨텍스트 캐시 최대 크기 | 32 | Spring Framework |

컨테이너를 `static`으로 두면 클래스 단위로 한 번 뜬다. 여러 클래스가 같은 기본 클래스를 상속하면 컨텍스트 캐시와 함께 재사용된다.

## 4. 결제 서비스 계약 테스트

주문 API의 `PaymentClient` 테스트는 결제 서비스가 이렇게 응답할 것이라는 가정 위에 있다. 결제 서비스가 필드 이름을 바꾸거나 오류 코드를 바꾸면 양쪽 테스트가 모두 통과한 채로 운영에서 깨진다. 계약 테스트는 그 가정을 양쪽이 공유하는 산출물로 만든다.

| 도구 | 방식 | 맞는 경우 |
| --- | --- | --- |
| [Spring Cloud Contract](https://docs.spring.io/spring-cloud-contract/reference/) | 계약을 제공자 저장소에 두고, 제공자 쪽 검증 테스트와 소비자용 WireMock 스텁을 생성한다 | 양쪽 모두 Spring이고 결제 팀이 계약을 소유하는 경우 |
| [Pact](https://docs.pact.io/) | 소비자 테스트가 계약(pact)을 만들고, 제공자가 그 계약으로 검증한다. Pact Broker로 배포 가능 여부를 확인한다 | 소비자가 여럿이고 언어가 섞인 경우 |

계약에 넣을 항목은 성공 응답만이 아니다. 결제 거절, 중복 요청(같은 멱등 키), 결과 불명 상태 조회처럼 [10. 외부 호출과 복원력](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/)에서 정한 경계 상황을 넣는다. 지연과 타임아웃은 계약이 아니라 다음 장의 복원력 시험이 다룬다.

## 5. 타임아웃과 재시도 시험

결제 서비스 자리에 WireMock을 띄우고 실제 HTTP로 지연과 오류를 만든다. 검증할 것은 "예외가 난다"가 아니라 "정한 시간 안에, 정한 횟수만큼 시도하고 실패한다"다.

```java
@Test
void 결제_응답이_읽기_타임아웃보다_늦으면_재시도_후_빠르게_실패한다() {
    payment.stubFor(post("/payments")
        .willReturn(ok().withFixedDelay(5_000)));          // 읽기 타임아웃(예: 2s)보다 길게

    long start = System.nanoTime();
    assertThatThrownBy(() -> paymentClient.pay(request("idem-123")))
        .isInstanceOf(PaymentTimeoutException.class);
    Duration elapsed = Duration.ofNanos(System.nanoTime() - start);

    assertThat(elapsed).isLessThan(Duration.ofSeconds(7));  // 시도 횟수 × 타임아웃 + 백오프의 상한
    payment.verify(2, postRequestedFor(urlEqualTo("/payments"))
        .withHeader("Idempotency-Key", equalTo("idem-123")));  // 재시도에도 같은 멱등 키
}
```

| 시나리오 | WireMock 설정 | 기대 결과 |
| --- | --- | --- |
| 읽기 지연 | `withFixedDelay` | 읽기 타임아웃 후 예외, 재시도 횟수 일치 |
| 연결 끊김 | `withFault(Fault.CONNECTION_RESET_BY_PEER)` | 재시도 대상 예외로 분류되는지 |
| 503 연속 | `serviceUnavailable()` | 서킷 브레이커가 열리고 이후 호출은 즉시 실패 |
| 4xx | `badRequest()` | 재시도하지 않는다 |

OkHttp의 MockWebServer를 쓰면 `setHeadersDelay`, `setBodyDelay`로 같은 시험을 만들 수 있다. `PaymentClient`는 애플리케이션과 같은 `RestClient` 빈으로 테스트해야 운영 설정(타임아웃, 관측 계측)이 함께 검증된다. 테스트 안에서 `RestClient.create()`로 새 클라이언트를 만들면 운영과 다른 객체를 시험하는 셈이다.

## 6. DB 연결 장애 주입

[HikariCP 연결 복구 글](/docs/tech/hikaricp-rapid-recovery/)에서 다룬 문제는 연결이 RST 없이 사라질 때 생긴다. Testcontainers의 Toxiproxy 모듈로 DB 앞에 프록시를 두면 이 상황을 재현할 수 있다.

```text
주문 API(테스트) ──▶ Toxiproxy 컨테이너 ──▶ PostgreSQL 컨테이너
                      │
                      ├─ proxy.disable()             연결을 닫는다(RST, 빠른 실패)
                      ├─ timeout 독성, timeout=0      데이터를 막고 연결을 닫지 않는다(무응답)
                      └─ latency 독성                 쿼리마다 지연 추가
```

DataSource URL은 `@DynamicPropertySource`로 프록시 포트를 가리키게 한다. 3.4 이후 `NON_TEST` 규칙에서 `@DynamicPropertySource`로 받은 URL도 테스트 DB로 본다.

| 시험 | 확인할 값 |
| --- | --- |
| 무응답 상태에서 주문 생성 | 요청이 드라이버 소켓 타임아웃이나 쿼리 타임아웃 안에 실패하는가. 0(무제한)이면 테스트가 끝나지 않는다 |
| 무응답 해제 후 | 풀이 몇 초 안에 정상 연결로 복구되는가 |
| 연결 끊김 중 `hikaricp.connections.pending` | 대기가 `connection-timeout` 뒤에 실패로 바뀌는가 |
| latency 독성 | 트랜잭션 시간이 늘 때 풀 고갈이 어느 지점에서 시작되는가 |

같은 방식으로 브로커 앞에도 프록시를 두어 `OrderEventPublisher`의 재연결과 outbox 재전송을 시험한다([11. 메시징](/docs/tech/spring-boot-for-architects/11-messaging/)).

## 7. 종료 시험

graceful shutdown 설정은 SIGTERM을 실제로 보내야 검증된다. 운영과 같은 이미지로 시험한다.

```text
1. 이미지로 컨테이너 실행, 결제 모의 서버에 응답 지연 8초 설정
2. 주문 요청 시작(응답 대기 중)
3. 1초 뒤 docker stop --time 45 <컨테이너>     # SIGTERM, 45초 뒤 SIGKILL
4. 기대: 진행 중 요청 200, 새 연결 거부,
         로그 "Commencing graceful shutdown" ... "Graceful shutdown complete"
```

이 시험이 잡는 것은 셸 형식 ENTRYPOINT(SIGTERM이 Java에 닿지 않는다), 3.3 이하에서 빠진 `server.shutdown=graceful`, phase timeout보다 긴 요청이다. Kubernetes 위의 라우팅 반영까지 보려면 시험 클러스터에서 부하를 거는 동안 `kubectl rollout restart`를 실행하고 5xx와 connection reset을 센다. 측정 방법은 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)의 검증 장에 있다.

## 8. 부하 시험으로 크기 검증

07장과 08장에서 정한 Tomcat 스레드 수, 풀 크기, 실행기 큐 크기는 계산값이다. 부하 시험으로 확인한다. 도구는 [k6](https://grafana.com/docs/k6/latest/)처럼 시나리오와 임곗값을 코드로 남길 수 있는 것을 고른다. 단순한 처리량 확인에는 `hey` 같은 도구로도 충분하다.

크기 산정은 리틀의 법칙(동시 사용 수 = 처리량 × 점유 시간)으로 기대값을 먼저 적고, 시험 결과와 비교한다.

```text
예: 주문 생성 200 rps, 요청당 DB 연결 점유 40ms
    평균 사용 연결 = 200 × 0.04 = 8   → Pod 4개면 Pod당 약 2
    결제 지연으로 점유가 400ms가 되면 = 80 → Pod당 20, 풀 크기 10이면 고갈
```

| 시험 | 방법 | 볼 지표(12장) |
| --- | --- | --- |
| 기준 부하 | 목표 처리량을 30분 유지 | p99, `hikaricp.connections.active`, GC 멈춤 |
| 하위 지연 | 결제 모의 서버 지연을 단계적으로 늘린다 | `tomcat.threads.busy`, `hikaricp.connections.pending`, 오류율 |
| 한계 | 오류율이 기준을 넘을 때까지 증가 | 먼저 고갈되는 자원이 설계 의도와 같은지 |
| 확장 | HPA가 켜진 상태에서 부하 증가 | Pod 증가 시점, 새 Pod Ready까지 시간, DB 세션 총량 |

부하 시험 환경의 Pod 리소스, JVM 옵션, 풀 크기가 운영과 다르면 결과를 옮겨 쓸 수 없다. 노트북에서 돌린 결과로 운영 풀 크기를 정하지 않는다.

## 9. 아키텍처 규칙 테스트

모듈 경계는 리뷰로만 지키면 몇 달 안에 무너진다. [ArchUnit](https://www.archunit.org/userguide/html/000_Index.html)으로 의존 규칙을 테스트로 만든다.

```java
@AnalyzeClasses(packages = "com.example.order")
class ArchitectureTest {

    @ArchTest
    static final ArchRule layers = layeredArchitecture().consideringAllDependencies()
        .layer("Web").definedBy("..web..")
        .layer("Application").definedBy("..application..")
        .layer("Domain").definedBy("..domain..")
        .layer("Infrastructure").definedBy("..infrastructure..")
        .whereLayer("Web").mayNotBeAccessedByAnyLayer()
        .whereLayer("Application").mayOnlyBeAccessedByLayers("Web")
        .whereLayer("Infrastructure").mayOnlyBeAccessedByLayers("Application");

    @ArchTest
    static final ArchRule repositoryOnlyFromApplication = classes()
        .that().haveSimpleNameEndingWith("Repository")
        .should().onlyBeAccessed().byAnyPackage("..application..", "..infrastructure..");
}
```

01장에서 정한 모듈 경계, 03장의 "같은 클래스 안 호출 금지" 같은 규칙 일부도 이 방식으로 고정할 수 있다. 규칙은 처음부터 많이 넣기보다, 실제로 어겨져 문제가 된 규칙부터 넣는다.

## 10. 운영 전 자동화 범위와 환경 일치

| 운영 전 반드시 자동화 | 이유 |
| --- | --- |
| 단위, 슬라이스, Testcontainers 통합 테스트 | 기능 회귀와 실제 DB 동작 |
| 결제 서비스 계약 검증 | 팀 간 배포 순서와 무관하게 깨짐을 잡는다 |
| 타임아웃, 재시도 시험 | 설정값이 바뀌면 바로 드러나야 한다 |
| 종료 시험 | 이미지, ENTRYPOINT, Spring Boot 버전이 바뀔 때마다 깨질 수 있다 |
| 아키텍처 규칙 | 경계가 조용히 무너지는 것을 막는다 |

부하 시험과 DB 장애 주입은 비용이 커서 매 PR마다 돌리기 어렵다. 릴리스 전, 그리고 풀 크기, 타임아웃, JVM 옵션, 리소스 같은 설정이 바뀔 때 돌리도록 파이프라인 조건을 정한다.

테스트 환경이 운영과 같아야 하는 항목은 다음과 같다.

| 항목 | 맞출 수준 |
| --- | --- |
| DB 엔진과 주 버전 | 같게(Testcontainers) |
| JDK 배포판과 주 버전 | 같게. 테스트용 이미지와 운영 이미지를 같은 기반으로 |
| 컨테이너 이미지 | 종료, 부하 시험은 운영에 배포할 바로 그 이미지 |
| Pod 리소스와 JVM 옵션 | 부하 시험 환경은 같게 |
| 타임아웃, 풀 크기 설정 | 프로필로 덮어쓰지 않는다. 다르게 둘 이유가 있으면 문서로 남긴다 |
| 네트워크 경로 | 시험 클러스터는 운영과 같은 Ingress, Service 유형 |

## 11. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 계층별 비중 | 설정 검증은 복원력, 종료, 부하 계층에서만 된다 | 커버리지 수치로 운영 준비를 판단 |
| 슬라이스와 전체 컨텍스트 | 계층 하나만 볼 때는 슬라이스 | 모든 테스트가 `@SpringBootTest` |
| 컨텍스트 캐시 | 기본 클래스로 목과 속성 조합 통일 | 클래스마다 다른 목으로 컨텍스트 수십 개, 테스트 DB 연결 고갈 |
| 테스트 DB | 운영과 같은 엔진, 주 버전 | H2로 잠금과 방언 차이를 놓친다 |
| 계약 | 성공, 거절, 중복, 결과 불명까지 | 성공 응답만 계약에 넣는다 |
| 타임아웃 시험 | 실제 HTTP와 지연으로, 경과 시간과 시도 횟수를 단언 | Mockito로 즉시 예외를 던져 타임아웃이 한 번도 실행되지 않는다 |
| DB 장애 주입 | 연결 끊김과 무응답을 구분 | 컨테이너를 멈추는 시험만 해서 RST가 있는 경우만 본다 |
| 종료 시험 | 운영 이미지에 SIGTERM | 로컬 IDE 종료로 대신한다 |
| 부하 시험 | 운영과 같은 리소스, 기대값을 먼저 계산 | 결과를 해석할 기준 없이 최대 처리량만 잰다 |
| 아키텍처 규칙 | 어겨진 적 있는 규칙부터 | 규칙을 많이 넣고 예외를 계속 추가 |

## 12. 확인 방법

- 테스트 로그에서 Spring Boot 배너나 `Started ... in` 줄이 몇 번 찍히는지 세어 컨텍스트가 몇 번 떴는지 본다.
- 통합 테스트 중 DB 쪽 세션 수를 조회해 컨텍스트 수 × 풀 크기와 맞는지 본다.
- 타임아웃 값을 일부러 늘린 브랜치에서 복원력 시험이 실패하는지 확인한다. 실패하지 않으면 그 시험은 설정을 검증하지 않는 것이다.
- Toxiproxy 무응답 시험에서 JDBC 소켓 타임아웃을 제거하면 시험이 끝나지 않는지 확인한다.
- 종료 시험 로그에 `Graceful shutdown complete`가 있고, 진행 중 요청이 200으로 끝났는지 확인한다.
- 부하 시험 결과의 `hikaricp.connections.active` 최댓값을 리틀의 법칙으로 계산한 값과 비교한다.
- ArchUnit 규칙을 일부러 어기는 의존을 추가해 빌드가 실패하는지 확인한다.

다음 글: [15. 아키텍처 점검표](/docs/tech/spring-boot-for-architects/15-architecture-checklist/)
