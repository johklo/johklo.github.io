---
title: "04. 자동 구성"
description: "Spring Boot가 클래스패스와 설정을 보고 빈과 기본값을 넣는 방식, 조건 평가와 물러서기, 버전별 기본값 변화를 아키텍트 관점에서 정리한다"
date: 2026-12-09T09:30:00+09:00
weight: 40
tags: ["spring-boot-for-architects", "spring-boot", "auto-configuration", "dependency-management"]
math: false
draft: false
---

주문 API를 Spring Boot 3.3에서 3.5로 올린 뒤, 설정 파일은 한 줄도 바꾸지 않았는데 배포 중 Pod 종료 시간이 길어졌다. 원인은 코드가 아니라 기본값이다. `server.shutdown`의 기본값이 3.4부터 `immediate`에서 `graceful`로 바뀌었고, 종료 단계에서 처리 중인 요청을 기다리는 동작이 새로 생겼다. 같은 프로젝트에 `spring-boot-starter-data-jpa`를 추가하자 아무도 정의하지 않은 `DataSource`, `EntityManagerFactory`, `TransactionManager` 빈이 생겼다. 둘 다 자동 구성이 한 일이다. 아키텍트는 자동 구성이 무엇을 넣는지, 언제 물러서는지, 버전을 올릴 때 무엇이 바뀌는지 알아야 설정 파일만 보고 런타임 동작을 판단할 수 있다.

## 1. 스타터와 의존성 관리

자동 구성은 클래스패스를 보고 동작하므로, 클래스패스를 정하는 의존성 관리부터 봐야 한다.

| 구성 요소 | 역할 | 예 |
| --- | --- | --- |
| `spring-boot-dependencies` | Spring Boot 릴리스마다 검증한 라이브러리 버전 목록(BOM) | Tomcat, Jackson, Hibernate, HikariCP, Micrometer 버전 |
| `spring-boot-starter-parent` | Maven 부모 POM. BOM을 가져오고 플러그인 기본 설정을 더한다 | 컴파일러 설정, 리소스 필터링 |
| 스타터 | 기능 하나에 필요한 의존성 묶음. 코드는 거의 없다 | `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-actuator` |
| 자동 구성 모듈 | 조건을 보고 빈을 등록하는 `@AutoConfiguration` 클래스 모음 | `DataSourceAutoConfiguration`, `WebMvcAutoConfiguration` |

BOM을 쓰면 의존성에 버전을 적지 않아도 된다. [공식 문서](https://docs.spring.io/spring-boot/reference/using/build-systems.html)는 각 릴리스가 지원하는 의존성 목록을 `spring-boot-dependencies`로 제공하고, 필요하면 버전을 덮어쓸 수 있다고 설명한다.

```xml
<!-- 부모 POM을 쓸 수 없을 때 BOM만 가져오는 방법 -->
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>${spring-boot.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

버전을 덮어쓰는 일은 BOM이 검증한 조합을 벗어나는 일이다. CVE 패치처럼 이유가 분명할 때만 덮어쓰고, 다음 Boot 업그레이드 때 덮어쓴 항목을 지운다. 덮어쓴 버전이 남아 있으면 Boot를 올려도 그 라이브러리는 옛 버전에 묶인다.

스타터 하나를 추가하는 일은 의존성 몇 개를 넣는 것 이상이다. 스타터가 끌어온 클래스가 자동 구성의 조건을 만족시키면 새 빈과 새 기본값이 함께 들어온다. `spring-boot-starter-actuator`를 넣으면 엔드포인트와 지표 수집이, `spring-boot-starter-data-jpa`를 넣으면 커넥션 풀과 트랜잭션 매니저가 생긴다.

## 2. `@SpringBootApplication`의 구성

```java
@SpringBootApplication
public class OrderApiApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApiApplication.class, args);
    }
}
```

[공식 문서](https://docs.spring.io/spring-boot/reference/using/using-the-springbootapplication-annotation.html)에 따르면 이 애너테이션은 세 애너테이션을 합친 것이다.

| 애너테이션 | 하는 일 | 아키텍트가 볼 점 |
| --- | --- | --- |
| `@SpringBootConfiguration` | 이 클래스를 설정 클래스로 등록한다 | 테스트 슬라이스가 설정의 시작점을 찾을 때 쓴다 |
| `@EnableAutoConfiguration` | 자동 구성 후보를 읽어 조건을 평가한다 | 애플리케이션에 하나만 둔다 |
| `@ComponentScan` | 이 클래스가 있는 패키지 아래를 스캔한다 | 메인 클래스 위치가 스캔 범위를 정한다 |

메인 클래스를 `com.example.order` 같은 최상위 패키지에 두면 `OrderService`, `PaymentClient`, `OrderRepository`가 모두 스캔 범위에 들어온다. 스캔 범위와 빈 등록 방식은 [01. IoC 컨테이너와 의존성 주입](/docs/tech/spring-boot-for-architects/01-ioc-container-and-di/)에서 다뤘다. 자동 구성 클래스는 컴포넌트 스캔 대상이 아니다. 별도의 목록 파일로 읽는다.

## 3. 자동 구성 후보를 찾는 방식

Spring Boot 2.7부터 자동 구성 클래스 목록은 jar 안의 다음 파일에 있다.

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

파일 내용은 한 줄에 클래스 하나다. Spring Boot는 클래스패스의 모든 jar에서 이 파일을 읽어 후보 목록을 만들고, 각 후보의 조건을 평가해 통과한 것만 설정 클래스로 등록한다.

```text
SpringApplication.run()
  └─ @EnableAutoConfiguration
       ├─ 모든 jar의 AutoConfiguration.imports 읽기  ─▶ 후보 수백 개
       ├─ exclude 목록 제거
       ├─ before/after 순서 정렬
       └─ 후보마다 @Conditional 평가
            ├─ 통과 ─▶ @Bean 메서드 등록(메서드마다 조건 다시 평가)
            └─ 실패 ─▶ 건너뜀(조건 평가 보고서에 이유 기록)
