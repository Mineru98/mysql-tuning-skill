# MySQL 튜닝 체크리스트

실무에서 쿼리 성능 문제를 만났을 때 순서대로 확인할 항목이다.

---

## 1단계: 실행계획 확인

→ 레퍼런스: `01-explain.md`

```sql
EXPLAIN SELECT ...;
EXPLAIN FORMAT=TREE SELECT ...;  -- 조인 구조 파악
EXPLAIN ANALYZE SELECT ...;      -- 실제 실행 시간/IO 측정 (주의: 실제 실행됨)
```

확인 항목:
- [ ] type이 ALL인가? → 인덱스 필요 (2단계로)
- [ ] key가 NULL인가? → 인덱스 후보가 없음 (2단계로)
- [ ] rows가 비정상적으로 큰가? → 통계 갱신 필요 (5단계로)
- [ ] Extra에 Using temporary + Using filesort? → 쿼리/인덱스 개선 (3단계로)

---

## 2단계: 인덱스 확인

→ 레퍼런스: `02-index.md`

```sql
SHOW INDEX FROM 테이블명;
```

확인 항목:
- [ ] WHERE/JOIN/ORDER BY/GROUP BY 컬럼에 인덱스가 있는가?
- [ ] 복합 인덱스의 선두 컬럼이 WHERE 조건과 일치하는가? (Leftmost Prefix Rule)
- [ ] 카디널리티가 높은 컬럼이 선두에 있는가?
- [ ] 중복 인덱스가 있는가? (`SELECT * FROM sys.schema_redundant_indexes`)
- [ ] 사용되지 않는 인덱스가 있는가? (`SELECT * FROM sys.schema_unused_indexes`)

---

## 3단계: 쿼리 패턴 확인

→ 레퍼런스: `03-query-patterns.md`

확인 항목:
- [ ] 좌변에 함수/연산이 적용되어 인덱스를 못 타는가?
  - `SUBSTRING(col, ...)` → `col LIKE 'X%'`
  - `DATE_FORMAT(col, ...)` → 범위 조건으로 변환
  - `IFNULL(col, 0) = 0` → `col IS NULL OR col = 0`
  - `col * 12 > 30000` → `col > 30000/12`
- [ ] 암묵적 형변환이 발생하는가?
  - VARCHAR 컬럼에 숫자 비교? → 문자열로 비교
- [ ] LIKE '%...'로 시작하는가? → Full-Text Index 또는 다른 방안
- [ ] SELECT *를 사용하고 있는가? → 필요 컬럼만 명시
- [ ] 불필요한 DISTINCT/ORDER BY가 있는가?
- [ ] 스칼라 서브쿼리를 JOIN으로 변환할 수 있는가?
- [ ] 대용량 페이징에서 OFFSET을 사용하고 있는가? → Keyset 또는 Deferred Join

---

## 4단계: 조인 확인

→ 레퍼런스: `04-join.md`

확인 항목:
- [ ] 작은 결과집합이 드라이빙(외부) 테이블인가?
- [ ] 드리븐(내부) 테이블의 조인 키에 인덱스가 있는가?
- [ ] 조인 순서가 잘못됐다면 STRAIGHT_JOIN 또는 힌트로 강제 검토
- [ ] OR 조건이 여러 컬럼에 걸려 있는가? → UNION ALL로 분리

---

## 5단계: 통계/설정 확인

→ 레퍼런스: `06-config-monitoring.md`

확인 항목:
- [ ] `ANALYZE TABLE` 실행이 필요한가? (대량 DML 후)
- [ ] `innodb_buffer_pool_size`가 적절한가? (서버 메모리의 70~80%)
- [ ] Buffer Pool 히트율이 99% 이상인가?
- [ ] 슬로우 쿼리 로그가 활성화되어 있는가?

---

## 6단계: Lock/대기 확인

→ 레퍼런스: `05-transaction-lock.md`

쿼리 자체는 빠른데 응답이 느린 경우, Lock 대기가 원인일 수 있다.

확인 항목:
- [ ] Lock 대기가 발생하고 있는가?
  ```sql
  SELECT * FROM performance_schema.data_lock_waits;
  ```
- [ ] 장기 실행 트랜잭션이 있는가?
  ```sql
  SELECT * FROM information_schema.innodb_trx ORDER BY trx_started;
  ```
- [ ] Deadlock이 발생하는가?
  ```sql
  SHOW ENGINE INNODB STATUS;
  ```

---

## 7단계: 대용량 데이터 처리

→ 레퍼런스: `03-query-patterns.md` (파티션, 대량 DML 섹션)

확인 항목:
- [ ] 파티션 적용이 필요한가? (특정 범위 조회가 빈번한 대용량 테이블)
- [ ] 대량 INSERT에서 Multi-Row INSERT 또는 LOAD DATA를 사용하고 있는가?
- [ ] 대량 DELETE/UPDATE를 배치로 나누어 처리하고 있는가?

---

## 튜닝 의사결정 플로우

```
쿼리가 느리다
│
├─ EXPLAIN type=ALL?
│  ├─ YES → WHERE 컬럼에 인덱스 추가
│  └─ NO  → 다음 단계
│
├─ 인덱스가 있는데 안 타는가?
│  ├─ 좌변 함수? → 우변으로 이동
│  ├─ 암묵적 형변환? → 타입 일치
│  ├─ 선두 컬럼 누락? → 인덱스 순서 변경
│  └─ 선택도 너무 높음? → 다른 조건 추가 또는 수용
│
├─ Using filesort / Using temporary?
│  ├─ ORDER BY/GROUP BY가 인덱스와 불일치 → 인덱스 조정
│  └─ 서브쿼리 → JOIN 변환 검토
│
├─ 조인이 느린가?
│  ├─ 드라이빙 테이블이 큰가? → 순서 변경 (STRAIGHT_JOIN)
│  └─ 드리븐 테이블에 인덱스 없음? → 인덱스 추가
│
├─ 쿼리는 빠른데 응답이 느린가?
│  ├─ Lock 대기 → Lock 원인 파악 및 해소
│  └─ 리소스 부족 → 시스템 변수 튜닝
│
└─ 전반적 느림?
   ├─ Buffer Pool 히트율 < 99%? → buffer_pool_size 증가
   ├─ 슬로우 쿼리 로그 분석 → 상위 쿼리 개별 튜닝
   └─ 통계 갱신 → ANALYZE TABLE
```
