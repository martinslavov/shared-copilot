---
name: spring-boot-expert
description: Provide practical senior-level guidance for Spring Framework and Spring Boot, including dependency injection, bean lifecycle, auto-configuration, AOP, transactions, MVC, JPA, security, testing, async execution, architecture, and production operations. Use when implementing, reviewing, debugging, or operating Spring applications.
---

# Spring Boot Expert

Use this skill for Spring Framework and Spring Boot implementation, architecture, debugging, reviews, and operations. Explain both the public contract and the relevant internal mechanism. Choose the simplest design that fits the existing project; annotations and framework layers do not replace understanding lifecycle, proxy boundaries, transaction semantics, or runtime costs.

## Version and evidence policy

This repository contains no Spring application, build descriptor, dependency lock/configuration, or Spring configuration from which to determine Spring Boot or Framework versions. In a consuming repository, inspect the resolved dependency graph, build files, dependency-management/BOM configuration, and runtime deployment. Do not infer the version from the latest documentation or from this skill.

Identify version-sensitive advice explicitly. In particular:

- Spring Boot 3.0 migrated to Spring Framework 6 and Jakarta EE APIs; imports such as `javax.servlet.*` and `javax.persistence.*` generally become `jakarta.servlet.*` and `jakarta.persistence.*`. Do not mix incompatible API generations.
- Spring Boot 2.x and 3.x differ in supported JDKs, dependency generations, configuration metadata, and test APIs. Verify the project's exact minor release.
- Boot 2.7 introduced the `AutoConfiguration.imports` registration mechanism while retaining compatibility paths for older auto-configuration registration. Use the registration format expected by the target Boot line and verify against its reference documentation.
- Spring Framework 6.2 introduced `@MockitoBean`/`@MockitoSpyBean`; Spring Boot 3.4 deprecated Boot's `@MockBean`/`@SpyBean` in favor of the Framework annotations. Check exact availability in the project's resolved versions.
- Spring APIs and defaults evolve. Verify signatures, defaults, and deprecations against documentation matching the project's exact version.

Separate Spring guarantees from implementation details, provider behavior, and database behavior. Spring source-code observations can explain a version's implementation but are not stable contracts across releases.

## A. Spring Framework fundamentals

### IoC, DI, and container roles

Inversion of Control means the application does not own every object's construction and coordination; Spring's container creates and wires managed objects. Dependency Injection is one way the container supplies collaborators. The container also provides lifecycle callbacks, scopes, environment/configuration, resource loading, events, and integration with infrastructure such as AOP.

`BeanFactory` is the foundational bean container: it resolves bean definitions and creates beans. `ApplicationContext` builds on it and adds application-facing facilities such as events, message resolution, resource loading, environment integration, and easier integration with annotation processing. Typical Boot applications use an `ApplicationContext`; direct `BeanFactory` use is appropriate only for narrow container needs.

`BeanFactoryPostProcessor` modifies bean definitions or container metadata **before** ordinary application beans are instantiated. `BeanDefinitionRegistryPostProcessor` can register additional definitions at this phase. `BeanPostProcessor` sees bean instances around initialization and may return a wrapped proxy. Keep these infrastructure callbacks small: eagerly looking up application beans in a post-processor can force premature creation and bypass expected processing.

Spring modules commonly used:

- **Core / Beans / Context / Expression:** container, dependency resolution, environment, events, SpEL.
- **AOP:** proxy-based cross-cutting interception.
- **Data Access / Transactions:** transaction abstraction and integration with JDBC/ORM providers.
- **Web MVC / WebFlux:** Servlet-based MVC or reactive HTTP stack; choose according to application needs.
- **Messaging / Integration:** message-driven and system-integration abstractions.
- **Spring Security:** authentication, authorization, and web/security integrations.
- **Testing:** test context framework and Spring test utilities.

Do not add a module merely because it exists; use dependency versions managed by the project's Boot dependency management unless a justified compatibility override is needed.

### Bean definitions and configuration

`@Component` is a generic component stereotype. `@Service` communicates application/domain service intent, `@Repository` communicates persistence role and enables persistence exception translation when the relevant infrastructure is active, and `@Controller`/`@RestController` identifies web components. These stereotypes are all candidates for component scanning; their semantics and integrations are not identical.

`@Configuration` classes declare bean methods. Full configuration classes are enhanced by Spring so inter-bean `@Bean` calls route through the container; “lite” configuration such as `@Component` classes with `@Bean` methods may not intercept direct calls between methods. Prefer method-parameter injection in `@Bean` methods so dependencies remain explicit:

```java
@Configuration
class ClientConfiguration {
    @Bean
    HttpClient httpClient(ClientProperties properties) {
        return HttpClient.newBuilder()
                .connectTimeout(properties.connectTimeout())
                .build();
    }
}
```

`@Import` composes configuration or registers imported components. `@ComponentScan` searches from its base package; place the application class at a deliberate root or configure scan packages explicitly. Broad scans can discover unintended components and create accidental coupling.

