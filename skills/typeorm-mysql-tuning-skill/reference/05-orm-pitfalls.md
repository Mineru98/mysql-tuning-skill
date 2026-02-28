# TypeORM 특유 주의사항

> TypeORM을 사용할 때 성능에 영향을 주는 ORM 특유의 함정과 해결책

---

## 주의사항 목록

| 항목 | 주의 | 해결 |
|------|------|------|
| `find()` 기본 SELECT * | 커버링 인덱스 무력화 | `select` 옵션 또는 QueryBuilder 사용 |
| `eager: true` 관계 | 항상 JOIN → 불필요한 데이터 로딩 | `eager: false` + 필요할 때만 `relations` |
| `lazy: true` 관계 | N+1 발생 위험 | `relations` 또는 `leftJoinAndSelect` |
| `synchronize: true` | 프로덕션에서 스키마 변경 위험 | 프로덕션은 반드시 `false` + migration 사용 |
| `save()` 반복 호출 | 건건이 SELECT + INSERT/UPDATE | `insert().values()` 배치 사용 |

---

## 상세 설명

### find()의 SELECT *

`find()`는 기본적으로 모든 컬럼을 SELECT한다. 커버링 인덱스를 활용하려면 QueryBuilder의 `select()`로 컬럼을 제한해야 한다.

```typescript
// SELECT * — 커버링 인덱스 불가
const emps = await empRepo.find({ where: { deptno: 10 } });

// 필요한 컬럼만 SELECT — 커버링 인덱스 가능
const emps = await empRepo
  .createQueryBuilder("e")
  .select(["e.deptno", "e.job"])
  .where("e.deptno = :deptno", { deptno: 10 })
  .getMany();
```

### eager: true 관계

`eager: true`로 설정된 관계는 `find()`를 호출할 때마다 항상 JOIN이 발생한다. 해당 데이터가 필요 없는 경우에도 JOIN이 실행되어 불필요한 부하가 생긴다.

```typescript
// 항상 dept를 JOIN — 불필요한 데이터 로딩
@ManyToOne(() => Dept, { eager: true })
dept: Dept;

// 권장: eager: false (기본값) + 필요할 때만 relations 지정
@ManyToOne(() => Dept)
dept: Dept;

// 필요할 때만 명시적으로 로딩
const emps = await empRepo.find({ relations: ["dept"] });
```

### lazy: true 관계

`lazy: true` 관계는 접근할 때 자동으로 쿼리가 실행된다. 루프 안에서 접근하면 N+1이 발생한다.

```typescript
// lazy: true — 루프에서 N+1 발생
@ManyToOne(() => Dept, { lazy: true })
dept: Dept;

// 해결: relations 또는 leftJoinAndSelect로 한 번에 로딩
const emps = await empRepo.find({ relations: ["dept"] });
```

### synchronize: true (프로덕션 위험)

`synchronize: true`는 애플리케이션 시작 시 엔티티 정의에 맞춰 DB 스키마를 자동으로 변경한다. 프로덕션에서는 데이터 손실이 발생할 수 있다.

```typescript
// 개발 환경에서만 허용
export const AppDataSource = new DataSource({
  // ...
  synchronize: process.env.NODE_ENV !== "production",
});

// 프로덕션: migration으로 스키마 변경 관리
// typeorm migration:generate, migration:run 사용
```

### save() 반복 호출

`save()`는 내부적으로 PK 존재 여부를 확인하는 SELECT를 먼저 실행한 뒤 INSERT 또는 UPDATE를 실행한다. 루프 안에서 호출하면 2N번의 쿼리가 발생한다.

```typescript
// save() 반복 — 2N번 쿼리 (SELECT + INSERT 각각)
for (const item of items) {
  await orderRepo.save(item);
}

// 배치 INSERT — 1번 쿼리
await orderRepo
  .createQueryBuilder()
  .insert()
  .into(Order)
  .values(items)
  .execute();
```

*MySQL 8.0+ | TypeORM 0.3+ 기준*
