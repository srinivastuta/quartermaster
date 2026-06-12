---
name: bdd-patterns
description: >
  Behaviour-Driven Development patterns using Cucumber with Java, including feature
  files, step definitions, scenario outlines, hooks, and living documentation.
  Use when writing Cucumber features, step defs, or practising BDD with any stack.
metadata:
  origin: ECC
  globs: ["**/*.feature", "**/stepdefs/**/*.java", "**/steps/**/*.java", "**/CucumberRunner*.java"]
---

# BDD Patterns

> This skill covers Behaviour-Driven Development using Cucumber as the primary framework.

## Core Concept

BDD bridges the gap between business requirements and executable specifications:

```
Business requirement → Feature file (Gherkin) → Step definitions (Java) → Production code
```

Every scenario is a living test and a piece of documentation. Write scenarios from the user's perspective, not the implementation's.

## Feature Files (Gherkin)

```gherkin
Feature: User Registration
  As a visitor
  I want to register for an account
  So that I can access the platform

  Background:
    Given the registration page is open

  Scenario: Successful registration with valid details
    When I fill in the registration form with:
      | name     | Alice              |
      | email    | alice@example.com  |
      | password | Password1!         |
    And I submit the form
    Then my account is created
    And I receive a welcome email at "alice@example.com"

  Scenario: Registration fails when email is already taken
    Given a user exists with email "alice@example.com"
    When I try to register with email "alice@example.com"
    Then I see the error "Email already registered"
    And no new account is created
```

## Scenario Outlines

Use outlines for data-driven scenarios:

```gherkin
Scenario Outline: Email validation
  When I enter the email "<email>"
  Then the form should be "<valid_or_invalid>"

  Examples:
    | email              | valid_or_invalid |
    | alice@example.com  | valid            |
    | not-an-email       | invalid          |
    |                    | invalid          |
    | user@              | invalid          |
    | @example.com       | invalid          |
```

## Step Definitions (Java / Cucumber 7)

```java
import io.cucumber.java.en.*;
import io.cucumber.java.Before;
import io.cucumber.java.After;
import io.cucumber.datatable.DataTable;
import static org.assertj.core.api.Assertions.*;

public class RegistrationSteps {

    private final UserService userService;
    private final EmailService emailService;
    private Exception caughtException;
    private User createdUser;

    // Constructor injection via Cucumber's PicoContainer
    public RegistrationSteps(UserService userService, EmailService emailService) {
        this.userService = userService;
        this.emailService = emailService;
    }

    @Given("the registration page is open")
    public void theRegistrationPageIsOpen() {
        // No-op or page navigation setup
    }

    @Given("a user exists with email {string}")
    public void aUserExistsWithEmail(String email) {
        userService.create(new CreateUserRequest("Existing", email, "Password1!"));
    }

    @When("I fill in the registration form with:")
    public void iFillInTheRegistrationFormWith(DataTable table) {
        Map<String, String> data = table.asMap();
        pendingRequest = new CreateUserRequest(
            data.get("name"), data.get("email"), data.get("password"));
    }

    @When("I submit the form")
    public void iSubmitTheForm() {
        try {
            createdUser = userService.create(pendingRequest);
        } catch (Exception e) {
            caughtException = e;
        }
    }

    @When("I try to register with email {string}")
    public void iTryToRegisterWithEmail(String email) {
        try {
            userService.create(new CreateUserRequest("Alice", email, "Password1!"));
        } catch (Exception e) {
            caughtException = e;
        }
    }

    @Then("my account is created")
    public void myAccountIsCreated() {
        assertThat(caughtException).isNull();
        assertThat(createdUser).isNotNull();
        assertThat(createdUser.getId()).isNotNull();
    }

    @Then("I receive a welcome email at {string}")
    public void iReceiveAWelcomeEmailAt(String email) {
        verify(emailService).sendWelcome(argThat(u -> u.getEmail().equals(email)));
    }

    @Then("I see the error {string}")
    public void iSeeTheError(String expectedMessage) {
        assertThat(caughtException)
            .isNotNull()
            .hasMessageContaining(expectedMessage);
    }

    @Then("no new account is created")
    public void noNewAccountIsCreated() {
        assertThat(userRepository.count()).isEqualTo(1); // only the pre-existing user
    }
}
```

