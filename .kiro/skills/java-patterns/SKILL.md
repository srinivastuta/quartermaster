---
name: java-patterns
description: >
  Java design patterns and idiomatic best practices including builders, value objects,
  Optional, streams, records, sealed classes, exception handling, and package organization.
  Use when working with Java code to apply idiomatic Java patterns.
metadata:
  origin: ECC
  globs: ["**/*.java", "**/pom.xml", "**/build.gradle", "**/build.gradle.kts"]
---

# Java Patterns

> This skill provides idiomatic Java patterns and best practices for modern Java (17+).

## Builder Pattern

Use the builder pattern for objects with many optional fields:

```java
public class UserRequest {
    private final String name;
    private final String email;
    private final String role;

    private UserRequest(Builder builder) {
        this.name = builder.name;
        this.email = builder.email;
        this.role = builder.role;
    }

    public static Builder builder() { return new Builder(); }

    public static class Builder {
        private String name;
        private String email;
        private String role = "USER";

        public Builder name(String name) { this.name = name; return this; }
        public Builder email(String email) { this.email = email; return this; }
        public Builder role(String role) { this.role = role; return this; }
        public UserRequest build() { return new UserRequest(this); }
    }
}

// Usage
UserRequest request = UserRequest.builder()
    .name("Alice")
    .email("alice@example.com")
    .build();
```

## Records (Java 16+)

Prefer records for immutable value objects:

```java
public record User(String id, String name, String email) {
    // Compact constructor for validation
    public User {
        Objects.requireNonNull(id, "id must not be null");
        if (email == null || !email.contains("@")) {
            throw new IllegalArgumentException("invalid email: " + email);
        }
    }
}

public record PageRequest(int page, int size) {
    public static PageRequest of(int page, int size) {
        return new PageRequest(Math.max(0, page), Math.clamp(size, 1, 100));
    }
}
```

## Sealed Classes (Java 17+)

Use sealed classes for closed type hierarchies:

```java
public sealed interface Result<T> permits Result.Ok, Result.Err {

    record Ok<T>(T value) implements Result<T> {}
    record Err<T>(String message, Throwable cause) implements Result<T> {}

    static <T> Result<T> ok(T value) { return new Ok<>(value); }
    static <T> Result<T> err(String message) { return new Err<>(message, null); }
}

// Exhaustive switch (compiler-checked)
String display = switch (result) {
    case Result.Ok<User> ok -> "User: " + ok.value().name();
    case Result.Err<User> err -> "Error: " + err.message();
};
```

## Optional

Use Optional for return types that may be absent — never for parameters or fields:

```java
// Good: Optional as return type
public Optional<User> findById(String id) {
    return userRepository.findById(id);
}

// Good: Optional chaining
String displayName = findById(id)
    .map(User::name)
    .filter(name -> !name.isBlank())
    .orElse("Unknown");

// Bad: Optional as parameter
public void process(Optional<String> value) { ... } // use overloads instead
```

## Streams

Prefer streams for collection transformations:

```java
// Filter, map, collect
List<String> activeEmails = users.stream()
    .filter(User::isActive)
    .map(User::email)
    .sorted()
    .collect(Collectors.toList());

// Grouping
Map<String, List<User>> byRole = users.stream()
    .collect(Collectors.groupingBy(User::role));

// Reduction
long activeCount = users.stream()
    .filter(User::isActive)
    .count();

// FlatMap for nested collections
List<String> allPermissions = roles.stream()
    .flatMap(role -> role.permissions().stream())
    .distinct()
    .toList(); // Java 16+ unmodifiable list
```

## Exception Handling

Define domain-specific exceptions:

```java
// Base domain exception
public class DomainException extends RuntimeException {
    private final String code;

    public DomainException(String code, String message) {
        super(message);
        this.code = code;
    }

    public String getCode() { return code; }
}

// Specific subtypes
public class UserNotFoundException extends DomainException {
    public UserNotFoundException(String userId) {
        super("USER_NOT_FOUND", "User not found: " + userId);
    }
}

public class ValidationException extends DomainException {
    private final List<String> errors;

    public ValidationException(List<String> errors) {
        super("VALIDATION_ERROR", "Validation failed");
        this.errors = List.copyOf(errors);
    }

    public List<String> getErrors() { return errors; }
}
```

## Dependency Injection (Constructor)

Always prefer constructor injection for mandatory dependencies:

```java
@Service
public class UserService {
    private final UserRepository userRepository;
    private final EmailService emailService;

    // Constructor injection — dependencies are explicit and testable
    public UserService(UserRepository userRepository, EmailService emailService) {
        this.userRepository = userRepository;
        this.emailService = emailService;
    }
}
```

## Package Organization

```
src/main/java/com/example/app/
├── config/           # Spring configuration
├── domain/           # Core business logic (no framework deps)
│   ├── model/        # Entities and value objects
│   ├── service/      # Domain services
│   └── repository/   # Repository interfaces
├── application/      # Use cases / application services
├── infrastructure/   # Framework-specific implementations
│   ├── persistence/  # JPA repositories, entities
│   └── external/     # HTTP clients, messaging
└── web/              # Controllers, DTOs, mappers
```

## Naming Conventions

- Classes: `PascalCase`
- Methods/fields: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Packages: `lowercase.dot.separated`
- Boolean fields: `is*`, `has*`, `can*`
- Factory methods: `of(...)`, `from(...)`, `create(...)`

## Collections

```java
// Prefer immutable collections
List<String> names = List.of("Alice", "Bob", "Charlie");
Map<String, Integer> scores = Map.of("Alice", 90, "Bob", 85);
Set<String> roles = Set.of("ADMIN", "USER");

// Mutable when needed
List<User> results = new ArrayList<>();
Map<String, User> cache = new HashMap<>();

// Defensive copy for return values
public List<User> getUsers() {
    return Collections.unmodifiableList(internalList);
}
```

## When to Use This Skill

- Designing Java classes and APIs
- Applying idiomatic Java patterns
- Refactoring legacy Java code
- Implementing domain models
- Writing clean, maintainable Java
