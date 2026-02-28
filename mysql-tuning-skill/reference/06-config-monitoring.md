# 시스템 설정 및 모니터링

## 목차
1. [슬로우 쿼리 로그](#1-슬로우-쿼리-로그)
2. [통계 정보 갱신](#2-통계-정보-갱신)
3. [핵심 시스템 변수](#3-핵심-시스템-변수)
4. [Buffer Pool 모니터링](#4-buffer-pool-모니터링)
5. [Performance Schema 활용](#5-performance-schema-활용)
6. [테이블/인덱스 정보 조회](#6-테이블인덱스-정보-조회)

---

## 1. 슬로우 쿼리 로그

느린 쿼리를 자동으로 기록하여 튜닝 대상을 파악하는 핵심 도구이다.

### 설정

```sql
-- 현재 설정 확인
SHOW VARIABLES LIKE 'slow_query%';
SHOW VARIABLES LIKE 'long_query_time';

-- 슬로우 쿼리 로그 활성화
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;              -- 1초 이상 걸리는 쿼리 기록
SET GLOBAL slow_query_log_file = '/var/log/mysql/slow.log';

-- 인덱스 미사용 쿼리도 기록
SET GLOBAL log_queries_not_using_indexes = 'ON';

-- 관리자 문장도 기록
SET GLOBAL log_slow_admin_statements = 'ON';
```

영구 설정(my.cnf):
```ini
[mysqld]
slow_query_log = 1
long_query_time = 1
slow_query_log_file = /var/log/mysql/slow.log
log_queries_not_using_indexes = 1
```

### 분석

```bash
# mysqldumpslow: 슬로우 쿼리 분석 도구
mysqldumpslow -s t -t 10 /var/log/mysql/slow.log
# -s t : 실행 시간 순 정렬
# -s c : 호출 횟수 순 정렬
# -t 10 : 상위 10개

# pt-query-digest (Percona Toolkit): 더 상세한 분석
pt-query-digest /var/log/mysql/slow.log
```

---

## 2. 통계 정보 갱신

옵티마이저는 통계 정보를 기반으로 실행계획을 결정한다. 대량 DML 후에는 통계를 갱신해야 올바른 실행계획이 생성된다.

```sql
-- 테이블 통계 갱신
ANALYZE TABLE emp;
ANALYZE TABLE orders;
ANALYZE TABLE customers;

-- 통계 정보 확인
SHOW TABLE STATUS LIKE 'orders';
-- Rows: 대략적 행 수
-- Data_length: 데이터 크기
-- Index_length: 인덱스 크기

-- 인덱스 통계 확인
SHOW INDEX FROM orders;
-- Cardinality: 인덱스의 고유 값 개수 (추정치)
```

### InnoDB 통계 관련 설정

```sql
-- 통계 자동 갱신 여부
SHOW VARIABLES LIKE 'innodb_stats_auto_recalc';  -- 기본 ON

-- 통계 수집 시 샘플 페이지 수
SHOW VARIABLES LIKE 'innodb_stats_persistent_sample_pages';  -- 기본 20

-- 통계를 디스크에 영구 저장 여부
SHOW VARIABLES LIKE 'innodb_stats_persistent';  -- 기본 ON
```

InnoDB는 테이블 행의 10% 이상이 변경되면 자동으로 통계를 재수집한다. 대량 작업 직후에는 명시적으로 `ANALYZE TABLE`을 실행하는 것이 안전하다.

### 히스토그램 (MySQL 8.0+)

인덱스가 없는 컬럼의 데이터 분포를 옵티마이저에게 알려주는 통계 정보이다.

```sql
-- 히스토그램 생성
ANALYZE TABLE orders UPDATE HISTOGRAM ON status WITH 100 BUCKETS;

-- 히스토그램 확인
SELECT SCHEMA_NAME, TABLE_NAME, COLUMN_NAME, HISTOGRAM
FROM INFORMATION_SCHEMA.COLUMN_STATISTICS
WHERE TABLE_NAME = 'orders';

-- 히스토그램 삭제
ANALYZE TABLE orders DROP HISTOGRAM ON status;
```

히스토그램은 인덱스를 생성하지 않고도 옵티마이저가 더 정확한 행 수 추정을 할 수 있게 한다. 카디널리티가 낮지만 데이터 분포가 편향된 컬럼에 효과적이다.

---

## 3. 핵심 시스템 변수

| 변수 | 기본값 | 설명 | 권장 |
|------|--------|------|------|
| `innodb_buffer_pool_size` | 128M | InnoDB 버퍼 풀 크기 | **서버 메모리의 70~80%** |
| `innodb_buffer_pool_instances` | 8 | 버퍼 풀 분할 수 | 버퍼 풀 1GB 이상이면 8+ |
| `innodb_log_file_size` | 48M | Redo 로그 크기 | 쓰기 많으면 1~2G |
| `innodb_log_buffer_size` | 16M | Redo 로그 버퍼 | 대량 트랜잭션 시 64M+ |
| `innodb_flush_log_at_trx_commit` | 1 | 커밋 시 로그 flush 정책 | 1=안전, 2=성능, 0=최고성능(위험) |
| `innodb_io_capacity` | 200 | InnoDB 백그라운드 I/O 능력 | SSD면 1000~2000 |
| `join_buffer_size` | 256K | 인덱스 없는 조인 시 버퍼 | 대용량 조인 시 증가 |
| `sort_buffer_size` | 256K | ORDER BY용 정렬 버퍼 | 대량 정렬 시 증가 |
| `read_buffer_size` | 128K | 순차 읽기 버퍼 | 풀스캔 빈번 시 증가 |
| `tmp_table_size` | 16M | 메모리 임시 테이블 최대 크기 | GROUP BY 빈번 시 증가 |
| `max_heap_table_size` | 16M | MEMORY 엔진 최대 크기 | tmp_table_size와 함께 조정 |
| `long_query_time` | 10 | 슬로우 쿼리 기준 시간(초) | 1~2초 권장 |
| `optimizer_switch` | - | 옵티마이저 기능 ON/OFF | 특정 기능 비활성화 시 |
| `cte_max_recursion_depth` | 1000 | WITH RECURSIVE 최대 깊이 | 깊은 계층 시 증가 |

### innodb_flush_log_at_trx_commit 상세

| 값 | 동작 | 안전성 | 성능 |
|----|------|--------|------|
| 1 | 매 커밋마다 로그를 디스크에 flush | ✅ 최고 | 느림 |
| 2 | 매 커밋마다 OS 캐시에 write, 1초마다 flush | 보통 | 중간 |
| 0 | 1초마다 write + flush | ❌ 위험 | 빠름 |

운영 환경에서는 1(기본값)을 권장. 대량 적재 시 일시적으로 2로 변경하는 것은 허용 가능.

---

## 4. Buffer Pool 모니터링

Buffer Pool은 InnoDB의 핵심 캐시로, 데이터 페이지와 인덱스 페이지를 메모리에 캐싱한다.

```sql
-- Buffer Pool 상태 확인
SHOW STATUS LIKE 'Innodb_buffer_pool%';

-- 핵심 지표
-- Innodb_buffer_pool_read_requests: 버퍼 풀 읽기 요청 수 (논리적 읽기)
-- Innodb_buffer_pool_reads: 디스크에서 읽은 횟수 (물리적 읽기)
```

### Buffer Pool 히트율 확인

99% 이상이 정상. 95% 이하면 buffer_pool_size 증가를 검토해야 한다.

```sql
SELECT
  ROUND(
    (1 - (
      (SELECT VARIABLE_VALUE FROM performance_schema.global_status
       WHERE VARIABLE_NAME = 'Innodb_buffer_pool_reads')
      /
      (SELECT VARIABLE_VALUE FROM performance_schema.global_status
       WHERE VARIABLE_NAME = 'Innodb_buffer_pool_read_requests')
    )) * 100, 2
  ) AS buffer_pool_hit_rate_pct;
```

### Buffer Pool 크기 조정

```sql
-- 현재 크기 확인
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';

-- 온라인 크기 변경 (MySQL 5.7+)
SET GLOBAL innodb_buffer_pool_size = 4 * 1024 * 1024 * 1024;  -- 4GB

-- 변경 진행 상태 확인
SHOW STATUS LIKE 'Innodb_buffer_pool_resize_status';
```

---

## 5. Performance Schema 활용

### 쿼리별 실행 통계

```sql
-- 가장 시간이 많이 소요된 쿼리 Top 10
SELECT DIGEST_TEXT, COUNT_STAR, AVG_TIMER_WAIT/1000000000 AS avg_ms,
       SUM_ROWS_EXAMINED, SUM_ROWS_SENT
FROM performance_schema.events_statements_summary_by_digest
ORDER BY AVG_TIMER_WAIT DESC
LIMIT 10;
```

### 대기 이벤트 분석

```sql
-- IO 대기가 많은 이벤트
SELECT EVENT_NAME, COUNT_STAR, SUM_TIMER_WAIT/1000000000 AS total_ms
FROM performance_schema.events_waits_summary_global_by_event_name
WHERE EVENT_NAME LIKE 'wait/io/%'
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 10;
```

### sys 스키마 활용 (MySQL 5.7+)

```sql
-- 가장 비용이 큰 쿼리
SELECT * FROM sys.statements_with_runtimes_in_95th_percentile;

-- 풀스캔하는 쿼리
SELECT * FROM sys.statements_with_full_table_scans;

-- 사용되지 않는 인덱스
SELECT * FROM sys.schema_unused_indexes WHERE object_schema = 'scottdb';

-- 중복 인덱스
SELECT * FROM sys.schema_redundant_indexes WHERE table_schema = 'scottdb';

-- 테이블별 I/O 통계
SELECT * FROM sys.schema_table_statistics WHERE table_schema = 'scottdb';

-- 인덱스별 사용 통계
SELECT * FROM sys.schema_index_statistics WHERE table_schema = 'scottdb';
```

---

## 6. 테이블/인덱스 정보 조회

```sql
-- 테이블 목록 및 상태
SHOW TABLES;
SHOW TABLE STATUS LIKE 'emp';

-- 테이블 구조
SHOW CREATE TABLE emp;
SHOW COLUMNS FROM emp;
DESC emp;

-- 인덱스 정보
SHOW INDEX FROM emp;

-- 테이블 크기 확인
SELECT
    TABLE_NAME,
    ROUND(DATA_LENGTH / 1024 / 1024, 2) AS data_mb,
    ROUND(INDEX_LENGTH / 1024 / 1024, 2) AS index_mb,
    TABLE_ROWS
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_SCHEMA = 'scottdb'
ORDER BY DATA_LENGTH DESC;
```
