---
name: java-testing
description: >
  Java TDD patterns using JUnit 5, Mockito, AssertJ, and Spring Boot Test. Covers
  unit tests, integration tests with @DataJpaTest and @WebMvcTest, Testcontainers,
  and the Red-Green-Refactor cycle. Use when writing Java tests or practising TDD.
metadata:
  origin: ECC
  globs: ["**/*Test.java", "**/*Tests.java", "**/*Spec.java", "**/src/test/**/*.java"]
---

# Java Testing (TDD)

> This skill covers test-driven development in Java using the modern JUnit 5 ecosystem.

## TDD Cycle

```
1. RED   — Write a failing test that describes the desired behavior
2. GREEN — Write the minimum code to make the test pass
3. REFACTOR — Clean up while keeping all tests green
```

Never write production code without a failing test first.

## JUnit 5 Basics

```java
import org.junit.jupiter.api.*;
import static org.assertj.core.api.Assertions.*;

class UserServiceTest {

    @BeforeEach
    void setUp() {
        // runs before each test
    }

    @AfterEach
    void tearDown() {
        // runs after each test
    }

    @Test
    @DisplayName("creates user with valid data")
    void createsUserWithValidData() {
        // Arrange
        var request = new CreateUserRequest("Alice", "alice@example.com", "Password1!");

        // Act
        User user = userService.create(request);

        // Assert
        assertThat(user.getId()).isNotNull();
        assertThat(user.getName()).isEqualTo("Alice");
        assertThat(user.getEmail()).isEqualTo("alice@example.com");
    }

    @Test
    @DisplayName("throws exception when email is already taken")
    void throwsWhenEmailAlreadyTaken() {
        given(userRepository.existsByEmail("alice@example.com")).willReturn(true);

        assertThatThrownBy(() -> userService.create(request))
            .isInstanceOf(ConflictException.class)
            .hasMessageContaining("alice@example.com");
    }
}
```

## Parameterized Tests

```java
@ParameterizedTest
@ValueSource(strings = {"", " ", "not-an-email", "@example.com"})
@DisplayName("rejects invalid email formats")
void rejectsInvalidEmails(String email) {
    assertThatThrownBy(() -> new User("Alice", email))
        .isInstanceOf(IllegalArgumentException.class);
}

@ParameterizedTest
@CsvSource({
    "alice@example.com, true",
    "bob@company.org,   true",
    "invalid,           false",
    "'',                false"
})
void validatesEmailFormat(String email, boolean expected) {
    assertThat(EmailValidator.isValid(email)).isEqualTo(expected);
}

@ParameterizedTest
@MethodSource("invalidRequests")
void rejectsInvalidRequests(CreateUserRequest request, String expectedError) {
    assertThatThrownBy(() -> userService.create(request))
        .isInstanceOf(ValidationException.class)
        .hasMessageContaining(expectedError);
}

static Stream<Arguments> invalidRequests() {
    return Stream.of(
        Arguments.of(new CreateUserRequest(null, "a@b.com", "pass"), "name"),
        Arguments.of(new CreateUserRequest("Alice", null, "pass"), "email"),
        Arguments.of(new CreateUserRequest("Alice", "a@b.com", null), "password")
    );
}
```

## Mockito

```java
import org.mockito.*;
import static org.mockito.BDDMockito.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class UserServiceTest {

    @Mock
    UserRepository userRepository;

    @Mock
    PasswordEncoder passwordEncoder;

    @InjectMocks
    UserService userService;

    @Test
    void createsUser() {
        // BDD-style stubbing
        given(userRepository.existsByEmail("alice@example.com")).willReturn(false);
        given(passwordEncoder.encode("Password1!")).willReturn("hashed");
        given(userRepository.save(any(User.class))).willAnswer(invocation -> {
            User u = invocation.getArgument(0);
            return new User(1L, u.getName(), u.getEmail());
        });

        User user = userService.create(new CreateUserRequest("Alice", "alice@example.com", "Password1!"));

        assertThat(user.getId()).isEqualTo(1L);
        then(userRepository).should().save(any(User.class));
        then(userRepository).shouldHaveNoMoreInteractions();
    }

    @Test
    void capturesArgumentPassedToRepository() {
        ArgumentCaptor<User> captor = ArgumentCaptor.forClass(User.class);

        userService.create(new CreateUserRequest("Alice", "alice@example.com", "pass"));

        verify(userRepository).save(captor.capture());
        assertThat(captor.getValue().getEmail()).isEqualTo("alice@example.com");
    }
}
```

## AssertJ Fluent Assertions

