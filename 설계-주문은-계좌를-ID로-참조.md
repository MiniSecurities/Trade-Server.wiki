# 주문은 계좌를 ID로 참조

주문(Order)은 계좌(Account)를 객체로 들고 있지 않고 계좌 ID만 저장합니다. 이 결정의 이유와 대가를 정리합니다.

- 코드: `order/Order.java` · `account/Account.java` · `OrderTest` (계좌와 함께)

---

## 1. 결정

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private Long accountId;
    ...
}
```

`@ManyToOne Account account` 대신 `Long accountId`를 둡니다. 계좌 쪽에도 주문 목록(`@OneToMany`)을 두지 않습니다.

---

## 2. 이유

### 📌 주문과 계좌는 따로 바뀌는 덩어리입니다

계좌는 현금 잔고와 묶인 돈을 가지고, 세 가지 규칙을 스스로 지킵니다.

| 규칙 | 지키는 메서드 |
|---|---|
| 묶는 돈은 주문 가능 금액을 넘을 수 없음 | `reserve` |
| 체결 반영과 풀기는 묶인 돈을 넘을 수 없음 | `applyFill` · `release` |
| 금액은 0보다 커야 함 | 모든 변경 메서드 |

주문은 수량, 지정가, 누적 체결을 가지고 자기 규칙(초과 체결 금지, 지정가 초과 체결 금지)을 지킵니다. 두 객체의 규칙은 서로 다른 값을 대상으로 하므로, 한 객체가 다른 객체의 값을 직접 바꿀 일이 없습니다.

### 📌 계좌는 계좌 메서드로만 바뀌어야 합니다

주문이 계좌 객체를 들고 있으면 주문을 처리하는 코드 어디서든 `order.getAccount()`로 계좌에 닿을 수 있습니다. 그 경로에서 계좌 규칙을 거치지 않은 변경이 끼어들 여지가 생깁니다.

ID만 들고 있으면 계좌를 바꾸려면 계좌를 따로 조회하고 `reserve`, `applyFill`, `release` 중 하나를 불러야 합니다. 돈이 움직이는 길이 계좌 메서드 셋으로 좁혀집니다. 주문은 얼마를 묶고 풀지 계산만 하고(`getOrderAmount`, `getRemainingAmount`), 돈은 계좌 밖으로 나가지 않습니다.

### 📌 객체 연결의 기본 동작이 이 프로젝트 설정과 맞지 않습니다

- `@ManyToOne`의 기본 로딩 방식은 즉시 로딩(EAGER)입니다. 그대로 두면 주문을 읽을 때마다 쓰지 않는 계좌까지 함께 읽습니다.
- 지연 로딩(LAZY)으로 바꾸면 OSIV를 끈 상태라서 트랜잭션 밖에서 계좌에 접근할 때 `LazyInitializationException`이 납니다.
- 주문 목록을 돌며 계좌에 접근하면 주문마다 계좌 조회가 한 번씩 더 나가는 N+1이 생깁니다.

다만 이 문제들은 fetch join 등으로 풀 수 있고, ID 참조에서도 반복문 안에서 계좌를 하나씩 조회하면 같은 N+1이 생깁니다. 결정의 핵심은 성능이 아니라 앞의 두 이유, 즉 변경 경계입니다.

### 📌 근거

DDD에서 Vaughn Vernon은 애그리거트 설계 규칙으로 다른 애그리거트는 식별자로 참조하라고 정리합니다. 객체로 참조하면 한 트랜잭션에서 여러 애그리거트를 함께 고치기 쉬워지기 때문입니다. Spring Data JDBC도 같은 원칙으로 다른 애그리거트 참조용 `AggregateReference` 타입을 제공합니다.

---

## 3. 대가

| 대가 | 대응 |
|---|---|
| 계좌가 필요하면 조회를 한 번 더 해야 함 | 계좌를 바꾸는 곳은 어차피 계좌를 직접 조회해야 하므로 추가 비용이 아님 |
| 주문과 계좌를 함께 보여 주는 화면 조회가 불편함 | 화면용 조회는 쿼리와 DTO로 따로 만듦 |
| 존재하지 않는 계좌 ID를 객체 수준에서 막지 못함 | 주문을 만드는 쪽에서 계좌를 먼저 조회해 확인해야 함 |

---

## 4. 참고

- Vaughn Vernon, Effective Aggregate Design Part II: https://www.dddcommunity.org/wp-content/uploads/files/pdf_articles/Vernon_2011_2.pdf
- Spring Data JDBC, References, and Aggregates: https://spring.io/blog/2018/09/24/spring-data-jdbc-references-and-aggregates
- Jakarta Persistence 명세, `@ManyToOne`의 `fetch` 기본값 `FetchType.EAGER`
