# 엔티티 인덱스 선언 및 커버링 인덱스

> JPA 엔티티 어노테이션으로 인덱스를 선언하고, Projection으로 커버링 인덱스를 활용하는 방법

---

## 2.1 엔티티 어노테이션으로 인덱스 선언

```java
@Entity
@Table(name = "emp", indexes = {
    @jakarta.persistence.Index(name = "idx_emp_deptno_job", columnList = "deptno, job"),
    @jakarta.persistence.Index(name = "idx_emp_sal", columnList = "sal")
})
public class Emp {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long empno;

    private String ename;
    private Integer deptno;
    private String job;

    @Column(precision = 10, scale = 2)
    private BigDecimal sal;

    @ManyToOne(fetch = FetchType.LAZY)     // ✅ LAZY 필수
    @JoinColumn(name = "deptno", insertable = false, updatable = false)
    private Dept dept;
}
```

---

## 2.2 커버링 인덱스 — Projection

```java
// ✅ 필요 컬럼만 조회 → 커버링 인덱스 가능
// 인덱스: (deptno, job)
List<Object[]> result = em.createQuery(
    "SELECT e.deptno, e.job FROM Emp e WHERE e.deptno = :d", Object[].class)
    .setParameter("d", 10)
    .getResultList();

// ✅ DTO Projection (더 깔끔)
public record EmpDeptJob(Integer deptno, String job) {}

List<EmpDeptJob> result = em.createQuery(
    "SELECT new com.example.dto.EmpDeptJob(e.deptno, e.job) FROM Emp e WHERE e.deptno = :d",
    EmpDeptJob.class)
    .setParameter("d", 10)
    .getResultList();

// ✅ Spring Data JPA Interface Projection
public interface EmpDeptJobView {
    Integer getDeptno();
    String getJob();
}

@Query("SELECT e.deptno AS deptno, e.job AS job FROM Emp e WHERE e.deptno = :d")
List<EmpDeptJobView> findDeptnoAndJob(@Param("d") Integer deptno);
```

---

*MySQL 8.0+ | Hibernate 6+ / Spring Boot 3+ 기준*