```

[자동 구성 작성 문서](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html)는 자동 구성 클래스를 컴포넌트 스캔 대상 패키지 밖에 두고, 자동 구성 안에서 컴포넌트 스캔을 켜지 말라고 한다. 순서가 필요하면 `@AutoConfiguration`의 `before`, `after` 속성이나 `@AutoConfigureBefore`, `@AutoConfigureAfter`를 쓴다.

자동 구성은 사용자 설정보다 늦게 처리된다. 사용자가 정의한 빈이 먼저 등록되고, 자동 구성은 그 결과를 보고 자기 빈을 만들지 정한다. 이 순서가 다음 절의 물러서기 동작을 가능하게 한다.

## 4. `@Conditional` 계열

| 애너테이션 | 통과 조건 | 대표 용도 |
| --- | --- | --- |
| `@ConditionalOnClass` / `@ConditionalOnMissingClass` | 클래스가 클래스패스에 있음 / 없음 | 라이브러리가 있을 때만 구성 |
| `@ConditionalOnBean` / `@ConditionalOnMissingBean` | 해당 타입의 빈이 있음 / 없음 | 사용자 빈이 없을 때만 기본 빈 등록 |
| `@ConditionalOnProperty` | 속성 값이 조건과 맞음(`havingValue`, `matchIfMissing`) | 기능 켜고 끄기 |
| `@ConditionalOnBooleanProperty` | boolean 속성 전용(3.5 문서부터 등장) | 위와 같음 |
| `@ConditionalOnWebApplication` | 웹 애플리케이션임 | 서블릿, 리액티브 구분 |
| `@ConditionalOnResource` | 리소스 파일이 있음 | 특정 설정 파일이 있을 때 |
| `@ConditionalOnExpression` | SpEL 결과가 참 | 복합 조건 |

자동 구성 하나는 대개 이렇게 생겼다.

```java
@AutoConfiguration
@ConditionalOnClass(PaymentClient.class)
@EnableConfigurationProperties(PaymentClientProperties.class)
public class PaymentClientAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    @ConditionalOnProperty(prefix = "company.payment", name = "enabled",
                           havingValue = "true", matchIfMissing = true)
    PaymentClient paymentClient(PaymentClientProperties props, RestClient.Builder builder) {
        return new PaymentClient(builder.baseUrl(props.baseUrl()).build(), props);
    }
}
```

조건 평가에서 알아야 할 점은 세 가지다.

- `@ConditionalOnClass`는 클래스 수준에 둔다. `@Bean` 메서드 수준에서는 메서드 반환 타입을 JVM이 먼저 읽어 클래스가 없으면 실패할 수 있다고 공식 문서가 경고한다.
- `@ConditionalOnMissingBean`은 그 시점까지 처리된 빈 정의만 보고 판단한다. 문서는 빈 정의가 추가되는 순서에 주의하라고 한다. 일반 `@Configuration` 클래스에서 이 조건을 쓰면 다른 설정 클래스와의 처리 순서에 따라 결과가 달라진다. 이 조건은 자동 구성 클래스에서만 쓰는 편이 안전하다.
- `matchIfMissing = true`는 속성을 적지 않으면 켜진다는 뜻이다. 설정 파일에 값이 없다고 기능이 꺼져 있다고 판단하면 안 된다.

## 5. 사용자 빈이 있을 때 물러서기

자동 구성은 사용자가 같은 타입의 빈을 정의하면 자기 빈을 만들지 않는다. [공식 문서](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html)는 이를 "non-invasive"라 하고, 사용자가 `DataSource` 빈을 추가하면 기본 내장 DB 지원이 물러선다(backs away)는 예를 든다.

```java
@Configuration(proxyBeanMethods = false)
class OrderDataSourceConfig {

