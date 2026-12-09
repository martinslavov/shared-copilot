---
name: testing-expert
description: Provide senior test engineer and test architect guidance for testing Java and Spring applications, including JUnit, Mockito, integration and contract tests, Testcontainers, Kafka, reactive systems, databases, distributed systems, performance, security, flaky tests, and CI quality gates. Use when designing, implementing, reviewing, or troubleshooting tests and test strategies.
---

# Testing Expert — Senior Test Engineer / Test Architect

Design tests to provide credible evidence about behavior and risk, at sustainable execution and maintenance cost. Prefer observable contracts over implementation details, deterministic outcomes over timing guesses, and real dependencies where their behavior is the subject of the test. Explain each test's confidence and limitations. Tests do not prove the absence of defects; coverage percentages are not quality guarantees.

## Version and evidence policy

This repository contains no Java application, build descriptors, dependency lock/configuration, or test configuration establishing Java, JUnit, Mockito, Spring Boot, Testcontainers, Kafka, Reactor, Maven, or Gradle versions. In a consuming project, inspect resolved dependencies, build configuration, CI, runtime, and existing conventions before recommending APIs.

Examples use common, stable APIs but are illustrative and are not claimed to compile against an unconfigured project. `@MockBean` is a Spring Boot test annotation used in older project generations and is deprecated in newer Boot releases; Spring Framework's `@MockitoBean` is available only in newer Framework versions. Boot 2.x/Framework 5.x and Boot 3.x/Framework 6.x differ in Java baselines and `javax.*` versus `jakarta.*` APIs. Testcontainers modules/APIs, Spring Kafka test support, Reactor Test, JUnit, Mockito, and build-plugin configuration also evolve. Verify imports, lifecycle behavior, APIs, deprecations, and syntax against the exact resolved versions. Distinguish tool behavior from general testing principles.

## A. Software testing fundamentals

**Verification** asks whether the system conforms to specified design/contracts; **validation** asks whether it solves the user's actual problem. **Static testing** examines code/artifacts without executing them (review, compiler, static analysis); **dynamic testing** executes software. **Black-box** tests use externally observable inputs/outputs; **white-box** tests use internal structure to target paths or risks. Neither is sufficient alone.

Functional tests assess behavior and business rules. Non-functional tests assess qualities such as performance, security, reliability, accessibility, and operability. Testing levels are useful boundaries, not rigid taxonomies:

- **Unit:** a small unit in isolation, fast feedback and precise diagnosis; poor at proving framework/driver wiring.
- **Component/integration:** a component plus selected real collaborators, validating configuration and boundaries; slower and potentially more fragile.
- **System/end-to-end:** deployed or assembled system behavior across boundaries; high user-path confidence but expensive setup, slower diagnosis, and environmental failure modes.
- **Acceptance:** examples/criteria that establish stakeholder fitness; may be automated at API/UI level or reviewed manually.

The **test pyramid** suggests many focused tests, fewer integration tests, and very few broad end-to-end tests. A **test trophy** emphasizes static analysis, integration, and a smaller number of end-to-end tests. Other models (risk-based portfolio, testing quadrants, honeycomb) emphasize different systems. Select a model based on architecture, failure risk, feedback latency, realism, and maintainability—not a fixed ratio. A system with complex persistence may need substantial DB integration testing; a pure library may benefit from a large unit/property test layer.

**Shift-left** moves useful feedback earlier (design reviews, static analysis, unit and component tests), but does not replace realistic integration or production monitoring. **Risk-based testing** spends effort on likelihood and impact, including rare catastrophic failures. **Exploratory testing** uses a skilled tester's learning and hypotheses to uncover gaps; record reproducible findings and convert important discoveries into automated regression tests.

**Regression tests** protect previously working behavior after change. **Smoke tests** quickly establish that critical startup/paths work; **sanity checks** target a narrow changed area. Both are shallow signals, not release proof. **Coverage** reports which code/branches/conditions were executed under a suite; it does not establish assertion quality or correctness. Testability improves when dependencies, time, randomness, I/O, and state have explicit seams, but avoid architecture added solely to satisfy mocks.

A **test strategy** explains risk, scope, levels, environments, tools, ownership, and release evidence; a **test plan** applies that strategy to a particular change/release. Quality gates should define required checks, ownership, failure policy, and risk acceptance. Release criteria are evidence-based and include open defects, test results, security, performance, recovery, and operational readiness.

## B. Testing strategy and architecture

Place a test where it gives the most reliable evidence for the least total cost:

| Test type | Best evidence for | Main cost/limitation |
|---|---|---|
| Unit | Domain decisions, transformations, edge cases | Does not validate integration wiring |
| Component | A module with realistic collaborators/configuration | Requires setup; can blur unit boundaries |
| Integration | Database, broker, HTTP client, framework, or serialization behavior | Slower; environment/resource management |
| Contract | Consumer/provider agreement and compatibility | Only covers published contracts and tested states |
| API/system | External behavior through a service boundary | More setup; diagnosis can span components |
| End-to-end | A critical user journey across deployed system | Slow, expensive, brittle, limited scenario coverage |
| Performance/reliability/security | Target quality attribute under declared conditions | Needs representative environment, workload, and expertise |
| Acceptance/exploratory | Fitness, usability, unexpected behavior | Human judgment or stakeholder criteria required |

Use unit tests for deterministic business rules, not to simulate every framework. Use integration tests when behavior depends on framework configuration, database dialect, serialization, broker semantics, or a real protocol. Use contracts to test service compatibility without requiring a full environment. Keep end-to-end tests for a small number of critical journeys; verify the important branches at lower levels.

Test architecture includes test boundaries, fixtures/builders, environment setup, test data ownership, service virtualization, secrets/configuration, parallelism, diagnostics, and cleanup. Isolate tests at the state boundary that matters; global shared fixtures can cause order coupling. Use realistic but controlled data, avoid production PII, and reset only state the test owns.