```java
// Collections
assertThat(users)
    .hasSize(3)
    .extracting(User::getName)
    .containsExactlyInAnyOrder("Alice", "Bob", "Charlie");

// Exceptions
assertThatThrownBy(() -> userService.findById(-1L))
    .isInstanceOf(IllegalArgumentException.class)
    .hasMessageContaining("must be positive");

// Soft assertions (collect all failures)
SoftAssertions.assertSoftly(soft -> {
    soft.assertThat(user.getName()).isEqualTo("Alice");
    soft.assertThat(user.getEmail()).contains("@");
    soft.assertThat(user.isActive()).isTrue();
});

// Optional
assertThat(userService.findByEmail("alice@example.com"))
    .isPresent()
    .get()
    .extracting(User::getName)
    .isEqualTo("Alice");
```

## Spring Boot Test

### Controller Layer (@WebMvcTest)

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired
    MockMvc mockMvc;

    @MockBean
    UserService userService;

    @Autowired
    ObjectMapper objectMapper;

    @Test
    void returnsUserOnGetById() throws Exception {
        given(userService.findById(1L)).willReturn(Optional.of(sampleUser()));

        mockMvc.perform(get("/api/v1/users/1")
                .contentType(MediaType.APPLICATION_JSON))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.id").value(1))
            .andExpect(jsonPath("$.name").value("Alice"));
    }

    @Test
    void returns404WhenUserNotFound() throws Exception {
        given(userService.findById(99L)).willReturn(Optional.empty());

        mockMvc.perform(get("/api/v1/users/99"))
            .andExpect(status().isNotFound());
    }

    @Test
    void createsUserWithValidRequest() throws Exception {
        var request = new CreateUserRequest("Alice", "alice@example.com", "Password1!");
        given(userService.create(any())).willReturn(sampleUser());

        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request)))
            .andExpect(status().isCreated())
            .andExpect(header().exists("Location"));
    }
}
```

### Repository Layer (@DataJpaTest)

```java
@DataJpaTest
class UserRepositoryTest {

    @Autowired
    UserRepository userRepository;

    @Test
    void findsUserByEmail() {
        userRepository.save(new User("Alice", "alice@example.com"));

        Optional<User> found = userRepository.findByEmail("alice@example.com");

        assertThat(found).isPresent();
        assertThat(found.get().getName()).isEqualTo("Alice");
    }

    @Test
    void returnsEmptyForUnknownEmail() {
        assertThat(userRepository.findByEmail("unknown@example.com")).isEmpty();
    }
}
```

### Full Integration (@SpringBootTest)

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@AutoConfigureMockMvc
class UserIntegrationTest {

    @Autowired
    MockMvc mockMvc;

    @Autowired
    UserRepository userRepository;

    @BeforeEach
    void cleanDb() {
        userRepository.deleteAll();
    }

    @Test
    void fullUserLifecycle() throws Exception {
        // Create
        mockMvc.perform(post("/api/v1/users")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"name":"Alice","email":"alice@example.com","password":"Password1!"}
                    """))
            .andExpect(status().isCreated());

        // Verify persisted
        assertThat(userRepository.findByEmail("alice@example.com")).isPresent();
    }
}
```

## Testcontainers (Real Database)

```java
@SpringBootTest
@Testcontainers
class UserRepositoryIntegrationTest {

    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    UserRepository userRepository;

    @Test
    void persistsAndRetrievesUser() {
        User saved = userRepository.save(new User("Alice", "alice@example.com"));

        assertThat(userRepository.findById(saved.getId()))
            .isPresent()
            .get()
            .extracting(User::getEmail)
            .isEqualTo("alice@example.com");
    }
}
```

## Test Organization

```
src/test/java/com/example/app/
├── unit/
│   ├── domain/service/UserServiceTest.java
│   └── web/controller/UserControllerTest.java   (@WebMvcTest)
├── integration/
│   ├── persistence/UserRepositoryTest.java       (@DataJpaTest)
│   └── UserIntegrationTest.java                 (@SpringBootTest)
└── bdd/
    └── stepdefs/                                 (Cucumber step defs)
```

## Best Practices

1. **Test behavior, not implementation** — assert on outputs and side effects, not internal state
2. **One concept per test** — keep tests focused; use `@DisplayName` for clarity
3. **AAA pattern** — Arrange / Act / Assert, separated by blank lines
4. **Avoid mocking what you own** — use real objects where cheap; mock at system boundaries
5. **Use `@DataJpaTest` over `@SpringBootTest`** for repository tests — faster, focused
6. **Use Testcontainers** instead of H2 for realistic SQL behaviour
7. **Name tests as sentences** — `createsUserWithValidData`, not `testCreate`

## When to Use This Skill

- Writing new Java unit or integration tests
- Practising TDD Red-Green-Refactor in Java
- Setting up Spring Boot test slices
- Debugging flaky Mockito or Spring tests
- Adding Testcontainers to a project