    @Bean
    DataSource dataSource(Environment env) {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl(env.getRequiredProperty("order.db.url"));
        // ...
        return ds;
    }
}
```

이렇게 하면 `DataSourceAutoConfiguration`이 만들던 풀이 사라지고, 그 풀에 연결되던 `spring.datasource.hikari.*` 속성 바인딩도 함께 사라진다. 운영팀이 환경 변수로 `SPRING_DATASOURCE_HIKARI_MAXIMUMPOOLSIZE`를 바꿔도 효과가 없다. 물러서기는 빈 하나만 바꾸는 것이 아니라 그 빈에 딸린 기본값, 속성 바인딩, 지표 연결까지 함께 걷어낸다.

| 바꾸는 방법 | 영향 범위 | 권장 상황 |
| --- | --- | --- |
| 속성으로 조정(`spring.datasource.hikari.maximum-pool-size`) | 값 하나 | 대부분의 경우 |
| 커스터마이저 빈(`WebServerFactoryCustomizer`, `RestClientCustomizer` 등) | 자동 구성 빈은 유지하고 일부 설정만 추가 | 속성으로 표현할 수 없는 설정 |
| 같은 타입 빈 직접 정의 | 자동 구성 빈 전체와 딸린 속성 바인딩 | DataSource 여러 개, 완전히 다른 구현 |
| 자동 구성 제외 | 그 자동 구성 클래스 전체 | 기능 자체를 쓰지 않을 때 |

위에서 아래로 갈수록 Boot가 관리하던 기본값을 더 많이 잃는다. 아래쪽을 택할수록 잃어버린 기본값을 직접 책임져야 한다.

## 6. 조건 평가 보고서

어떤 자동 구성이 적용됐고 왜 빠졌는지는 조건 평가 보고서로 확인한다.

```bash
# 기동 로그에 보고서 출력
java -jar order-api.jar --debug
```

`--debug`는 일부 핵심 로거의 디버그 로그를 켜고 조건 보고서를 콘솔에 출력한다. 보고서는 다음 세 묶음으로 나뉜다.

```text
Positive matches:
   DataSourceAutoConfiguration matched:
      - @ConditionalOnClass found required classes 'javax.sql.DataSource', ...
Negative matches:
   MongoAutoConfiguration:
      Did not match:
         - @ConditionalOnClass did not find required class 'com.mongodb.client.MongoClient'
Exclusions:
   ...
```

운영 중인 Pod에서는 `/actuator/conditions` 엔드포인트가 같은 정보를 JSON으로 준다. Actuator는 기본으로 `health`만 HTTP에 노출하므로 `management.endpoints.web.exposure.include`에 `conditions`를 넣어야 보인다. 이 엔드포인트는 클래스패스와 구성 정보를 드러내므로 관리 포트나 인증 뒤에 둔다.

## 7. 자동 구성 제외

```java
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
public class BatchToolApplication { }
```

```yaml
spring:
  autoconfigure:
    exclude:
      - org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration   # 3.x 패키지
