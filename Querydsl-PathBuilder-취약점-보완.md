## 문제 발견

Querydsl에서 동적 정렬을 구현하기 위해 PathBuilder와 OrderSpecifier를 사용했다.  
그러나 해당 방식은 취약점이 있는 방식이다.
[Querydsl 취약점](https://osv.dev/vulnerability/GHSA-6q3q-6v5j-h6vg)

## HQL Injection 시나리오

```java
private OrderSpecifier<?> createOrderSpecifier(Pageable pageable) {
    if (!pageable.getSort().isSorted()) {
        return null;
    }

    Sort.Order order = pageable.getSort().iterator().next();
    PathBuilder pathBuilder = new PathBuilder(reservationHistory.getType(), reservationHistory.getMetadata());

    return new OrderSpecifier(order.isAscending() ? Order.ASC : Order.DESC, pathBuilder.get(order.getProperty()));
}
```

예를 들어 유저가 다음의 입력값을 넣는다.
`http://localhost:8080/api/admin/reservations?page=1&size=10&sortBy=sn, select(sleep(9999))`

```
from
        reservation_history rh1_0 
    order by
        rh1_0.sn,
        (select
            sleep(9999)) desc 
    limit
        ?, ?
```
서버는 대기하고 만약 여러 컴퓨터로 요청을 넣으면 커넥션풀이 고갈되어 서버가 응답 불가 상태가 된다.

## 해결

문제의 원인은 유저가 입력한 값이 곧바로 PathBuilder로 들어가 그대로 쿼리가 된다는 것인데 이를 막기위한 방법으로는 화이트 리스트가 있다.
ENUM 타입으로 설정해 안전한, 실제 존재하는 컬럼으로만 정렬되도록 수정한다.

```java
@Getter
@AllArgsConstructor
public enum ReservationSortType {
    SN(QReservationHistory.reservationHistory.sn),
    CREATEDAT(QReservationHistory.reservationHistory.createdAt),
    STRTDT(QReservationHistory.reservationHistory.strtDt);

    private final Expression<? extends Comparable> path;
}
```
```java
@Getter
@AllArgsConstructor
public enum SortDirection {
    ASC(Order.ASC),
    DESC(Order.DESC);

    private final Order querydslOrder;
}
```
```java
Pageable pageable = requestDTO.getPageable();
    OrderSpecifier<?> orderSpecifier = new OrderSpecifier<>(
            requestDTO.getSortDir().getQuerydslOrder(),
             requestDTO.getSortBy().getPath());
```
이렇게 해서 취약점을 보완할 수 있다.