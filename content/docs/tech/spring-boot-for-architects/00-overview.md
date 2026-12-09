---
title: "00. 시리즈 개요와 읽는 순서"
description: "애플리케이션 아키텍트가 Spring과 Spring Boot를 원리부터 운영까지 쌓아 가는 순서, 공통 예제, 버전 기준"
date: 2026-12-09T09:30:00+09:00
weight: 1
tags: ["spring-boot-for-architects", "spring-boot", "spring", "architecture"]
math: false
draft: false
---

주문 API가 배포 중에 502를 내고, DB 순단 뒤 몇 분 동안 응답이 없고, Pod 메모리가 한도를 넘어 재시작된다. 세 문제의 원인은 각각 빈 수명 주기, 커넥션 풀과 드라이버 타임아웃, JVM 메모리 설정에 있다. 애플리케이션 아키텍트는 이런 문제를 코드 한 줄이 아니라 설정 사이의 관계로 판단해야 하고, 그러려면 Spring이 객체를 만들고 요청을 처리하고 종료하는 방식을 알아야 한다.

이 시리즈는 Spring의 기본 원리에서 시작해 Spring Boot의 구성 방식, 요청 처리와 데이터 접근 계층, Kubernetes 위의 운영으로 올라간다. 앞 글의 개념을 뒤 글이 그대로 쓴다.

## 공통 예제

모든 글은 같은 서비스를 예로 든다.

```text
클라이언트 ─▶ Gateway ─▶ 주문 API(Spring Boot) ─┬─▶ 결제 서비스(HTTP)
                                                 ├─▶ 주문 DB(JDBC, HikariCP)
                                                 └─▶ 메시지 브로커(주문 이벤트)
```

주문 API는 AKS에서 여러 Pod로 돈다. 결제 서비스 호출은 느려지거나 실패할 수 있고, DB 연결은 네트워크 순단으로 끊길 수 있으며, Pod는 배포와 노드 점검으로 수시로 교체된다.

## 기준 버전

| 구성 요소 | 기준 |
| --- | --- |
| Java | 21(LTS) |
| Spring Boot | 3.x(필요한 곳에서 3.4 이후와 4.x 차이를 표시) |
| Spring Framework | 6.x |
| Kubernetes | 1.30 이상(AKS) |

기본값은 버전마다 바뀐다. 글에 적은 기본값은 작성일 기준 공식 문서로 확인한 값이고, 문서로 확인하지 못한 내용은 "미확인"으로 표시했다.

## 읽는 순서

| 단계 | 글 | 아키텍트가 얻는 것 |
| --- | --- | --- |
| 원리 | [01. IoC 컨테이너와 의존성 주입](/docs/tech/spring-boot-for-architects/01-ioc-container-and-di/) | 객체 생성과 연결을 누가 맡는지, 모듈 경계를 어떻게 나누는지 |
| 원리 | [02. 빈 수명 주기와 이벤트](/docs/tech/spring-boot-for-architects/02-bean-lifecycle-and-events/) | 기동과 종료 순서, 종료 중 오류가 생기는 지점 |
| 원리 | [03. AOP와 프록시](/docs/tech/spring-boot-for-architects/03-aop-and-proxies/) | `@Transactional`, `@Async`가 적용되지 않는 경우 |
| 구성 | [04. 자동 구성](/docs/tech/spring-boot-for-architects/04-auto-configuration/) | Boot가 어떤 빈과 기본값을 넣는지, 바꾸는 방법 |
| 구성 | [05. 외부 설정과 프로필](/docs/tech/spring-boot-for-architects/05-externalized-configuration/) | 환경별 값이 어디서 덮어써지는지, 비밀 관리 |
| 실행 | [06. 웹 계층과 내장 웹서버](/docs/tech/spring-boot-for-architects/06-web-mvc-and-embedded-server/) | 요청 하나가 거치는 경로와 스레드 모델 |
| 실행 | [07. 동시성과 가상 스레드](/docs/tech/spring-boot-for-architects/07-concurrency-and-virtual-threads/) | 스레드 풀 크기, 비동기 작업, 가상 스레드 도입 판단 |
| 실행 | [08. DataSource와 HikariCP](/docs/tech/spring-boot-for-architects/08-datasource-and-hikaricp/) | 풀 크기, 타임아웃 체인, 끊긴 연결 |
| 실행 | [09. 트랜잭션과 JPA](/docs/tech/spring-boot-for-architects/09-transactions-and-jpa/) | 연결을 오래 잡는 구간, 정합성 경계 |
| 실행 | [10. 외부 호출과 복원력](/docs/tech/spring-boot-for-architects/10-http-clients-and-resilience/) | 타임아웃, 재시도, 서킷 브레이커, 멱등성 |
| 실행 | [11. 메시징](/docs/tech/spring-boot-for-architects/11-messaging/) | 전달 보장, 중복 처리, outbox |
| 운영 | [12. 관측성](/docs/tech/spring-boot-for-architects/12-observability/) | 장애 원인을 나누는 지표와 추적 |
| 운영 | [13. Kubernetes에서 실행하기](/docs/tech/spring-boot-for-architects/13-running-on-kubernetes/) | JVM 메모리, 프로브, 종료 시간 예산, 이미지 |
| 운영 | [14. 테스트 전략](/docs/tech/spring-boot-for-architects/14-testing-strategy/) | 계층별 테스트와 장애 주입 |
| 정리 | [15. 아키텍처 점검표](/docs/tech/spring-boot-for-architects/15-architecture-checklist/) | 설계 리뷰 항목 |

## 함께 보는 글

- [Spring Boot graceful shutdown: Kubernetes에서 요청을 끊지 않고 Pod 내리기](/docs/tech/spring-boot-graceful-shutdown/)
- [HikariCP 연결 복구: 끊긴 연결이 풀에 남을 때](/docs/tech/hikaricp-rapid-recovery/)
