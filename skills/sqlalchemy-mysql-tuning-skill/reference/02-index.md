# 인덱스 관리 — 모델 인덱스 선언 및 커버링 인덱스 활용

> SQLAlchemy ORM 모델에서 인덱스를 선언하고 커버링 인덱스를 활용하는 방법

---

## 1. 모델에서 인덱스 선언

### 1.1 컬럼 레벨 인덱스

```python
from sqlalchemy import Column, Integer, String, Numeric
from sqlalchemy.orm import DeclarativeBase

class Base(DeclarativeBase):
    pass

class Emp(Base):
    __tablename__ = "emp"

    empno  = Column(Integer, primary_key=True)
    ename  = Column(String(50))
    deptno = Column(Integer, index=True)   # 컬럼 레벨 단일 인덱스
    job    = Column(String(50))
    sal    = Column(Numeric(10, 2))
```

- `index=True`: 해당 컬럼에 단일 인덱스를 생성한다

### 1.2 테이블 레벨 복합 인덱스

```python
from sqlalchemy import Column, Integer, String, Numeric, Index
from sqlalchemy.orm import DeclarativeBase

class Base(DeclarativeBase):
    pass

class Emp(Base):
    __tablename__ = "emp"
    __table_args__ = (
        Index("idx_emp_deptno_job", "deptno", "job"),   # 복합 인덱스
        Index("idx_emp_sal", "sal"),                      # 단일 인덱스
    )

    empno  = Column(Integer, primary_key=True)
    ename  = Column(String(50))
    deptno = Column(Integer)
    job    = Column(String(50))
    sal    = Column(Numeric(10, 2))
```

- `__table_args__`에 `Index` 객체를 튜플로 나열한다
- 복합 인덱스는 선두 컬럼부터 순서대로 나열한다 (선두 컬럼이 WHERE 조건에 있어야 인덱스를 탄다)

---

## 2. 커버링 인덱스 활용 — 컬럼 지정 조회

커버링 인덱스는 쿼리에 필요한 모든 컬럼이 인덱스에 포함되어 데이터 파일 접근 없이 인덱스만으로 결과를 반환하는 최적화 기법이다.

```python
from sqlalchemy import select

# ✅ 커버링 인덱스 활용
# 인덱스: (deptno, job)
stmt = select(Emp.deptno, Emp.job).where(Emp.deptno == 10)
# → SELECT emp.deptno, emp.job FROM emp WHERE emp.deptno = :deptno_1
# → 인덱스만으로 결과 반환 (Extra: Using index)

# ❌ 전체 컬럼 → 커버링 인덱스 불가
stmt = select(Emp).where(Emp.deptno == 10)
# → SELECT emp.empno, emp.ename, emp.deptno, emp.job, emp.sal FROM emp ...
# → 인덱스로 행을 찾은 후 데이터 파일에서 나머지 컬럼을 추가로 읽음
```

### 핵심 원칙

| 패턴 | 커버링 인덱스 | 비고 |
|------|:---:|------|
| `select(Emp.deptno, Emp.job)` | 가능 | 인덱스 컬럼만 조회 |
| `select(Emp)` | 불가 | SELECT * 와 동일 |
| `select(Emp.empno)` | PK만 | PK는 항상 인덱스에 포함 |

---

*MySQL 8.0+ | SQLAlchemy 2.0+ 기준*
