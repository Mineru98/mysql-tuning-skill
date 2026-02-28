# 공통 튜닝 체크리스트

> TypeORM + MySQL 성능 튜닝 시 종합 점검 목록

---

## 체크리스트

```
 1. ✅ SQL 로깅을 켜서 실제 발생 쿼리를 확인했는가?
 2. ✅ N+1 쿼리가 발생하고 있지 않은가?
 3. ✅ EXPLAIN으로 type=ALL (풀스캔) 여부를 확인했는가?
 4. ✅ SELECT *를 피하고 필요한 컬럼만 조회하는가?
 5. ✅ WHERE 절 좌변에 함수/연산을 사용하고 있지 않은가?
 6. ✅ 파라미터 타입이 컬럼 타입과 일치하는가? (암묵적 형변환)
 7. ✅ 복합 인덱스 선두 컬럼이 WHERE 조건에 포함되는가?
 8. ✅ 대용량 페이징에서 OFFSET 대신 Keyset을 사용하는가?
 9. ✅ 대량 INSERT/DELETE는 배치로 처리하는가?
10. ✅ 트랜잭션 범위를 최소한으로 유지하는가?
11. ✅ 프로덕션에서 스키마 자동 동기화를 꺼놓았는가?
```

---

## 항목별 참조 파일

| 체크 항목 | 참조 파일 |
|-----------|-----------|
| 1. SQL 로깅 확인 | `01-explain-logging.md` |
| 2. N+1 문제 | `03-n-plus-one.md` |
| 3. EXPLAIN 풀스캔 확인 | `01-explain-logging.md` |
| 4. SELECT * 제한 | `02-index.md`, `05-orm-pitfalls.md` |
| 5. 좌변 가공 방지 | `04-query-patterns.md` §4.1 |
| 6. 암묵적 형변환 방지 | `04-query-patterns.md` §4.2 |
| 7. 복합 인덱스 선두 컬럼 | `02-index.md` §2.3 |
| 8. Keyset 페이징 | `04-query-patterns.md` §4.4 |
| 9. 배치 INSERT/DELETE | `04-query-patterns.md` §4.5, §4.6 |
| 10. 트랜잭션 최소화 | `04-query-patterns.md` §4.7 |
| 11. synchronize 설정 | `05-orm-pitfalls.md` |

---

## 빠른 진단 순서

증상별로 다음 순서로 점검한다.

**"쿼리가 느려요"**
1. `logging: true` 켜기 → 실제 SQL 확인
2. N+1인가? → `03-n-plus-one.md`
3. EXPLAIN 확인 → `01-explain-logging.md`
4. 쿼리 패턴 문제 → `04-query-patterns.md`

**"대량 데이터 처리가 느려요"**
1. INSERT → `04-query-patterns.md` §4.5 (배치 INSERT)
2. DELETE → `04-query-patterns.md` §4.6 (배치 DELETE)
3. 페이징 → `04-query-patterns.md` §4.4 (Keyset)

**"배포 후 DB가 변경됐어요"**
1. `synchronize: true` 설정 확인 → `05-orm-pitfalls.md`
2. 프로덕션에서 반드시 `false`로 변경 후 migration 사용

*MySQL 8.0+ | TypeORM 0.3+ 기준*
