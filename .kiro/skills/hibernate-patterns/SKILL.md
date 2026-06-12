---
name: hibernate-patterns
description: >
  Hibernate ORM patterns including entity mapping, relationships, lazy/eager loading,
  N+1 prevention, JPQL, Criteria API, caching, and transaction management. Use when
  working with Hibernate or JPA-based persistence layers.
metadata:
  origin: ECC
  globs: ["**/*.java", "**/persistence.xml", "**/hibernate.cfg.xml", "**/application.yml", "**/application.properties"]
---

# Hibernate Patterns

> This skill provides Hibernate/JPA best practices for correct, performant data access.

## Entity Mapping

```java
@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "email", nullable = false, unique = true, length = 255)
    private String email;

    @Column(name = "name", nullable = false, length = 100)
    private String name;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false)
    private UserStatus status;

    @CreationTimestamp
    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt;

    @UpdateTimestamp
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    // Always provide no-args constructor for JPA
    protected User() {}

    // Business constructor
    public User(String name, String email) {
        this.name = name;
        this.email = email;
        this.status = UserStatus.ACTIVE;
    }
}
```

## Relationships

### One-to-Many / Many-to-One

```java
@Entity
public class Order {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)   // always LAZY for *ToOne
    @JoinColumn(name = "user_id", nullable = false)
    private User user;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    // Use add/remove helpers to keep both sides in sync
    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this);
    }

    public void removeItem(OrderItem item) {
        items.remove(item);
        item.setOrder(null);
    }
}
```

### Many-to-Many

```java
@Entity
public class Product {

    @ManyToMany
    @JoinTable(
        name = "product_tags",
        joinColumns = @JoinColumn(name = "product_id"),
        inverseJoinColumns = @JoinColumn(name = "tag_id")
    )
    private Set<Tag> tags = new HashSet<>(); // Set prevents duplicate join rows
}
```

## Preventing N+1 Queries

### Fetch Join in JPQL

```java
@Repository
public interface OrderRepository extends JpaRepository<Order, Long> {

    // Avoid N+1: fetch items in one query
    @Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.user.id = :userId")
    List<Order> findByUserIdWithItems(@Param("userId") Long userId);

    // Fetch multiple collections with EntityGraph instead (see below)
}
```

### EntityGraph

```java
@NamedEntityGraph(
    name = "Order.withItemsAndUser",
    attributeNodes = {
        @NamedAttributeNode("items"),
        @NamedAttributeNode("user")
    }
)
@Entity
public class Order { ... }

// Usage
@EntityGraph("Order.withItemsAndUser")
List<Order> findAll();
```

### Batch Fetching

```java
@OneToMany(mappedBy = "order")
@BatchSize(size = 25)   // fetches 25 collections per SQL round-trip
private List<OrderItem> items;
```

## JPQL

```java
// Named parameter
@Query("SELECT u FROM User u WHERE u.email = :email AND u.status = :status")
Optional<User> findActiveByEmail(@Param("email") String email,
                                  @Param("status") UserStatus status);

// Pagination
@Query("SELECT u FROM User u WHERE u.status = 'ACTIVE' ORDER BY u.createdAt DESC")
Page<User> findActiveUsers(Pageable pageable);

// Projection (DTO constructor)
@Query("SELECT new com.example.UserSummary(u.id, u.name, u.email) FROM User u")
List<UserSummary> findAllSummaries();

// Count query alongside paged query
@Query(value = "SELECT u FROM User u WHERE u.role = :role",
       countQuery = "SELECT COUNT(u) FROM User u WHERE u.role = :role")
Page<User> findByRole(@Param("role") String role, Pageable pageable);
```

## Criteria API

Use for dynamic queries:

```java
public List<User> search(UserSearchCriteria criteria) {
    CriteriaBuilder cb = entityManager.getCriteriaBuilder();
    CriteriaQuery<User> cq = cb.createQuery(User.class);
    Root<User> root = cq.from(User.class);

    List<Predicate> predicates = new ArrayList<>();

    if (criteria.getName() != null) {
        predicates.add(cb.like(cb.lower(root.get("name")),
            "%" + criteria.getName().toLowerCase() + "%"));
    }
    if (criteria.getStatus() != null) {
        predicates.add(cb.equal(root.get("status"), criteria.getStatus()));
    }
    if (criteria.getCreatedAfter() != null) {
        predicates.add(cb.greaterThan(root.get("createdAt"), criteria.getCreatedAfter()));
    }

    cq.where(predicates.toArray(new Predicate[0]));
    cq.orderBy(cb.desc(root.get("createdAt")));

    return entityManager.createQuery(cq).getResultList();
}
```

## Caching

```java
// Enable second-level cache on entity
@Entity
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class Product { ... }

// Cache a collection
@OneToMany
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
private List<Category> categories;

// Query cache
@QueryHints(@QueryHint(name = "org.hibernate.cacheable", value = "true"))
@Query("SELECT p FROM Product p WHERE p.active = true")
List<Product> findActiveProducts();
```

## Transaction Management

```java
@Service
@Transactional(readOnly = true)   // default read-only for the class
public class UserService {

    @Transactional   // overrides to read-write for writes
    public User createUser(CreateUserRequest request) {
        User user = new User(request.name(), request.email());
        return userRepository.save(user);
    }

    // readOnly = true inherited — no @Transactional needed
    public Optional<User> findById(Long id) {
        return userRepository.findById(id);
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void auditAction(String action) { ... }
}
```

## Optimistic Locking

```java
@Entity
public class Account {

    @Version
    private Long version;  // Hibernate manages this — prevents lost updates

    // On concurrent updates, throws OptimisticLockException
}
```

## Common Pitfalls

### LazyInitializationException

```java
// Bad: accessing lazy collection outside transaction
User user = userRepository.findById(id).get();
session.close();
user.getOrders().size(); // throws LazyInitializationException

// Good: use JOIN FETCH or keep transaction open
@Transactional
public UserDTO getUserWithOrders(Long id) {
    User user = userRepository.findByIdWithOrders(id)
        .orElseThrow(() -> new UserNotFoundException(id.toString()));
    return mapper.toDTO(user);
}
```

### Cascading Deletes

```java
// Bad: cascade ALL on ManyToOne can delete parent
@ManyToOne(cascade = CascadeType.ALL)  // never cascade ALL toward the parent

// Good: cascade only on the owning side
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
private List<OrderItem> items;
```

## When to Use This Skill

- Designing JPA entities and relationships
- Writing JPQL and Criteria queries
- Debugging N+1 query issues
- Tuning Hibernate performance
- Configuring caching and transactions