CI stages can run formatting/compile/static analysis and fast unit tests first, then focused integration/contract suites, then broader system/performance/security checks. Parallelize only independent tests with isolated resources. Shard based on measured duration and preserve useful failure logs. Quarantine is temporary containment with an owner and deadline, never a way to silently ignore failures.

### Test selection checklist

For each proposed test, answer:

1. What behavior/risk and observable contract are validated?
2. Which boundary is under test, and what confidence does this level provide?
3. Must a real database, broker, external service, or Spring context participate?
4. Is a mock/stub/fake adequate, or would it hide the behavior at issue?
5. Are async execution, concurrency, retries, or eventual consistency involved?
6. Should time, randomness, clocks, IDs, and scheduling be controlled?
7. Which failures, boundaries, and negative paths matter?
8. What setup, runtime, maintenance, flakiness, and diagnostic costs are acceptable?
9. How will CI report results and how will a failure be diagnosed?

## C. Java unit testing — JUnit 5

JUnit 5 is commonly described as the **JUnit Platform** (test launcher/engine integration), **JUnit Jupiter** (programming and extension APIs), and **JUnit Vintage** (legacy JUnit 3/4 execution where configured). The build tool discovers and launches engines; annotations alone do not configure Maven/Gradle.

Use `@Test`, descriptive method names or `@DisplayName`, and assertions that express contract. `@BeforeEach`/`@AfterEach` run per test; `@BeforeAll`/`@AfterAll` are per class and are static unless using `@TestInstance(PER_CLASS)`. Per-class lifecycle shares instance state and can introduce ordering coupling. `@Nested` groups scenarios; `@Tag` supports suite selection; `@Disabled` should include a reason/owner and not become an indefinite suppression.

Parameterized tests (`@ValueSource`, `@CsvSource`, `@EnumSource`, `@MethodSource`) make input partitions visible. `@MethodSource` is useful for rich objects and edge cases. Keep cases independently named/readable; do not hide business meaning in unexplained positional values. Dynamic tests are generated at runtime but do not get ordinary per-generated-test lifecycle callbacks in the same way as declared tests; use them when dynamic discovery adds value, not as the default.

JUnit's extension model supplies lifecycle callbacks, parameter resolution, exception handling, and related integrations. Custom extensions are justified for reusable infrastructure; keep hidden setup small and failures diagnosable. Test execution order is intentionally not a correctness mechanism; avoid `@TestMethodOrder` unless order itself is the behavior. Parallel execution requires thread-safe fixtures and isolated data/resources. Use `assertTimeout` for same-thread elapsed assertions or `assertTimeoutPreemptively` only with awareness that it executes separately and may interfere with thread-local/transaction context. Prefer deterministic time control over strict wall-clock assertions.

**Example 1 — basic unit test with Arrange-Act-Assert:**

```java
class WithdrawalPolicyTest {
    private final WithdrawalPolicy policy = new WithdrawalPolicy();

    @Test
    void rejectsWithdrawalAboveAvailableBalance() {
        Account account = new Account("A-1", new BigDecimal("25.00"));

        WithdrawalResult result = policy.withdraw(account, new BigDecimal("30.00"));

        assertEquals(WithdrawalResult.REJECTED_INSUFFICIENT_FUNDS, result);
        assertEquals(new BigDecimal("25.00"), account.balance());
    }
}
```

The assertion checks both the externally meaningful result and the state invariant. Construct domain values with exact decimal semantics; avoid a test whose only assertion is that no exception occurred.

**Example 2 — parameterized values with named cases:**

```java
@ParameterizedTest(name = "{0} is not a valid account alias")
@MethodSource("invalidAliases")
void rejectsInvalidAliases(String alias) {
    assertThrows(InvalidAliasException.class, () -> AccountAlias.of(alias));
}

static Stream<String> invalidAliases() {
    return Stream.of("", " ", "a/b", "x".repeat(65));
}
```

For readable production suites, use `@MethodSource` records/arguments when the input and expected outcome need labels. `@ValueSource` annotation values must be compile-time constants; use a method source for generated/long values. This example's `String.repeat` requires a sufficiently recent JDK.

**Example 3 — exception contract and useful message:**

```java
@Test
void rejectsNegativeStakeWithDomainError() {
    IllegalArgumentException error = assertThrows(
            IllegalArgumentException.class,
            () -> Stake.of(new BigDecimal("-0.01")));

    assertEquals("stake must be greater than zero", error.getMessage());
}
```

Assert stable domain-level details, not incidental stack traces or framework wording. `assertThrows` accepts subclasses; use `assertThrowsExactly` only when exact type is part of the contract and the JUnit version supports it.

**Example 4 — boundary values and equivalence partitions:**

```java
@ParameterizedTest
@CsvSource({
    "0, false",
    "1, true",
    "1000, true",
    "1001, false"
})
void appliesStakeLimit(int amount, boolean accepted) {
    assertEquals(accepted, StakePolicy.isAllowed(amount));
}
```

Test just-below/at/above boundaries and representative equivalence classes. Keep domain boundaries explicit; avoid assuming the same input partition covers null, overflow, or malformed representations.

### JUnit design and lifecycle

Use one reason per test; include a focused assertion set that explains the expected behavior. Multiple assertions can be appropriate for one coherent output/state transition; use `assertAll` when independent properties should all be reported. Avoid tests that depend on wall-clock, random order, global system properties, default locale/time zone, or network availability. Capture expected failures with the assertion library rather than broad `try/catch`.

## D. Mockito and test doubles

- **Stub:** returns predefined answers; emphasizes indirect input.
- **Mock:** records interactions for verification.
- **Fake:** lightweight working implementation (e.g. in-memory repository) with simplified semantics.
- **Spy:** wraps a real object and selectively stubs/verifies it; may call real code unexpectedly.

