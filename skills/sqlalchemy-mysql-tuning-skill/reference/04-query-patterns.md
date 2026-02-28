# 실전 쿼리 튜닝 패턴

> SQLAlchemy ORM에서 자주 발생하는 성능 문제 패턴과 해결 방법

---

## 4.1 좌변 가공 방지

인덱스 컬럼에 함수를 적용하면 인덱스를 사용할 수 없다. 비교 값(우변)을 가공해야 한다.

```python
from sqlalchemy import func, select

# ❌ 좌변 함수 → 풀스캔 (인덱스 무력화)
stmt = select(Emp).where(func.date_format(Emp.hiredate, "%Y-%m") == "2021-09")

# ✅ 범위 조건으로 변환 → 인덱스 사용
stmt = select(Emp).where(
    Emp.hiredate >= "2021-09-01",
    Emp.hiredate < "2021-10-01",
)
```

**원칙**: `WHERE 함수(컬럼) = 값` → `WHERE 컬럼 >= 값1 AND 컬럼 < 값2`

---

## 4.2 암묵적 형변환 방지

컬럼 타입과 다른 Python 타입을 전달하면 MySQL이 암묵적으로 형변환을 수행해 인덱스를 타지 않는다.

```python
# phone 컬럼이 VARCHAR 타입인 경우

# ❌ int 전달 → MySQL이 VARCHAR를 int로 형변환 → 인덱스 무력화
stmt = select(Customer).where(Customer.phone == 1012340000)

# ✅ str 전달 → 타입 일치 → 인덱스 사용
stmt = select(Customer).where(Customer.phone == "01012340000")
```

**원칙**: Python 값의 타입을 DB 컬럼 타입과 맞춘다.

---

## 4.3 서브쿼리 → JOIN 변환

상관 서브쿼리(correlated subquery)는 외부 쿼리 행마다 반복 실행되어 성능이 나쁘다.

```python
from sqlalchemy import func, select

# ❌ 상관 서브쿼리 — 행마다 반복 실행
subq = (
    select(func.count())
    .where(Emp.deptno == Emp.deptno)
    .correlate(Emp)
    .scalar_subquery()
)
stmt = select(Emp.empno, Emp.ename, subq.label("cnt"))

# ✅ GROUP BY + JOIN — 한 번에 집계 후 조인
dept_cnt = (
    select(Emp.deptno, func.count().label("cnt"))
    .group_by(Emp.deptno)
    .subquery()
)
stmt = (
    select(Emp.empno, Emp.ename, dept_cnt.c.cnt)
    .join(dept_cnt, Emp.deptno == dept_cnt.c.deptno)
)
```

---

## 4.4 Keyset 페이징

OFFSET 방식은 건너뛸 행까지 모두 읽어야 해서 뒤로 갈수록 느려진다.

```python
# ❌ OFFSET 방식 — 99990번째 행까지 모두 읽음
stmt = select(Order).order_by(Order.order_id).offset(99990).limit(10)

# ✅ Keyset 방식 — 마지막으로 본 ID 이후부터 바로 읽음
stmt = (
    select(Order)
    .where(Order.order_id > last_seen_id)
    .order_by(Order.order_id)
    .limit(10)
)
```

- `last_seen_id`: 이전 페이지의 마지막 행 ID를 클라이언트가 보관한다
- `order_id` 컬럼에 인덱스가 있어야 효과적이다
- 임의 페이지 이동이 필요한 경우에는 OFFSET을 사용해야 한다

---

## 4.5 대량 INSERT

개별 `session.add()` 반복은 행마다 별도 INSERT를 발생시킨다.

```python
# ❌ add() 반복 — 건건이 INSERT
for item in items:
    session.add(Order(**item))
session.commit()

# ✅ bulk_insert_mappings — Multi-Row INSERT (SQLAlchemy 1.x/2.x 호환)
session.bulk_insert_mappings(Order, items)
session.commit()

# ✅ SQLAlchemy 2.0+ insert().values() — 가장 빠름 (ORM 이벤트 지원)
from sqlalchemy import insert
session.execute(insert(Order), items)    # executemany 또는 multi-row
session.commit()

# ✅ Core level — 최대 성능 (ORM 오버헤드 완전 제거)
with engine.begin() as conn:
    conn.execute(Order.__table__.insert(), items)
```

| 방법 | ORM 이벤트 | 성능 | 비고 |
|------|:---:|------|------|
| `session.add()` 반복 | O | 느림 | 소량에만 적합 |
| `bulk_insert_mappings` | X | 빠름 | 1.x/2.x 호환 |
| `insert(Order), items` | O | 빠름 | 2.0+ 권장 |
| Core `__table__.insert()` | X | 최고 | ORM 완전 우회 |

---

## 4.6 대량 DELETE

한 번에 대량 DELETE는 Lock을 장시간 점유한다.

```python
from sqlalchemy import delete, text

# ❌ 한 번에 대량 DELETE — 테이블/행 Lock 장시간 유지
session.execute(
    delete(Order).where(Order.order_datetime < "2020-01-01")
)

# ✅ 배치 DELETE — 소량씩 나눠서 삭제
while True:
    result = session.execute(text(
        "DELETE FROM orders WHERE order_datetime < :cutoff LIMIT 1000"
    ), {"cutoff": "2020-01-01"})
    session.commit()
    if result.rowcount == 0:
        break
```

- `LIMIT 1000`: 한 번에 삭제할 행 수를 제한해 Lock 시간을 최소화한다
- 각 배치마다 `commit()`을 호출해 트랜잭션을 짧게 유지한다
- `rowcount == 0`이면 삭제할 행이 없으므로 종료한다

---

## 4.7 세션/커넥션 관리

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

engine = create_engine(
    "mysql+pymysql://user:pass@localhost/db",
    pool_size=10,               # 커넥션 풀 크기
    max_overflow=20,            # 풀 초과 시 추가 허용 커넥션 수
    pool_recycle=3600,          # 1시간마다 커넥션 재생성 (MySQL wait_timeout 대응)
    pool_pre_ping=True,         # 사용 전 커넥션 유효성 검사 (끊어진 커넥션 방지)
)

SessionLocal = sessionmaker(bind=engine)

# ✅ 세션을 짧게 사용 — with 문으로 자동 close
with SessionLocal() as session:
    # 작업 수행
    session.commit()
# 자동 close
```

### 커넥션 풀 주요 파라미터

| 파라미터 | 설명 | 권장값 |
|----------|------|--------|
| `pool_size` | 유지할 커넥션 수 | CPU 코어 수 × 2 |
| `max_overflow` | 풀 초과 시 추가 허용 수 | `pool_size` 이하 |
| `pool_recycle` | 커넥션 재생성 주기(초) | 3600 (MySQL wait_timeout 미만) |
| `pool_pre_ping` | 사용 전 유효성 검사 | True |

---

*MySQL 8.0+ | SQLAlchemy 2.0+ 기준*
