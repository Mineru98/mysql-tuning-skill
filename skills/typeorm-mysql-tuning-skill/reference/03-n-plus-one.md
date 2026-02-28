# N+1 문제 해결

> TypeORM에서 가장 빈번한 성능 문제인 N+1 쿼리를 진단하고 해결하는 방법

---

## N+1 문제란?

1개의 쿼리로 N개의 행을 가져온 뒤, 각 행마다 추가 쿼리가 N번 발생하는 패턴이다.
예: 직원 10명을 조회한 후 각 직원의 부서를 10번 별도 조회 → 총 11번 쿼리.

`logging: true`를 켜면 콘솔에서 반복되는 SELECT가 보여 바로 발견할 수 있다.

---

## 3.1 Eager Loading (relations / leftJoinAndSelect)

### 문제: lazy: true 설정 시 N+1 발생

```typescript
// 엔티티 정의
@Entity()
export class Emp {
  @ManyToOne(() => Dept, { lazy: true })
  dept: Dept;
}

// N+1 발생 코드
const emps = await empRepo.find();
for (const e of emps) {
  console.log((await e.dept).dname);  // emp 수만큼 쿼리 발생!
}
// SQL: SELECT * FROM emp
// SQL: SELECT * FROM dept WHERE id = 1
// SQL: SELECT * FROM dept WHERE id = 2
// ... (emp 개수만큼 반복)
```

### 해결 1: find()의 relations 옵션

```typescript
// LEFT JOIN으로 한 번에 로딩
const emps = await empRepo.find({
  relations: ["dept"],                // LEFT JOIN 발생
});
// SQL: SELECT emp.*, dept.* FROM emp LEFT JOIN dept ON ...
// → 쿼리 1번으로 해결
```

### 해결 2: QueryBuilder의 leftJoinAndSelect

```typescript
// 명시적 JOIN으로 한 번에 로딩
const emps = await empRepo
  .createQueryBuilder("e")
  .leftJoinAndSelect("e.dept", "d")   // 명시적 LEFT JOIN + SELECT
  .getMany();
```

### relations vs leftJoinAndSelect 비교

| 방식 | 장점 | 단점 |
|------|------|------|
| `find({ relations: [...] })` | 간단한 코드 | 컬럼 선택 불가 (SELECT *) |
| `leftJoinAndSelect` | 컬럼 선택 가능, 복잡한 조건 추가 가능 | 코드가 길어짐 |

---

## 3.2 필요한 컬럼만 가져오기

`relations` 또는 `leftJoinAndSelect`를 사용하더라도, 필요한 컬럼만 가져오면 전송 데이터와 메모리를 줄일 수 있다.

```typescript
// select로 필요한 컬럼만 지정
const emps = await empRepo
  .createQueryBuilder("e")
  .leftJoin("e.dept", "d")                         // JOIN만 (SELECT 제외)
  .select(["e.empno", "e.ename", "d.dname"])        // 필요한 컬럼만
  .where("e.deptno = :deptno", { deptno: 10 })
  .getMany();
```

> `leftJoin` (SELECT 없음) + `select([...])` 조합으로 JOIN은 하되 필요한 컬럼만 선택한다.
> `leftJoinAndSelect`는 해당 엔티티의 모든 컬럼을 SELECT한다.

---

## 진단 체크리스트

- [ ] `logging: true`를 켜고 동일한 테이블에 반복 SELECT가 보이는가?
- [ ] `@ManyToOne`, `@OneToMany` 관계에서 `lazy: true`를 사용하고 있는가?
- [ ] `@OneToMany` 관계에서 `eager: true`를 사용하고 있는가? (항상 JOIN 발생)
- [ ] `find()` 결과를 루프 돌며 관계 엔티티에 접근하는 코드가 있는가?

*MySQL 8.0+ | TypeORM 0.3+ 기준*