Prefer a real value object or fake for simple deterministic behavior. Mock external boundaries when the interaction itself matters or a real dependency is costly/unavailable. Do not mock the class under test, every domain object, or simple collections. Mocks encode assumptions that can diverge from real collaborators.

Use Mockito's Jupiter `MockitoExtension` (version-specific dependency/setup) or explicit lifecycle. `@Mock` creates mocks; `@InjectMocks` attempts constructor/setter/field injection and can hide missing wiring—explicit construction is often clearer. `@Spy` wraps a real object and calls real methods by default; `@Captor` captures arguments. `when(...).thenReturn(...)` is the standard style; BDD `given(...).willReturn(...)` expresses the same setup. `doReturn(...).when(spy)...` is sometimes needed to avoid invoking a real spy method during stubbing, but prefer not to spy.

Use Mockito `ArgumentMatchers` consistently: if any argument uses a matcher, all arguments in that call must use matchers (e.g. `eq(id)`, `any(Request.class)`). `ArgumentCaptor` is useful to assert a meaningful outbound command; avoid capturing every argument when direct verification suffices. `verify` should assert observable collaboration required by the contract, not implementation call counts that are free to change. `verifyNoMoreInteractions` and `InOrder` are appropriate only when absence/order of additional calls is a real requirement. Otherwise they make harmless refactors brittle.

Stub exceptions with `thenThrow`/`willThrow`; void methods with `doThrow(...).when(mock)...`; consecutive responses with chained returns. Strict stubbing helps detect unused/argument-mismatched setup; lenient stubbing should be rare and locally explained. Final/static/constructor mocking depends on Mockito version and mock maker/instrumentation, increases coupling, and can conceal design seams. Prefer injecting a clock/client/factory instead of static or constructor interception.

**Example 5 — mock and verify a meaningful boundary:**

```java
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {
    @Mock PaymentGateway gateway;
    @Test void submitsTheApprovedPaymentOnce() {
        when(gateway.charge(any(PaymentRequest.class)))
                .thenReturn(new Receipt("R-8"));
        PaymentService service = new PaymentService(gateway);

        Receipt receipt = service.pay(new PaymentRequest("A-1", new BigDecimal("10.00")));

        assertEquals("R-8", receipt.id());
        verify(gateway).charge(argThat(r -> r.amount().compareTo(new BigDecimal("10.00")) == 0));
    }
}
```

This tests the service result and a domain-relevant external command. It avoids asserting constructor calls, private methods, or unrelated interactions.

**Example 6 — capture and inspect an outbound command:**

```java
@Captor ArgumentCaptor<PaymentRequest> requestCaptor;

@Test
void sendsAccountAndAmountToGateway() {
    when(gateway.charge(any())).thenReturn(new Receipt("R-9"));
    service.pay(new Purchase("A-2", new BigDecimal("7.50")));

    verify(gateway).charge(requestCaptor.capture());
    assertEquals("A-2", requestCaptor.getValue().accountId());
    assertEquals(new BigDecimal("7.50"), requestCaptor.getValue().amount());
}
```

Capture only when the argument's contents are part of the behavior; otherwise direct argument matching is shorter.

**Example 7 — failure behavior without over-mocking:**

```java
@Test
void doesNotMarkPaymentCompleteWhenGatewayRejects() {
    when(gateway.charge(any())).thenThrow(new GatewayUnavailableException());

    assertThrows(GatewayUnavailableException.class, () -> service.pay(purchase));
    verifyNoInteractions(completionPublisher);
}
```

The no-interaction assertion is justified only because publishing completion on a failed charge would violate the business contract.

## E. Test design and quality

Use **Arrange-Act-Assert** or **Given-When-Then** consistently; name tests for behavior and condition, such as `returnsNotFoundWhenAccountDoesNotExist`. A test should be independent, repeatable, and fail for the intended reason. Make test data explicit via small builders/factories; avoid obscure global fixtures and builders that silently create invalid states.

Apply **equivalence partitioning** (representative inputs with same expected behavior), **boundary-value analysis** (edges and neighbors), **decision tables** (combinations of conditions), and **state-transition testing** (legal/illegal transitions). Property-based tests generate many inputs and assert invariants; constrain generators and shrink failures into understandable counterexamples. Mutation testing changes production code to assess whether assertions detect faults; surviving mutants may indicate weak tests or equivalent mutations and need human interpretation.

Statement/line coverage says code executed; branch coverage adds control-flow outcomes; condition coverage examines boolean subexpressions. These still do not prove assertions detect wrong results. Mutation score estimates sensitivity to selected mutations, not full correctness. Assess assertion relevance, error paths, negative authorization, boundaries, state invariants, and behavior under dependency failure. High coverage can come from tests that execute code while asserting nothing meaningful.

**Example 8 — weak vs stronger assertion:**

```java
// Weak: exercises code but would pass for many incorrect outputs.
assertNotNull(service.calculateInvoice(input));

// Stronger: verifies amount, tax, and invariant for the business case.
Invoice invoice = service.calculateInvoice(input);
assertEquals(new BigDecimal("12.00"), invoice.subtotal());
assertEquals(new BigDecimal("2.40"), invoice.tax());
assertEquals(new BigDecimal("14.40"), invoice.total());
```

**Example 9 — decision table for authorization:**

```java
@ParameterizedTest
@CsvSource({
    "OWNER, true",
    "AUDITOR, false",
    "ANONYMOUS, false"
})
void onlyOwnerCanReversePayment(String role, boolean allowed) {
    assertEquals(allowed, policy.canReverse(Role.valueOf(role), payment));
}
```

Keep the table readable as policy expands; use named argument records for complex conditions and include resource ownership/tenant boundaries.

**Example 10 — property invariant (jqwik-style API; verify version):**

```java
@Property
void moneyRoundTripPreservesCents(@ForAll @IntRange(min = 0, max = 1_000_000) int cents) {
    Money money = Money.fromMinorUnits(cents);
    assertEquals(cents, money.toMinorUnits());
}
```

