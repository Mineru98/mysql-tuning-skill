# JPA 특유 주의사항

> JPA/Hibernate를 사용할 때 성능에 영향을 주는 함정들과 해결 방법

---

## 5. JPA 특유 주의사항 테이블

| 항목 | 주의 | 해결 |
|------|------|------|
| `@ManyToOne` 기본 EAGER | N+1 | 모든 관계 `FetchType.LAZY` |
| `@OneToMany` 기본 LAZY | 접근 시 N+1 | `@BatchSize` 또는 Fetch Join |
| IDENTITY 전략 | Hibernate 배치 INSERT 불가 | SEQUENCE 전략 또는 JdbcTemplate |
| OSIV 기본 true | 커넥션 장기 점유 | `open-in-view: false` |
| Bulk 연산 후 | 영속성 컨텍스트 불일치 | `em.clear()` 필수 |
| `saveAll()` | 건건이 SELECT 발생 (merge 체크) | ID가 없으면 `persist`, 있으면 `JdbcTemplate` |
| `findAll()` | SELECT * | DTO Projection 사용 |
| 1차 캐시 | 대량 처리 시 메모리 폭발 | 주기적 `flush()` + `clear()` |

---

*MySQL 8.0+ | Hibernate 6+ / Spring Boot 3+ 기준*
