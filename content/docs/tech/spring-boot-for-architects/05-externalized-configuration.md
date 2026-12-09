---
title: "05. 외부 설정과 프로필"
description: "Environment와 PropertySource 우선순위, 느슨한 바인딩, @ConfigurationProperties 검증, 프로필과 설정 import, Kubernetes와 Key Vault 비밀 주입을 아키텍트 관점에서 정리한다"
date: 2026-12-09T09:30:00+09:00
weight: 50
tags: ["spring-boot-for-architects", "spring-boot", "configuration", "profiles", "kubernetes", "secrets"]
math: false
draft: false
---

운영팀이 주문 DB 부하를 줄이려고 ConfigMap의 `application.yaml`에서 커넥션 풀 크기를 20에서 10으로 내렸다. Pod를 재시작했지만 `hikaricp.connections.max` 지표는 여전히 20이다. Deployment 매니페스트에 누군가 넣어 둔 환경 변수 `SPRING_DATASOURCE_HIKARI_MAXIMUMPOOLSIZE=20`이 파일 값을 덮어쓰고 있었다. 같은 속성이 이미지 안 yml, 프로필 yml, ConfigMap, 환경 변수, 명령행 인자 다섯 곳에 있을 수 있고, 어느 값이 이기는지는 Spring Boot가 정한 순서를 따른다. 아키텍트는 이 순서를 알아야 환경별 값이 어디서 바뀌는지 추적하고, 비밀을 어디에 둘지 정할 수 있다.

## 1. Environment와 PropertySource

Spring의 `Environment`는 여러 `PropertySource`를 순서대로 쌓은 목록이다. 속성을 찾을 때 위에서부터 보고 처음 찾은 값을 쓴다. `@Value`, `@ConfigurationProperties`, `@ConditionalOnProperty`([04. 자동 구성](/docs/tech/spring-boot-for-architects/04-auto-configuration/)) 모두 이 `Environment`에서 값을 읽는다.