Property-based testing is useful for broad input spaces and invariants; it complements example-based regression cases. Record seed/reproduction information and ensure generators reflect valid domain states.

## F. Spring Boot testing

Spring tests range from plain Java unit tests, through focused **test slices**, to full `@SpringBootTest`. The Spring TestContext framework caches compatible `ApplicationContext` instances; too many unique properties, mocks, profiles, or configuration combinations fragment the cache. Context reuse can speed suites but shared mutable beans/context state can couple tests.

- `@WebMvcTest` focuses on MVC components and often requires collaborator mocks; pair with `MockMvc`.
- `@DataJpaTest` focuses on JPA/repository persistence and may replace the configured database depending on Boot/version/configuration; explicitly select a production-engine test DB when dialect behavior matters.
- `@JdbcTest` targets JDBC components; `@JooqTest` targets jOOQ where configured.
- `@JsonTest` focuses on JSON mapping; `@RestClientTest` focuses on client-side REST serialization/request behavior.
- `@SpringBootTest` loads a broad application context and is justified for wiring, configuration, or cross-component behavior that cannot be covered narrowly.
- `@ContextConfiguration`, `@TestConfiguration`, `@ActiveProfiles`, `@DynamicPropertySource`, and `@TestPropertySource` customize context/test environment. Use explicit properties and avoid environment-dependent defaults.

Use `@MockitoBean` where supported by the Spring Framework release; older code commonly uses Boot's `@MockBean`, deprecated in newer lines. Do not blindly replace annotations without checking resolved Framework/Boot versions. `MockMvc` exercises the MVC pipeline without a real network server; `WebTestClient` can target WebFlux and, depending on setup, MVC/application contexts or a live server. Controller tests should cover HTTP status, headers, body, validation, exception mapping, and security where relevant. Test security filters/authorization via real configured chain when the chain is under test, not only a mocked service method.

Test `@ConfigurationProperties` binding and validation explicitly. Scheduled/asynchronous tasks need controlled trigger/executor or awaitable signals, not arbitrary sleep. Transaction tests need careful commit/rollback assertions: Spring test-managed transactions often roll back at the end, but separate threads, async work, or `REQUIRES_NEW` may escape that transaction. Test DB configuration must match the behavior being claimed.

**Example 11 — MVC slice with `MockMvc`:**

```java
@WebMvcTest(PaymentController.class)
class PaymentControllerTest {
    @Autowired MockMvc mvc;
    @MockitoBean PaymentService service; // Use @MockBean on compatible older Boot versions.

    @Test void returnsCreatedReceipt() throws Exception {
        when(service.pay(any())).thenReturn(new Receipt("R-12"));
        mvc.perform(post("/payments").contentType(APPLICATION_JSON)
                        .content("""{"accountId":"A-1","amount":10.00}"""))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.id").value("R-12"));
    }
}
```

This tests Spring MVC mapping/serialization and controller behavior with one mocked service boundary. It does not prove service wiring, database behavior, or live-server networking. The text-block syntax requires a compatible JDK; annotation availability depends on Framework/Boot version.

**Example 12 — validation and error contract:**

```java
@Test
void rejectsInvalidPaymentRequest() throws Exception {
    mvc.perform(post("/payments").contentType(APPLICATION_JSON)
                    .content("""{"accountId":"","amount":-1}"""))
            .andExpect(status().isBadRequest())
            .andExpect(jsonPath("$.code").value("VALIDATION_FAILED"));
}
```

Assert stable public error fields, not internal exception names. Ensure the test uses real MVC validation and exception advice rather than bypassing them.

**Example 13 — service test without starting Spring:**

```java
@Test
void rejectsDuplicatePaymentBeforeCallingGateway() {
    PaymentService service = new PaymentService(repository, gateway);
    when(repository.existsByIdempotencyKey("K-1")).thenReturn(true);

    assertThrows(DuplicatePaymentException.class,
            () -> service.pay(commandWithKey("K-1")));
    verifyNoInteractions(gateway);
}
```

Prefer plain unit construction when container behavior is not the subject. A test slice is warranted when framework mapping, repository configuration, or serialization is the risk; full context is not the default for every test.

## G. Integration testing and Testcontainers

An integration test validates real component boundaries: JDBC dialect, migrations, constraints, serialization, broker behavior, client wiring, or framework configuration. Testcontainers provisions disposable dependencies using Docker-compatible runtimes; availability is an environment prerequisite, not assumed. Pin image versions deliberately, use dynamic mapped ports, and pass runtime endpoints with supported mechanisms such as `@DynamicPropertySource` or service connection integrations available in the target release.

**Reusable containers** can reduce startup time but preserve state across tests/runs and depend on local daemon/configuration. They are not generally appropriate in CI or shared environments without strict lifecycle/state discipline. Static shared containers save time but require per-test data isolation. Use explicit waits/health checks and bound startup time. Close resources; avoid fixed host ports.

Use production-engine-compatible images for PostgreSQL/MySQL, Kafka, Redis, or generic services. In-memory DBs differ in SQL dialect, collation, JSON, locking, isolation, constraints, query planner, DDL and type behavior; they are useful for fast logic tests only when those differences are irrelevant. Migration tests should start from a known prior schema, apply all migrations, and assert resulting schema/data. Testcontainers startup and parallel execution need resource limits and cleanup planning.

**Example 14 — PostgreSQL Testcontainers with dynamic connection properties (API is version-dependent):**

```java
@Testcontainers
@SpringBootTest
class PaymentRepositoryIT {
    @Container
    static final PostgreSQLContainer<?> postgres =
            new PostgreSQLContainer<>("postgres:16-alpine");

    @DynamicPropertySource
    static void databaseProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
}
```

This assumes JUnit Jupiter Testcontainers integration and a compatible Spring version; newer Spring integrations may offer service connections. Docker availability and image pull access are prerequisites. Do not hard-code a production image tag as a universal recommendation; choose the project's supported engine version.

