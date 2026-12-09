---
title: "08. DataSource와 HikariCP"
description: "Spring Boot가 만드는 DataSource와 HikariCP 커넥션 풀의 동작, 기본값, 풀 크기 산정과 타임아웃 체인을 아키텍트 관점에서 정리"
date: 2026-12-09T09:30:00+09:00
weight: 80
tags: ["spring-boot-for-architects", "spring-boot", "hikaricp", "jdbc", "datasource", "resilience"]
math: false
draft: false
---

주문 API를 Pod 6개에서 20개로 늘린 날 오후, 주문 DB가 "too many connections"로 새 세션을 거부했다. 애플리케이션 쪽 풀 설정은 한 줄도 바꾸지 않았다. 다음 주에는 결제 서비스 장애와 상관없는 조회 API까지 30초씩 걸리다가 `Connection is not available, request timed out after 30000ms`를 냈다. 앞의 문제는 풀 크기를 Pod 단위로만 정한 결과이고, 뒤의 문제는 커넥션을 빌린 채 오래 기다리는 코드와 기본 `connection-timeout` 30초가 겹친 결과다. 둘 다 DataSource를 "DB 접속 정보"로만 보고 자원 한도로 보지 않아서 생긴다.

## 1. DataSource 자동 구성

`spring-boot-starter-jdbc`나 `spring-boot-starter-data-jpa`를 넣으면 HikariCP가 함께 들어온다. Boot는 클래스패스에서 커넥션 풀 구현을 HikariCP, Tomcat pooling DataSource, Commons DBCP2, Oracle UCP 순서로 찾고, HikariCP가 있으면 항상 HikariCP를 고른다([SQL Databases, Supported Connection Pools](https://docs.spring.io/spring-boot/reference/data/sql.html)). 직접 `DataSource` 빈을 정의하면 자동 구성은 물러난다.

```yaml
spring:
  datasource:
    url: jdbc:postgresql://order-db:5432/orders
    username: order_app
    hikari:
      pool-name: order-db
      maximum-pool-size: 20        # 예
      connection-timeout: 3000       # ms, 예
      max-lifetime: 1500000          # ms, 예: 중간 장비 유휴 타임아웃보다 짧게
      keepalive-time: 120000         # ms
      leak-detection-threshold: 20000  # ms, 예: 검증 환경
      data-source-properties:
        socketTimeout: 30          # PostgreSQL, 초 단위
```

`spring.datasource.hikari.*`는 `HikariDataSource`의 setter에 그대로 바인딩된다. 시간 값은 setter 타입이 `long`(밀리초)이므로 숫자로 적는다. 드라이버 고유 속성은 `data-source-properties` 아래에 둔다. `pool-name`을 지정해 두면 로그와 지표에서 풀을 구분하기 쉽다.

## 2. 커넥션 수명 주기

```text
               getConnection()
OrderService ─────────────────▶ HikariCP ─┬─ 쉬는 연결 있음 ─▶ 검사(isValid) ─▶ 대여
                                          ├─ 없음, 풀 < max ─▶ 새 연결 생성 ─▶ 대여
                                          └─ 없음, 풀 = max ─▶ 대기 (connection-timeout)
                 close()
OrderService ─────────────────▶ HikariCP ─▶ 풀에 반납 (실제 TCP 연결은 유지)
```

| 단계 | 일어나는 일 | 관련 설정 |
| --- | --- | --- |
| 생성 | 드라이버가 TCP 연결과 인증을 수행한다 | 드라이버 connect timeout |
| 대여 | 쉬는 연결을 꺼내 마지막 사용 뒤 일정 시간이 지났으면 `isValid()`로 확인한다 | `validation-timeout` |
| 사용 | 애플리케이션이 쿼리를 실행한다. 풀은 이 구간에 개입하지 못한다 | 쿼리 타임아웃, 드라이버 socket timeout |
| 반납 | `close()`가 연결을 풀로 돌려보낸다 | `leak-detection-threshold`(반납이 늦으면 경고) |
| 유휴 | 쉬는 연결을 주기적으로 확인한다 | `keepalive-time`, `idle-timeout` |
| 폐기 | 수명이 다하면 사용 중이 아닐 때 닫고 새로 만든다 | `max-lifetime` |

Spring에서 대여와 반납 시점은 대부분 트랜잭션이 정한다. `@Transactional` 메서드에 들어갈 때 빌리고 커밋이나 롤백 뒤에 반납한다. 트랜잭션이 없는 `JdbcTemplate` 호출은 쿼리 하나마다 빌리고 반납한다. 커넥션을 얼마나 오래 잡는지는 [09. 트랜잭션과 JPA](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/)에서 다룬다.

## 3. 주요 속성과 기본값

HikariCP README의 기본값이다([HikariCP README, Configuration](https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby)). Boot 속성 이름은 케밥 표기로 바꾼 것이다.

| Boot 속성 | HikariCP 기본값 | 의미 | 제약 |
| --- | --- | --- | --- |
| `spring.datasource.hikari.maximum-pool-size` | 10 | 쉬는 연결과 사용 중 연결을 합한 최대 수 | |
| `spring.datasource.hikari.minimum-idle` | `maximum-pool-size`와 같음 | 유지할 최소 유휴 연결 수 | HikariCP는 설정하지 않고 고정 크기로 쓰기를 권한다 |
| `spring.datasource.hikari.connection-timeout` | 30,000ms | 풀에서 연결을 기다리는 최대 시간 | 최소 250ms |
| `spring.datasource.hikari.idle-timeout` | 600,000ms(10분) | 유휴 연결을 닫기까지의 시간 | `minimum-idle` < `maximum-pool-size`일 때만 적용. 최소 10,000ms |
| `spring.datasource.hikari.max-lifetime` | 1,800,000ms(30분) | 연결의 최대 수명. 사용 중인 연결은 반납 뒤 폐기 | 최소 30,000ms. DB나 중간 장비 제한보다 몇 초 짧게 |
| `spring.datasource.hikari.keepalive-time` | 120,000ms(2분) | 유휴 연결을 확인하는 주기 | 최소 30,000ms, `max-lifetime`보다 작게 |
| `spring.datasource.hikari.validation-timeout` | 5,000ms | 연결 생존 확인에 쓰는 최대 시간 | 최소 250ms, `connection-timeout`보다 작게 |
| `spring.datasource.hikari.leak-detection-threshold` | 0(끔) | 연결이 풀 밖에 머문 시간이 이 값을 넘으면 경고 로그 | 켤 때 최소 2,000ms |
| `spring.datasource.hikari.auto-commit` | `true` | 풀에서 나가는 연결의 기본 auto-commit | |

`minimum-idle`을 따로 두지 않으면 풀은 항상 `maximum-pool-size`만큼 연결을 유지한다. 부하가 없을 때도 DB 세션을 그만큼 점유하므로 총 세션 계산에 그대로 들어간다(4장).

## 4. 풀 크기 산정

### 총 세션 수

풀 크기는 Pod 하나의 값이 아니라 DB가 받는 총 세션 수로 정한다.

```text
DB 총 세션 = Σ (서비스별 Pod 수 × 풀 크기)
           + 롤링 배포 중 추가 Pod(maxSurge) × 풀 크기
           + 배치, 관리 도구, 다른 서비스의 세션
           ≤ DB 최대 세션 수 - 관리용 여유분
```

예: 주문 API가 HPA 최대 20 Pod, `maxSurge` 25%, 풀 20이면 배포 중 최대 25 Pod × 20 = 500 세션이다. HPA 최대값과 배포 중 초과분을 빼먹으면 스케일 아웃이나 배포 시점에만 DB가 세션을 거부한다.

### DB가 처리할 수 있는 동시성

HikariCP 위키의 [About Pool Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)은 출발점으로 `connections = (core_count × 2) + effective_spindle_count`를 제시한다. 여기서 `core_count`는 DB 서버의 코어 수이고, 이 값은 DB 전체에 대한 것이다. 여러 Pod가 나눠 가져야 한다. 같은 위키는 "작은 풀에 스레드가 대기하는 상태"를 목표로 삼으라고 한다. 풀을 키울수록 DB 안에서 문맥 전환과 잠금 경합이 늘어 개별 쿼리가 느려진다.

Pod 쪽 요청 스레드(Tomcat 200개)를 풀 크기에 맞출 필요는 없다. 대부분의 요청이 커넥션을 잠깐씩만 쓰면 스레드 200개가 풀 20개를 나눠 쓴다. 문제는 커넥션을 오래 잡는 요청이 섞일 때다. 그때는 풀을 키우기보다 잡는 시간을 줄인다.

### 한 스레드가 연결을 여러 개 잡는 경우

`REQUIRES_NEW`처럼 한 요청이 동시에 연결 두 개를 잡는 코드가 있으면, 풀이 작을 때 모든 스레드가 첫 연결을 쥔 채 두 번째 연결을 기다리는 교착이 생긴다. 위키는 교착을 피하는 최소 크기로 `pool size = Tn × (Cm - 1) + 1`(Tn: 최대 스레드 수, Cm: 스레드 하나가 동시에 잡는 최대 연결 수)을 제시한다. 예: Tomcat 스레드 200개가 각각 연결 2개를 잡을 수 있으면 201이다. 풀을 이만큼 키울 수 없으므로 이런 코드 경로 자체를 없애는 편이 현실적이다.

## 5. 타임아웃 체인

요청 하나가 DB까지 가는 길에는 타임아웃이 여러 겹 있다. 바깥이 안쪽보다 길어야 안쪽에서 난 오류가 호출자에게 의미 있는 응답으로 돌아간다.

```text
Gateway 요청 타임아웃         예: 10s
 └ 주문 API 요청 처리 상한     예: 8s
    └ HikariCP connection-timeout  예: 2~3s   (풀에서 연결 대기)
    └ 트랜잭션 / 쿼리 타임아웃     예: 5s     (Statement.setQueryTimeout)
       └ 드라이버 socket read timeout 예: 30s  (네트워크가 응답 없이 끊긴 경우의 최후 상한)
```

| 계층 | 막는 상황 | 기본값 |
| --- | --- | --- |
| `connection-timeout` | 풀 고갈, 죽은 연결 검사가 길어짐 | 30,000ms(HikariCP) |
| 쿼리 타임아웃 | 느린 쿼리, 잠금 대기 | Spring 트랜잭션 기본은 하부 시스템 기본값. `spring.transaction.default-timeout`으로 지정 가능 |
| 드라이버 socket read timeout | RST 없이 끊긴 네트워크 | PostgreSQL `socketTimeout` 0(끔, 초 단위). Oracle `oracle.jdbc.ReadTimeout`, MySQL `socketTimeout`의 기본값은 (미확인) |

`connection-timeout` 30초를 그대로 두면 풀이 고갈됐을 때 요청이 30초를 기다린 뒤 실패한다. Gateway 타임아웃이 그보다 짧으면 클라이언트는 이미 떠났는데 서버 스레드는 계속 기다린다. 요청 타임아웃보다 확실히 짧게 잡아 빨리 실패시키고, 그 실패를 503 같은 명시적인 응답으로 바꾼다.

드라이버 socket timeout은 쿼리 타임아웃의 대체물이 아니다. 정상인 긴 쿼리도 끊으므로 가장 긴 정상 쿼리보다 충분히 길게 잡고, 쿼리별 상한은 쿼리 타임아웃으로 따로 건다. 드라이버별 속성 이름과 단위는 [HikariCP 연결 복구 글](/docs/tech/hikaricp-rapid-recovery/)에 정리했다.

## 6. 네트워크 순단과 끊긴 연결

방화벽이나 LB가 유휴 연결을 RST 없이 버리면 풀 안에 죽은 연결이 남는다. 어디서 감지되는지는 연결 상태에 따라 다르다.

| 연결 상태 | 감지 주체 |
| --- | --- |
| 쿼리 실행 중 | 드라이버 socket read timeout |
| 풀에서 쉬는 중 | `keepalive-time` 주기 검사 |
| 대여 직전 | `validation-timeout` 안의 `isValid()` |

`max-lifetime`을 중간 장비(Azure Load Balancer, 방화벽, DB 서버)의 유휴 제한보다 짧게, `keepalive-time`을 그 유휴 제한보다 짧게 두는 것이 기본 방어다. 감지 지점별 동작과 DB 경로를 끊는 실험 결과는 [HikariCP 연결 복구: 끊긴 연결이 풀에 남을 때](/docs/tech/hikaricp-rapid-recovery/)에 자세히 있다.

## 7. 종료 순서

DataSource는 Spring 컨텍스트 종료의 마지막 쪽, 싱글턴 빈 소멸 단계에서 `HikariDataSource.close()`로 닫힌다. 웹서버 graceful shutdown과 lifecycle 단계의 executor 정지는 그보다 먼저 끝난다. 소멸 단계에서 작업을 기다리는 executor(`await-termination=true`)와 DataSource 중 어느 쪽이 먼저 정리되는지는 빈 등록 순서에 달려 있다. Spring은 자기가 모르는 스레드(직접 만든 `ExecutorService`, 폴링 루프)의 작업을 기다리지 않는다. 그런 작업은 닫힌 풀에서 `HikariDataSource ... has been closed.` 오류를 받는다. 순서는 [02. 빈 수명 주기와 이벤트](/docs/tech/spring-boot-for-architects/02-bean-lifecycle-and-events/), 시간 예산은 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)을 본다.

## 8. 지표

Micrometer가 있으면 Boot가 HikariCP 지표를 등록한다. 태그 `pool`에 풀 이름이 들어간다.

| 지표 | 의미 | 볼 때 |
| --- | --- | --- |
| `hikaricp.connections.active` | 사용 중 연결 수 | `max`에 붙어 있으면 풀 포화 |
| `hikaricp.connections.idle` | 쉬는 연결 수 | |
| `hikaricp.connections.pending` | 연결을 기다리는 스레드 수 | 0보다 크면 대기 발생. 장애 판단의 첫 지표 |
| `hikaricp.connections.acquire` | 연결 획득 시간(Timer) | p99가 오르면 풀 대기 또는 검사 지연 |
| `hikaricp.connections.usage` | 연결을 빌려 쓴 시간(Timer) | 커넥션을 오래 잡는 코드 탐지 |
| `hikaricp.connections.creation` | 새 연결 생성 시간(Timer) | DB 인증, 네트워크 지연 |
| `hikaricp.connections.timeout` | 획득 타임아웃 횟수 | `connection-timeout` 초과 건수 |
| `hikaricp.connections.max`, `.min` | 설정된 최대, 최소 | 배포된 설정값 확인 |

`active`가 `max`에 붙어 있고 `pending`이 쌓이는데 `usage`가 평소보다 길면 풀 크기보다 연결을 잡는 시간이 원인이다. `active`가 낮은데 `acquire`가 길면 죽은 연결 검사나 새 연결 생성이 느린 것이다.

## 9. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 풀 크기 | HPA 최대 Pod 수와 배포 중 초과분을 곱한 총 세션이 DB 한도 안에 들어가게 | Pod 하나 기준으로만 정해 스케일 아웃 때 DB 세션 고갈 |
| 고정 크기 여부 | 기본(고정 크기)을 유지하고, 유휴 세션이 부담이면 `minimum-idle`을 낮춘다 | `minimum-idle`을 낮췄는데 부하 급증 때 연결 생성 지연 |
| `connection-timeout` | 요청 타임아웃보다 짧게, 빨리 실패해 503으로 응답 | 기본 30초로 두어 Gateway가 먼저 끊고 서버는 계속 대기 |
| 드라이버 socket timeout | 0이 아닌 값, 가장 긴 정상 쿼리보다 길게 | 기본 0(무제한)으로 두어 네트워크 순단 때 스레드가 무기한 대기 |
| 쿼리 타임아웃 | 트랜잭션 timeout이나 `setQueryTimeout`으로 쿼리 상한을 둔다 | socket timeout 하나로 느린 쿼리까지 막으려 함 |
| `max-lifetime`, `keepalive-time` | 중간 장비와 DB의 유휴 제한보다 짧게 | 기본 30분이 방화벽 유휴 제한보다 길어 죽은 연결이 풀에 남음 |
| 한 요청의 다중 연결 | `REQUIRES_NEW`, 중첩 DataSource 호출을 설계에서 제거 | 작은 풀에서 모든 스레드가 두 번째 연결을 기다리며 교착 |
| 누수 감지 | 검증 환경에서 `leak-detection-threshold`를 켠다 | 운영에서 처음 발견 |
| 풀 분리 | 배치, 보고서 쿼리는 별도 DataSource나 별도 서비스로 | 긴 보고서 쿼리가 주문 처리 연결을 모두 점유 |

## 10. 확인 방법

- `GET /actuator/metrics/hikaricp.connections.pending?tag=pool:order-db`로 대기 스레드 수를 본다. 부하 시험에서 `active`, `pending`, `acquire`를 함께 기록한다.
- `GET /actuator/configprops`에서 `spring.datasource.hikari` 바인딩 값을 확인한다. 운영 환경에서는 민감 값 마스킹 설정을 먼저 확인한다.
- 기동 로그의 `HikariPool-1 - Start completed.` 또는 지정한 풀 이름으로 풀이 만들어졌는지 확인하고, `com.zaxxer.hikari` 로거를 DEBUG로 올리면 주기적으로 풀 상태(`total`, `active`, `idle`, `waiting`)가 찍힌다.
- DB 쪽에서 애플리케이션 사용자별 세션 수를 조회해(PostgreSQL `pg_stat_activity`, Oracle `v$session`) Pod 수 × 풀 크기와 맞는지 본다.
- 순단 대응은 검증 환경에서 DB 경로를 RST 없이 차단해 쿼리 중 요청이 socket timeout에 끝나는지, 회복 시간이 얼마인지 측정한다.

다음 글: [09. 트랜잭션과 JPA](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/)
