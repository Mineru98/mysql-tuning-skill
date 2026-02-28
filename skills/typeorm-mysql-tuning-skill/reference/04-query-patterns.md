# 실전 쿼리 튜닝 패턴

> TypeORM QueryBuilder에서 자주 발생하는 성능 문제 패턴과 해결책

---

## 4.1 좌변 가공 방지

WHERE 절의 컬럼(좌변)에 함수나 연산을 적용하면 인덱스를 사용할 수 없어 풀스캔이 발생한다.
우변(비교값)을 가공하는 방식으로 변환한다.

```typescript
// DB 함수 사용 → 풀스캔 (인덱스 무력화)
const result = await empRepo
  .createQueryBuilder("e")
  .where("DATE_FORMAT(e.hiredate, '%Y-%m') = :ym", { ym: "2021-09" })
  .getMany();

// 범위 조건으로 변환 → 인덱스 사용
const result = await empRepo
  .createQueryBuilder("e")
  .where("e.hiredate >= :start AND e.hiredate < :end", {
    start: "2021-09-01",
    end: "2021-10-01",
  })
  .getMany();
```

---

## 4.2 암묵적 형변환 방지

파라미터 타입이 컬럼 타입과 다르면 MySQL이 암묵적 형변환을 수행하여 인덱스를 사용하지 못한다.

```typescript
// phone 컬럼이 VARCHAR인 경우

// 숫자로 전달 → 암묵적 형변환 → 인덱스 미사용
.where("c.phone = :phone", { phone: 1012340000 })

// 문자열로 전달 → 타입 일치 → 인덱스 사용
.where("c.phone = :phone", { phone: "01012340000" })
```

> TypeScript에서 타입이 `number`로 추론되지 않도록 주의한다. 문자열 컬럼은 항상 문자열로 전달한다.

---

## 4.3 스칼라 서브쿼리 → JOIN 변환

서브쿼리는 행마다 반복 실행되어 느리다. JOIN으로 변환하면 한 번의 실행으로 처리된다.

```typescript
// 서브쿼리 (행마다 반복 실행) → 느림
const emps = await empRepo
  .createQueryBuilder("e")
  .addSelect(
    (qb) => qb.select("d.dname").from(Dept, "d").where("d.deptno = e.deptno"),
    "dname"
  )
  .getRawMany();

// JOIN 방식 → 한 번 실행 → 빠름
const emps = await empRepo
  .createQueryBuilder("e")
  .leftJoinAndSelect("e.dept", "d")
  .getMany();
```

---

## 4.4 Keyset 페이징

OFFSET 방식은 페이지 번호가 커질수록 건너뛸 행을 모두 읽어야 해서 점점 느려진다.
Keyset 방식은 마지막으로 읽은 키 이후부터 바로 조회하여 항상 일정한 성능을 유지한다.

```typescript
// OFFSET 방식 — 페이지 깊어질수록 느림
const page10000 = await orderRepo.find({
  order: { orderId: "ASC" },
  skip: 99990,   // 99990개를 건너뜀 → 내부적으로 모두 읽음
  take: 10,
});

// Keyset 방식 — 항상 일정한 성능
const nextPage = await orderRepo
  .createQueryBuilder("o")
  .where("o.orderId > :lastId", { lastId: 99990 })  // 마지막 ID 이후부터
  .orderBy("o.orderId", "ASC")
  .take(10)
  .getMany();
```

> Keyset 페이징은 이전/다음 방식의 페이지네이션에 적합하다. 임의 페이지 점프가 필요한 경우에는 적용이 어렵다.

---

## 4.5 대량 INSERT

`save()`를 반복 호출하면 건건이 SELECT + INSERT/UPDATE가 발생한다.
`insert().values()`로 Multi-Row INSERT를 사용한다.

```typescript
// save() 반복 — 건건이 INSERT (느림)
for (const item of items) {
  await orderRepo.save(item);
}

// Bulk insert — Multi-Row INSERT (빠름)
await orderRepo
  .createQueryBuilder()
  .insert()
  .into(Order)
  .values(items)          // 배열 전달 → INSERT INTO ... VALUES (...), (...), ...
  .execute();

// chunk 단위 처리 — 메모리 관리 + 트랜잭션 부담 분산
const CHUNK = 1000;
for (let i = 0; i < items.length; i += CHUNK) {
  await orderRepo
    .createQueryBuilder()
    .insert()
    .into(Order)
    .values(items.slice(i, i + CHUNK))
    .execute();
}
```

---

## 4.6 대량 UPDATE/DELETE

한 번에 대량 DELETE/UPDATE를 실행하면 락이 오래 유지되어 다른 쿼리를 블로킹한다.
배치로 나눠서 처리한다.

```typescript
// 한 번에 대량 DELETE → 락 장시간 점유
await orderRepo.delete({ orderDatetime: LessThan("2020-01-01") });

// 배치 DELETE — 1000건씩 나눠서 처리
let affected = 0;
do {
  const result = await dataSource.query(
    `DELETE FROM orders WHERE order_datetime < ? LIMIT 1000`,
    ["2020-01-01"]
  );
  affected = result.affectedRows;
} while (affected > 0);
```

---

## 4.7 트랜잭션 최소화

트랜잭션 범위가 길면 락 보유 시간이 길어지고 동시성이 떨어진다.
트랜잭션 안에는 반드시 필요한 DB 작업만 포함한다.

```typescript
// 트랜잭션을 짧게 유지
await dataSource.transaction(async (manager) => {
  // 필요한 DB 작업만 트랜잭션 안에
  await manager.save(Order, order);
  await manager.update(Inventory, { productId }, { qty: () => "qty - 1" });
});
// 외부 API 호출, 파일 I/O 등은 트랜잭션 밖에서 수행
```

> 트랜잭션 안에서 외부 API를 호출하면 응답 지연 동안 락이 유지된다. 항상 트랜잭션 밖으로 빼낸다.

*MySQL 8.0+ | TypeORM 0.3+ 기준*