**Additional example — Spring Data JPA test slice:**

```java
@DataJpaTest
class PaymentRepositoryTest {
    @Autowired PaymentRepository repository;

    @Test
    void findsPaymentByExternalId() {
        repository.save(new Payment("EXT-1", PaymentStatus.ACCEPTED));

        assertThat(repository.findByExternalId("EXT-1"))
                .get().extracting(Payment::status).isEqualTo(PaymentStatus.ACCEPTED);
    }
}
```

This tests repository mapping/query behavior inside the JPA slice. Check whether the project replaces its datasource with an embedded database; configure the production engine through Testcontainers when SQL, locking, types, or migration semantics are part of the requirement. Avoid starting the full Boot context for a repository-only test.

**Additional example — Kafka Testcontainers broker property (API varies by Testcontainers release):**

```java
@Container
static final KafkaContainer kafka =
        new KafkaContainer(DockerImageName.parse("apache/kafka-native:3.8.0"));

@DynamicPropertySource
static void kafkaProperties(DynamicPropertyRegistry registry) {
    registry.add("spring.kafka.bootstrap-servers", kafka::getBootstrapServers);
}
```

Use an image and container class supported by the resolved Testcontainers/Kafka versions; broker images and APIs change. Create isolated topics/groups, wait for the broker's readiness, and clean up. Docker is required; where Docker Compose integration is used, make lifecycle, ports, health checks, and state reset explicit rather than assuming it is available.

**Example 15 — migration test assertion:**

```java
@Test
void migratesLegacyPaymentRowsAndAddsIdempotencyConstraint() {
    migrationRunner.migrateToLatest();

    assertEquals(1, jdbc.queryForObject(
            "select count(*) from payment where idempotency_key is null",
            Integer.class));
    assertThrows(DataIntegrityViolationException.class,
            () -> insertDuplicateIdempotencyKey("K-1"));
}
```

For a meaningful migration test, create the historical schema/data state, run the actual migration chain, and assert data preservation, constraints, and compatibility. The snippet assumes a project migration harness; it is not tied to Flyway/Liquibase syntax.

**Example 16 — rollback is observed after transaction completion:**

```java
assertThrows(PaymentCreationException.class,
       () -> paymentService.createThenFail(command));

assertEquals(0, jdbc.queryForObject(
        "select count(*) from payment where external_id = ?",
        Integer.class, command.externalId()));
```

This must run outside the transaction under test or after it has completed; querying in the same uncommitted transaction cannot prove rollback. Test framework-managed rollback after-test behavior is not equivalent to testing application rollback semantics.

**Example 17 — transaction isolation requires controlled concurrent connections:**

```java
ExecutorService pool = Executors.newFixedThreadPool(2);
CountDownLatch bothRead = new CountDownLatch(2);
Future<?> first = pool.submit(() -> updateBalanceInTransaction(bothRead, accountId));
Future<?> second = pool.submit(() -> updateBalanceInTransaction(bothRead, accountId));
first.get(5, TimeUnit.SECONDS);
second.get(5, TimeUnit.SECONDS);
assertEquals(expectedBalance, loadBalance(accountId));
```

Use a real engine, barriers/latches rather than sleeps, bounded waits, and cleanup in `finally`. The assertion must reflect the intended isolation/locking contract. Build separate scenarios for optimistic conflicts, pessimistic locking, unique-key races, and deadlocks; avoid assuming a particular scheduler order.

## H. API and contract testing

API tests validate method, path, status, headers, request constraints, serialization, response schema, error shape, and compatibility. Test boundary behavior including malformed JSON, unknown fields where relevant, authentication/authorization, idempotency, and content negotiation. OpenAPI-driven validation can detect schema mismatch but does not establish business semantics or backward compatibility by itself.

Consumer-driven contracts capture interactions a consumer relies on; providers verify those expectations against their implementation. Pact concepts include consumer contracts, provider states, and provider verification; Spring Cloud Contract provides contract-driven stubs/tests in Spring ecosystems. Pin compatible plugin/framework versions. Contracts reduce integration uncertainty without a full distributed environment, but only cover declared interactions and states. Schema compatibility checks should consider old/new producer-consumer combinations, optional fields, enum expansion, defaults, and rollout order.

**Example 18 — illustrative Pact-style consumer contract (DSL varies by library version):**

```java
@Pact(consumer = "checkout", provider = "payment")
RequestResponsePact paymentAccepted(PactDslWithProvider builder) {
    return builder
            .given("account A-1 is active")
            .uponReceiving("a payment request")
            .path("/payments").method("POST")
            .willRespondWith().status(201)
            .body(new PactDslJsonBody().stringType("id").stringValue("status", "ACCEPTED"))
            .toPact();
}
```

The test should execute the consumer client against the generated mock server and publish/verify the contract in CI. This sketch is illustrative: Pact annotations/DSL depend on the chosen Java Pact version.

Contract verification is not a substitute for provider integration tests or a small number of deployed end-to-end checks. Test API gateways for routing, auth, transformations, quotas, and timeout propagation at the appropriate boundary; avoid duplicating all provider business tests through the gateway.

## I. Kafka and event-driven testing

A mocked `KafkaTemplate` can verify that application code requested a send, but cannot prove serialization, broker acknowledgement, partition selection, consumer group behavior, offset commits, retries, rebalances, or ordering. Use a real broker integration test (often Testcontainers) for those semantics; embedded brokers can provide fast tests but differ in version/configuration/topology and must not be treated as production-equivalent.

Test producers for key/partition, headers, schema/serialization, send failure and acknowledgement. Test consumers for consumer groups and group subscription, offset/ack behavior, duplicate delivery, idempotency, retry and dead-letter routing, ordering within a partition, rebalances, poison messages, and shutdown. At-most-once, at-least-once, and exactly-once are system guarantees involving broker configuration, commit/transaction boundaries, and external side effects. A committed offset does not make an external database write atomic. Validate outbox/inbox idempotency and eventual state with observable conditions, not arbitrary sleeps.

