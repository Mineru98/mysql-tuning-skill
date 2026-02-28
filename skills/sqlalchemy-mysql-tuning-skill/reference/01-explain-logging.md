# 실행계획 확인 — SQL 로깅 및 EXPLAIN

> SQLAlchemy에서 실행되는 실제 SQL을 확인하고 EXPLAIN으로 실행계획을 분석하는 방법

---

## 1. Engine echo 설정 — SQL 로깅 활성화

```python
from sqlalchemy import create_engine, text

engine = create_engine(
    "mysql+pymysql://user:pass@localhost/db",
    echo=True,         # SQL 로깅 (개발용)
    # echo="debug",    # 바인드 파라미터까지 출력
)
```

- `echo=True`: 실행되는 모든 SQL을 표준 출력(stdout)에 기록한다
- `echo="debug"`: SQL + 바인드 파라미터까지 상세 출력한다
- 프로덕션에서는 `echo=False`(기본값)로 설정한다

---

## 2. EXPLAIN 직접 실행

```python
from sqlalchemy import create_engine, text

# EXPLAIN 실행
with engine.connect() as conn:
    result = conn.execute(
        text("EXPLAIN FORMAT=JSON SELECT * FROM emp WHERE deptno = :d"),
        {"d": 10}
    )
    print(result.fetchone()[0])
```

- `FORMAT=JSON`: 트리 구조로 가독성 높은 실행계획 출력
- `FORMAT=TRADITIONAL`(기본): 테이블 형태 출력

---

## 3. ORM 쿼리의 SQL 문자열 확인

```python
from sqlalchemy.orm import Session
from sqlalchemy import select

stmt = select(Emp).where(Emp.deptno == 10)
print(stmt.compile(engine, compile_kwargs={"literal_binds": True}))
```

- `literal_binds=True`: 바인드 파라미터를 실제 값으로 치환해서 출력한다
- 출력된 SQL을 직접 DB 클라이언트에 붙여넣어 EXPLAIN을 실행할 수 있다

---

## 4. 쿼리 이벤트 리스너로 슬로우 쿼리 감지

```python
import time
from sqlalchemy import event

@event.listens_for(engine, "before_cursor_execute")
def before_cursor_execute(conn, cursor, statement, parameters, context, executemany):
    conn.info["query_start_time"] = time.time()

@event.listens_for(engine, "after_cursor_execute")
def after_cursor_execute(conn, cursor, statement, parameters, context, executemany):
    elapsed = time.time() - conn.info["query_start_time"]
    if elapsed > 1.0:  # 1초 이상
        print(f"[SLOW QUERY] {elapsed:.2f}s: {statement[:200]}")
```

- `before_cursor_execute`: 쿼리 실행 직전에 시작 시각을 기록한다
- `after_cursor_execute`: 실행 후 경과 시간을 계산하고 임계값 초과 시 로깅한다
- 임계값(`1.0`)은 환경에 맞게 조정한다

---

*MySQL 8.0+ | SQLAlchemy 2.0+ 기준*