[공식 문서](https://docs.spring.io/spring-boot/3.5/reference/features/external-config.html)는 다음 순서를 제시하고, 뒤에 있는 소스가 앞의 값을 덮어쓴다고 설명한다. 아래 표는 문서 순서를 그대로 옮기고 우선순위 번호를 붙였다(숫자가 클수록 우선).

| 우선순위 | PropertySource | 주문 API에서의 예 |
| --- | --- | --- |
| 1 | 기본 속성(`SpringApplication.setDefaultProperties`) | 거의 쓰지 않음 |
| 2 | `@Configuration` 클래스의 `@PropertySource` | 레거시 properties 파일 |
| 3 | Config data(`application.yaml` 등, 아래 세부 순서) | 이미지 안 yml, ConfigMap으로 마운트한 yml |
| 4 | `RandomValuePropertySource`(`random.*`) | 테스트용 임의 값 |
| 5 | OS 환경 변수 | Deployment의 `env`, `envFrom` |
| 6 | Java 시스템 속성(`-D`) | `JAVA_TOOL_OPTIONS`로 넣은 값 |
| 7 | JNDI(`java:comp/env`) | 외부 WAS 배포 시 |
| 8 | `ServletContext` 초기화 매개변수 | 외부 WAS 배포 시 |
| 9 | `ServletConfig` 초기화 매개변수 | 외부 WAS 배포 시 |
| 10 | `SPRING_APPLICATION_JSON` | 환경 변수 하나에 JSON으로 묶어 넣은 값 |
| 11 | 명령행 인자(`--server.port=8081`) | 컨테이너 `args` |
| 12 | 테스트의 `properties` 속성 | `@SpringBootTest(properties = ...)` |
| 13 | 테스트의 `@DynamicPropertySource` | Testcontainers 접속 정보 |
| 14 | 테스트의 `@TestPropertySource` | 테스트 전용 값 |
| 15 | devtools 전역 설정 | 개발 PC |

Config data 안에서도 순서가 있다. 뒤가 앞을 덮어쓴다.

```text
1. jar 안 application.yaml
2. jar 안 application-{profile}.yaml
3. jar 밖 application.yaml            (예: ConfigMap을 /config에 마운트)
4. jar 밖 application-{profile}.yaml
```

같은 위치에 `.properties`와 `.yaml`이 함께 있으면 `.properties`가 이긴다. 문서는 한 형식만 쓰라고 권한다.

`@PropertySource`는 컨텍스트 refresh 때 `Environment`에 추가되므로, refresh 전에 읽는 `logging.*`, `spring.main.*` 값은 여기에 두면 적용되지 않는다. 빈 생성 순서는 [02. 빈 수명 주기와 이벤트](/docs/tech/spring-boot-for-architects/02-bean-lifecycle-and-events/)에서 다뤘다.

도입부 사례는 표에서 바로 설명된다. ConfigMap yml은 3번 Config data이고 환경 변수는 5번이므로 환경 변수가 이긴다.

## 2. 느슨한 바인딩

Spring Boot는 속성 이름 표기가 조금 달라도 같은 속성으로 묶는다. 환경 변수는 점(`.`)과 하이픈(`-`)을 쓸 수 없으므로 다음 규칙으로 바꾼다.

1. 점을 밑줄로 바꾼다.
2. 하이픈을 지운다.
3. 대문자로 바꾼다.

| 정규 이름(kebab-case) | 환경 변수 |
| --- | --- |
| `spring.datasource.hikari.maximum-pool-size` | `SPRING_DATASOURCE_HIKARI_MAXIMUMPOOLSIZE` |
| `spring.main.log-startup-info` | `SPRING_MAIN_LOGSTARTUPINFO` |
| `order.payment.read-timeout` | `ORDER_PAYMENT_READTIMEOUT` |
| `order.payment.endpoints[0]` | `ORDER_PAYMENT_ENDPOINTS_0_` |

목록 인덱스는 밑줄로 감싼 숫자로 쓴다. 하이픈을 밑줄로 바꾸면(`SPRING_DATASOURCE_HIKARI_MAXIMUM_POOL_SIZE`) 규칙과 다른 이름이 된다. 이런 실수는 오류 없이 무시되므로, 값이 적용되지 않을 때 가장 먼저 의심한다.

## 3. `@ConfigurationProperties`와 `@Value`

결제 서비스 호출 설정을 예로 든다.

```java
@ConfigurationProperties(prefix = "order.payment")
@Validated
public record PaymentClientProperties(
        @NotNull URI baseUrl,
        @NotNull @DurationMin(millis = 100) Duration connectTimeout,
        @NotNull @DurationMin(millis = 100) Duration readTimeout,
        @Min(0) @Max(3) int maxRetries) {
}
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class OrderApiApplication { }
```

```yaml
order:
  payment:
    base-url: https://payment.internal
    connect-timeout: 1s
    read-timeout: 3s
    max-retries: 2
```

`@Validated`를 붙이고 클래스패스에 Bean Validation 구현(`spring-boot-starter-validation`)이 있으면, 값이 제약을 어길 때 애플리케이션이 기동하지 않는다. 잘못된 설정이 첫 요청이 아니라 배포 시점에 드러난다. `@DurationMin`은 Hibernate Validator 확장 제약이다.

[공식 문서](https://docs.spring.io/spring-boot/3.5/reference/features/external-config.html)의 비교표를 옮기면 다음과 같다.

| 기능 | `@ConfigurationProperties` | `@Value` |
| --- | --- | --- |
| 느슨한 바인딩 | 지원 | 제한적 |
| 메타데이터(IDE 자동 완성, 문서화) | 지원 | 미지원 |
| SpEL 평가 | 미지원 | 지원 |

`@Value`를 쓴다면 문서 권고대로 정규 이름(소문자 kebab-case)으로 참조한다. `@Value("${order.payment.read-timeout}")`는 `ORDER_PAYMENT_READTIMEOUT` 환경 변수도 읽지만, 카멜 표기로 참조하면 kebab 표기 키를 놓친다. 설정 키가 서너 개를 넘는 기능은 `@ConfigurationProperties`로 묶는 편이 타입, 기본값, 검증을 한곳에서 관리하기 좋고 `/actuator/configprops`에서 바인딩 결과도 보인다.

## 4. 프로필

프로필은 같은 이미지에서 환경별 설정 묶음을 고르는 장치다.

```yaml
# application.yaml
spring:
  application:
    name: order-api
order:
  payment:
    read-timeout: 3s
---
spring:
  config:
    activate:
      on-profile: "prod"
order:
  payment:
    read-timeout: 2s
```

| 속성 | 역할 | 제약 |
| --- | --- | --- |
| `spring.profiles.active` | 활성 프로필 지정 | 프로필 전용 파일이나 `on-profile` 문서 안에 둘 수 없다 |
| `spring.profiles.default` | 활성 프로필이 없을 때 쓸 프로필(기본 이름 `default`) | 위와 같음 |
| `spring.profiles.group.<name>` | 프로필 하나로 여러 프로필 활성화 | 위와 같음 |
| `spring.config.activate.on-profile` | 이 문서가 적용될 프로필 조건 | 프로필 표현식 사용 가능 |

[프로필 문서](https://docs.spring.io/spring-boot/reference/features/profiles.html)는 `spring.profiles.active`, `spring.profiles.default`, `spring.profiles.group`을 프로필 전용 문서에 두는 구성을 잘못된 것으로 규정한다. 여러 프로필이 활성일 때는 나중에 지정한 프로필의 값이 이긴다(`prod,live`이면 `live`가 `prod`를 덮어쓴다).

프로필을 쓰는 방식에서 아키텍트가 정할 일은 프로필의 의미다.

| 방식 | 예 | 평가 |
| --- | --- | --- |
| 환경 이름 프로필 | `dev`, `stg`, `prod` | 흔하지만 환경 수만큼 파일이 늘고 환경 간 차이가 커진다 |
| 기능 또는 인프라 프로필 | `kafka`, `azure`, `local-db` | 조합이 명확하고 이미지 하나로 여러 환경을 지원하기 쉽다 |
| 프로필 없이 외부 주입만 | 값은 모두 ConfigMap, Secret | 이미지와 설정이 완전히 분리되지만 기본값 관리가 필요하다 |

`prod` 프로필 파일을 이미지 안에 두면 운영 값이 이미지에 들어간다. 환경별 값이 이미지에 많을수록 "같은 이미지를 승격한다"는 원칙이 약해진다.

## 5. `spring.config.import`와 설정 트리

`spring.config.import`는 설정 파일에서 다른 설정 소스를 가져온다. 가져온 값은 가져오기를 선언한 문서 바로 아래에 삽입된 문서처럼 처리되고, 가져온 값이 선언한 파일의 값을 덮어쓴다.

```yaml
spring:
  config:
    import:
      - "optional:file:/config/order-api.yaml"
      - "optional:configtree:/etc/secrets/order-api/"
```

| 접두사 | 동작 |
| --- | --- |
| `file:`, `classpath:` | 파일 하나를 가져온다 |
| `configtree:` | 디렉터리 아래 파일 이름을 키로, 파일 내용을 값으로 쓴다 |
| `env:` | 여러 줄 환경 변수 하나를 properties나 yaml로 읽는다 |
| `optional:` | 위치가 없어도 기동한다. 없으면 기본은 `ConfigDataLocationNotFoundException`으로 기동 실패 |

Kubernetes Secret을 볼륨으로 마운트하면 키마다 파일이 생긴다. 이 구조에 `configtree:`가 맞는다.

```yaml
# Deployment 일부
volumes:
  - name: order-db-secret
    secret:
      secretName: order-db
containers:
  - name: order-api
    volumeMounts:
      - name: order-db-secret
        mountPath: /etc/secrets/order-api
        readOnly: true
```

```text
/etc/secrets/order-api/
  spring.datasource.username      내용: order_app
  spring.datasource.password      내용: (비밀번호)
```

설정 트리의 폴더와 파일 이름이 속성 이름이 되고, 점이 들어간 파일 이름도 그대로 매핑된다. 위 구조에서는 `spring.datasource.password`가 `Environment`에 들어간다.

`optional:`은 편하지만 운영에서는 양날이다. Secret 마운트가 빠진 채 배포돼도 앱은 기동하고, 비밀번호가 없어 첫 DB 연결에서 실패한다. 운영 프로필에서 반드시 있어야 하는 위치는 `optional:`을 빼거나, 6절의 검증으로 기동 시점에 막는다.

## 6. Kubernetes ConfigMap과 Secret 주입 방식

| 방식 | 우선순위 위치 | 장점 | 단점 |
| --- | --- | --- | --- |
| 환경 변수(`env`, `envFrom`) | 5번(OS 환경 변수) | 단순하다. 대부분의 도구가 지원 | 값 변경 시 Pod 재생성 필요. 프로세스 환경에 남아 덤프, `/proc`, 자식 프로세스로 새기 쉽다 |
| 파일 마운트 + `configtree:` | 3번(Config data) | 비밀을 환경 변수에 두지 않는다. 키 단위 파일 | 환경 변수보다 우선순위가 낮다 |
| 파일 마운트 + yml import | 3번(Config data) | 구조화된 설정을 통째로 관리 | 이미지 안 yml과 어느 쪽이 이기는지 헷갈리기 쉽다 |

[공식 문서](https://docs.spring.io/spring-boot/3.5/reference/features/external-config.html)도 비밀을 환경 변수에 두는 방식의 단점을 들며 설정 트리를 대안으로 소개한다. 파일 마운트는 환경 변수보다 우선순위가 낮으므로, 같은 키를 두 방식으로 동시에 넣지 않는다는 규칙을 함께 정해야 도입부 사례가 반복되지 않는다.

Secret 볼륨 파일은 Kubernetes가 갱신할 수 있지만, Spring Boot는 기동 때 읽은 값을 빈에 바인딩한 뒤 다시 읽지 않는다. 파일이 바뀌어도 커넥션 풀의 비밀번호는 그대로다.

## 7. Azure Key Vault

AKS에서 비밀은 Azure Key Vault에 두는 경우가 많다. 두 가지 경로가 있다.

| 경로 | 방식 | 애플리케이션 변화 |
| --- | --- | --- |
| Secrets Store CSI Driver | Key Vault 비밀을 Pod 파일로 마운트 | 5절의 `configtree:`로 읽는다. 코드 변화 없음 |
| Spring Cloud Azure | Key Vault를 `PropertySource`로 추가 | 의존성과 속성 추가. 워크로드 ID 또는 관리 ID로 인증 |

Spring Cloud Azure를 쓰면 다음처럼 설정한다. 속성 이름은 [Spring Cloud Azure Key Vault 비밀 설정 문서](https://learn.microsoft.com/en-us/azure/developer/java/spring-framework/configuration-properties-azure-key-vault-secrets)로 확인했다.

```yaml
spring:
  cloud:
    azure:
      keyvault:
        secret:
          property-source-enabled: true
          property-sources:
            - name: order-kv
              endpoint: https://order-kv.vault.azure.net/
```

어느 경로든 이미지와 Git 저장소에는 Key Vault 주소와 비밀 이름만 남고 값은 남지 않는다. Key Vault 접근이 기동 경로에 들어오므로, Key Vault 장애나 권한 오류가 기동 실패로 이어진다는 점을 복구 계획에 넣는다.

## 8. Actuator로 설정 확인하기와 노출 위험

| 엔드포인트 | 보여 주는 것 | 기본 상태 |
| --- | --- | --- |
| `/actuator/env` | 모든 PropertySource와 각 값의 출처 | HTTP 미노출, 값은 `******`로 가림 |
| `/actuator/env/{name}` | 속성 하나가 어느 소스에서 왔는지 | 위와 같음 |
| `/actuator/configprops` | `@ConfigurationProperties` 빈에 바인딩된 결과 | HTTP 미노출, 값은 가림 |

[Actuator 문서](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)에 따르면 HTTP와 JMX 모두 기본으로 `health`만 노출하고, `/env`, `/configprops`, `/quartz`의 값은 기본으로 모두 가린다. 값 노출은 `show-values` 속성으로 정한다.

| `management.endpoint.env.show-values` | 동작 |
| --- | --- |
| `never`(기본) | 항상 `******` |
| `when-authorized` | 인증되고 지정 역할을 가진 사용자에게만 원래 값 |
| `always` | 모든 사용자에게 원래 값 |

장애 분석 때 `always`로 바꿔 배포하는 일이 생기는데, 그 순간 DB 비밀번호와 API 키가 HTTP 응답에 실린다. 값보다 출처가 더 유용한 경우가 많다. `never` 상태에서도 `/actuator/env/spring.datasource.hikari.maximum-pool-size` 응답에는 어느 PropertySource가 값을 제공했는지가 나오므로, 도입부 사례처럼 "누가 덮어썼나"는 값을 보지 않고도 찾을 수 있다. 엔드포인트는 관리 포트(`management.server.port`)로 분리하고 Ingress에 열지 않는다.

## 9. 설정 변경과 재시작

Spring Boot는 기동 때 `Environment`를 만들고 빈에 값을 바인딩한다. 이후 ConfigMap이나 Secret 파일이 바뀌어도 이미 만든 빈은 그 값을 계속 쓴다.

| 방법 | 동작 | 주의 |
| --- | --- | --- |
| Pod 재시작(롤링 배포) | 새 Pod가 새 값으로 기동 | 기본 선택. 변경 이력이 배포 이력에 남는다 |
| Spring Cloud의 `@RefreshScope`와 refresh 엔드포인트 | 지정한 빈을 다시 만든다 | DataSource처럼 상태를 가진 빈은 재생성 중 요청이 실패할 수 있다. Pod마다 다른 값으로 도는 구간이 생긴다 |
| 애플리케이션이 직접 다시 읽기 | 기능 플래그 등 일부 값을 주기적으로 조회 | 범위를 좁게 둔다 |

운영 중 값을 바꾸는 요구가 있으면 그 값만 기능 플래그 서비스로 빼고, 나머지는 재시작으로 반영하는 편이 상태를 예측하기 쉽다. 재시작이 안전하려면 종료 순서가 맞아야 한다. [graceful shutdown 글](/docs/tech/spring-boot-graceful-shutdown/)을 함께 본다.

## 10. 아키텍트가 판단할 일

| 판단 항목 | 기준 | 흔한 함정 |
| --- | --- | --- |
| 속성별 단일 출처 | 속성마다 값을 넣는 곳을 하나로 정하고 문서화한다(예: 풀 크기는 ConfigMap, 비밀번호는 Key Vault) | 같은 키가 yml과 환경 변수 양쪽에 들어가 바꿔도 반영되지 않는다 |
| 비밀 위치 | 이미지, Git, 프로필 yml에 비밀을 두지 않는다. Key Vault나 Secret 마운트를 쓴다 | 테스트용 비밀번호가 `application-prod.yaml`에 남아 이미지 레이어에 들어간다 |
| 환경 간 차이 최소화 | 환경별로 다른 값은 접속 주소, 자격 증명, 용량 정도로 줄인다 | 타임아웃, 재시도 같은 동작 값이 환경마다 달라 검증 환경 결과가 운영에서 재현되지 않는다 |
| 기동 시 검증 | `@ConfigurationProperties`에 `@Validated`와 제약을 걸고, 운영 필수 import에서 `optional:`을 뺀다 | 잘못된 값이 첫 요청 처리 중에야 드러난다 |
| 환경 변수 이름 규칙 | 느슨한 바인딩 규칙을 팀 표준으로 문서화하고 Helm 값 검사에 넣는다 | `MAXIMUM_POOL_SIZE`처럼 하이픈을 밑줄로 바꿔 조용히 무시된다 |
| Actuator 노출 | `env`, `configprops`는 관리 포트와 인증 뒤에만, `show-values`는 `never` 유지 | 장애 대응 중 `always`로 바꾸고 되돌리지 않는다 |
| 변경 반영 방식 | 기본은 재시작. 동적 변경은 대상 값을 명시해 좁게 | refresh로 DataSource까지 다시 만들다 장애를 키운다 |

## 11. 확인 방법

- `/actuator/env/{속성 이름}`으로 값이 어느 PropertySource에서 왔는지 본다. 값이 가려져 있어도 출처 이름(예: `systemEnvironment`, `Config resource 'file [/config/application.yaml]'`)은 보인다.
- `/actuator/configprops`로 `order.payment`, `spring.datasource.hikari` 접두사가 기대한 객체에 바인딩됐는지 확인한다.
- Pod에서 `env`를 실행하거나 `kubectl describe pod`로 매니페스트가 넣은 환경 변수 목록을 보고, ConfigMap 키와 겹치는지 검사한다.
- 기동 로그 첫 부분의 활성 프로필 줄(예: `The following 1 profile is active: "prod"`)로 실제 프로필을 확인한다.
- `@ConfigurationProperties` 검증 실패는 기동 로그의 `Binding to target ... failed` 메시지로 드러난다. 잘못된 값을 넣은 설정으로 기동 실패를 확인하는 테스트를 하나 둔다.
- 컨테이너 이미지를 `docker history`나 이미지 스캐너로 열어 yml 파일에 비밀이 들어 있지 않은지 점검한다.

다음 글: [06. 웹 계층과 내장 웹서버](/docs/tech/spring-boot-for-architects/06-web-mvc-and-embedded-server/)