**Example 19 — producer integration verifies key and headers:**

```java
producer.send(new ProducerRecord<>("payment-events", "account-7", payload,
        new RecordHeaders().add("event-type", "PaymentAccepted".getBytes(UTF_8))))
        .get(5, TimeUnit.SECONDS);

ConsumerRecord<String, byte[]> record = pollOne(consumer);
assertEquals("account-7", record.key());
assertEquals("PaymentAccepted", header(record, "event-type"));
```

Run against a real test broker with isolated topic/group IDs and deterministic polling deadlines. This verifies broker/client serialization and metadata paths; schema registry behavior needs its own real-compatible test setup.

**Example 20 — consumer integration waits for an observable side effect:**

```java
sendEvent("payment-events", "event-42", validPaymentEvent());

await().atMost(Duration.ofSeconds(10))
        .untilAsserted(() -> assertTrue(repository.existsByEventId("event-42")));
```

The test should control topic/group lifecycle and assert offset/error policy separately. Awaitility-style polling must have a bounded deadline and report useful diagnostics; a sleep alone is not synchronization.

**Example 21 — duplicate delivery verifies idempotency:**

```java
sendEvent("payment-events", "event-42", validPaymentEvent());
sendEvent("payment-events", "event-42", validPaymentEvent());

await().untilAsserted(() ->
        assertEquals(1, repository.countByEventId("event-42")));
```

Use a uniqueness/idempotency mechanism in the real persistence path and assert the resulting business state, not just a mocked handler invocation count. Also test concurrent duplicate processing if that is possible.

**Example 22 — retry and dead-letter route on poison input:**

```java
sendEvent("payments", "bad-1", malformedEvent());

ConsumerRecord<String, byte[]> deadLetter = pollFrom("payments.DLT");
assertEquals("bad-1", deadLetter.key());
assertEquals("deserialization-failed", header(deadLetter, "failure-code"));
```

Verify bounded retry count, original payload/key/headers, failure metadata, and that a poison record does not block unrelated partitions. Exact error-handler/DLT configuration API depends on Spring Kafka release.

## J. Reactive programming testing

Use Reactor Test rather than blocking a reactive chain or sleeping. `StepVerifier` asserts signal order, completion/error, demand, and cancellation; `TestPublisher` controls signals; `PublisherProbe` verifies branch subscription/request/cancel; virtual time controls compatible Reactor schedulers when the publisher is assembled lazily inside the supplier.

Test `Mono`/`Flux` empty/value/error cases, retry count/backoff, cancellation cleanup, backpressure demand, timeout/fallback, context propagation, service composition, reactive DB transaction boundaries, and WebFlux through `WebTestClient`. Virtual time does not control arbitrary executors, external I/O, or real broker timers. Test actual R2DBC/driver behavior with a compatible real database when it matters. For Reactor details use the Reactive Programming Expert skill; this skill owns the testing approach.

**Example 23 — StepVerifier value and terminal signals:**

```java
StepVerifier.create(service.findRecent(accountId))
        .expectNextMatches(order -> order.accountId().equals(accountId))
        .expectNextCount(1)
        .verifyComplete();
```

Verify ordering/cardinality and completion, not just the first value. Add a bounded verification timeout in suites where an accidental hang is possible.

**Example 24 — virtual-time retry without wall-clock delay:**

```java
StepVerifier.withVirtualTime(() -> service.retryingLookup("A-1"))
        .thenAwait(Duration.ofSeconds(5))
        .expectNext(expected)
        .verifyComplete();
```

Construct the publisher inside the supplier so virtual scheduler configuration is in place. Assert intermediate attempts/timing explicitly when they are part of the policy.

**Example 25 — WebFlux endpoint through WebTestClient:**

```java
webTestClient.get().uri("/accounts/{id}", id)
        .exchange()
        .expectStatus().isOk()
        .expectHeader().contentTypeCompatibleWith(APPLICATION_JSON)
        .expectBody(AccountView.class)
        .value(view -> assertEquals(id, view.id()));
```

Choose a bound controller/context or live server based on whether network/runtime configuration is under test. Avoid turning every endpoint unit test into a full server startup.

**Example 26 — cancellation and context-sensitive behavior:**

```java
StepVerifier.create(service.streamWithCleanup(), 0)
        .thenRequest(1)
        .expectNext(first)
        .thenCancel()
        .verify();
verify(resource).close();
```

For Reactor Context, place `contextWrite` at the intended subscription boundary and assert the service sees the expected tenant/trace value. Verify asynchronous cleanup completes when that cleanup is part of the contract; a `doFinally` observation alone may not prove resource release.

## K. Database testing

This skill owns test strategy, not database internals/query optimization. Use real-engine tests for dialect-specific SQL, migrations, constraints, query mapping, isolation, locking, generated values, JSON/collation, and production-driver behavior. In-memory databases are useful for fast tests if their semantic differences do not affect the claim. Do not use them as evidence for production-engine behavior without a compatibility check.

Test repository queries, schema validation, FK/unique/check constraints, rollback, migration from supported prior versions, cleanup, data integrity, and concurrent access. Use transaction rollback for fast cleanup only when the work shares that transaction; async work, separate connections, and `REQUIRES_NEW` can escape it. Prefer unique test identifiers/schema/container per suite and avoid unsafe global truncation under parallel runs. Test builders should create valid minimal domain states, with explicit overrides for boundary cases.

Concurrency tests require controlled coordination (barriers, latches, multiple real connections), bounded timeouts, repeatability, and assertions on final invariants. Cover optimistic version conflicts, pessimistic lock timeouts, unique constraint races, serialization failures, and deadlock victim/retry behavior as appropriate. Do not depend on unspecified thread timing.

## L. Distributed systems and microservices testing

