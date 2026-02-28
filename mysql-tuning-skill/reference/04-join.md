# 조인 전략 및 순서 최적화

## 목차
1. [MySQL 조인 알고리즘](#1-mysql-조인-알고리즘)
2. [드라이빙 / 드리븐 테이블](#2-드라이빙--드리븐-테이블)
3. [조인 순서 강제 (STRAIGHT_JOIN)](#3-조인-순서-강제)
4. [ON vs WHERE 조건 차이](#4-on-vs-where-조건-차이)
5. [Anti Join / Semi Join](#5-anti-join--semi-join)
6. [실전 조인 튜닝 시나리오](#6-실전-조인-튜닝-시나리오)

---

## 1. MySQL 조인 알고리즘

### Nested Loop Join (NLJ)

외부(드라이빙) 테이블의 1행마다 내부(드리븐) 테이블을 인덱스로 조회한다.

```
외부 테이블 (10건)
  └─ 각 행마다 → 내부 테이블 인덱스 조회 (1건씩)
  = 총 10번의 인덱스 조회
```

적합한 상황: 드리븐 테이블에 인덱스가 있고, 드라이빙 테이블 결과가 적을 때

### Block Nested Loop (BNL) - MySQL 8.0.18 이전

외부 테이블을 블록(join_buffer_size) 단위로 메모리에 올려서 내부 테이블과 한꺼번에 비교한다. NLJ보다 내부 루프 반복 횟수를 줄인다.

### Hash Join - MySQL 8.0.18+

작은 테이블로 메모리에 해시 테이블을 빌드(Build)하고, 큰 테이블을 스캔(Probe)하며 해시 함수로 매핑한다.

```
작은 테이블 → [Hash Table Build]
큰 테이블 → [Scan & Probe] → 매칭 결과
```

적합한 상황:
- 인덱스가 없는 등가 조인 (=)
- 대용량 테이블 간 조인
- 8.0.18 이전의 BNL을 대체

```sql
-- Hash Join 확인
EXPLAIN FORMAT=TREE
SELECT * FROM emp e JOIN dept d ON e.deptno = d.deptno;
-- → Hash join, Inner join 등으로 표시됨
```

| 조인 방식 | 인덱스 필요 | 적합 데이터량 | 조인 조건 |
|-----------|-----------|-------------|----------|
| NLJ | ✅ 드리븐 테이블에 필요 | 소~중량 | 모든 조건 |
| Hash Join | ❌ 불필요 | 대용량 | 등가(=)만 |

---

## 2. 드라이빙 / 드리븐 테이블

| 용어 | 의미 | 원칙 |
|------|------|------|
| 드라이빙(외부) 테이블 | 먼저 읽는 테이블 | **WHERE로 필터링 후 결과 건수가 적은 테이블**이 유리 |
| 드리븐(내부) 테이블 | 반복 조회되는 테이블 | **조인 키에 인덱스가 있어야** 함 |

옵티마이저가 대부분 최적의 순서를 선택하지만, 통계가 부정확하거나 복잡한 쿼리에서는 잘못된 순서를 선택할 수 있다.

```sql
-- EXPLAIN으로 조인 순서 확인
-- 결과의 첫 번째 행이 드라이빙 테이블
EXPLAIN SELECT * FROM emp e JOIN dept d ON e.deptno = d.deptno;
```

---

## 3. 조인 순서 강제

### STRAIGHT_JOIN

FROM 절에 나열된 순서대로 조인을 강제한다.

```sql
-- 옵티마이저 기본 순서 (잘못 선택할 수 있음)
SELECT * FROM orders o JOIN customers c ON o.customer_id = c.customer_id
WHERE c.grade = 'VIP' AND o.status = 'COMPLETE';

-- STRAIGHT_JOIN으로 customers를 먼저 읽도록 강제
SELECT *
FROM customers c
STRAIGHT_JOIN orders o ON o.customer_id = c.customer_id
WHERE c.grade = 'VIP' AND o.status = 'COMPLETE';
```

STRAIGHT_JOIN 사용 시 주의:
- 반드시 EXPLAIN으로 전후 비교 확인
- 데이터 분포가 변하면 오히려 역효과가 날 수 있으므로 주기적 검증 필요
- 옵티마이저 힌트(`/*+ JOIN_ORDER(c, o) */`)도 8.0에서 사용 가능

### MySQL 8.0 옵티마이저 힌트

```sql
-- 조인 순서 힌트
SELECT /*+ JOIN_ORDER(c, o) */ *
FROM customers c
JOIN orders o ON o.customer_id = c.customer_id
WHERE c.grade = 'VIP';

-- 특정 테이블에 인덱스 사용 강제
SELECT /*+ INDEX(e idx_emp_deptno) */ *
FROM emp e WHERE deptno = 10;

-- 특정 테이블에 인덱스 사용 금지
SELECT /*+ NO_INDEX(e idx_emp_deptno) */ *
FROM emp e WHERE deptno = 10;

-- Hash Join 강제
SELECT /*+ HASH_JOIN(e, d) */ *
FROM emp e JOIN dept d ON e.deptno = d.deptno;

-- Hash Join 금지 (NLJ 유도)
SELECT /*+ NO_HASH_JOIN(e, d) */ *
FROM emp e JOIN dept d ON e.deptno = d.deptno;
```

---

## 4. ON vs WHERE 조건 차이

INNER JOIN에서는 ON과 WHERE의 결과가 동일하지만, OUTER JOIN에서는 결과가 달라진다.

```sql
-- LEFT JOIN에서 ON 조건: 조인 시 필터 (NULL 행 유지)
SELECT e.ename, d.dname
FROM emp e
LEFT JOIN dept d ON e.deptno = d.deptno AND d.loc = 'DALLAS';
-- → 모든 emp가 출력됨. DALLAS가 아닌 부서는 dname이 NULL

-- LEFT JOIN에서 WHERE 조건: 조인 후 필터 (NULL 행 제거)
SELECT e.ename, d.dname
FROM emp e
LEFT JOIN dept d ON e.deptno = d.deptno
WHERE d.loc = 'DALLAS';
-- → DALLAS 부서 사원만 출력 (사실상 INNER JOIN과 동일)
```

---

## 5. Anti Join / Semi Join

### Semi Join (EXISTS)

외부 테이블에서 내부 테이블에 **존재하는** 행만 반환. 내부 테이블에 매칭이 하나라도 있으면 즉시 반환한다.

```sql
-- 주문이 있는 고객
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);
```

### Anti Join (NOT EXISTS)

외부 테이블에서 내부 테이블에 **존재하지 않는** 행만 반환.

```sql
-- 주문이 없는 고객
SELECT * FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- LEFT JOIN + IS NULL 방식 (같은 결과)
SELECT c.*
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.customer_id IS NULL;
```

NOT IN 주의사항:
```sql
-- ⚠️ NOT IN은 서브쿼리에 NULL이 있으면 결과가 0건이 됨
SELECT * FROM emp WHERE deptno NOT IN (SELECT deptno FROM dept WHERE deptno IS NULL);
-- → 0건 반환! NOT EXISTS 사용이 안전
```

---

## 6. 실전 조인 튜닝 시나리오

### 시나리오: 대용량 주문에서 VIP 고객 조회

ORDERS = 1,000,000건, CUSTOMERS = 100,000건, VIP 고객 = 1% (1,000명)

```sql
-- 필요한 인덱스
CREATE INDEX idx_customers_grade ON customers(grade);
CREATE INDEX idx_orders_status_customer_id ON orders(status, customer_id);
```

#### ❌ 잘못된 순서: ORDERS를 먼저 풀스캔

```sql
EXPLAIN
SELECT o.order_id, CONCAT(c.first_name, ' ', c.last_name) AS name
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE o.status = 'COMPLETE' AND c.grade = 'VIP';
```

옵티마이저가 ORDERS(100만건)를 먼저 읽으면 → 약 90만건(COMPLETE) 스캔 후 고객 매칭

#### ✅ 올바른 순서: VIP 고객을 먼저 조회

```sql
EXPLAIN
SELECT o.order_id, CONCAT(c.first_name, ' ', c.last_name) AS name
FROM customers c
STRAIGHT_JOIN orders o ON o.customer_id = c.customer_id
WHERE o.status = 'COMPLETE' AND c.grade = 'VIP';
```

VIP 고객(1,000건) 먼저 읽고 → 각 고객의 COMPLETE 주문만 인덱스로 조회

#### 성능 비교

| 순서 | 읽는 건수 |
|------|----------|
| ORDERS 먼저 | ~1,000,000건 |
| CUSTOMERS(VIP) 먼저 | ~1,000 ~ 10,000건 |
| **차이** | **최대 100배 이상** |
