# N+1 문제 해결 — Eager Loading 전략

> SQLAlchemy의 lazy loading 기본값으로 인한 N+1 문제를 진단하고 Eager Loading으로 해결하는 방법

---

## 1. N+1 문제란?

ORM이 관계(relationship)에 접근할 때마다 별도의 SELECT를 발생시키는 문제다.

```python
from sqlalchemy.orm import relationship
from sqlalchemy import Column, Integer, String, ForeignKey

class Emp(Base):
    __tablename__ = "emp"
    empno  = Column(Integer, primary_key=True)
    deptno = Column(Integer, ForeignKey("dept.deptno"))
    dept   = relationship("Dept", lazy="select")   # 기본: lazy loading

class Dept(Base):
    __tablename__ = "dept"
    deptno = Column(Integer, primary_key=True)
    dname  = Column(String(50))
```

```python
with Session(engine) as session:
    # ❌ N+1 발생
    emps = session.scalars(select(Emp)).all()
    for e in emps:
        print(e.dept.dname)   # emp 행마다 SELECT on dept → N번 추가 실행
```

- Emp가 100건이면 Dept SELECT가 100번 추가 발생한다
- `lazy="select"`는 SQLAlchemy의 기본값이므로 의식적으로 방지해야 한다

---

## 2. Eager Loading 전략

### 2.1 joinedload — LEFT JOIN으로 한 번에 로드 (N:1, 1:1 관계에 적합)

```python
from sqlalchemy.orm import joinedload, Session
from sqlalchemy import select

with Session(engine) as session:
    # ✅ joinedload: LEFT JOIN으로 한 번에 가져옴
    stmt = select(Emp).options(joinedload(Emp.dept))
    emps = session.scalars(stmt).unique().all()
    # → SELECT emp.*, dept.* FROM emp LEFT JOIN dept ON emp.deptno = dept.deptno
```

- 1번의 JOIN 쿼리로 Emp와 Dept를 동시에 로드한다
- `.unique()`를 반드시 호출해야 JOIN으로 인한 중복 행을 제거한다
- N:1, 1:1 관계에 적합하다

### 2.2 selectinload — WHERE IN으로 로드 (1:N 컬렉션에 적합)

```python
from sqlalchemy.orm import selectinload

with Session(engine) as session:
    # ✅ selectinload: SELECT ... WHERE deptno IN (...) 로 가져옴
    stmt = select(Dept).options(selectinload(Dept.emps))
    depts = session.scalars(stmt).unique().all()
    # → SELECT * FROM dept
    # → SELECT * FROM emp WHERE emp.deptno IN (10, 20, 30)
```

- 2번의 쿼리로 처리한다 (부모 로드 → 자식 일괄 로드)
- 1:N 컬렉션 관계에 적합하다
- JOIN으로 인한 카르테시안 곱 문제가 없다

### 2.3 subqueryload — 서브쿼리로 로드 (1:N 대량 데이터)

```python
from sqlalchemy.orm import subqueryload

stmt = select(Dept).options(subqueryload(Dept.emps))
```

- 서브쿼리를 사용해 자식 데이터를 로드한다
- 대량 데이터 1:N 관계에서 selectinload 대비 성능 이점이 있는 경우도 있다

---

## 3. Eager Loading 전략 비교

| 전략 | 생성 SQL | 적합한 관계 | 비고 |
|------|----------|------------|------|
| `joinedload` | LEFT JOIN | N:1, 1:1 | `.unique()` 필수 |
| `selectinload` | WHERE id IN (...) | 1:N (컬렉션) | 가장 일반적 선택 |
| `subqueryload` | 서브쿼리 | 1:N (대량) | 경우에 따라 빠름 |
| `lazyload` (기본) | 접근 시 별도 쿼리 | 거의 접근 안 하는 관계 | N+1 위험 |

---

## 4. 필요한 컬럼만 로드

관계 전체를 로드하는 대신 필요한 컬럼만 명시적으로 JOIN해서 가져올 수 있다.

```python
from sqlalchemy import select

# ✅ 필요 컬럼만 — 가볍고 커버링 인덱스 가능
stmt = (
    select(Emp.empno, Emp.ename, Dept.dname)
    .join(Dept, Emp.deptno == Dept.deptno)
    .where(Emp.deptno == 10)
)
rows = session.execute(stmt).all()
# → Row 튜플 반환 (ORM 엔티티가 아님)
# → SELECT emp.empno, emp.ename, dept.dname FROM emp
#    JOIN dept ON emp.deptno = dept.deptno WHERE emp.deptno = :deptno_1
```

- `session.execute(stmt).all()`: Row 튜플 리스트를 반환한다 (`session.scalars`와 다름)
- ORM 엔티티가 필요 없고 읽기 전용이라면 이 패턴이 가장 가볍다

---

*MySQL 8.0+ | SQLAlchemy 2.0+ 기준*
