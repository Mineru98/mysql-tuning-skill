# SQLAlchemy + MySQL 튜닝 체크리스트

> 성능 문제를 진단할 때 이 체크리스트를 순서대로 확인한다

---

## 공통 튜닝 체크리스트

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

## SQLAlchemy 추가 체크리스트

```
12. ✅ pool_recycle과 pool_pre_ping을 설정했는가?
13. ✅ expire_on_commit 기본값으로 인한 불필요한 SELECT가 없는가?
14. ✅ relationship의 lazy="select" 기본값을 인식하고 있는가?
15. ✅ joinedload 사용 후 .unique()를 호출했는가?
16. ✅ 세션을 with 문으로 짧게 사용하고 있는가?
```

---

## 항목별 참조 레퍼런스

| 체크 항목 | 참조 파일 |
|-----------|-----------|
| 1. SQL 로깅, EXPLAIN 실행 | `01-explain-logging.md` |
| 2. N+1 문제 | `03-n-plus-one.md` |
| 3. EXPLAIN 분석 | `01-explain-logging.md` |
| 4. 필요 컬럼만 조회, 커버링 인덱스 | `02-index.md` |
| 5. 좌변 가공 방지 | `04-query-patterns.md` §4.1 |
| 6. 암묵적 형변환 방지 | `04-query-patterns.md` §4.2 |
| 7. 복합 인덱스 선언 | `02-index.md` |
| 8. Keyset 페이징 | `04-query-patterns.md` §4.4 |
| 9. 대량 INSERT/DELETE | `04-query-patterns.md` §4.5, §4.6 |
| 10. 트랜잭션/세션 관리 | `04-query-patterns.md` §4.7 |
| 11~16. SQLAlchemy 특유 함정 | `05-orm-pitfalls.md` |

---

*MySQL 8.0+ | SQLAlchemy 2.0+ 기준*