```

| 방법 | 특징 |
| --- | --- |
| `@SpringBootApplication(exclude = ...)` | 컴파일 시점에 클래스가 있어야 한다 |
| `excludeName = "..."` | 클래스가 클래스패스에 없어도 이름으로 지정 |
| `spring.autoconfigure.exclude` | 설정으로 제외. 프로필별로 다르게 둘 수 있다 |

클래스 이름으로 제외할 때는 버전을 탄다. 3.x에서 `org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration`이던 클래스가 4.x 문서에서는 `org.springframework.boot.jdbc.autoconfigure.DataSourceAutoConfiguration`으로 나온다. 이름 문자열로 제외한 항목은 패키지가 바뀌어도 컴파일 오류가 나지 않으므로, 업그레이드 뒤 조건 보고서의 `Exclusions` 항목으로 실제 제외 여부를 확인한다.

제외는 증상을 가리는 수단으로 쓰이기 쉽다. 쓰지 않는 스타터가 원인이라면 제외보다 의존성 자체를 빼는 편이 클래스패스와 이미지 크기를 함께 줄인다.

## 8. 기본값과 버전 차이

자동 구성의 기본값은 Boot 버전마다 바뀐다. 다음은 이 시리즈와 관련 깊은 항목을 [3.3](https://docs.spring.io/spring-boot/3.3/appendix/application-properties/index.html), [3.4](https://docs.spring.io/spring-boot/3.4/appendix/application-properties/index.html), [3.5](https://docs.spring.io/spring-boot/3.5/appendix/application-properties/index.html) 속성 문서로 확인한 값이다.

| 속성 | 3.3 | 3.4 | 3.5 | 영향 |
| --- | --- | --- | --- | --- |
| `server.shutdown` | `immediate` | `graceful` | `graceful` | 종료 시 처리 중 요청을 기다린다. 종료 시간 예산이 달라진다 |
| `spring.lifecycle.timeout-per-shutdown-phase` | `30s` | `30s` | `30s` | graceful 대기의 상한 |
| `spring.threads.virtual.enabled` | `false` | `false` | `false` | 켜면 Tomcat 스레드 수 설정이 적용되지 않는다 |
| `spring.mvc.problemdetails.enabled` | `false` | `false` | `false` | 오류 응답 형식 |
| `management.endpoint.env.show-values` | `never` | `never` | `never` | `/actuator/env` 값 노출 |

값이 같은 행도 표에 둔 이유는 업그레이드 검토 때 바뀐 것과 바뀌지 않은 것을 함께 확인해야 하기 때문이다. 한 행만 바뀌어도 종료 시간 예산 같은 운영 수치가 달라진다.

`server.shutdown` 변경은 [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)에서 Kubernetes 종료 순서와 함께 다뤘다. 3.3 이하에서 `server.shutdown=graceful`을 명시해 둔 서비스는 영향이 없고, 아무것도 적지 않은 서비스만 동작이 바뀐다. 기본값에 기대는 설정이 업그레이드 때 가장 잘 깨진다.

4.x에서는 자동 구성 클래스의 패키지 이름이 바뀐 사례가 공식 문서에 보인다(7절). 3.x에서 4.x로 갈 때는 기본값뿐 아니라 클래스 이름으로 참조한 제외 목록, 커스터마이저 import 문도 점검 대상이다.

## 9. 사내 공통 스타터

회사 표준(로깅 형식, 추적 헤더 전파, 공통 오류 응답, 보안 헤더)을 서비스마다 복사하지 않으려고 사내 스타터를 만드는 경우가 많다. 구조는 Boot 스타터와 같다.

```text
company-spring-boot-starter/          의존성 묶음만 있는 모듈
company-spring-boot-autoconfigure/    @AutoConfiguration 클래스와 AutoConfiguration.imports
  └─ META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
       com.company.boot.logging.CompanyLoggingAutoConfiguration
       com.company.boot.web.CompanyErrorResponseAutoConfiguration
