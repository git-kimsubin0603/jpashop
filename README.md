#  JPA 성능 최적화 API 서버 (jpashop)

Spring Boot와 JPA를 활용한 주문 관리 시스템 REST API 서비스입니다.  
엔티티 직접 노출 방식부터 DTO 직접 조회 및 배치 사이즈 최적화까지, 
**조회 성능 최적화 단계별 실습과 N+1 문제 해결 과정**을 다룬 프로젝트입니다.

---

## 🛠 기술 스택

* **Language**: Java 17
* **Framework**: Spring Boot 3.4.4, Spring Data JPA, Spring Web, Spring Validation
* **Database**: H2 Database (In-Memory / Local)
* **Build Tool**: Gradle
* **Libraries**: Lombok,Jackson Datatype Hibernate5

---

## 핵심 성능 최적화 및 학습 내용

이 프로젝트는 연관관계(`ToOne`, `ToMany`) 데이터 조회 시 발생하는 **N+1 문제**와 **데이터 뻥튀기**, **페이징 한계**를 단계적으로 해결하는 데 초점을 맞추었습니다.

### 1. 컬렉션 조회 성능 최적화 단계 (Order - OrderItem - Item)

| 단계 | 방식 | 핵심 구현 내용 | 장점 / 한계점 |
| :--- | :--- | :--- | :--- |
| **V1** | **엔티티 직접 노출** | 엔티티 그대로 JSON 반환 | ❌ 양방향 순환참조 및 보안 문제 발생 |
| **V2** | **엔티티 → DTO 변환** | DTO 내부의 연관관계까지 완전히 DTO화 | ❌ DTO 격리는 완료되었으나 **N+1 쿼리 폭탄** 발생 |
| **V3** | **컬렉션 페치 조인** | `join fetch` + `distinct` 활용 | ⭕ 단 1번의 쿼리로 해결<br>❌ **1:N 관계 페치 조인 시 DB 페이징 절대 불가능** |
| **V3.1** | **To One 페치 조인 + Batch Size** | `ToOne` 관계만 페치 조인 + `default_batch_fetch_size: 100` | **⭕ DB 페이징 지원 + `IN` 절을 통한 1+1+1 쿼리 최적화 (★ 추천)** |
| **V4** | **JPA에서 DTO 직접 조회** | `select new` JPQL 구문 사용 | ⭕ 애플리케이션 메모리 최소 사용<br>❌ DTO 직접 조회에서도 N+1 문제 재발 |

---

##  주요 문제 해결 경험

### 1. N+1 문제 원인 분석 및 해결
* **문제**: 지연 로딩(LAZY) 적용 시, N개의 주문을 조회하면 연관된 `Member`, `Delivery`, `OrderItem`, `Item`을 끌어오기 위해 수십 번의 `SELECT` SQL이 연쇄 실행되는 현상 확인.
* **해결**: `To One` 관계는 `join fetch`로 한 번에 조회하고, `To Many` 컬렉션 관계는 `hibernate.default_batch_fetch_size` 옵션을 지정해 `IN` 절 쿼리로 묶어서 가져오도록 개선.

### 2. 컬렉션 페치 조인과 페이징(Paging) 한계 극복
* **문제**: 1:N 페치 조인 적용 시 DB 결과 행(Row)이 뻥튀기되어, 하이버네이트가 DB 레벨 `LIMIT`/`OFFSET`을 포기하고 모든 데이터를 메모리에 올리는 위험(`OutOfMemoryError`) 감지.
* **해결**: 컬렉션 페치 조인을 제거하고 `default_batch_fetch_size`를 설정함으로써 **DB 레벨 페이징을 정상 수행하면서 쿼리 수도 극단적으로 줄이는 구조 구축**.

---

##  프로젝트 구조

```text
src/main/java/jpabook/jpashop
├── api/             # REST Controller (V1 ~ V5 성능 최적화 API)
├── domain/          # JPA Domain Entities (Order, Member, Item 등)
├── repository/      # JPA Repositories
│   └── order/       # 주문 조회 및 최적화 전용 리포지토리 (DTO 조회 분리)
└── service/         # Business Logic Services