# 트랜잭션, Lock, 동시성

## 목차
1. [격리 수준 (Isolation Level)](#1-격리-수준)
2. [MVCC (다중 버전 동시성 제어)](#2-mvcc)
3. [InnoDB Lock 종류](#3-innodb-lock-종류)
4. [Lock 모니터링 및 대응](#4-lock-모니터링-및-대응)
5. [Deadlock 진단 및 예방](#5-deadlock-진단-및-예방)
6. [트랜잭션 성능 가이드](#6-트랜잭션-성능-가이드)

---

## 1. 격리 수준

```sql
-- 현재 격리 수준 확인
SELECT @@transaction_isolation;

-- 세션 격리 수준 변경
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

| 격리 수준 | Dirty Read | Non-Repeatable Read | Phantom Read | 설명 |
|-----------|-----------|-------------------|-------------|------|
| READ UNCOMMITTED | 발생 | 발생 | 발생 | 커밋 안 된 데이터도 읽음 |
| READ COMMITTED | 방지 | 발생 | 발생 | 커밋된 데이터만 읽음 |
| **REPEATABLE READ** | 방지 | 방지 | InnoDB에서 방지 | MySQL **기본값** |
| SERIALIZABLE | 방지 | 방지 | 방지 | 모든 SELECT에 공유 Lock |

InnoDB는 REPEATABLE READ에서도 MVCC + Gap Lock 조합으로 Phantom Read를 방지한다. 이는 다른 DBMS와 다른 InnoDB의 특징이다.

### 읽기 현상 설명

| 현상 | 설명 |
|------|------|
| **Dirty Read** | 다른 트랜잭션이 커밋하지 않은 변경을 읽음 |
| **Non-Repeatable Read** | 같은 행을 두 번 읽었는데 값이 달라짐 |
| **Phantom Read** | 같은 조건으로 조회했는데 행이 추가/삭제되어 결과 건수가 달라짐 |

---

## 2. MVCC

InnoDB는 MVCC(Multi-Version Concurrency Control)를 통해 읽기와 쓰기가 서로 블로킹되지 않도록 한다.

동작 원리:
- 데이터 변경 시 이전 버전을 **Undo Log**에 보관
- 읽기 트랜잭션은 자신의 시작 시점(스냅샷)에 맞는 버전을 Undo Log에서 읽음
- 쓰기 트랜잭션은 현재 버전에 Lock을 걸고 변경

이점:
- SELECT는 Lock을 걸지 않으므로 읽기-쓰기 간 경합이 없음
- 높은 동시성 처리 가능

주의:
- 장시간 실행되는 트랜잭션은 Undo Log가 계속 쌓여서 디스크 사용량 증가 및 성능 저하
- `SHOW ENGINE INNODB STATUS`에서 History list length가 큰 경우 장기 트랜잭션 확인 필요

---

## 3. InnoDB Lock 종류

### Row-Level Lock

| Lock 종류 | 설명 | 발생 시점 |
|-----------|------|----------|
| **Shared Lock (S)** | 읽기 Lock. 다른 S Lock 허용, X Lock 차단 | `SELECT ... FOR SHARE` |
| **Exclusive Lock (X)** | 쓰기 Lock. 모든 Lock 차단 | `INSERT`, `UPDATE`, `DELETE`, `SELECT ... FOR UPDATE` |

### Gap Lock & Next-Key Lock

REPEATABLE READ에서 Phantom Read를 방지하기 위해 사용된다.

| Lock 종류 | 설명 |
|-----------|------|
| **Record Lock** | 인덱스 레코드 자체에 Lock |
| **Gap Lock** | 인덱스 레코드 사이의 "갭"에 Lock. 새 행의 삽입을 차단 |
| **Next-Key Lock** | Record Lock + Gap Lock. InnoDB의 기본 Lock 단위 |

```sql
-- 예: deptno에 인덱스가 있고, 값이 10, 20, 30일 때
SELECT * FROM emp WHERE deptno = 20 FOR UPDATE;
-- → deptno=20 레코드에 Record Lock
-- → (10, 20) 갭과 (20, 30) 갭에 Gap Lock
-- → 다른 트랜잭션이 deptno=15나 deptno=25를 INSERT 불가
```

Gap Lock을 줄이려면 READ COMMITTED 격리 수준 사용을 고려할 수 있다 (Phantom Read 허용됨).

### Intention Lock (테이블 레벨)

| Lock | 설명 |
|------|------|
| IS (Intention Shared) | 행에 S Lock을 걸겠다는 의도 |
| IX (Intention Exclusive) | 행에 X Lock을 걸겠다는 의도 |

테이블 전체에 대한 Lock(DDL 등)과 행 단위 Lock 간의 호환성을 빠르게 판단하기 위해 사용된다.

---

## 4. Lock 모니터링 및 대응

### Lock 대기 확인

```sql
-- 현재 Lock 대기 중인 트랜잭션
SELECT
    r.trx_id AS waiting_trx_id,
    r.trx_mysql_thread_id AS waiting_thread,
    r.trx_query AS waiting_query,
    b.trx_id AS blocking_trx_id,
    b.trx_mysql_thread_id AS blocking_thread,
    b.trx_query AS blocking_query
FROM information_schema.innodb_lock_waits w
JOIN information_schema.innodb_trx b ON b.trx_id = w.blocking_trx_id
JOIN information_schema.innodb_trx r ON r.trx_id = w.requesting_trx_id;
```

### MySQL 8.0 performance_schema 방식

```sql
-- Lock 대기 상세
SELECT * FROM performance_schema.data_lock_waits;

-- 현재 걸린 Lock 목록
SELECT * FROM performance_schema.data_locks;
```

### 실행 중인 트랜잭션 확인

```sql
-- 활성 트랜잭션 목록
SELECT trx_id, trx_state, trx_started, trx_query,
       trx_rows_locked, trx_rows_modified
FROM information_schema.innodb_trx
ORDER BY trx_started;

-- 프로세스 확인
SHOW PROCESSLIST;

-- 문제 프로세스 Kill
KILL [process_id];
```

### Lock Wait Timeout 설정

```sql
-- Lock 대기 타임아웃 확인 (기본 50초)
SHOW VARIABLES LIKE 'innodb_lock_wait_timeout';

-- 변경
SET SESSION innodb_lock_wait_timeout = 10;
```

---

## 5. Deadlock 진단 및 예방

### Deadlock 진단

```sql
-- 최근 Deadlock 정보 확인
SHOW ENGINE INNODB STATUS;
-- → LATEST DETECTED DEADLOCK 섹션에서 관련 트랜잭션, SQL, Lock 정보 확인
```

InnoDB는 Deadlock을 감지하면 **비용이 적은 트랜잭션을 자동 롤백**한다.

### Deadlock 예방 원칙

1. **트랜잭션을 짧게 유지**: 불필요한 작업을 트랜잭션 밖으로
2. **테이블/행 접근 순서를 통일**: 모든 트랜잭션이 같은 순서로 테이블과 행에 접근
3. **적절한 인덱스**: Lock 범위를 최소화 (인덱스가 없으면 테이블 전체에 Lock)
4. **격리 수준 검토**: 필요하다면 READ COMMITTED로 낮추어 Gap Lock 감소
5. **SELECT ... FOR UPDATE 최소화**: 꼭 필요한 경우에만 사용

### Deadlock 로그 활성화

```sql
-- Deadlock 로그를 에러 로그에 기록 (기본값 OFF)
SET GLOBAL innodb_print_all_deadlocks = ON;
```

---

## 6. 트랜잭션 성능 가이드

### Auto-commit과 성능

```sql
-- 대량 작업 시 auto-commit 비활성화
SET autocommit = 0;
-- ... 여러 DML 수행 ...
COMMIT;
SET autocommit = 1;
```

건건이 COMMIT하면 매번 디스크에 Redo Log를 flush하므로 대량 작업 시 매우 느리다. 배치 단위로 COMMIT하면 성능이 크게 향상된다.

### 장기 트랜잭션 방지

장기 트랜잭션의 문제:
- Undo Log가 쌓여 디스크 공간 소모
- 다른 트랜잭션의 Lock 대기 시간 증가
- MVCC 성능 저하 (오래된 버전을 계속 유지해야 함)

모니터링:
```sql
-- 60초 이상 실행 중인 트랜잭션 조회
SELECT trx_id, trx_state, trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS duration_sec,
       trx_query
FROM information_schema.innodb_trx
WHERE TIMESTAMPDIFF(SECOND, trx_started, NOW()) > 60;
```

### Undo / Redo 로그

| 로그 | 역할 | 성능 영향 |
|------|------|----------|
| **Redo Log** | 커밋된 변경의 복구용 (장애 복구) | innodb_log_file_size가 작으면 빈번한 체크포인트 → I/O 증가 |
| **Undo Log** | 롤백 및 MVCC용 (이전 버전 보관) | 장기 트랜잭션이 있으면 계속 쌓임 → 디스크/성능 문제 |