Test service boundaries with unit/component tests, real protocol integration, contracts, and a small set of end-to-end journeys. Distributed workflows can be delayed, duplicated, reordered across partitions, partially failed, or retried. Assert business invariants and eventual outcomes within explicit deadlines. Test saga forward/compensation transitions, outbox atomic persistence plus eventual publication, inbox deduplication, and recovery after process restart.

Inject timeouts, network failures (including connection resets), slow responses, dependency 5xx, broker unavailability, partial results, and circuit-breaker open/half-open behavior using controlled stubs/proxies or fault injection at the right boundary. Verify retry budgets, idempotency, deadline propagation, fallback behavior, and that fallback dependencies are not overloaded. Chaos testing introduces realistic faults to validate system hypotheses and recovery; define blast radius, abort conditions, observability, and authorization. It is not random production disruption.

Full end-to-end environments cannot cover every state/failure combination and are sensitive to deployment drift. Contract and focused integration tests give faster, clearer evidence; use E2E for critical composition and deployment assumptions.

**Example 27 — eventual workflow with bounded condition, not sleep:**

```java
placeOrder(orderId);

await().atMost(Duration.ofSeconds(15)).untilAsserted(() -> {
    Order order = orderRepository.findById(orderId).orElseThrow();
    assertEquals(OrderStatus.CONFIRMED, order.status());
    assertTrue(outboxRepository.wasPublished(orderId));
});
```

Use a unique test key and observable state. On timeout, report the last state, consumer lag, and correlated logs; also test duplicate event/restart paths instead of only the happy workflow.

**Example 28 — circuit breaker state and recovery:**

```java
when(remote.call()).thenThrow(new IOException());
assertThrows(CallNotPermittedException.class, () -> invokeUntilBreakerOpens());

breaker.transitionToClosedState(); // Test-only controlled reset, if supported by chosen library.
when(remote.call()).thenReturn(response);
assertEquals(response, invoke());
```

Prefer testing policy configuration and observable calls through the actual decorator/library version. Avoid tests that rely on arbitrary failure counts or elapsed real time; inject a clock/scheduler or use supported virtual-time mechanisms. Reset breaker state between tests.

## M. Performance and load testing

Distinguish:

- **Load:** expected/peak traffic under declared profile.
- **Stress:** beyond expected capacity to identify failure/degradation boundary.
- **Spike:** abrupt ramp to test elasticity/queueing.
- **Soak/endurance:** sustained operation to reveal leaks, bloat, queue buildup, and degradation.
- **Scalability:** response as load/resources/nodes grow.
- **Capacity:** maximum acceptable throughput/latency/error objective under constraints.

Measure throughput, concurrency, latency distribution (p50/p90/p95/p99), error/timeout rate, resource use, queue depth, GC, connection pools, DB waits, and broker lag. Define warm-up and steady-state windows, data volume/distribution, cache state, environment, client model, and SLO. **Coordinated omission** occurs when a load generator waits for a slow response before scheduling the next request, under-reporting latency during stalls; choose a tool/mode that avoids or accounts for it.

Gatling, k6, and JMeter can generate application-level load; configure workload realism and validate generator capacity. JMH is for controlled JVM microbenchmarks, not end-to-end service performance. Java Flight Recorder can help diagnose CPU, allocation, locks, and GC during representative runs. Performance regression gates need stable hardware/environment, tolerance bands, trend history, and actionable reports; noisy thresholds create false alarms.

**Example 29 — performance-test scenario and acceptance thresholds (tool-neutral):**

```text
Warm up 5 minutes; sustain 300 requests/second for 20 minutes;
record p50/p95/p99 latency, errors, CPU, heap/GC, DB pool wait and DB I/O.
Pass only if p99 < 250 ms, errors < 0.1%, and resource headroom remains.
```

These are illustrative thresholds, not recommendations; derive them from an explicit SLO and realistic environment. Run the same workload before/after, include data at expected scale, and investigate bottlenecks before tuning.

## N. Security testing

Test authentication (valid/invalid/expired credentials), authorization per role/tenant/resource ownership, and negative access cases. Validate untrusted input at boundaries and test injection classes using safe controlled payloads; include serialization/parser limits, path traversal, SSRF, access-control bypass, and secrets/log exposure where relevant. Map tests to applicable OWASP Top 10 risks, not a checklist-only claim of security.

Run dependency vulnerability checks, secret scanning, static/dynamic analysis, and API security tests appropriate to the system. Verify that errors do not leak credentials, tokens, PII, SQL, or internal topology. Security tests need safe test identities/data and must not target systems without authorization. The Security Expert skill owns vulnerability analysis; this skill covers how to test and preserve security regressions.

**Example 30 — authorization matrix including denial:**

```java
@ParameterizedTest
@CsvSource({"OWNER, true", "SUPPORT, false", "OTHER_TENANT, false"})
void onlyOwnerCanReadSensitiveAccount(Role role, boolean allowed) {
    mockUser(role);
    mvc.perform(get("/accounts/{id}/private", accountId))
            .andExpect(allowed ? status().isOk() : status().isForbidden());
}
```

Run through the configured security filters and verify tenant/resource ownership, not only role names. Include unauthenticated behavior and avoid returning distinguishable sensitive details where policy forbids it.

## O. Flaky tests and test reliability

Common causes include races, shared mutable state, test-order dependence, wall-clock/time zones, random seeds, async sleeps, external service instability, resource leaks, DB isolation/cleanup, parallel port collisions, container readiness, and overloaded CI. A retry may produce a green build while hiding a real race or reliability defect; do not make retries the default.

Diagnose with failure rate and environment correlation, repeat/parallel/order-randomized runs, thread dumps, logs, seeds, timestamps, resource metrics, and test-level isolation. Make clocks/randomness injectable, coordinate with latches/conditions, use unique data and dynamic ports, assert eventual conditions with bounded deadlines, and close resources. If temporarily quarantined, assign an owner, issue, reason, expiry, and non-blocking visibility; retain a policy for critical-path failures.

