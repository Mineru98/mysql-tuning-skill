# SQL 로깅 및 EXPLAIN 실행

> JPA/Hibernate 환경에서 실행계획 확인과 SQL 로깅을 설정하는 방법

---

## 1.1 SQL 로깅

```yaml
# application.yml (Spring Boot)
spring:
  jpa:
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        # use_sql_comments: true

logging:
  level:
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql.BasicBinder: TRACE   # 파라미터 값
    # Hibernate 6+
    org.hibernate.orm.jdbc.bind: TRACE
```

---

## 1.2 EXPLAIN 실행

```java
@PersistenceContext
private EntityManager em;

// Native Query로 EXPLAIN
List<Object[]> explain = em.createNativeQuery(
    "EXPLAIN FORMAT=JSON SELECT * FROM emp WHERE deptno = ?")
    .setParameter(1, 10)
    .getResultList();
```

---

## 1.3 Hibernate Statistics

```yaml
spring:
  jpa:
    properties:
      hibernate:
        generate_statistics: true    # 쿼리 수, 시간 통계
```

```java
// 프로그래밍 방식
Statistics stats = em.unwrap(Session.class).getSessionFactory().getStatistics();
stats.setStatisticsEnabled(true);

// ... 비즈니스 로직 실행 후
log.info("쿼리 수: {}", stats.getQueryExecutionCount());
log.info("최대 시간: {}ms", stats.getQueryExecutionMaxTime());
stats.clear();
```

---

*MySQL 8.0+ | Hibernate 6+ / Spring Boot 3+ 기준*