## Cucumber Runner

```java
@Suite
@IncludeEngines("cucumber")
@SelectClasspathResource("features")
@ConfigurationParameter(key = GLUE_PROPERTY_NAME, value = "com.example.app.bdd")
@ConfigurationParameter(key = PLUGIN_PROPERTY_NAME, value = "pretty, html:target/cucumber-report.html")
@ConfigurationParameter(key = FILTER_TAGS_PROPERTY_NAME, value = "not @wip")
public class CucumberRunnerTest {}
```

## Hooks

```java
public class CucumberHooks {

    private final DatabaseCleaner dbCleaner;

    public CucumberHooks(DatabaseCleaner dbCleaner) {
        this.dbCleaner = dbCleaner;
    }

    @Before
    public void setUp(Scenario scenario) {
        dbCleaner.clean();
        if (scenario.getSourceTagNames().contains("@slow")) {
            System.out.println("Running slow scenario: " + scenario.getName());
        }
    }

    @After
    public void tearDown(Scenario scenario) {
        if (scenario.isFailed()) {
            // attach screenshot or logs for debugging
            scenario.attach(captureScreenshot(), "image/png", "screenshot");
        }
    }

    @Before("@authenticated")
    public void authenticate() {
        // set up auth token in scenario context
    }
}
```

## Tags

```gherkin
@smoke
Feature: Core Registration

  @happy-path
  Scenario: Successful registration

  @wip
  Scenario: Registration with OAuth (not yet implemented)

  @slow @integration
  Scenario: Full email delivery flow
```

```bash
# Run only smoke tests
mvn test -Dcucumber.filter.tags="@smoke"

# Exclude WIP
mvn test -Dcucumber.filter.tags="not @wip"

# Smoke AND not slow
mvn test -Dcucumber.filter.tags="@smoke and not @slow"
```

## Shared State (World Object)

```java
// Shared context across step definition classes
public class ScenarioContext {
    public User currentUser;
    public Exception lastException;
    public String authToken;
    public List<String> capturedEmails = new ArrayList<>();
}

// Injected into multiple step classes via PicoContainer
public class AuthSteps {
    private final ScenarioContext ctx;
    public AuthSteps(ScenarioContext ctx) { this.ctx = ctx; }

    @Given("I am logged in as {string}")
    public void iAmLoggedInAs(String email) {
        ctx.authToken = authService.login(email, "Password1!");
        ctx.currentUser = userService.findByEmail(email).orElseThrow();
    }
}
```

## Spring Boot Integration

```java
@CucumberContextConfiguration
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class CucumberSpringConfig {
    // Spring context is shared across all steps in a scenario
    // Spring beans are injected into step definitions
}
```

## Writing Good Scenarios

### Prefer declarative over imperative

```gherkin
# Bad (imperative — describes UI clicks, not behavior)
When I click the "Email" field
And I type "alice@example.com"
And I click the "Submit" button

# Good (declarative — describes intent)
When I register with email "alice@example.com"
```

### Express business rules, not code

```gherkin
# Bad (leaks implementation)
Then the "users" table has 1 row with email "alice@example.com"

# Good (expresses outcome)
Then Alice has an active account
```

### Keep scenarios independent

- Each scenario sets up its own preconditions via `Background` or `Given`
- Never rely on execution order
- Clean database state in `@Before` hooks

## Directory Structure

```
src/test/
├── java/com/example/app/bdd/
│   ├── CucumberRunnerTest.java
│   ├── CucumberSpringConfig.java
│   ├── context/ScenarioContext.java
│   ├── hooks/CucumberHooks.java
│   └── stepdefs/
│       ├── RegistrationSteps.java
│       ├── AuthSteps.java
│       └── OrderSteps.java
└── resources/features/
    ├── registration.feature
    ├── authentication.feature
    └── ordering.feature
```

## When to Use This Skill

- Writing Cucumber feature files and step definitions
- Structuring BDD test suites for Spring Boot applications
- Setting up Cucumber with JUnit 5 and Spring
- Coaching teams on writing good Gherkin scenarios
- Integrating BDD into a CI/CD pipeline
