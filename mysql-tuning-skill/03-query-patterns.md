# 실전 쿼리 튜닝 패턴

## 목차
1. [좌변 함수 제거](#1-좌변-함수-제거)
2. [암묵적 형변환 방지](#2-암묵적-형변환-방지)
3. [OR vs IN 최적화](#3-or-vs-in-최적화)
4. [IN 대량 값 처리](#4-in-대량-값-처리)
5. [스칼라 서브쿼리 → JOIN 변환](#5-스칼라-서브쿼리--join-변환)
6. [LIKE 패턴 최적화](#6-like-패턴-최적화)
7. [ORDER BY / GROUP BY 인덱스 활용](#7-order-by--group-by-인덱스-활용)
8. [페이징 최적화 (OFFSET vs Keyset)](#8-페이징-최적화)
9. [COUNT 최적화](#9-count-최적화)
10. [EXISTS vs IN 선택](#10-exists-vs-in-선택)
11. [SELECT * 지양](#11-select--지양)
12. [대량 DML 최적화](#12-대량-dml-최적화)
13. [파티션 활용](#13-파티션-활용)

---

## 1. 좌변 함수 제거

**핵심: 인덱스 컬럼(좌변)을 가공하지 말고, 비교 대상(우변)을 가공하라.**

### 문자열 함수

```sql
-- ❌ FULL SCAN: 좌변에 SUBSTRING 적용
SELECT empno, ename FROM emp WHERE SUBSTRING(ename, 1, 1) = 'S';

-- ✅ RANGE SCAN: LIKE로 변환
SELECT empno, ename FROM emp WHERE ename LIKE 'S%';
```

### 날짜 함수

```sql
-- ❌ FULL SCAN: 좌변에 DATE_FORMAT 적용
SELECT * FROM emp WHERE DATE_FORMAT(hiredate, '%Y-%m') = '2021-09';

-- ✅ RANGE SCAN: 범위 조건으로 변환
SELECT * FROM emp
WHERE hiredate >= '2021-09-01'
  AND hiredate <  '2021-10-01';
```

### NULL 함수

```sql
-- ❌ FULL SCAN: 좌변에 IFNULL 적용
SELECT * FROM emp WHERE IFNULL(comm, 0) = 0;

-- ✅ 조건 분리로 인덱스 사용 가능성 확보
SELECT * FROM emp WHERE comm IS NULL OR comm = 0;
```

### 산술 연산

```sql
-- ❌ FULL SCAN: 좌변에 연산
SELECT * FROM emp WHERE sal * 12 > 30000;

-- ✅ RANGE SCAN: 우변으로 이동
SELECT * FROM emp WHERE sal > 30000 / 12;
```

### YEAR(), MONTH() 등 날짜 추출 함수

```sql
-- ❌ FULL SCAN
SELECT * FROM orders WHERE YEAR(order_datetime) = 2025;

-- ✅ RANGE SCAN
SELECT * FROM orders
WHERE order_datetime >= '2025-01-01'
  AND order_datetime <  '2026-01-01';
```

---

## 2. 암묵적 형변환 방지

컬럼 타입과 비교 값의 타입이 다르면 MySQL이 자동으로 형변환을 수행하며, 이 과정에서 인덱스를 사용하지 못할 수 있다.

```sql
-- phone 컬럼이 VARCHAR인 경우

-- ❌ 숫자와 비교 → 암묵적 형변환 → FULL SCAN
SELECT * FROM customers WHERE phone = 01012340000;

-- ✅ 문자열과 비교 → INDEX 사용
SELECT * FROM customers WHERE phone = '01012340000';
```

MySQL 형변환 규칙:
- **문자열 vs 숫자**: 문자열이 숫자로 변환됨 → VARCHAR 컬럼에 인덱스가 있어도 무시
- **날짜 vs 문자열**: 문자열이 날짜로 변환 시도 → 형식에 주의
- **원칙**: 컬럼 타입에 맞는 값을 사용하라

---

## 3. OR vs IN 최적화

### 같은 컬럼의 OR → IN으로 변환

```sql
-- OR (동작하지만 가독성 낮음)
SELECT * FROM emp WHERE deptno = 10 OR deptno = 20;

-- ✅ IN (권장: 가독성 우수, 안정적 range scan)
SELECT * FROM emp WHERE deptno IN (10, 20);
```

### 다른 컬럼의 OR → UNION ALL

```sql
-- ❌ 다른 컬럼 OR: FULL SCAN 위험
SELECT * FROM emp WHERE deptno = 10 OR job = 'CLERK';

-- ✅ UNION ALL로 분리 (각각 인덱스 활용 가능)
SELECT * FROM emp WHERE deptno = 10
UNION ALL
SELECT * FROM emp WHERE job = 'CLERK' AND deptno != 10;
-- 중복 제거가 필요하면 UNION (ALL 없이) 사용하되 성능 영향 고려
```

| 항목 | OR (같은 컬럼) | IN | OR (다른 컬럼) |
|------|--------------|-----|---------------|
| 인덱스 | 사용 가능 | ✅ 안정적 | ❌ 불안정 |
| 가독성 | 보통 | 좋음 | 보통 |
| 권장 대안 | IN | - | UNION ALL |

---

## 4. IN 대량 값 처리

MySQL은 Oracle의 1000개 하드 제한이 없지만, 수천 개 이상이면 쿼리 파싱/최적화 비용이 증가한다.

```sql
-- ✅ TEMPORARY TABLE 사용
CREATE TEMPORARY TABLE temp_ids (id INT PRIMARY KEY);

-- 대량 데이터 삽입
WITH RECURSIVE seq AS (
  SELECT 1 AS n UNION ALL SELECT n + 1 FROM seq WHERE n < 5000
)
INSERT INTO temp_ids (id) SELECT n FROM seq;

-- JOIN으로 처리
SELECT e.* FROM emp e JOIN temp_ids t ON e.empno = t.id;

-- 사용 후 정리 (세션 종료 시 자동 삭제되긴 함)
DROP TEMPORARY TABLE IF EXISTS temp_ids;
```

---

## 5. 스칼라 서브쿼리 → JOIN 변환

### 단순 조회

```sql
-- ❌ 스칼라 서브쿼리: EMP 행마다 DEPT 반복 조회 가능
SELECT e.empno, e.ename,
       (SELECT d.dname FROM dept d WHERE d.deptno = e.deptno) AS dname
FROM emp e;

-- ✅ JOIN: 한 번에 결합, 옵티마이저가 조인 순서 최적화
SELECT e.empno, e.ename, d.dname
FROM emp e
JOIN dept d ON e.deptno = d.deptno;
```

### 집계 서브쿼리

```sql
-- ❌ 행마다 COUNT 실행
SELECT e.empno, e.ename,
       (SELECT COUNT(*) FROM emp x WHERE x.deptno = e.deptno) AS cnt
FROM emp e;

-- ✅ GROUP BY로 한 번만 계산 후 JOIN
SELECT e.empno, e.ename, d.cnt
FROM emp e
JOIN (SELECT deptno, COUNT(*) cnt FROM emp GROUP BY deptno) d
  ON e.deptno = d.deptno;
```

대량 데이터 환경에서 스칼라 서브쿼리는 외부 행 수 × 내부 쿼리 실행 횟수만큼 비용이 발생하므로 인라인뷰 + JOIN이 훨씬 안정적이다.

참고: MySQL에서 인라인뷰(FROM 절 서브쿼리)에는 **반드시 ALIAS**를 붙여야 한다.

---

## 6. LIKE 패턴 최적화

```sql
-- ✅ 인덱스 사용 (앞부분 고정)
SELECT * FROM emp WHERE ename LIKE 'SM%';

-- ❌ 인덱스 미사용 (앞에 와일드카드)
SELECT * FROM emp WHERE ename LIKE '%ITH';
SELECT * FROM emp WHERE ename LIKE '%MIT%';
```

앞에 `%`가 오면 인덱스를 사용할 수 없다. 대안:
- Full-Text Index 사용
- 검색엔진(Elasticsearch 등) 연동
- 데이터가 작다면 풀스캔도 수용 가능

---

## 7. ORDER BY / GROUP BY 인덱스 활용

정렬과 그룹핑도 인덱스를 활용하면 filesort를 제거할 수 있다.

```sql
-- 인덱스: (deptno, sal)
CREATE INDEX idx_emp_deptno_sal ON emp(deptno, sal);

-- ✅ 인덱스 순서와 동일 → filesort 없음
SELECT * FROM emp WHERE deptno = 10 ORDER BY sal;

-- ❌ 인덱스 순서와 다름 → Using filesort
SELECT * FROM emp WHERE deptno = 10 ORDER BY ename;

-- ⚠️ 정렬 방향 혼합 주의 (MySQL 8.0+에서 DESC 인덱스 지원)
-- 인덱스 (A ASC, B ASC)에서 ORDER BY A ASC, B DESC → filesort 발생
-- 해결: CREATE INDEX idx ON tbl(A ASC, B DESC);
```

---

## 8. 페이징 최적화

### OFFSET 방식의 문제

```sql
-- ❌ offset이 커질수록 느림
SELECT * FROM orders ORDER BY order_id LIMIT 999990, 10;
-- 내부적으로 1,000,000행을 읽고 999,990개를 버림
```

### Keyset(커서) 방식

```sql
-- ✅ 항상 일정한 성능
SELECT * FROM orders
WHERE order_id > 999990   -- 마지막으로 본 order_id
ORDER BY order_id
LIMIT 10;
-- 인덱스로 해당 위치부터 10건만 읽음
```

### Deferred Join (지연 조인) 방식

OFFSET을 꼭 써야 하는 경우, PK만으로 OFFSET을 처리한 뒤 JOIN하면 빠르다.

```sql
-- ✅ Deferred Join
SELECT o.*
FROM orders o
JOIN (SELECT order_id FROM orders ORDER BY order_id LIMIT 999990, 10) t
  ON o.order_id = t.order_id;
-- 서브쿼리에서 PK만으로 OFFSET 처리 (커버링 인덱스) → 빠름
```

| 방식 | 100페이지 | 10,000페이지 | 구현 난이도 |
|------|----------|-------------|-----------|
| OFFSET | 빠름 | 매우 느림 | 쉬움 |
| Keyset | 빠름 | 빠름 | 중간 (이전 키 보관 필요) |
| Deferred Join | 빠름 | 보통 | 쉬움 |

---

## 9. COUNT 최적화

```sql
-- InnoDB는 MVCC 때문에 COUNT(*) 시 매번 스캔 (MyISAM과 다름)
SELECT COUNT(*) FROM orders;

-- 조건부 COUNT는 인덱스 활용 가능
SELECT COUNT(*) FROM orders WHERE status = 'COMPLETE';
-- idx_orders_status가 있으면 인덱스 스캔으로 처리

-- 대략적 건수로 충분하면 (즉시 반환, 정확하지 않음)
SELECT TABLE_ROWS FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'scottdb' AND TABLE_NAME = 'orders';

-- 조건별 COUNT를 한 번에 처리
SELECT
    COUNT(*) AS total,
    SUM(CASE WHEN status = 'COMPLETE' THEN 1 ELSE 0 END) AS complete_cnt,
    SUM(CASE WHEN status = 'CANCEL' THEN 1 ELSE 0 END) AS cancel_cnt
FROM orders;
```

---

## 10. EXISTS vs IN 선택

```sql
-- 서브쿼리 결과가 대량일 때: EXISTS 유리
SELECT * FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id);

-- 서브쿼리 결과가 소량일 때: IN 유리
SELECT * FROM emp
WHERE deptno IN (SELECT deptno FROM dept WHERE loc = 'DALLAS');
```

MySQL 8.0+ 옵티마이저는 대부분 자동 변환하지만, 대용량에서는 명시적으로 작성하는 것이 안전하다.

---

## 11. SELECT * 지양

```sql
-- ❌ 불필요한 컬럼까지 모두 조회
SELECT * FROM orders WHERE customer_id = 100;

-- ✅ 필요한 컬럼만 명시
SELECT order_id, status, amount FROM orders WHERE customer_id = 100;
-- 커버링 인덱스 활용 가능성 증가, 네트워크 전송량 감소
```

---

## 12. 대량 DML 최적화

### INSERT 최적화

```sql
-- ❌ 건건이 INSERT (느림)
INSERT INTO orders VALUES (1, ...);
INSERT INTO orders VALUES (2, ...);

-- ✅ Multi-Row INSERT (빠름)
INSERT INTO orders VALUES (1, ...), (2, ...), (3, ...);

-- ✅ 대량 적재 시 (가장 빠름)
LOAD DATA INFILE '/tmp/orders.csv'
INTO TABLE orders FIELDS TERMINATED BY ',' LINES TERMINATED BY '\n';

-- 대량 INSERT 팁
ALTER TABLE orders DISABLE KEYS;  -- 인덱스 임시 비활성화
-- ... 대량 INSERT ...
ALTER TABLE orders ENABLE KEYS;   -- 인덱스 재구축

SET autocommit = 0;
-- ... 1000건 INSERT ...
COMMIT;
-- ... 1000건 INSERT ...
COMMIT;
SET autocommit = 1;
```

### 대량 UPDATE/DELETE

대량 UPDATE/DELETE는 Lock과 Undo 로그 부하를 유발한다. 배치로 나누어 처리한다.

```sql
-- ❌ 한 번에 100만건 DELETE (Lock 장시간 유지, Undo 폭발)
DELETE FROM orders WHERE order_datetime < '2020-01-01';

-- ✅ 배치 DELETE (1000건씩 반복)
DELETE FROM orders WHERE order_datetime < '2020-01-01' LIMIT 1000;
-- 0건이 될 때까지 반복 실행 (애플리케이션에서 루프)
```

---

## 13. 파티션 활용

대용량 테이블에서 특정 범위만 조회하는 패턴이 빈번할 때 파티션이 효과적이다.

```sql
-- 년단위 RANGE 파티션
CREATE TABLE contract_partitioned (
    contract_id    BIGINT NOT NULL,
    customer_id    BIGINT NOT NULL,
    start_datetime DATETIME NOT NULL,
    amount         DECIMAL(10,2),
    PRIMARY KEY (contract_id, start_datetime)  -- PK에 파티션 키 필수 포함
) PARTITION BY RANGE (YEAR(start_datetime)) (
    PARTITION p_2023 VALUES LESS THAN (2024),
    PARTITION p_2024 VALUES LESS THAN (2025),
    PARTITION p_2025 VALUES LESS THAN (2026),
    PARTITION p_others VALUES LESS THAN MAXVALUE
);

-- 파티션 프루닝 확인
EXPLAIN SELECT * FROM contract_partitioned
WHERE start_datetime >= '2025-01-01' AND start_datetime < '2026-01-01';
-- partitions: p_2025 (해당 파티션만 접근)
```

파티션 주의사항:
- MySQL 파티션 테이블은 **PK에 파티션 키 컬럼이 반드시 포함**되어야 함
- UNIQUE 인덱스에도 파티션 키가 포함되어야 함
- 파티션 수가 너무 많으면 오히려 성능 저하 (일반적으로 50~100개 이내 권장)