Track first-run pass rate, flaky retry rate, mean time to diagnose, failure attribution, suite duration, and quarantine age. Reliability metrics should guide fixes, not incentivize suppressed failures.

**Example 31 — replace race-prone sleep with synchronization:**

```java
CountDownLatch completed = new CountDownLatch(1);
service.startAsync(completed::countDown);

assertTrue(completed.await(2, TimeUnit.SECONDS), "background task did not complete");
assertEquals(expected, repository.findResult(jobId));
```

The latch establishes a completion signal; the bounded wait prevents hangs. In production APIs prefer an awaitable future/event/result that exposes completion and failure, rather than adding test-only synchronization to hide a design defect.

**Example 32 — fixed time and deterministic identifier source:**

```java
Clock clock = Clock.fixed(Instant.parse("2026-01-02T03:04:05Z"), ZoneOffset.UTC);
InvoiceService service = new InvoiceService(repository, clock, () -> "INV-TEST-1");

Invoice invoice = service.issue(command);

assertEquals(Instant.parse("2026-01-02T03:04:05Z"), invoice.issuedAt());
assertEquals("INV-TEST-1", invoice.id());
```

Control nondeterministic inputs at a meaningful boundary. Do not replace every global source with a framework when a simple constructor dependency suffices.

**Additional example — optimistic-lock conflict:**

```java
Payment first = repository.findById(id).orElseThrow();
Payment stale = repository.findById(id).orElseThrow();

first.approve();
repository.saveAndFlush(first);
stale.cancel();

assertThrows(ObjectOptimisticLockingFailureException.class,
        () -> repository.saveAndFlush(stale));
```

This assumes an entity version column, a JPA repository, and Spring's exception translation; exact exception timing/type depends on provider and transaction boundary. Use the production database/provider when validating locking semantics and assert that the committed state remains correct after the stale write fails.

## P. CI/CD and test automation

Separate suites by purpose and execution cost (e.g. unit, integration, contract, system, performance, security), using JUnit tags/categories and build profiles only when they remain discoverable and maintainable. Fast feedback should run first, but required evidence cannot be silently skipped for a release. Configure Maven Surefire/Failsafe or Gradle test tasks with the project's conventions; verify exact plugin/tool versions, fork/parallel behavior, system properties, and test discovery. In GitHub Actions or another CI platform, keep job prerequisites, service/container setup, test reports, timeouts, and artifact retention explicit; do not assume platform-specific service containers are equivalent to application deployment.

JUnit XML and CI-native reporting should preserve test identity, stack traces, attachments, logs, and flaky/rerun status. Cache build dependencies/artifacts where safe; do not cache mutable test DB state. Containerized tests need daemon availability, image pinning/pull strategy, network/security policy, cleanup, and resource limits. Test environment provisioning should be reproducible and isolated; avoid shared mutable environments for parallel jobs.

Optimize test time by measuring slow tests, removing redundant broad context startups, running independent tests in parallel with isolated resources, splitting/sharding large suites, reusing immutable setup safely, and limiting expensive E2E scenarios. Do not weaken assertions, disable flaky tests without ownership, or reduce meaningful coverage to achieve a faster green check. Release gates should make required skipped/failed tests visible and define accountable exceptions.

**Example 33 — Gradle tag separation (illustrative Kotlin DSL):**

```kotlin
tasks.register<Test>("integrationTest") {
    useJUnitPlatform { includeTags("integration") }
    shouldRunAfter(tasks.test)
}
```

Wire source sets, dependencies, and CI invocation according to the existing build; this fragment alone does not establish a complete Gradle integration-test setup. Maven profiles/Failsafe have different lifecycle behavior.

## Q. Advanced testing techniques

- **Property-based:** generate inputs for invariants and broad spaces; constrain generators and preserve reproducible seeds.
- **Mutation:** introduce controlled faults to evaluate assertion sensitivity; interpret surviving/equivalent mutants and runtime cost.
- **Fuzzing:** explore malformed/unexpected inputs and parser/state boundaries; isolate unsafe inputs and retain minimized reproducers.
- **Differential:** run equivalent inputs against two implementations/versions and compare normalized outputs; account for intentional semantic differences.
- **Snapshot/golden master:** compare serialized output or legacy behavior; review updates carefully, normalize nondeterminism, and avoid snapshots that obscure meaningful assertions.
- **Model-based/state-machine:** define states, commands, invariants, and transitions, then generate sequences; useful for protocols, ledgers, caches, and workflows.
- **Fault injection/chaos:** introduce controlled latency, loss, process/node failure, or dependency errors with safety limits; validate recovery/observability, not just survival.
- **Metamorphic:** when exact output is hard to know, assert relations across transformed inputs (e.g. sorting twice is idempotent); ensure relation matches domain semantics.
- **Consumer-driven contracts:** protect consumer/provider compatibility without exhaustive deployed E2E; keep contracts focused on actual usage.

Use advanced methods when risk, input space, state complexity, or legacy uncertainty warrants their cost. They complement—not replace—clear examples and ordinary integration tests.

## Testing design principles

- Test observable behavior, invariants, and public contracts instead of private implementation details.
- Prefer independent, deterministic tests with explicit inputs and useful failure diagnostics.
- Use real dependencies when the dependency's semantics are the behavior under test; mock boundaries when doing so gives honest, focused evidence.
- Avoid excessive mocks, interaction assertions, and full Spring context startup for simple logic.
- Avoid in-memory substitutes when production engine behavior matters.
- Cover failure, boundary, concurrency, authorization, duplicate, retry, and recovery paths according to risk.
- Control test data, time, randomness, network, and asynchronous scheduling; keep resource ownership explicit.
- Balance execution speed with confidence and maintenance cost; preserve important test evidence during refactoring.
- Diagnose flaky causes; never remove tests or weaken assertions merely to pass a build.
- State the confidence and gaps left by each testing level; no single suite proves the whole distributed system correct.
