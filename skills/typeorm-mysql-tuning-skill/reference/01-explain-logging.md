# 실행계획 확인 및 쿼리 로깅

> TypeORM에서 실행계획(EXPLAIN)을 확인하고 쿼리 로깅을 활성화하는 방법

---

## QueryBuilder의 SQL 확인 (getSql())

실제 실행될 SQL을 DB에 보내기 전에 미리 확인한다.

```typescript
const query = dataSource.getRepository(Emp)
  .createQueryBuilder("e")
  .where("e.deptno = :deptno", { deptno: 10 });

console.log(query.getSql());
// → SELECT ... FROM emp e WHERE e.deptno = ?
```

---

## EXPLAIN 실행

TypeORM에서는 `dataSource.query()`로 EXPLAIN을 직접 실행한다.

```typescript
// EXPLAIN FORMAT=JSON — 실행계획을 JSON 형태로 확인
const explain = await dataSource.query(
  `EXPLAIN FORMAT=JSON SELECT * FROM emp WHERE deptno = ?`, [10]
);
console.log(JSON.stringify(explain, null, 2));

// EXPLAIN ANALYZE — 실제로 쿼리를 실행하고 실측 통계를 반환 (주의: 실제 실행됨)
const analyzeResult = await dataSource.query(
  `EXPLAIN ANALYZE SELECT * FROM emp WHERE deptno = ?`, [10]
);
```

> `EXPLAIN ANALYZE`는 실제로 쿼리를 실행하므로 프로덕션에서 주의한다.

---

## 쿼리 로깅 활성화

`data-source.ts` 또는 DataSource 설정에서 로깅 옵션을 지정한다.

```typescript
// data-source.ts
export const AppDataSource = new DataSource({
  type: "mysql",
  // ...
  logging: ["query", "error"],       // 모든 쿼리 로깅
  // logging: "all",                 // 쿼리 + 파라미터 + 슬로우쿼리 전부
  maxQueryExecutionTime: 1000,       // 1초 이상 쿼리를 슬로우 쿼리로 경고
});
```

### logging 옵션 값 정리

| 값 | 동작 |
|----|------|
| `true` | 모든 쿼리 콘솔 출력 (개발 환경 기본 권장) |
| `["query", "error"]` | 쿼리와 에러만 로깅 |
| `"all"` | 쿼리, 파라미터, 슬로우 쿼리 전부 |
| `false` | 로깅 비활성화 (프로덕션 기본) |

> `logging: true`만 켜도 콘솔에 실행 SQL이 출력되므로 N+1 문제를 쉽게 발견할 수 있다.

### maxQueryExecutionTime

지정한 밀리초를 초과하는 쿼리를 자동으로 경고 로그로 출력한다.

```typescript
maxQueryExecutionTime: 1000,  // 1000ms(1초) 이상 걸리는 쿼리 경고
```

---

## 활용 흐름

1. 개발 환경: `logging: true` + `maxQueryExecutionTime: 500` 으로 슬로우 쿼리 감지
2. `getSql()`로 실제 발생 SQL 확인
3. 느린 쿼리에 `EXPLAIN FORMAT=JSON` 적용하여 실행계획 분석
4. `type: ALL` (풀스캔) 또는 `Using filesort`, `Using temporary` 확인

*MySQL 8.0+ | TypeORM 0.3+ 기준*