When multiple beans match a dependency, Spring uses type and qualifier metadata, primary candidates, names, and other resolution rules. `@Primary` supplies a default for a type; `@Qualifier` narrows a specific injection point. Qualifiers are semantic selectors, not merely a workaround for unclear bean naming:

```java
interface PaymentGateway { }

@Service("cardGateway")
class CardGateway implements PaymentGateway { }

@Service
class CheckoutService {
    CheckoutService(@Qualifier("cardGateway") PaymentGateway gateway) { }
}
```

Conditional registration (`@Profile`, `@Conditional`, Boot's `@ConditionalOn...`) evaluates metadata/environment/bean presence during configuration. It does not dynamically switch existing consumers when properties later change. Conditions should be visible, documented, and testable.

XML configuration remains supported in Spring Framework and legacy applications, but new Boot code normally uses Java configuration, component scanning, and properties. Preserve XML where migration risk outweighs benefit; do not introduce XML for a new application without a concrete reason.

### Dependency injection resolution

At a high level, Spring registers bean definitions, determines candidates for injection points, resolves constructor or property dependencies (including qualifiers and primary candidates), creates instances, performs property population, invokes aware callbacks and post-processors, runs initialization callbacks, and may expose a wrapped object such as an AOP proxy. Exact internal ordering has extension points and version-specific details; rely on documented lifecycle contracts rather than assuming a simplistic sequence.

Prefer constructor injection for required collaborators: dependencies are visible, objects can be immutable, and missing dependencies fail during startup. Use setter injection for genuinely optional/reconfigurable dependencies or framework constraints. Field injection hides dependencies and complicates plain unit testing; avoid it for application code.

Circular dependencies usually indicate unclear ownership or overly coupled responsibilities. Constructor cycles cannot be constructed without indirection and should be fixed by redesigning responsibilities, extracting a shared collaborator, or introducing an appropriate event/port boundary. Spring may resolve some setter/field singleton cycles in certain configurations, but Boot circular-reference policy has varied and allowing such cycles obscures design problems. Do not use `@Lazy` merely to silence a cycle unless deferred creation is an intentional boundary.

Spring bean conditions use definitions and environment information, so conditions should be deterministic and should not rely on eager lookup of arbitrary application objects. In Boot, prefer a supported conditional annotation over custom container mutation for ordinary optional integration.

## B. Bean lifecycle and scope

### Typical singleton lifecycle

A common singleton lifecycle is:

1. Register bean definitions and run registry/factory post-processors.
2. Instantiate the bean (constructor/factory method).
3. Populate dependencies and properties.
4. Invoke awareness callbacks such as `BeanNameAware` or `ApplicationContextAware`, when implemented.
5. Apply `BeanPostProcessor` before-initialization callbacks.
6. Invoke initialization callbacks: `@PostConstruct`, `InitializingBean.afterPropertiesSet()`, then a configured init method (the exact callback ordering follows Spring lifecycle contracts).
7. Apply post-initialization processors; auto-proxy creators may wrap the target and expose a proxy.
8. Use the exposed bean; on context shutdown, invoke destruction callbacks for managed singleton beans.

Prefer one clear lifecycle mechanism over implementing multiple equivalent callbacks. `@PostConstruct`/`@PreDestroy` use Jakarta annotations in modern Spring 6/Boot 3, while older Spring generations used `javax.annotation` when available. `InitializingBean` and `DisposableBean` couple code directly to Spring; use them only when that coupling is appropriate. Prototype destruction is generally not managed by the container after handing the instance to a caller; the caller owns cleanup.

### Scopes and thread safety

| Scope | Meaning | Important caveat |
|---|---|---|
| `singleton` | One bean instance per bean definition per container | It is not automatically thread-safe; request concurrency shares the instance |
| `prototype` | A new instance for each container lookup/injection creation | Injecting a prototype into a singleton normally resolves it once; use a provider/lookup method for repeated instances |
| `request` | One instance per HTTP request | Requires an active web request and proxy/provider when used from a longer-lived scope |
| `session` | One instance per HTTP session | State and memory live across requests; avoid storing sensitive or unbounded data |
| `application` | One instance per `ServletContext` | Web-container scope, distinct from Spring singleton |

Use singleton beans for stateless services and immutable configuration. A singleton with mutable shared state needs an explicit concurrency design. Scope proxies/providers defer resolution of shorter-lived beans; do not let an application-scoped service retain request state accidentally.

`@Lazy` defers bean creation until first use (subject to where it is declared and dependency resolution). It can reduce startup work or break a deliberate optional boundary, but can move failures to runtime and hide dependency cycles. Measure startup and preserve fail-fast behavior for required infrastructure.

`FactoryBean<T>` is a Spring extension point whose `getObject()` produces the bean exposed under its bean name; requesting the factory itself uses the `&` prefix. Do not confuse it with ordinary factory methods annotated `@Bean`.

AOP proxy creation is typically performed by bean post-processors. The injected reference may be a proxy while the target is the original object. This distinction explains self-invocation and proxy-type behavior; see AOP and transaction sections.

## C. Spring Boot internals and auto-configuration

`@SpringBootApplication` composes `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`. `SpringApplication.run` prepares an environment, determines application type, creates and refreshes an appropriate context, loads sources/initializers/listeners, invokes runners, and reports startup. Exact internals evolve; use lifecycle hooks documented for the target Boot release instead of depending on private startup order.

Auto-configuration contributes conditional bean definitions based on the classpath, properties, existing beans, and application type. It is not “magic”: Boot evaluates configuration metadata and conditions during context refresh. A user bean commonly causes an auto-configuration guarded by `@ConditionalOnMissingBean` to back off. Inspect the condition evaluation report/startup diagnostics when expected configuration is absent.

Common conditions:

- `@ConditionalOnClass`: an optional class/library is present.
- `@ConditionalOnMissingBean`: user/application configuration has not supplied a matching bean.
- `@ConditionalOnProperty`: a property matches the configured condition.
- `@ConditionalOnBean`: a prerequisite bean definition exists.

Use conditions to create optional, composable configuration; avoid conditions dependent on implementation details or broad bean types that cause surprising matches.

Boot 2.7+ auto-configuration registration uses `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`; older Boot 2.x generations commonly registered candidates through `spring.factories`. Verify the exact Boot release's format, annotations, ordering, and test utilities before authoring a starter. A custom starter usually separates dependency aggregation from auto-configuration and configuration metadata; avoid creating one for an application with no reuse requirement.

Use `@ConfigurationProperties` for structured, validated external configuration. Prefer typed properties with documented defaults over scattered `@Value` strings for a group of settings:

```java
@ConfigurationProperties("catalog.client")
@Validated
record CatalogClientProperties(@NotNull URI baseUrl,
                               @NotNull Duration connectTimeout) { }
```

Record binding, validation, and registration details depend on the target Boot/Spring version; confirm the project's requirements. Do not place secrets in source-controlled YAML or log bound credentials.

`Environment` provides property sources and profiles. `application.properties` and YAML are alternative formats for externalized configuration; choose the project's convention. Profile-specific configuration supports environment differences, not arbitrary business feature branching. Property precedence is layered and version/source dependent (command-line, environment, config data, and other sources can override defaults); use the target Boot documentation and debug effective values safely. Do not assume a profile file overrides every higher-precedence source.

## D. Spring AOP and proxies

Spring AOP applies advice to method executions through proxies. Core terms:

- **Aspect:** module containing cross-cutting behavior.
- **Advice:** action run before/after/around a matched join point.
- **Pointcut:** predicate selecting join points.
- **Join point:** in Spring proxy AOP, an intercepted method execution on a proxied object (not arbitrary field access or every possible AspectJ join point).

`@Aspect` declares an aspect when AspectJ integration and proxy configuration are enabled. `@Around` receives a `ProceedingJoinPoint`; call `proceed()` exactly as intended, preserve return/exception semantics, and avoid swallowing failures:

For transparent logging/timing, preserve the original outcome:

```java
@Aspect
@Component
class TimingAspect {
private final MeterRegistry registry;

TimingAspect(MeterRegistry registry) {
    this.registry = registry;
}

@Around("@annotation(MeasureExecution)")
Object measure(ProceedingJoinPoint joinPoint) throws Throwable {
    long started = System.nanoTime();
    try {
        return joinPoint.proceed();
    } finally {
        long elapsedNanos = System.nanoTime() - started;
        // Record a bounded-cardinality metric; avoid user IDs or raw arguments as tags.
        registry.timer("app.method",
                "method", joinPoint.getSignature().getName())
                .record(elapsedNanos, TimeUnit.NANOSECONDS);
    }
}
```

`MeasureExecution` is an application-defined marker annotation, and the snippet assumes the corresponding Spring AOP, AspectJ annotation, Micrometer, and `TimeUnit` imports. This is an illustrative metric aspect, not a recommendation to replace framework instrumentation or Micrometer Observation. Production metrics should use bounded tags and avoid sensitive data. Exception logging should not duplicate logs already emitted at the owning boundary.

Spring often uses JDK dynamic proxies for interface-based beans and CGLIB subclass proxies when class-based proxying is selected or required. Exact selection depends on configuration and version. JDK proxies expose interface methods; subclass proxies cannot override final classes/methods and have construction/visibility constraints. Do not rely on concrete-type injection when a JDK proxy may be exposed.

Proxy interception only occurs when a call crosses the proxy. A method calling another method on `this` bypasses the proxy; this is the self-invocation problem for `@Transactional`, `@Async`, and proxy-based advice. Prefer moving the advised operation to a separate collaborator or redesigning the boundary; self-injecting proxies is usually harder to reason about.

Proxy AOP generally requires interceptable methods. Private/final methods cannot be overridden by subclass proxies; interface proxies only expose interface methods. Aspect ordering can be controlled with `@Order`/`Ordered`, but interactions such as transaction-vs-logging order must be explicit and tested. AspectJ weaving can intercept broader join points, including self-invocation in applicable configurations, but introduces weaving/build/runtime complexity; use only for requirements proxy AOP cannot meet.

Common uses include transactions, security method interception, caching, metrics, and cross-cutting auditing. Do not put core business decisions in aspects; hidden control flow harms readability and debugging.

## E. Spring transactions

### Abstraction and interception

Spring's transaction abstraction coordinates a transaction manager with resources such as JDBC connections or JPA entity managers. `PlatformTransactionManager` is the imperative contract; `ReactiveTransactionManager` works with reactive pipelines and Reactor context. The transaction manager and resource provider determine the actual database transaction behavior.

In common proxy mode, `@Transactional` is metadata read by transaction advice around an intercepted method. The interceptor obtains/joins/suspends a transaction according to propagation, applies settings, invokes the method, and commits or rolls back according to the outcome. Annotation presence alone does not guarantee interception: the bean must be managed, the method must be reached through the relevant proxy, and the selected manager must manage the resource.

Imperative transaction resources are commonly bound to the executing thread. Reactive transactions use reactive context and require the reactive chain to remain in the supported context; imperative thread-local assumptions do not transfer. Spring transaction behavior is orchestration; isolation, locking, constraints, commit durability, and supported savepoints are ultimately provided/defined by the database and driver.

### Propagation

| Propagation | Behavior when a transaction exists | Typical use / caution |
|---|---|---|
| `REQUIRED` | Join it; otherwise create one | Default for a unit of work; inner settings may not replace the outer transaction's settings |
| `REQUIRES_NEW` | Suspend the current transaction and create an independent one | Independent audit/outbox-like work only when atomicity trade-off is intended; needs another resource/connection and can exhaust pools |
| `SUPPORTS` | Join if present; otherwise execute without one | Optional participation; behavior with synchronization depends on manager/configuration |
| `NOT_SUPPORTED` | Suspend existing transaction and execute non-transactionally | Long external work that must not hold a DB transaction; suspended resources may still be retained |
| `MANDATORY` | Require an existing transaction; otherwise fail | Enforce caller-owned transaction boundary |
| `NEVER` | Require no existing transaction; otherwise fail | Assert non-transactional execution |
| `NESTED` | Use a nested transaction/savepoint when supported; otherwise behavior depends on manager | Not equivalent to `REQUIRES_NEW`; support is manager/database-specific |

Propagation describes Spring's participation policy, not a universal database feature. A nested savepoint does not create an independent committed transaction.

### Boundaries, self-invocation, and REQUIRES_NEW

With proxy-based transaction management, calls must cross the proxy:

```java
@Service
class ImportService {
    void importAll(List<Row> rows) {
        for (Row row : rows) {
            saveOne(row); // self-invocation: does not cross the transaction proxy
        }
    }

    @Transactional
    public void saveOne(Row row) {
        // In proxy mode, this annotation is not applied to the call above.
    }
}
```

Move the transaction boundary to a separate Spring bean, or annotate the externally invoked use-case method when one transaction for the whole import is intended:

```java
@Service
class RowWriter {
    @Transactional
    public void saveOne(Row row) {
        // Invoked through the RowWriter proxy from another bean.
    }
}
```

Private methods are not externally proxy-invoked entry points; do not rely on `@Transactional` there. AspectJ transaction mode can differ, but is not the default and must be configured.

If method A is transactional and calls method B with `REQUIRES_NEW`, B starts an independent transaction only if the call crosses B's transaction proxy and the chosen manager supports the operation:

```java
@Service
class OrderService {
    private final AuditService auditService;

    OrderService(AuditService auditService) { this.auditService = auditService; }

    @Transactional
    public void placeOrder(Order order) {
        saveOrder(order);
        auditService.recordAttempt(order.id()); // proxy boundary
        continueOrderProcessing(order);
    }
}

@Service
class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void recordAttempt(UUID orderId) {
        // Commits/rolls back independently of OrderService's transaction.
    }
}
```

If the outer transaction later rolls back, a successfully committed inner `REQUIRES_NEW` transaction remains committed. This may be desired for an attempt audit, but can create inconsistent business records; use an outbox or another explicit consistency design when appropriate. The suspended outer transaction may retain a connection while the inner transaction obtains another; pool sizing and concurrent nesting can cause pool exhaustion.

If A and B are methods on the same bean, `this.b()` bypasses the proxy, so `REQUIRES_NEW` is not applied. Extract B to a separate bean or use an explicitly configured programmatic transaction boundary when that is clearer.

### Rollback, isolation, read-only, synchronization

By default, Spring's declarative transaction rules normally roll back on unchecked exceptions (`RuntimeException`) and `Error`, not checked exceptions. Configure `rollbackFor`/`noRollbackFor` when the domain contract requires different behavior, and verify exact framework/version rules:

```java
@Transactional(rollbackFor = ImportFormatException.class)
public void importFile(Path path) throws ImportFormatException {
    // Checked ImportFormatException also marks this transaction for rollback.
}
```

Catching an exception and returning normally usually prevents the interceptor from seeing that exception; an inner participating transaction may also mark the shared transaction rollback-only, causing `UnexpectedRollbackException` at the outer commit. Do not swallow failures that should abort the unit of work.

Isolation levels request semantics from the transaction manager/database. `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, and `SERIALIZABLE` differ in visibility/anomaly guarantees, but actual support and implementation vary by database. Spring cannot make a database provide an unsupported isolation model. A method joining an existing transaction typically cannot independently change its isolation/timeout/read-only characteristics unless validation/configuration is enabled.

`readOnly = true` is generally a hint to the manager/provider/driver and may enable optimizations or prevent writes in some configurations; it is not a portable guarantee that writes are impossible. Treat read-only as intent, not authorization or integrity protection.

`TransactionSynchronizationManager` and transaction synchronization callbacks allow resource-aware hooks such as after-commit actions. Avoid using callbacks as a durable messaging guarantee: a process can fail after commit before publishing. Use a transactional outbox when reliable delivery is required. Do not perform slow remote calls while holding a database transaction open.

Multiple transaction managers require deliberate selection, often by qualifier/name (for example `@Transactional("ordersTransactionManager")`). A transaction manager generally controls its own resource; two managers do not automatically create a distributed atomic transaction. Use an explicit distributed consistency strategy instead of assuming annotations coordinate multiple databases.

### Database and async boundaries

Spring commonly binds a connection/entity manager to the transaction context and obtains/releases it through the configured manager. Flush sends pending ORM changes to the database; commit finalizes the database transaction. A flush can fail before commit and does not itself mean committed data is durable. Connection pools (commonly HikariCP in Boot JDBC configurations) must have capacity consistent with transaction duration and nested work.

Imperative `@Transactional` context does not automatically propagate to a newly started thread or `@Async` task. The async operation needs its own transaction boundary if it performs transactional work. Never pass a transaction-bound connection/entity manager between threads. Reactive transactions are instead associated with Reactor context and require compatible reactive access patterns.

### Transaction anti-patterns

- Assuming self-invocation, private methods, or object construction with `new` activates advice.
- Huge transactions containing HTTP calls, sleeps, user interaction, or unbounded loops.
- Using `REQUIRES_NEW` to silence rollback behavior without understanding independent commits and pool use.
- Catching exceptions and returning success after partial writes.
- Assuming `readOnly` enforces write prevention or that isolation names have identical effects on every DB.
- Assuming one annotation atomically spans multiple transaction managers.
- Starting `@Async` work and expecting it to share the caller's imperative transaction.
- Publishing a message in an after-commit callback as a durable outbox substitute.

## F. Spring MVC and REST APIs

### Request path

A typical Servlet MVC request flows through the servlet container and filters, then `DispatcherServlet`. A `HandlerMapping` selects a controller/handler; a `HandlerAdapter` invokes it. Argument resolvers bind path/query/header/body values and validation; message converters serialize/deserialize content (commonly Jackson for JSON when configured). Exception resolvers and `@ControllerAdvice` map failures, and return-value handlers/converters produce the response.

Filters operate at the Servlet boundary and can wrap or reject requests before MVC (Spring Security is filter-chain based). Interceptors run in MVC around mapped handler execution and have access to handler metadata. Use filters for cross-cutting Servlet concerns and security integration; use interceptors for MVC-specific concerns. Neither replaces service-layer authorization or domain validation.

```java
@RestController
@RequestMapping("/api/orders")
class OrderController {
    private final OrderService orders;

    OrderController(OrderService orders) { this.orders = orders; }

    @PostMapping
    ResponseEntity<OrderView> create(@Valid @RequestBody CreateOrderRequest request) {
        OrderView created = orders.create(request);
        return ResponseEntity.created(URI.create("/api/orders/" + created.id()))
                .body(created);
    }
}
```

Use request/response DTOs rather than exposing persistence entities. `@RequestParam`, `@PathVariable`, `@RequestHeader`, and `@RequestBody` communicate binding intent. Bean Validation (`jakarta.validation` in modern Boot 3/Spring 6; older generations use `javax.validation`) validates declared constraints; `@Valid` triggers cascaded validation, while `@Validated` can enable groups and method validation depending on context. Validation is not authorization and does not replace domain invariants.

`@ControllerAdvice`/`@RestControllerAdvice` can map domain/application exceptions to stable API error responses. Return appropriate status codes and avoid leaking stack traces, SQL, tokens, or internal class names. Define a consistent error schema; handle validation and not-found/conflict cases deliberately.

`ResponseEntity` is useful when status/headers vary; otherwise a direct response type is simpler. Content negotiation uses request headers, configured strategies, and converters. Avoid relying on undocumented converter ordering or accepting ambiguous content types.

Use composed mappings (`@GetMapping`, `@PostMapping`, etc.) for clarity. REST API design should consider resource identity, safe/idempotent methods, pagination, validation, concurrency conflicts, versioning/compatibility, caching, and stable error semantics. Multipart handling should enforce file size/type limits at the appropriate container and application layers, avoid trusting filenames/content types, and stream large uploads where possible.

## G. Spring Data JPA and Hibernate

Spring Data repositories generate implementations from repository interfaces and query metadata; `JpaRepository` adds JPA-oriented operations beyond basic `CrudRepository`. Repository methods are not automatically a substitute for defining transaction boundaries. Put transactions at application use-case boundaries when a use case spans repositories or requires a consistent unit of work.

### Persistence context and lifecycle

JPA entity states are transient/new, managed, detached, and removed. The persistence context (first-level cache) maintains identity and tracks changes to managed entities. Hibernate commonly implements dirty checking by comparing/snapshotting managed state at flush time; exact enhancement/dirty tracking details depend on provider/configuration. Changes to managed entities are synchronized on flush/commit without an explicit repository save in many cases.

`flush()` synchronizes pending changes to SQL but does not commit the database transaction. Commit finalizes the transaction. A persistence context is not a general application cache; it is scoped to its entity manager/transaction/context.

Second-level cache is provider/configuration-specific and must define cacheability and invalidation/consistency. Do not enable it as a generic performance fix. Cache stale data can be worse than slower reads.

### Fetching and query performance

Lazy associations defer loading; eager associations request loading but do not guarantee a single join query. Accessing lazy state outside a valid persistence context may fail. Unplanned traversal can produce N+1 queries. Fix this by selecting the required data intentionally using fetch joins, entity graphs, projections, or dedicated queries—not by globally switching all relationships to eager.

```java
public interface OrderRepository extends JpaRepository<Order, UUID> {
    @EntityGraph(attributePaths = {"lines", "customer"})
    Optional<Order> findWithDetailsById(UUID id);
}
```

A fetch join to a collection combined with pagination can duplicate root rows or force in-memory pagination depending on provider/query. Verify generated SQL, result shape, and query plan. Entity graphs specify fetch intent, not necessarily a particular SQL plan.

Pagination and sorting should be bounded and deterministic. Offset pagination can become costly at large offsets; keyset pagination may be appropriate for stable ordered traversal. Do not expose arbitrary client-provided entity property paths without validation.

Optimistic locking with `@Version` detects conflicting updates and raises a provider/JPA exception; handle conflicts at the application/API boundary. Pessimistic locking asks the DB for locks; it can block and deadlock, and timeout/support is database-dependent. Keep lock scope short.

JPA batch writes depend on provider settings, identifier strategy, flush/clear behavior, and database driver support. Large persistence contexts retain entities and increase dirty-checking cost; process bounded chunks and verify SQL batching. Do not assume `saveAll` always means one SQL batch.

### Choosing persistence APIs and OSIV

- **JDBC:** direct control and low abstraction; more manual mapping/resource handling.
- **`JdbcTemplate`:** JDBC resource/exception boilerplate reduction while retaining SQL control.
- **JPA/Hibernate:** object/relational mapping, persistence context, dirty checking, and unit-of-work behavior; adds mapping/fetch and state-management complexity.
- **Spring Data JPA:** repository/query conveniences over JPA; does not eliminate SQL, transaction, or fetch-plan reasoning.

Use the simplest data access approach fitting query complexity, domain behavior, and team expertise. PostgreSQL-specific SQL, locking, isolation, and index choices must be verified against the actual PostgreSQL version and schema; JPA does not make database behavior portable in every detail.

Open Session in View (OSIV) can keep persistence access open through web rendering, allowing lazy loads during response construction. It can hide missing fetch plans and create unbounded query behavior. Decide explicitly whether it is enabled in the target Boot version; many services disable it and load/map response data within a transaction. If retained, monitor query behavior and do not let controllers traverse arbitrary entity graphs.

## H. Spring Security

Spring Security's Servlet support is based on a chain of filters. The `DelegatingFilterProxy` connects the Servlet container to Spring's `FilterChainProxy`, which selects a `SecurityFilterChain`; filters handle security context, authentication mechanisms, exception translation, authorization, and related behavior according to configuration and order.

Authentication establishes a principal; authorization decides whether that principal may perform an action. `SecurityContext` carries the current authentication; in Servlet applications it is commonly associated with the current execution context, but propagation across async/thread boundaries must be deliberately configured. `AuthenticationManager` delegates to providers; `AuthenticationProvider` validates a supported authentication type; `UserDetailsService` is a common username/password lookup abstraction, not a universal authentication mechanism.

Modern configuration should declare `SecurityFilterChain` beans rather than extend deprecated `WebSecurityConfigurerAdapter` (deprecated in Spring Security 5.7 and removed in Security 6):

```java
@Configuration
@EnableMethodSecurity
class SecurityConfiguration {
    @Bean
    SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
        return http
                .csrf(csrf -> csrf.disable()) // only appropriate for a truly stateless API
                .sessionManagement(session -> session
                        .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health").permitAll()
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
                .build();
    }
}
```

This is a version-sensitive sketch: DSL signatures, matcher APIs, and defaults differ across Spring Security releases. Disabling CSRF is not generally safe for browser/session authentication; do so only after establishing that credentials are not automatically attached by browsers and the API is genuinely stateless. Prefer framework-provided OAuth2 resource server support to custom JWT parsing.

Use adaptive password hashing through `PasswordEncoder` (for example, configured BCrypt/Argon2 where supported); never store plaintext or reversible passwords. Use role/authority rules that follow least privilege. `@PreAuthorize`/`@PostAuthorize` require method security to be enabled and should complement, not replace, request-level rules where appropriate.

JWT validation must verify signature, allowed algorithm, issuer, audience, expiry, and key rotation according to the trusted issuer and resource-server configuration. Do not put secrets or sensitive data in JWT claims; signed tokens are not encrypted. Avoid hand-rolled crypto, `alg=none` acceptance, trusting arbitrary key URLs, or logging bearer tokens.

OAuth2 is an authorization framework; OpenID Connect adds an identity layer. Use established Spring Security client/resource-server integrations and a trusted identity provider. Session-based applications require secure cookie flags, session fixation protection, CSRF defenses, and appropriate same-site policy.

CORS controls browser cross-origin access; it is not authentication or authorization. Configure specific origins/methods/headers, especially when credentials are allowed; wildcard origins cannot be combined safely with credentialed access under standard browser rules. Filter ordering matters: ensure CORS preflight is handled before authentication rejection as appropriate for the configured chain.

Common misconfigurations include permit-all catch-all matchers, disabling CSRF for cookie-authenticated browsers, overly broad CORS, weak password storage, trusting unvalidated JWT claims, exposing detailed auth errors, confusing roles with authorities, and relying only on frontend checks. Test the effective filter chain and authorization outcomes.

## I. Spring Boot testing

Choose the narrowest test that verifies the behavior:

- Plain unit tests for business logic without Spring when possible.
- `@WebMvcTest` for MVC slices, usually with `MockMvc`; required service collaborators are replaced/configured for that slice.
- `@DataJpaTest` for JPA mappings/repositories, often transactional and rolled back by default; confirm database replacement and provider behavior.
- `@JsonTest` for serialization contract tests.
- `@SpringBootTest` for broader application-context integration; use a real web environment only when needed.
- `WebTestClient` is common with WebFlux and can also test MVC in supported setups; `TestRestTemplate` is a Boot test helper for live HTTP integration, not the default for unit tests.

`@TestConfiguration` contributes test-only beans. `@DynamicPropertySource` supplies dynamic properties, commonly for Testcontainers, and must follow the test framework's static method requirements for the target version. Testcontainers integration mechanics depend on Boot/Testcontainers versions; verify the project's dependencies and avoid assuming containers are automatically wired.

Boot's `@MockBean`/`@SpyBean` were commonly used in older versions; Spring Framework 6.2 added `@MockitoBean`/`@MockitoSpyBean`, and Boot 3.4 deprecated the Boot annotations in favor of those Framework annotations. Use the API available in the actual dependency versions. Context caching can speed suites but is keyed by test configuration; excessive unique contexts and dynamic mutation of cached singletons reduce reuse and can cause brittle tests.

Transactional tests may roll back after a test, masking commit-time behavior, deferred constraints, after-commit synchronization, or async interactions. Add tests that verify actual commit/rollback boundaries when they matter; do not assume an async task joins the test thread's transaction. Prefer isolated integration tests for database-specific locking/isolation.

Avoid overusing `@SpringBootTest`, mocking every collaborator in an integration test, and asserting private framework internals. Keep tests deterministic, isolate external systems, and use real infrastructure containers when actual DB/driver behavior is part of the contract.

## J. Production, configuration, and observability

Spring Boot Actuator exposes operational endpoints through configured management infrastructure. Include only needed endpoints and secure sensitive ones; endpoint exposure and access defaults vary by version. Health indicators should report meaningful dependency/application health without turning temporary downstream degradation into uncontrolled restart loops.

Distinguish:

- **Liveness:** whether the process should be restarted; generally do not fail it solely because a remote dependency is unavailable.
- **Readiness:** whether the instance should receive traffic; include dependencies only when required to serve safely and account for orchestration behavior.

Micrometer provides dimensional metrics and integrates with registries. Keep tag cardinality bounded; do not tag with user IDs, full URLs, exception messages, or arbitrary request values. Use histograms/percentiles and SLO-aligned metrics intentionally; instrumentation has storage and CPU cost.

Use structured, appropriately leveled logs with correlation/trace identifiers. Avoid logging credentials, tokens, personal data, and full request bodies by default. OpenTelemetry/Micrometer Tracing integrations are version/dependency-specific; propagate trace context through supported instrumentation rather than inventing incompatible headers. Correlation IDs are not necessarily trace IDs.

Configure graceful shutdown and termination budgets so the server stops accepting new work, drains in-flight requests, and closes resources within the orchestrator's deadline. Measure startup before enabling lazy initialization globally; lazy startup can shift failures to first requests.

Externalize environment-specific configuration, keep secrets in a managed secret store or platform secret mechanism, apply least privilege and rotation, and never commit secrets. Validate required configuration at startup. Do not print secret-bearing `Environment` or configuration objects.

Connection pool sizing (HikariCP is common in Boot JDBC/JPA apps) should reflect database capacity, request concurrency, transaction duration, and replica count. Oversized pools can overload the DB; undersized pools queue requests. Monitor active/idle/pending connections and acquisition time. Bound executor queues and timeouts; align them with downstream capacity. Shutdown executors and clients predictably.

For production diagnostics, capture startup reports, health details under access control, thread dumps, JFR recordings, GC logs, and pool metrics as appropriate. Treat dumps and recordings as potentially sensitive and control retention/access.

## K. Async processing and scheduling

`@Async` and `@Scheduled` are commonly implemented through Spring infrastructure and proxy interception. Enable/configure them deliberately; self-invocation does not cross the proxy. `@Async` methods typically need a supported return type such as `void` or `Future`/`CompletableFuture`; uncaught exceptions from `void` methods require an `AsyncUncaughtExceptionHandler`, while future failures are observed through the future.

Use a named, bounded `ThreadPoolTaskExecutor` with explicit thread naming, capacity, rejection, shutdown, and metrics for production work:

```java
@Configuration
@EnableAsync
class AsyncConfiguration {
    @Bean("notificationExecutor")
    ThreadPoolTaskExecutor notificationExecutor() {
        var executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(200);
        executor.setThreadNamePrefix("notification-");
        executor.setWaitForTasksToCompleteOnShutdown(true);
        return executor;
    }
}
```

The numbers are placeholders, not tuning advice. Derive them from workload and downstream limits. Avoid default executors with unexpected capacity and unbounded backlog. Define what overload does.

`@Scheduled` requires an appropriate scheduler and clear semantics for fixed rate, fixed delay, and cron/time zone. By default, scheduling is not a distributed lock: multiple application replicas may run the same job. Use a database/queue/coordination mechanism when cluster-wide single execution is required. Make jobs idempotent and observable.

Transactions do not automatically propagate to async threads. Put a transaction on the async worker's proxied method when needed; avoid passing managed JPA entities across threads. Security, MDC, locale, and tracing contexts also need explicit supported context propagation/decorators; do not copy all thread-local state blindly or leak identity across tasks.

## L. Application architecture

Spring supports layered, modular, and domain-oriented architectures; it does not mandate one. A small CRUD service may need only a clear controller/application service/repository separation. Complex domain policy may benefit from explicit domain types, bounded contexts, and ports/adapters.

- **Layered:** web, application, domain, and infrastructure layers can clarify dependency direction. Avoid pass-through layers that add no policy or boundary.
- **Controller–Service–Repository:** useful conventional separation; controllers map transport, application services coordinate use cases/transactions, repositories handle persistence. Do not put business rules in controllers or make every service a transactionless forwarding wrapper.
- **Modular monolith:** organize features/modules around cohesive capabilities with explicit APIs when the codebase has multiple domains/teams/change areas. Enforce dependency boundaries and avoid cyclic module access.
- **Package by feature:** co-locates a capability's web/application/domain/persistence code and often improves navigation for evolving features. Package by layer can be appropriate for small systems or strong technical ownership. Follow existing project structure unless a concrete problem justifies migration.
- **DDD:** use aggregates, entities, value objects, and domain services where domain complexity and invariants justify them. Do not wrap CRUD in ceremonial domain abstractions.
- **Hexagonal architecture:** define ports around application needs and adapters for external technologies when isolation, alternative adapters, or policy testing has real value. Do not create interfaces for every class without a boundary.

Keep configuration boundaries explicit. Prefer constructor injection, small cohesive configuration classes, and typed configuration properties. Avoid component scanning across unrelated modules, global mutable state, service-locator access to `ApplicationContext`, entities used as API contracts, and framework annotations spread into domain policy without a reason.

## Review and troubleshooting checklist

For Spring implementation, review, or production diagnosis:

1. Identify exact Spring Boot, Spring Framework, Spring Security, Data/JPA provider, Jakarta API, JDK, database, and Servlet/reactive stack versions.
2. Check whether each bean is container-managed and whether proxy advice is crossed at the call site.
3. Trace configuration sources, profiles, conditions, bean candidates, and auto-configuration back-off behavior.
4. For transactions, document boundary, manager/resource, propagation, rollback rule, thread/context, and database semantics.
5. For web/security, trace the filter chain, MVC mapping, validation, authorization, exception mapping, and serialization path.
6. For persistence/performance, inspect generated SQL, transaction duration, fetch plan, indexes, pool wait, and measured workload.
7. Verify version-specific APIs against matching official documentation; tests should exercise behavior, not just annotation presence.
8. Explain trade-offs and operational consequences; avoid speculative tuning and architecture churn.
