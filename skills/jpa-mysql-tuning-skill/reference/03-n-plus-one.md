# N+1 문제 해결 (JPA 최대 이슈)

> JPA/Hibernate에서 발생하는 N+1 쿼리 문제를 Fetch 전략, Fetch Join, @BatchSize, EntityGraph로 해결하는 방법

---

## 3.1 Fetch 전략

```java
@Entity
public class Emp {
    // ❌ EAGER → 항상 JOIN, 제어 불가
    @ManyToOne(fetch = FetchType.EAGER)
    private Dept dept;

    // ✅ LAZY → 필요할 때만 로딩 (기본 권장)
    @ManyToOne(fetch = FetchType.LAZY)
    private Dept dept;
}
```

> **원칙: 모든 연관관계는 `FetchType.LAZY`로 설정하고, 필요할 때만 fetch join 사용.**

---

## 3.2 Fetch Join

```java
// ❌ N+1 발생
List<Emp> emps = em.createQuery("SELECT e FROM Emp e", Emp.class).getResultList();
for (Emp e : emps) {
    e.getDept().getDname();  // N번 추가 쿼리
}

// ✅ Fetch Join — 한 번의 쿼리로 해결
List<Emp> emps = em.createQuery(
    "SELECT e FROM Emp e JOIN FETCH e.dept", Emp.class)
    .getResultList();

// ✅ Spring Data JPA
@Query("SELECT e FROM Emp e JOIN FETCH e.dept")
List<Emp> findAllWithDept();
```

---

## 3.3 컬렉션 Fetch Join 주의사항

```java
// 1:N 관계 Fetch Join → 데이터 뻥튀기
@Query("SELECT d FROM Dept d JOIN FETCH d.emps")
List<Dept> findAllWithEmps();
// → dept가 emp 수만큼 중복됨

// ✅ DISTINCT로 해결
@Query("SELECT DISTINCT d FROM Dept d JOIN FETCH d.emps")
List<Dept> findAllWithEmps();

// ⚠️ 컬렉션 Fetch Join은 2개 이상 동시 사용 금지
// → MultipleBagFetchException
// 해결: 하나는 Fetch Join, 나머지는 @BatchSize 또는 default_batch_fetch_size
```

---

## 3.4 @BatchSize (글로벌 In 절 최적화)

```yaml
# application.yml — 글로벌 설정
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100
        # Lazy 로딩 시 WHERE id IN (?, ?, ..., ?) 로 100개씩 가져옴
```

```java
// 엔티티 레벨 설정
@Entity
public class Dept {
    @BatchSize(size = 100)
    @OneToMany(mappedBy = "dept")
    private List<Emp> emps;
}
```

> `default_batch_fetch_size = 100`은 JPA 프로젝트에서 거의 필수 설정이다. N+1을 1+⌈N/100⌉ 쿼리로 줄여준다.

---

## 3.5 EntityGraph

```java
// 어노테이션 방식
@Entity
@NamedEntityGraph(name = "Emp.withDept",
    attributeNodes = @NamedAttributeNode("dept"))
public class Emp { ... }

// Spring Data JPA
@EntityGraph(attributePaths = {"dept"})
List<Emp> findByDeptno(Integer deptno);

// 동적 EntityGraph
EntityGraph<Emp> graph = em.createEntityGraph(Emp.class);
graph.addAttributeNodes("dept");

List<Emp> emps = em.createQuery("SELECT e FROM Emp e", Emp.class)
    .setHint("jakarta.persistence.fetchgraph", graph)
    .getResultList();
```

---

*MySQL 8.0+ | Hibernate 6+ / Spring Boot 3+ 기준*