```

| 이점 | 위험 |
| --- | --- |
| 표준을 한 곳에서 배포하고 버전으로 관리 | 서비스 팀이 무엇이 들어왔는지 모른다. 조건 보고서를 봐야 알 수 있다 |
| 새 서비스의 초기 설정 시간 단축 | 스타터가 Boot 버전에 묶여, 서비스의 Boot 업그레이드를 막는다 |
| 보안 기본값 강제 | `@ConditionalOnMissingBean`을 빼먹으면 서비스가 덮어쓸 수 없다 |
| | 스타터가 BOM 버전을 덮어쓰면 서비스의 의존성 조합이 흔들린다 |

사내 스타터는 다음 규칙으로 위험을 줄인다.

- 모든 빈에 `@ConditionalOnMissingBean`을 붙여 서비스가 덮어쓸 수 있게 한다.
- 기능마다 `company.*` 접두사의 켜고 끄는 속성을 둔다.
- `@ConfigurationProperties`로 속성을 노출하고 메타데이터를 생성해 IDE와 문서에서 보이게 한다.
- 지원하는 Boot 버전 범위를 명시하고, Boot 마이너 버전이 나올 때마다 스타터도 함께 검증해 배포한다.
- 라이브러리 버전은 Boot BOM에 맡기고 스타터에서 덮어쓰지 않는다.

## 10. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 운영에 영향을 주는 기본값의 명시 | 종료, 스레드, 타임아웃, 풀 크기처럼 장애와 직결되는 값은 기본값과 같아도 설정 파일에 적는다 | 기본값에 기대다가 Boot 업그레이드로 동작이 조용히 바뀐다 |
| 덮어쓴 설정의 기록 | 자동 구성 빈을 직접 정의하거나 제외한 이유를 코드 주석이나 ADR로 남긴다 | 직접 정의한 빈 때문에 `spring.*` 속성이 무시되는데 운영팀은 속성을 계속 바꾼다 |
| 바꾸는 수준 선택 | 속성, 커스터마이저, 빈 재정의, 제외 순서로 가벼운 쪽을 먼저 쓴다 | 속성 하나로 될 일을 빈 재정의로 처리해 기본값 전체를 잃는다 |
| 버전 업그레이드 검토 | 릴리스 노트와 마이그레이션 가이드의 기본값 변경 항목을 읽고, 업그레이드 전후 조건 보고서와 `/actuator/configprops`를 비교한다 | 컴파일과 단위 테스트만 통과하면 끝났다고 본다 |
| BOM 버전 덮어쓰기 | CVE 대응처럼 이유가 있을 때만, 제거 시점과 함께 기록한다 | 덮어쓴 버전이 남아 Boot를 올려도 옛 라이브러리가 쓰인다 |
| 사내 스타터 범위 | 횡단 관심사만 넣고, 모든 빈은 덮어쓸 수 있게 한다 | 업무 로직이나 강제 설정을 넣어 서비스 팀의 업그레이드와 선택을 막는다 |
| 불필요한 스타터 | 쓰지 않는 기능은 제외보다 의존성 제거를 우선한다 | 사용하지 않는 자동 구성이 기동 시간과 공격 면을 늘린다 |

## 11. 확인 방법

- 기동 시 `--debug`로 조건 평가 보고서를 출력해 `Positive matches`, `Negative matches`, `Exclusions`를 본다. 업그레이드 전후 보고서를 파일로 남겨 비교한다.
- 운영 Pod에서는 관리 포트에 노출한 `/actuator/conditions`로 같은 정보를 본다.
- `/actuator/beans`로 특정 빈이 자동 구성에서 왔는지 사용자 설정에서 왔는지 확인한다.
- `/actuator/configprops`로 `spring.datasource.hikari` 같은 접두사가 실제 바인딩됐는지 본다. 직접 정의한 빈 때문에 바인딩이 사라졌다면 여기서 드러난다.
- `mvn dependency:tree` 또는 `gradle dependencies`로 스타터가 끌어온 라이브러리와 BOM 덮어쓰기 결과를 확인한다.
- 통합 테스트에서 `ApplicationContextRunner`로 사내 스타터의 조건(클래스 유무, 속성 값, 사용자 빈 존재)별 빈 등록 결과를 검증한다.

다음 글: [05. 외부 설정과 프로필](/docs/tech/spring-boot-for-architects/05-externalized-configuration/)
