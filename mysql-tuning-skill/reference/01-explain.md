# EXPLAIN 실행계획 읽는 법

## 목차
1. [EXPLAIN 종류](#1-explain-종류)
2. [필드 상세](#2-필드-상세)
3. [type 컬럼 - 접근 방식](#3-type-컬럼---접근-방식)
4. [Extra 컬럼 주요 값](#4-extra-컬럼-주요-값)
5. [key_len으로 복합 인덱스 활용도 판단](#5-key_len으로-복합-인덱스-활용도-판단)
6. [해석 예시](#6-해석-예시)

---

## 1. EXPLAIN 종류

```sql
-- 예상 실행계획 (쿼리를 실행하지 않고 계획만 확인)
EXPLAIN SELECT * FROM emp WHERE deptno = 10;

-- 트리 형태 (조인 구조 파악에 유리)
EXPLAIN FORMAT=TREE SELECT * FROM emp e JOIN dept d ON e.deptno = d.deptno;

-- JSON 형태 (상세 비용 정보 포함)
EXPLAIN FORMAT=JSON SELECT * FROM emp WHERE deptno = 10;

-- 실제 실행계획 (실제로 쿼리를 실행하고 IO/시간까지 측정)
EXPLAIN ANALYZE SELECT * FROM emp WHERE deptno = 10;
```

`EXPLAIN ANALYZE`는 실제로 쿼리를 실행하므로 대용량 테이블에서는 주의해서 사용해야 한다. INSERT/UPDATE/DELETE에도 사용 가능하지만 실제 변경이 발생하므로 트랜잭션 안에서 실행 후 롤백하는 것이 안전하다.

---

## 2. 필드 상세

```
+----+-------------+-------+------+---------------+---------+---------+-------+------+----------+-------+
| id | select_type | table | type | possible_keys | key     | key_len | ref   | rows | filtered | Extra |
+----+-------------+-------+------+---------------+---------+---------+-------+------+----------+-------+
```

| 필드 | 의미 | 핵심 포인트 |
|------|------|-------------|
| **id** | SELECT 실행 순서 | 값이 클수록 먼저 실행. 서브쿼리/UNION이 있으면 여러 id 생성 |
| **select_type** | SELECT 유형 | SIMPLE(단순), PRIMARY(외부), SUBQUERY(서브쿼리), DERIVED(인라인뷰), UNION |
| **table** | 접근 테이블 | 서브쿼리는 `<derivedN>`, UNION은 `<unionM,N>` 형태 |
| **type** | 접근 방식 | **가장 중요한 필드**. 아래 섹션 참조 |
| **possible_keys** | 사용 가능 인덱스 후보 | NULL이면 인덱스 후보 없음 |
| **key** | 실제 사용된 인덱스 | NULL이면 Full Scan 가능성 높음 |
| **key_len** | 사용된 인덱스 길이(Byte) | 복합 인덱스에서 몇 개 컬럼이 활용됐는지 판단 |
| **ref** | 인덱스 비교 대상 | const(상수), 테이블.컬럼, func(함수 결과) |
| **rows** | 예상 읽기 행 수 | 클수록 느릴 가능성. 실제와 다를 수 있음 (통계 기반) |
| **filtered** | WHERE 필터링 비율(%) | 100%면 대부분 통과, 낮으면 많이 걸러짐 |
| **Extra** | 추가 정보 | 아래 섹션 참조 |

### select_type 상세

| 값 | 의미 |
|----|------|
| SIMPLE | 서브쿼리/UNION 없는 단순 SELECT |
| PRIMARY | 서브쿼리를 포함하는 가장 바깥 SELECT |
| SUBQUERY | WHERE 절의 서브쿼리 |
| DERIVED | FROM 절의 서브쿼리 (인라인뷰) |
| UNION | UNION의 두 번째 이후 SELECT |
| DEPENDENT SUBQUERY | 외부 쿼리에 의존하는 서브쿼리 (성능 주의) |

---

## 3. type 컬럼 - 접근 방식

성능이 좋은 순서대로 나열:

| type | 설명 | 언제 발생하는가 | 성능 |
|------|------|----------------|------|
| **system** | 테이블에 1행만 존재 | 시스템 테이블 | ★★★★★ |
| **const** | PK/UNIQUE로 정확히 1행 조회 | `WHERE empno = 7369` (PK) | ★★★★★ |
| **eq_ref** | 조인 시 PK/UNIQUE로 1행 매칭 | `JOIN ON pk = pk` | ★★★★☆ |
| **ref** | 인덱스로 여러 행 조회 | `WHERE deptno = 10` (non-unique index) | ★★★★☆ |
| **ref_or_null** | ref + NULL 조건 포함 | `WHERE col = val OR col IS NULL` | ★★★☆☆ |
| **range** | 인덱스 범위 스캔 | BETWEEN, <, >, IN, LIKE 'S%' | ★★★☆☆ |
| **index** | 인덱스 풀 스캔 | 인덱스 전체를 순서대로 읽음 | ★★☆☆☆ |
| **ALL** | 테이블 풀 스캔 | 인덱스 사용 불가 | ★☆☆☆☆ |

**type=ALL이 나오면 반드시 검토:**
- WHERE 조건 컬럼에 인덱스가 있는가?
- 좌변에 함수/연산이 적용되어 인덱스를 못 타는 건 아닌가?
- 암묵적 형변환이 발생하는 건 아닌가?

---

## 4. Extra 컬럼 주요 값

| Extra | 의미 | 판단 |
|-------|------|------|
| **Using index** | 커버링 인덱스 (데이터 파일 접근 없음) | ✅ 최선 |
| **Using index condition** | 인덱스 컨디션 푸시다운 (ICP) | ✅ 좋음 |
| **Using where** | WHERE 조건으로 행 필터링 | 보통 |
| **Using where; Using index** | 커버링 인덱스 + WHERE 필터링 | ✅ 좋음 |
| **Using temporary** | 임시 테이블 생성 | ⚠️ 튜닝 필요 |
| **Using filesort** | 별도 정렬 수행 | ⚠️ 튜닝 필요 |
| **Using join buffer (hash join)** | Hash Join 사용 | 인덱스 확인 필요 |
| **Using join buffer (BNL)** | Block Nested Loop 사용 | 인덱스 확인 필요 |
| **Impossible WHERE** | WHERE 조건이 항상 거짓 | 쿼리 로직 확인 |
| **Select tables optimized away** | 인덱스로 즉시 결과 반환 | ✅ 최선 |

**Using temporary + Using filesort가 동시에 나오면 튜닝 1순위.** GROUP BY, DISTINCT, ORDER BY에서 인덱스를 활용하지 못할 때 주로 발생한다.

---

## 5. key_len으로 복합 인덱스 활용도 판단

key_len은 바이트 단위이며, 복합 인덱스에서 실제로 몇 개 컬럼이 활용됐는지 알 수 있다.

| 타입 | 바이트 수 | NULL 허용 시 |
|------|----------|-------------|
| INT | 4 | +1 = 5 |
| BIGINT | 8 | +1 = 9 |
| VARCHAR(N) utf8mb4 | N × 4 + 2 | +1 |
| DATETIME | 5 | +1 = 6 |
| CHAR(N) utf8mb4 | N × 4 | +1 |

**예시**: 인덱스 `(deptno INT NOT NULL, job VARCHAR(9) NOT NULL)`
- key_len = 4 → deptno만 사용
- key_len = 4 + (9×4+2) = 42 → deptno + job 모두 사용

---

## 6. 해석 예시

### 예시 1: 좋은 실행계획

```
id: 1 | type: ref | key: idx_deptno | rows: 5 | Extra: Using where
```
→ deptno 인덱스를 사용하여 5건만 읽음. 양호.

### 예시 2: 나쁜 실행계획

```
id: 1 | type: ALL | key: NULL | rows: 100000 | Extra: Using where; Using filesort
```
→ 인덱스 없이 10만건 풀스캔 + 별도 정렬. WHERE/ORDER BY 컬럼에 인덱스 추가 필요.

### 예시 3: 서브쿼리가 포함된 경우

```
id: 1 | select_type: PRIMARY  | type: ALL  | rows: 14
id: 2 | select_type: SUBQUERY | type: ref  | rows: 1
```
→ 외부 쿼리(id=1)가 풀스캔. 서브쿼리(id=2)는 인덱스 사용 중이지만, 외부 행마다 반복 실행될 수 있으므로 JOIN 변환을 검토.

### 예시 4: EXPLAIN FORMAT=TREE 읽기

```
-> Nested loop inner join  (cost=2.05 rows=5)
    -> Index lookup on e using idx_deptno (deptno=10)  (cost=1.05 rows=5)
    -> Single-row index lookup on d using PRIMARY (deptno=e.deptno)  (cost=0.25 rows=1)
```
→ emp를 deptno 인덱스로 5건 조회 후, 각 행에 대해 dept PK로 1건씩 조인. 효율적인 NL Join.
