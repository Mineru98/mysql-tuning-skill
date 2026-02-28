# 인덱스 원리 및 설계

## 목차
1. [InnoDB 인덱스 구조](#1-innodb-인덱스-구조)
2. [클러스터 인덱스 vs 세컨더리 인덱스](#2-클러스터-인덱스-vs-세컨더리-인덱스)
3. [커버링 인덱스](#3-커버링-인덱스)
4. [복합 인덱스와 선두 컬럼 원칙](#4-복합-인덱스와-선두-컬럼-원칙)
5. [선택도와 카디널리티](#5-선택도와-카디널리티)
6. [인덱스가 무시되는 경우](#6-인덱스가-무시되는-경우)
7. [인덱스 설계 실전 가이드](#7-인덱스-설계-실전-가이드)

---

## 1. InnoDB 인덱스 구조

InnoDB는 B+Tree 기반 인덱스를 사용한다. 탐색 시간은 O(log N)이다.

```
         [Branch Node]
        /      |      \
  [Branch]  [Branch]  [Branch]
   /   \     /   \     /   \
[Leaf]◄─►[Leaf]◄─►[Leaf]◄─►[Leaf]   ← Linked List로 연결
```

B+Tree의 특징:
- 모든 Leaf의 깊이가 동일 (균형 트리)
- Branch에는 Key + Pointer만 저장
- 실제 데이터는 Leaf에만 존재
- Leaf끼리 Linked List로 연결되어 범위 스캔에 유리

---

## 2. 클러스터 인덱스 vs 세컨더리 인덱스

```
클러스터 인덱스 (PK)           세컨더리 인덱스
┌──────────┐                  ┌──────────┐
│ Branch   │                  │ Branch   │
│ (Key+Ptr)│                  │ (Key+Ptr)│
└────┬─────┘                  └────┬─────┘
     │                             │
┌────▼─────┐                  ┌────▼─────┐
│ Leaf     │                  │ Leaf     │
│(PK + 전체│◄──►              │(인덱스 키│◄──►
│  행 데이터)│                │  + PK 값)│
└──────────┘                  └──────────┘
```

| 항목 | 클러스터 인덱스 (PK) | 세컨더리 인덱스 |
|------|---------------------|----------------|
| Leaf 저장 내용 | 실제 데이터 행 전체 | 인덱스 키 + PK 값 |
| 테이블당 개수 | 1개 | 여러 개 가능 |
| 물리적 정렬 | PK 순서로 정렬 저장 | 별도 구조 |
| 데이터 접근 | 직접 접근 | PK로 클러스터 인덱스를 다시 조회 (랜덤 I/O) |

세컨더리 인덱스로 조회하면 Leaf에서 PK 값을 얻은 뒤, 클러스터 인덱스에서 실제 데이터를 다시 조회해야 한다. 이 과정이 랜덤 I/O를 유발하므로 **커버링 인덱스**가 중요하다.

InnoDB에서 PK가 없으면 첫 번째 NOT NULL UNIQUE 인덱스를 클러스터 인덱스로 사용하고, 그것도 없으면 내부적으로 숨겨진 Row ID를 생성한다. 그러므로 항상 명시적으로 PK를 지정하는 것이 좋다.

---

## 3. 커버링 인덱스

쿼리에 필요한 모든 컬럼이 인덱스에 포함되어 있으면, 데이터 파일(클러스터 인덱스)에 접근하지 않고 인덱스만으로 결과를 반환할 수 있다. EXPLAIN의 Extra에 `Using index`로 표시된다.

```sql
-- 인덱스: (deptno, job)
CREATE INDEX idx_emp_deptno_job ON emp(deptno, job);

-- ✅ 커버링 인덱스 활용 (SELECT 컬럼이 모두 인덱스에 존재)
SELECT deptno, job FROM emp WHERE deptno = 10;
-- Extra: Using index

-- ❌ 커버링 인덱스 미활용 (ename은 인덱스에 없음)
SELECT deptno, job, ename FROM emp WHERE deptno = 10;
-- Extra: NULL (데이터 파일 접근 필요)
```

커버링 인덱스를 노리고 인덱스에 SELECT 컬럼을 추가하는 전략도 있다:
```sql
-- ename까지 커버하는 인덱스
CREATE INDEX idx_emp_deptno_job_ename ON emp(deptno, job, ename);
```
단, 인덱스가 커지면 INSERT/UPDATE 성능이 저하되므로 읽기 위주 테이블에서 효과적이다.

---

## 4. 복합 인덱스와 선두 컬럼 원칙

### Leftmost Prefix Rule

복합 인덱스는 왼쪽(선두)부터 순서대로만 활용할 수 있다.

인덱스 `(A, B, C)`가 있을 때:

| WHERE 조건 | 인덱스 활용 | 이유 |
|------------|-----------|------|
| `WHERE A = 1` | ✅ A 사용 | 선두 컬럼 포함 |
| `WHERE A = 1 AND B = 2` | ✅ A+B 사용 | 선두부터 연속 |
| `WHERE A = 1 AND B = 2 AND C = 3` | ✅ A+B+C 전체 | 모든 컬럼 포함 |
| `WHERE B = 2` | ❌ 미사용 | 선두 A 없음 |
| `WHERE B = 2 AND C = 3` | ❌ 미사용 | 선두 A 없음 |
| `WHERE A = 1 AND C = 3` | ⚠️ A만 사용 | B가 빠져서 C까지 도달 불가 |
| `WHERE A > 1 AND B = 2` | ⚠️ A만 range | A가 범위 조건이면 B는 인덱스 활용 불가 |

### 복합 인덱스 순서 결정 원칙

```sql
-- 예: WHERE job = 'MANAGER' 쿼리가 빈번

-- ❌ 인덱스 (deptno, job) → job 단독 검색 불가
CREATE INDEX idx1 ON emp(deptno, job);
EXPLAIN SELECT * FROM emp WHERE job = 'MANAGER';
-- type=ALL ❌

-- ✅ 인덱스 (job, deptno) → job 단독 검색 가능
CREATE INDEX idx2 ON emp(job, deptno);
EXPLAIN SELECT * FROM emp WHERE job = 'MANAGER';
-- type=ref ✅
```

**실전 원칙:**
1. WHERE 절에서 **등호(=) 조건으로 자주 사용되는 컬럼**을 선두에 배치
2. **범위 조건**(>, <, BETWEEN)이 사용되는 컬럼은 뒤에 배치 (범위 조건 뒤의 컬럼은 인덱스 활용 불가)
3. ORDER BY/GROUP BY 컬럼도 인덱스 순서와 일치시키면 filesort를 제거할 수 있음
4. 카디널리티가 높은 컬럼을 앞에 두는 것이 일반적으로 유리하지만, **사용 패턴이 최우선**

---

## 5. 선택도와 카디널리티

### 선택도 (Selectivity)

조건에 의해 선택되는 행의 비율. 낮을수록 인덱스가 효과적이다.

```
선택도 = 조건에 맞는 행 수 / 전체 행 수
```

- 선택도 5% 이하: 인덱스 매우 효과적
- 선택도 20% 이상: 옵티마이저가 풀스캔을 선택할 수 있음

### 카디널리티 (Cardinality)

컬럼의 고유 값 개수. 높을수록 인덱스가 효과적이다.

```sql
-- 카디널리티 확인
SELECT
    COUNT(DISTINCT empno) AS empno_card,    -- 14 (높음 → 인덱스 효과적)
    COUNT(DISTINCT deptno) AS deptno_card,  -- 3 (보통)
    COUNT(DISTINCT gender) AS gender_card   -- 2 (낮음 → 인덱스 비효율)
FROM emp;

-- 인덱스 카디널리티 확인
SHOW INDEX FROM emp;
-- Cardinality 컬럼에서 확인 가능
```

### 카디널리티 기반 복합 인덱스 순서 예시

| 인덱스 순서 | empno 검색 | gender 검색 |
|------------|-----------|------------|
| (gender, empno) | ❌ Full Scan | ⚠️ 많은 Row 스캔 |
| (empno, gender) | ✅ 매우 효율적 | ❌ Full Scan |

---

## 6. 인덱스가 무시되는 경우

옵티마이저가 인덱스를 사용하지 않는 주요 상황:

| 상황 | 예시 | 이유 |
|------|------|------|
| 좌변 함수 | `WHERE SUBSTRING(name,1,1) = 'S'` | 인덱스 값이 변환됨 |
| 좌변 연산 | `WHERE sal * 12 > 30000` | 인덱스 값이 변환됨 |
| 암묵적 형변환 | `WHERE varchar_col = 123` | 문자→숫자 변환 발생 |
| LIKE 앞쪽 와일드카드 | `WHERE name LIKE '%ITH'` | 인덱스 정렬 순서 활용 불가 |
| 선택도가 너무 높음 | `WHERE gender = 'M'` (50%) | 풀스캔이 더 효율적이라 판단 |
| 선두 컬럼 누락 | 인덱스(A,B,C)에서 `WHERE B = 1` | Leftmost Prefix Rule 위반 |
| NOT, != 조건 | `WHERE status != 'CANCEL'` | 인덱스 범위 특정 불가 |
| OR (다른 컬럼) | `WHERE col1 = 1 OR col2 = 2` | 두 인덱스를 동시에 활용하기 어려움 |

---

## 7. 인덱스 설계 실전 가이드

### 인덱스 정보 확인 명령

```sql
-- 테이블의 인덱스 목록 확인
SHOW INDEX FROM emp;

-- 테이블 구조 확인
SHOW CREATE TABLE emp;

-- 인덱스 사용 통계 (MySQL 8.0)
SELECT * FROM sys.schema_index_statistics WHERE table_schema = 'scottdb';

-- 사용되지 않는 인덱스 확인
SELECT * FROM sys.schema_unused_indexes WHERE object_schema = 'scottdb';
```

### 인덱스 생성/삭제

```sql
-- 단일 컬럼 인덱스
CREATE INDEX idx_emp_sal ON emp(sal);

-- 복합 인덱스
CREATE INDEX idx_emp_deptno_job ON emp(deptno, job);

-- UNIQUE 인덱스
CREATE UNIQUE INDEX idx_cust_email ON customers(email);

-- 인덱스 삭제
DROP INDEX idx_emp_sal ON emp;

-- 인덱스 추가 (ALTER TABLE 방식)
ALTER TABLE emp ADD INDEX idx_emp_hiredate (hiredate);
```

### 인덱스 설계 시 고려사항

1. **WHERE, JOIN, ORDER BY, GROUP BY에 사용되는 컬럼** 위주로 생성
2. **과도한 인덱스는 쓰기 성능을 저하**시킴 (INSERT/UPDATE/DELETE마다 인덱스도 갱신)
3. **중복 인덱스 제거**: (A, B) 인덱스가 있으면 (A) 단독 인덱스는 불필요
4. **NULL이 많은 컬럼**의 인덱스는 효과가 낮을 수 있음
5. **문자열 컬럼**은 접두어 인덱스를 고려: `CREATE INDEX idx ON tbl(long_text(20))`
