# SQLAlchemy 특유 주의사항

> SQLAlchemy를 사용할 때 성능 문제를 유발하는 ORM 고유의 함정들

---

## 주의사항 요약표

| 항목 | 주의 | 해결 |
|------|------|------|
| `lazy="select"` (기본) | N+1 | `joinedload` / `selectinload` 명시 |
| `select(Emp)` | SELECT * → 커버링 인덱스 무력화 | 필요 컬럼만 `select(Emp.col1, ...)` |
| `session.add()` 반복 | 느린 개별 INSERT | `bulk_insert_mappings` 또는 Core insert |
| 세션 장기 보유 | Lock 장시간 유지 | `with` 문 사용, 짧은 세션 |
| `pool_recycle` 미설정 | MySQL이 idle 커넥션 끊음 | `pool_recycle=3600` 설정 |
| `expire_on_commit=True` (기본) | commit 후 속성 접근 시 추가 SELECT | 읽기 전용이면 `expire_on_commit=False` |

---

## 항목별 상세 설명

### lazy="select" (기본값)

모든 `relationship()`의 기본 로딩 전략이 `lazy="select"`이다. 관계에 처음 접근하는 순간 별도의 SELECT가 실행된다.

```python
# 기본값 — N+1 위험
dept = relationship("Dept", lazy="select")

# 해결: 쿼리 시점에 명시적 Eager Loading 옵션 사용
stmt = select(Emp).options(joinedload(Emp.dept))
```

### select(Emp) — SELECT * 와 동일

`select(Model)` 형태는 모든 컬럼을 조회한다. 커버링 인덱스를 활용할 수 없다.

```python
# ❌ 모든 컬럼 조회
stmt = select(Emp)

# ✅ 필요 컬럼만 조회
stmt = select(Emp.empno, Emp.ename)
```

### session.add() 반복

루프 안에서 `session.add()`를 호출하면 행마다 개별 INSERT가 발생한다. `bulk_insert_mappings` 또는 `insert(Model), items`를 사용한다.

### 세션 장기 보유

세션을 오랫동안 열어두면 트랜잭션이 길어지고 MySQL의 InnoDB Lock을 장시간 점유한다. `with SessionLocal() as session:` 패턴으로 세션 범위를 최소화한다.

### pool_recycle 미설정

MySQL의 `wait_timeout`(기본 8시간)이 지나면 MySQL 서버가 idle 커넥션을 끊는다. SQLAlchemy가 이미 끊어진 커넥션을 재사용하면 `OperationalError`가 발생한다.

```python
engine = create_engine(
    url,
    pool_recycle=3600,   # 1시간마다 커넥션 재생성
    pool_pre_ping=True,  # 사용 전 유효성 검사 추가 보호
)
```

### expire_on_commit=True (기본값)

`session.commit()` 후 세션 내 모든 ORM 객체가 expired 상태가 된다. 이후 해당 객체의 속성에 접근하면 추가 SELECT가 발생한다.

```python
# 읽기 전용 API 등에서 commit 후 객체 접근이 없으면 비활성화 가능
SessionLocal = sessionmaker(bind=engine, expire_on_commit=False)
```

- `expire_on_commit=False`: commit 후에도 객체가 메모리 상태를 유지한다
- 쓰기 작업이 있는 경우 주의: DB 상태와 메모리 상태가 불일치할 수 있다

---

*MySQL 8.0+ | SQLAlchemy 2.0+ 기준*
