# 실전 쿼리 튜닝 패턴

> JPA/Hibernate 환경에서 자주 발생하는 성능 문제 패턴과 해결 방법

---

## 4.1 좌변 가공 방지

```java
// ❌ 좌변 함수 → 풀스캔
@Query("SELECT e FROM Emp e WHERE FUNCTION('DATE_FORMAT', e.hiredate, '%Y-%m') = :ym")
List<Emp> bad(@Param("ym") String ym);

// ✅ 범위 조건
@Query("SELECT e FROM Emp e WHERE e.hiredate >= :start AND e.hiredate < :end")
List<Emp> good(@Param("start") LocalDate start, @Param("end") LocalDate end);
```

---

## 4.2 스칼라 서브쿼리 → JOIN

```java
// ✅ JPQL JOIN
@Query("""
    SELECT e.empno, e.ename, d.dname
    FROM Emp e JOIN e.dept d
    """)
List<Object[]> findWithDeptName();

// ✅ 집계 서브쿼리 → 서브쿼리 JOIN
@Query(value = """
    SELECT e.empno, e.ename, sub.cnt
    FROM emp e
    JOIN (SELECT deptno, COUNT(*) cnt FROM emp GROUP BY deptno) sub
      ON e.deptno = sub.deptno
    """, nativeQuery = true)
List<Object[]> findWithDeptCount();
```

---

## 4.3 Keyset 페이징

```java
// ❌ OFFSET 방식 (Spring Data 기본)
Page<Order> page = orderRepo.findAll(PageRequest.of(9999, 10, Sort.by("orderId")));

// ✅ Keyset 방식
@Query("SELECT o FROM Order o WHERE o.orderId > :lastId ORDER BY o.orderId")
List<Order> findNextPage(@Param("lastId") Long lastId, Pageable pageable);

// 사용
List<Order> next = orderRepo.findNextPage(lastSeenId, PageRequest.ofSize(10));
```

---

## 4.4 대량 INSERT

```java
// ❌ saveAll() — 건건이 persist + merge 체크
orderRepo.saveAll(items);   // ID 전략에 따라 SELECT + INSERT

// ✅ JDBC Batch — Hibernate 배치 설정
// application.yml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50                   # 50건씩 배치
          order_inserts: true              # INSERT 정렬 (배치 효율)
          order_updates: true              # UPDATE 정렬

// ⚠️ IDENTITY 전략은 배치 INSERT 불가 (Hibernate 제약)
// → SEQUENCE 또는 TABLE 전략 사용 시에만 배치 가능

// ✅ 최대 성능: JdbcTemplate 직접 사용
@Autowired
private JdbcTemplate jdbcTemplate;

jdbcTemplate.batchUpdate(
    "INSERT INTO orders (customer_id, amount) VALUES (?, ?)",
    items,
    1000,    // 배치 크기
    (ps, order) -> {
        ps.setLong(1, order.getCustomerId());
        ps.setBigDecimal(2, order.getAmount());
    }
);
```

> **IDENTITY 전략 + Hibernate = 배치 INSERT 불가**. 이것은 JPA에서 가장 흔한 성능 함정이다. `GenerationType.SEQUENCE`를 사용하거나 대량 INSERT는 JdbcTemplate으로 우회한다.

---

## 4.5 대량 UPDATE/DELETE — Bulk Operation

```java
// ✅ JPQL Bulk Update (영속성 컨텍스트 무시 — 주의)
int count = em.createQuery(
    "UPDATE Order o SET o.status = 'CANCELLED' WHERE o.orderDate < :cutoff")
    .setParameter("cutoff", LocalDate.of(2020, 1, 1))
    .executeUpdate();

em.clear();   // ⚠️ 벌크 연산 후 반드시 영속성 컨텍스트 초기화

// ✅ 배치 DELETE (대량일 때 Lock 분산)
int affected;
do {
    affected = em.createNativeQuery(
        "DELETE FROM orders WHERE order_datetime < :cutoff LIMIT 1000")
        .setParameter("cutoff", "2020-01-01")
        .executeUpdate();
    em.flush();
    em.clear();
} while (affected > 0);
```

---

## 4.6 OSIV (Open Session In View) 끄기

```yaml
# application.yml
spring:
  jpa:
    open-in-view: false    # ✅ 프로덕션 필수
```

| OSIV | 동작 | 문제점 |
|------|------|--------|
| `true` (기본) | View 레이어까지 세션 유지 | DB 커넥션 장기 점유, 의도치 않은 Lazy 로딩 |
| `false` (권장) | Service 레이어에서 세션 종료 | Lazy 로딩은 Service 안에서 처리해야 함 |

---

*MySQL 8.0+ | Hibernate 6+ / Spring Boot 3+ 기준*
