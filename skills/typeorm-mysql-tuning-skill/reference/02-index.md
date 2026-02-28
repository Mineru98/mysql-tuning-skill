# 인덱스 관리

> TypeORM 엔티티 데코레이터로 인덱스를 선언하고, 커버링 인덱스와 선두 컬럼 원칙을 활용하는 방법

---

## 2.1 엔티티 데코레이터로 인덱스 생성

TypeORM에서는 `@Index` 데코레이터로 엔티티에 인덱스를 선언한다.

```typescript
import { Entity, PrimaryGeneratedColumn, Column, Index } from "typeorm";

@Entity()
@Index("idx_emp_deptno_job", ["deptno", "job"])         // 복합 인덱스
@Index("idx_emp_sal", ["sal"])                           // 단일 인덱스
export class Emp {
  @PrimaryGeneratedColumn()
  empno: number;

  @Column()
  ename: string;

  @Index()                   // 컬럼 레벨 단일 인덱스
  @Column()
  deptno: number;

  @Column()
  job: string;

  @Column("decimal", { precision: 10, scale: 2 })
  sal: number;
}
```

### @Index 선언 방식 비교

| 방식 | 예시 | 용도 |
|------|------|------|
| 클래스 레벨 복합 인덱스 | `@Index("name", ["col1", "col2"])` | 복합 인덱스 |
| 클래스 레벨 단일 인덱스 | `@Index("name", ["col"])` | 이름 있는 단일 인덱스 |
| 컬럼 레벨 | `@Index()` (컬럼 위에 선언) | 간단한 단일 인덱스 |

> `synchronize: true`일 때 자동으로 인덱스가 생성된다. 프로덕션에서는 migration을 통해 관리한다.

---

## 2.2 커버링 인덱스 활용 — select 제한

커버링 인덱스는 인덱스만으로 결과를 반환하여 데이터 파일 접근을 없앤다.
TypeORM에서는 `createQueryBuilder`의 `select()`로 조회 컬럼을 제한한다.

```typescript
// 인덱스: (deptno, job)

// 커버링 인덱스 활용 (deptno, job만 조회)
const result = await dataSource.getRepository(Emp)
  .createQueryBuilder("e")
  .select(["e.deptno", "e.job"])      // SELECT 제한 → Using index
  .where("e.deptno = :deptno", { deptno: 10 })
  .getMany();

// select 없이 전체 조회 → 데이터 파일 접근 필요 (커버링 인덱스 불가)
const result2 = await dataSource.getRepository(Emp)
  .find({ where: { deptno: 10 } });
// SELECT * → 커버링 인덱스 불가
```

EXPLAIN에서 `Extra: Using index`가 나오면 커버링 인덱스가 적용된 것이다.

---

## 2.3 선두 컬럼 원칙 주의

복합 인덱스는 선두(첫 번째) 컬럼부터 순서대로 사용해야 인덱스가 동작한다.

```typescript
// 인덱스: (deptno, job)

// 선두 컬럼 포함 → 인덱스 사용
.where("e.deptno = :deptno", { deptno: 10 })

// 선두부터 연속 → 인덱스 사용
.where("e.deptno = :d AND e.job = :j", { d: 10, j: "MANAGER" })

// 선두 컬럼 없음 → 인덱스 미사용 (풀스캔)
.where("e.job = :job", { job: "MANAGER" })
```

### 선두 컬럼 원칙 요약

- 복합 인덱스 `(A, B, C)` 에서 `A`가 WHERE에 없으면 인덱스 미사용
- `A`만 있으면 인덱스 사용, `A + B`면 더 효율적, `A + B + C`면 최적
- `B`나 `C`만 단독으로 조건에 넣으면 인덱스 미사용

*MySQL 8.0+ | TypeORM 0.3+ 기준*
