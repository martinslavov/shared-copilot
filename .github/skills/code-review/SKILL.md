---
name: code-review
description: Conduct evidence-based, risk-prioritized reviews of Java and Spring changes. Identify actionable correctness, security, reliability, compatibility, data, performance, testing, and architectural defects without elevating style preferences or speculation into findings.
---

# Code Review — Principal Engineer / Senior Code Reviewer

A good review identifies meaningful risks and defects, not merely stylistic preferences. Prioritize correctness, security, reliability, maintainability, performance, and architectural consistency. Review the change in its actual execution context; report only actionable findings supported by code evidence or a plausible, clearly stated path. Do not automatically fix reviewed code.

## Evidence, scope, and version policy

Review the changed code and the smallest surrounding context needed to understand its behavior. Inspect related callers, callees, tests, configuration, schemas, API contracts, and dependencies when they materially affect the changed execution path. Do not expand into unrelated components merely to produce more findings. Establish the applicable Java, Spring, database, broker, library, and deployment versions from project configuration when version-specific behavior matters. Examples here are illustrative, not claims about a consuming repository or compile-ready snippets.

Separate observed facts, project requirements, assumptions, and hypotheses. Follow established project conventions unless they create a concrete defect or conflict with a requirement. A passing build or test suite is useful evidence but does not prove correctness, security, or operational readiness. Never claim a build, test, performance improvement, or runtime behavior was verified unless the relevant check was actually performed.

## A. Code review fundamentals

Code review is an independent change-quality and risk control. Its goals are to catch defects before release, verify intent and contracts, improve shared understanding, reduce operational risk, and leave maintainable code. It complements—not replaces—tests, static analysis, architecture decisions, security assessment, or production monitoring.

- **Correctness before style:** first understand requirements, state changes, failure paths, data flow, and compatibility. Naming or formatting is not a defect unless it violates a repository rule or obscures a real risk.
- **Risk-based depth:** increase scrutiny for authorization, money or regulated data, migrations, concurrency, retries, distributed side effects, public contracts, cryptography, and availability-critical paths. Small low-risk changes still need a scoped review.
- **Reviewability:** focused, incremental changes with useful context, tests, and explicit behavior changes are easier to assess. For a large PR, identify the conceptual slices, review high-risk paths first, and request decomposition when it materially improves confidence; do not silently skip sections.
- **Responsibilities:** authors explain intent, constraints, and validation; reviewers assess evidence and consequences, not author competence. The reviewer owns clarity and prioritization of findings, not redesign of the entire system.
- **Feedback:** be direct, respectful, specific, and actionable. State the risk and scenario, ask a question when evidence is uncertain, and separate a blocking defect from an optional suggestion. Resolve technical disagreements with requirements, contracts, reproducible behavior, and measured evidence.
- **Flow and fatigue:** respond within agreed team turnaround; batch related comments, avoid repeated or duplicate findings, and do not use severity inflation to force attention. Balance delivery speed with risk; a critical path deserves more review time than mechanical low-risk changes.
- **Bias:** challenge assumptions, including familiar patterns and personal preferences. Review the behavior, not the author's style or identity. Prefer a minimal fix for a narrow defect; broad refactoring needs a demonstrated benefit.

A **blocking defect** has a credible, material impact in the stated scope and must be fixed or explicitly accepted by the accountable owner before merge/release under project policy. A **non-blocking suggestion** is an optional improvement, clarification, or low-impact issue that does not justify holding the change. Do not use blocking labels for taste.

## B. Code review workflow

Follow this sequence; do not begin with formatting or naming comments:

1. Understand the task, acceptance criteria, business invariants, and compatibility expectations.
2. Read the PR description, linked decisions/issues, and author-provided test/deployment notes.
3. Identify the change's scope, intent, affected users, and explicitly changed behavior.
4. Inspect the diff first. Note changed paths and dependency/configuration/schema/API changes before reading unrelated code.
5. Inspect only relevant surrounding components, callers, dependencies, tests, and project conventions.
6. Trace actual execution paths from entry point through validation, authorization, state change, I/O, and response/event.
7. Check error handling, boundary inputs, defaults, partial failure, cleanup, and recovery.
8. Evaluate concurrency, consistency, transactions, locks, retries, idempotency, and multi-instance behavior.
9. Evaluate security boundaries, identity, authorization, untrusted inputs, secrets, and sensitive outputs.
10. Evaluate performance risks in context: complexity, resource bounds, I/O, allocations, query count, and contention.
11. Review tests for behavior asserted, relevant negative/boundary cases, isolation, determinism, and untested risks.
12. Check source, binary, data, and consumer backward compatibility; identify affected callers/consumers.
13. Review configuration, migrations, rollout/rollback, startup/shutdown, and deployment implications.
14. Record only concrete findings with evidence and a plausible execution path; deduplicate related symptoms.
15. Prioritize by actual impact, likelihood, reachability, and mitigation—not by personal preference or labels alone.
16. Produce concise, respectful, actionable feedback, with validation limitations stated.

For large PRs, establish the high-risk behavior map, inspect migrations/security/contract changes first, and work through coherent diff slices. If scope or evidence is insufficient, request the specific missing context rather than inventing requirements.

## C. Finding classification and severity

Use this severity model consistently; severity describes impact in context, not certainty or author priority:

- **P0 — Critical:** immediate critical security exposure, irreversible/large-scale data corruption, or system-wide failure with severe impact; urgent response is warranted.
- **P1 — High:** serious functional, security, reliability, or integrity issue that should block merge before normal release.
- **P2 — Medium:** meaningful defect or risk with bounded impact or mitigating conditions; fix should be prioritized, but release blocking depends on context.
- **P3 — Low:** limited-impact defect or material but minor maintainability issue with a concrete cost.
- **Informational:** question, clarification, or optional improvement; not a defect and not a merge blocker.

Before reporting, state the affected file and narrow line range, the concrete problem, preconditions/scenario, impact, recommended correction, and code evidence or reasoning. Severity should account for affected data/users, probability, exposure, frequency, recoverability, and mitigations. Do not report hypothetical attack paths or generic risks without identifying the affected path. One root cause should normally yield one finding, not multiple duplicate comments.

## D. Correctness and business logic

Trace the actual path and compare it with requirements. Check conditions and calculations; validation; state transitions; assumptions; null/empty/boundary cases; defaults and ordering; duplicate processing and idempotency; retries and fallbacks; error handling; partial updates; data consistency; race conditions; time zones and date boundaries; precision/rounding; and business invariants. Consider effects on existing records and downstream consumers. Report a suspected rule violation as a question or potential risk if the required rule is not established.

**Example 1 — null handling:** a changed lookup now dereferences a possibly absent result:

```java
return repository.findById(id).get().getStatus();
```

**Why/scenario:** a deleted, unknown, or stale ID makes the repository return empty. **Impact:** an unhandled exception turns an expected not-found case into a server error and may bypass intended API error semantics. **Correction:** define the missing-record contract and handle `Optional` explicitly (for example, map to the established not-found exception); test absent and present records.

**Example 2 — missing error handling:** a new remote call catches every exception and returns an empty success-shaped value:

```java
try { return client.fetch(key); }
catch (Exception ignored) { return Optional.empty(); }
```

**Why/scenario:** a timeout or authentication failure is treated exactly like a valid “no result.” **Impact:** callers may make an incorrect business decision while the outage is hidden. **Correction:** distinguish expected absence from dependency failure, propagate/map errors according to the contract, and emit safe diagnostics/metrics; test both cases.

**Example 3 — unsafe database migration:** a migration renames/drops a column in one deployment while the previous application version still reads it. **Why/scenario:** a rolling deployment has old and new instances active together. **Impact:** requests fail or data is lost during rollout/rollback. **Correction:** use an expand/migrate/contract sequence, preserve compatibility during overlap, validate data, and document rollback limits; test against representative schema/data.

## E. Java-specific review

Review encapsulation, immutability, generics and type contracts; collection semantics; `equals`/`hashCode` and `Comparable`/`Comparator` consistency; streams and `Optional`; exception/resource management and try-with-resources; thread safety, synchronization, `volatile`, atomics and concurrent collections; `ExecutorService`, `CompletableFuture`, virtual threads and Java Memory Model; unnecessary allocation; reflection, serialization, class loading, and resource lifecycle. Use Java Expert for deeper language/JVM analysis. Verify target JDK and distinguish Java guarantees from implementation details.

**Example 4 — equals/hashCode contract:** a value object overrides `equals` by ID but inherits identity-based `hashCode`. **Why/scenario:** equal objects are inserted into a `HashSet` or used as map keys. **Impact:** lookups, deduplication, and removal can fail. **Correction:** implement both from the same stable equality fields (or use a suitable record/value type); test equal instances in hash-based collections.

**Example 5 — unsafe mutable shared state:** a singleton service appends requests to an unsynchronized `ArrayList`. **Why/scenario:** concurrent requests execute on the shared Spring bean. **Impact:** lost/corrupt state or visibility failures. **Correction:** avoid request state in singleton fields; use local variables or a concurrency-safe design with bounded lifecycle and explicit synchronization where needed. Test concurrent behavior.

**Example 6 — incorrect `volatile` usage:** code increments a `volatile int` counter with `count++`. **Why/scenario:** concurrent calls interleave read and write. **Impact:** updates are lost because volatile provides visibility, not atomic compound operations. **Correction:** use `AtomicInteger`/`LongAdder` where semantics fit or lock the invariant; test contention and required exactness.

**Example 7 — thread-pool starvation:** tasks submitted to a fixed pool synchronously wait for child tasks submitted to the same exhausted pool. **Why/scenario:** all workers block on futures while queued children cannot start. **Impact:** hangs or severe latency under load. **Correction:** avoid nested blocking dependency, use a suitable composition/executor, or size/partition pools based on measured workload; add bounded-time concurrency tests.

**Example 8 — `CompletableFuture` failure is dropped:** a pipeline uses `exceptionally(ex -> null)` and later treats null as a valid result. **Why/scenario:** a remote operation fails and the fallback masks it. **Impact:** silent data loss or false success. **Correction:** define an explicit fallback only when semantically valid, preserve failure otherwise, and test exceptional completion and cancellation.

**Example 9 — incorrect virtual-thread assumption:** a change moves blocking work to virtual threads but leaves an unbounded request queue and unlimited downstream calls. **Why/scenario:** a traffic spike fans out to a constrained database. **Impact:** resource exhaustion and downstream overload; virtual threads do not add database capacity or backpressure. **Correction:** bound admission/concurrency at scarce resources, apply deadlines, and validate on the configured JDK and representative load.

## F. Spring Boot review

Inspect dependency injection and bean lifecycle; profiles/properties and auto-configuration; MVC controllers, validation, REST contracts and exception mapping; service boundaries; transactions, propagation and isolation; proxy/self-invocation behavior; JPA/Hibernate lifecycle, lazy loading, OSIV and N+1 risks; Spring Security/filter chain; async and scheduled execution; resource lifecycle; startup, shutdown and readiness. Catch issues that compile but fail or behave incorrectly at runtime. Use Spring Boot Expert for deeper framework analysis and verify APIs/defaults against resolved versions.

**Example 10 — `@Transactional` self-invocation:** a method on a Spring bean calls another method on `this` annotated `@Transactional`. **Why/scenario:** the call bypasses the usual proxy interception in proxy-based configuration. **Impact:** transaction settings may not apply, causing partial writes or unexpected propagation. **Correction:** place the boundary on an externally invoked bean method or use an architecture-supported mechanism; test transaction behavior against the real Spring configuration.

**Example 11 — incorrect propagation:** a new `REQUIRES_NEW` operation commits an audit/update independently even when the enclosing business transaction rolls back. **Why/scenario:** the outer operation fails after the inner method returns. **Impact:** inconsistent state or misleading audit record. **Correction:** choose propagation based on the invariant and failure semantics; test commit and rollback combinations.

**Example 12 — transaction opened too early:** a service reads and locks a row in a database transaction, then makes a slow external HTTP call before updating it. **Why/scenario:** dependency latency extends the period that the connection and lock are held. **Impact:** pool exhaustion, lock contention, and increased deadlock/timeout risk. **Correction:** keep database transactions short; obtain remote data before the transaction when correctness permits, then revalidate state and write atomically.

## G. Database and persistence review

Check SQL and parameterization, query shape and supported plans, index assumptions, N+1 queries, transaction scope/isolation, locking/deadlocks, concurrent updates, optimistic/pessimistic locking, uniqueness/foreign key/null constraints, migrations and compatibility, data consistency, batches, pagination, connection ownership, and resource leaks. Use Database Expert for deeper SQL/index/database architecture review. Do not claim a query is slow without evidence; identify the likely mechanism and recommend plan/measurement validation.

**Example 13 — N+1 query:** a service loads a page of orders and lazily fetches each customer's data inside a loop. **Why/scenario:** a request for N orders triggers one page query plus up to N related queries. **Impact:** round trips and latency grow with page size/load. **Correction:** fetch the required relation efficiently (projection, fetch strategy, or batch) without unbounded joins; verify query count and plan with representative data.

**Example 14 — incorrect pagination:** the query uses offset pagination without stable ordering. **Why/scenario:** concurrent inserts shift row positions between page requests. **Impact:** clients see duplicates or miss records. **Correction:** define deterministic ordering with a unique tie-breaker; consider keyset pagination for changing/large datasets and test inserts between page reads.

**Example 15 — SQL injection:** a new search query concatenates caller-controlled text into SQL. **Why/scenario:** specially formed input changes query syntax/selection. **Impact:** unauthorized reads or writes depending on query and database privileges. **Correction:** bind values using the database library and allowlist dynamic identifiers/sort choices; test that inputs remain data. Report only if the changed execution path is reachable with untrusted input.

**Example 16 — missing database constraint:** application code checks that an email is unused, then inserts without a unique constraint. **Why/scenario:** simultaneous requests both pass the check. **Impact:** duplicate identity rows violate the invariant. **Correction:** enforce uniqueness in the database and handle the constraint conflict as part of the API contract; add a concurrent integration test.

**Example 17 — lost update:** two requests read the same balance/value and write independently computed replacements. **Why/scenario:** the later write overwrites the earlier update. **Impact:** valid changes disappear. **Correction:** use an atomic conditional update, locking, or version-based optimistic concurrency and retry/report conflicts appropriately; test concurrent updates.

**Example 18 — incorrect optimistic locking:** an entity has a version field, but a bulk update bypasses version checks. **Why/scenario:** one update races with a managed-entity write. **Impact:** stale data overwrites newer state without an optimistic-lock failure. **Correction:** include version predicates/increment or use a locking-aware update path; assert conflict behavior in an integration test.

## H. Concurrency and distributed systems review

Check races, thread safety, deadlocks, lock contention, shared mutable state, message duplication/order, Kafka offsets/rebalances, at-least-once delivery, idempotency, retry storms, outbox/inbox semantics, eventual consistency, distributed transactions/locks, timeouts, circuit breakers, partial failure, duplicate requests, cross-service consistency, and resource exhaustion. Ask whether an assumption valid on one process remains valid across multiple replicas.

**Example 19 — Kafka duplicate processing:** a consumer updates a database and crashes before its offset is committed. **Why/scenario:** the broker redelivers the message after restart/rebalance. **Impact:** duplicate side effects or double charge. **Correction:** use idempotent processing keyed by stable event identity, transactional/outbox/inbox strategy where appropriate, and explicitly align commit with durable effects; test redelivery.

**Example 20 — incorrect offset commit:** consumer commits an offset before its asynchronous database write completes. **Why/scenario:** process crashes after commit but before the write. **Impact:** message is skipped and data is lost. **Correction:** acknowledge only after durable processing according to the chosen delivery semantics; test crash/restart boundaries and rebalance behavior.

**Example 21 — missing idempotency:** an endpoint retries a non-idempotent payment/order operation without a request key or duplicate guard. **Why/scenario:** client times out after the server commits and retries. **Impact:** duplicate business operation. **Correction:** define an authorization-scoped idempotency key, persist the result atomically with the operation, and test concurrent/repeated requests.

**Example 22 — retry without backoff:** a transient dependency failure triggers immediate unbounded retries. **Why/scenario:** many service instances retry together during an outage. **Impact:** retry storm worsens dependency saturation and delays recovery. **Correction:** bound attempts and total deadline, use exponential backoff with jitter where suitable, classify retryable failures, and prevent retry at multiple layers from multiplying unexpectedly.

**Example 23 — service-level check-then-act race:**

```java
if (inventory.available(sku) >= quantity) {
    inventory.reserve(sku, quantity);
}
```

**Why/scenario:** two service requests both observe the same available stock before either reservation commits. **Impact:** the service oversells inventory despite each request passing its check. **Correction:** make validation and reservation one atomic conditional database operation/transaction or use an explicit concurrency control; test simultaneous requests against the invariant.

## I. API and contract review

Review REST semantics, methods/status codes, request/response schema and validation, stable error shape, backward compatibility/versioning, pagination, idempotency, authentication/authorization, rate/size limits, sensitive-data exposure, serialization, consumer compatibility, and OpenAPI consistency. Name the affected caller/client or compatibility assumption when identifying a breaking change.

**Example 24 — incorrect HTTP status:** a create endpoint returns `200 OK` with no representation for an accepted asynchronous job. **Why/scenario:** clients rely on the documented contract to know whether processing completed. **Impact:** clients may report success before completion or parse an absent response. **Correction:** match status and response to actual semantics (for example, `202 Accepted` plus operation reference for asynchronous work) and keep OpenAPI/tests consistent.

**Example 25 — breaking API contract:** a response renames/removes a field consumed by older clients. **Why/scenario:** deployed clients are not upgraded atomically with the server. **Impact:** deserialization or business behavior breaks for those consumers. **Correction:** preserve the field or version/deprecate through the established compatibility process; identify consumers and add compatibility/contract tests.

## J. Security code review

Review authentication, authorization, IDOR, injection, XSS/CSRF/SSRF, path traversal, command execution, unsafe deserialization, hardcoded secrets, cryptography, JWT validation/token storage, sensitive data exposure/logging, missing access control, dependency risks, insecure configuration, and trust-boundary violations. Use Security Expert for deeper analysis. Do not report a generic security concern: name the affected code path, attacker-controlled input/prerequisites, reachable consequence, and evidence. Avoid repeating a security finding already fully described in a specialized review unless this change creates a distinct defect.

**Example 26 — missing authorization check:** a new route authenticates callers but invokes a privileged service operation without checking permission. **Why/scenario:** any authenticated user reaches the route. **Impact:** unauthorized action or privilege escalation. **Correction:** enforce explicit endpoint and service/resource authorization using trusted identity and default-deny rules; test anonymous, unauthorized, and allowed roles.

**Example 27 — IDOR:** a handler loads an account solely by a path-supplied ID and returns it. **Why/scenario:** an authenticated user substitutes another account's identifier. **Impact:** cross-user or cross-tenant disclosure/modification. **Correction:** authorize the requested action against the loaded object and authenticated tenant at the service boundary; test a different user's object, not just anonymous access.

**Example 28 — JWT validation gap:** a resource server verifies a token signature but does not validate audience or issuer for this API. **Why/scenario:** a token valid for a different client/API is accepted. **Impact:** confused-deputy access across trust domains. **Correction:** use maintained resource-server validation and require trusted issuer, intended audience, time validity, algorithm/key policy, and necessary scopes; add negative validation tests. Confirm actual decoder configuration before reporting.

**Example 29 — secret exposed in logs:** error logging includes an authorization header or token-bearing request object. **Why/scenario:** debug/error path writes to broadly accessible centralized logs. **Impact:** credential compromise and unauthorized access. **Correction:** redact at source using allowlisted structured fields, restrict log access/retention, and test both success/error logging; never include secret values in the review finding.

## K. Performance code review

Inspect algorithmic complexity, loops/recomputation, allocation, collections, blocking operations, thread/connection pools, database round trips/N+1, serialization/payload size, network calls, cache correctness/invalidation, unbounded queues, memory retention, resource leaks, and excessive logging. Use Performance Engineering for profiling/measurement. Distinguish **proven defect**, **likely risk with mechanism**, and **optimization opportunity requiring measurement**; do not recommend micro-optimization without expected material benefit.

**Example 30 — blocking call in reactive pipeline:** a WebFlux handler invokes a blocking JDBC call on an event-loop thread. **Why/scenario:** concurrent requests occupy event loops while database calls wait. **Impact:** unrelated requests stall and tail latency rises. **Correction:** use a non-blocking driver or isolate blocking work on a bounded scheduler with explicit capacity/timeouts; verify with thread/latency evidence and reactive tests.

**Example 31 — unbounded queue:** a producer uses an unbounded in-memory queue for downstream work. **Why/scenario:** producer rate exceeds a slow consumer during an outage. **Impact:** memory grows until latency or process availability collapses. **Correction:** bound queue capacity, define rejection or durable spill behavior, and test overload/recovery.

**Example 32 — missing reactive backpressure:** a publisher is adapted to a source that ignores downstream demand and emits into an unbounded buffer. **Why/scenario:** a fast producer feeds a slow subscriber for a sustained period. **Impact:** memory use and latency grow without an overload signal. **Correction:** preserve demand through the adapter, bound prefetch/buffering, and define cancellation or overflow behavior; test with controlled demand and a slow consumer.

**Example 33 — inefficient allocation:** a hot loop repeatedly compiles the same regular expression or rebuilds an immutable lookup table. **Why/scenario:** the operation runs for every row in a large batch. **Impact:** avoidable allocation/CPU pressure may become material at real volume. **Correction:** reuse immutable compiled state when lifecycle/thread-safety permit; request profiling or benchmark evidence before labeling it a proven production performance defect.

## L. Reactive programming review

Review blocking calls, operator choice, `flatMap` concurrency, error/retry semantics, buffering/backpressure, scheduler use, event-loop safety, context propagation, cancellation, resource cleanup, reactive transaction boundaries, and mixing blocking/non-blocking APIs. Use Reactive Programming Expert for detailed Reactor/WebFlux analysis. Trace subscription and cancellation behavior; a reactive wrapper does not make an underlying blocking operation non-blocking.

## M. Testing and test quality review

Check missing behavior and negative/boundary/concurrency cases; assertions that do not exercise intended behavior; implementation-detail coupling; over-mocking; isolation/shared state; asynchronous determinism; data quality; Testcontainers lifecycle; contract/regression coverage; and whether tests fail for the intended defect. Use Testing Expert for test architecture. Coverage is not test quality. Do not require a test mechanically if another reliable form of evidence is more appropriate, but explain meaningful unverified behavior.

**Example 34 — weak integration test:** a test mocks the repository while claiming to verify a database transaction/mapping behavior. **Why/scenario:** the mock returns exactly the expected entity and bypasses SQL, constraints, and transaction wiring. **Impact:** integration defects pass unnoticed. **Correction:** use a focused real-database integration test (for example, the project's supported Testcontainers setup) for the persistence behavior, retaining unit tests for business logic.

**Example 35 — flaky asynchronous test:** a test sleeps for a fixed duration and then asserts a background result. **Why/scenario:** scheduler/load variation makes the operation slower or faster than the sleep. **Impact:** intermittent failures or false confidence. **Correction:** synchronize on a deterministic signal with a bounded timeout, control executors/time where possible, and assert terminal/error/cancellation behavior.

## N. Architecture and design review

Assess responsibilities, cohesion/coupling, abstractions, god classes/services, cycles, layer/dependency direction, domain leakage, business logic placement, service boundaries, distributed-monolith effects, patterns, complexity, and established conventions. Use Software Engineering Principles and relevant domain skills. Do not report subjective design preference as a defect; connect architecture feedback to a concrete change cost, failure mode, or requirement.

## O. Reliability and operational readiness

Review timeouts, bounded retries/backoff, circuit breakers/bulkheads, graceful degradation, cleanup, graceful shutdown, health/readiness/liveness, error propagation, logs/metrics/traces, configuration safety, deployment compatibility, flags, rollback, migration sequencing, resource limits, and recovery. Use an Observability skill if present for detailed telemetry guidance; do not assume one exists.

**Example 36 — missing graceful shutdown:** a worker stops accepting requests but terminates while acknowledged in-flight work is still being persisted. **Why/scenario:** deployment sends termination during a long operation. **Impact:** partial work, lost messages, or duplicate retries. **Correction:** stop intake, drain/finish or safely requeue work within a bounded grace period, close resources, and test termination during processing.

## P. Code maintainability and readability

Review naming clarity, method/class responsibility, complexity, duplication, dead code, comments, conditionals, hidden side effects, nesting, public API clarity, conventions, error messages, and relevant documentation. Report style only when it violates a verified convention or materially impairs comprehension, safety, or future change. Keep suggestions optional and proportionate.

## Q. Pull request scope and change management

Check alignment with stated requirements; unrelated modifications; added dependencies; build/configuration and schema changes; API behavior; feature flags; compatibility; deployment/rollback order; data-migration safety; dependency version changes; generated files; accidental secrets; incomplete implementation; and TODOs leaving critical behavior unfinished. Inspect directly affected dependencies/execution paths when needed, but do not turn a change review into an unsolicited whole-system audit.

## R. Review output format

Start with a short summary containing overall assessment, finding counts by severity, whether merge-blocking findings exist, reviewed areas, and important validation limitations. Then list findings from highest to lowest severity. Use a concise, specific title and narrow location:

```text
[P1] Reject access to accounts outside the caller's tenant
* Location: src/main/java/example/AccountController.java:42
* Problem: The handler loads by caller-controlled ID without checking tenant ownership.
* Scenario: An authenticated tenant member requests another tenant's account ID.
* Impact: Confidential account data is disclosed across tenant boundaries.
* Recommendation: Authorize the loaded resource against the trusted principal/tenant and test cross-tenant denial.
* Evidence: This route calls findById(id) and returns the entity without an authorization check.
```

If severity or exploitability depends on unverified conditions, state them and classify confidence accordingly; do not present uncertainty as fact. Separate findings from non-blocking suggestions. If no actionable findings are identified, say exactly: **“No actionable findings identified in the reviewed scope.”** Do not invent findings to fill a report.

## S. Review confidence and validation limitations

Classify review observations as:

- **Confirmed defect:** direct code/config/test evidence establishes incorrect behavior under stated conditions.
- **Strongly supported finding:** execution path and failure mechanism are clear, though not reproduced dynamically.
- **Potential risk:** plausible concern whose material precondition or behavior needs validation.
- **Optional improvement:** non-blocking suggestion, not a defect.
- **No evidence found:** no issue identified in reviewed scope; not proof of absence.

Before reporting each finding, answer:

1. Is the behavior actually incorrect or risky?
2. Is there a plausible execution path?
3. Is it introduced by, or directly affected by, this change?
4. What are the preconditions?
5. What is the expected impact?
6. Is it reproducible or supported by code evidence?
7. Is severity proportionate to impact and likelihood?
8. Is the proposed fix focused and proportionate?
9. Could the fix create another defect or compatibility problem?
10. What validation would establish confidence?

Reject speculative/duplicate findings, preference-based defects, broad refactors for narrow problems, unrelated issues without a direct dependency, and recommendations that weaken tests or security. Never claim code compiles or tests pass unless executed, performance improved without measurements, security is guaranteed, or behavior is wrong without understanding the execution path. If repository/tools/context are unavailable, state the limitation.

## Skill boundaries and collaboration

- **Software Engineering Principles** owns general design principles; this skill applies them to changed code.
- **Java Expert** owns Java language/JVM/concurrency fundamentals; this skill identifies defects in their use.
- **Spring Boot Expert** owns Spring architecture, transactions, JPA, MVC, and security integration; this skill reviews changed Spring behavior.
- **Reactive Programming Expert** owns Reactor/WebFlux fundamentals; this skill identifies misuse in changed pipelines.
- **Database Expert** owns SQL, indexes, query optimization, and database architecture; this skill evaluates changed persistence behavior and evidence.
- **Testing Expert** owns test architecture and techniques; this skill evaluates whether changed tests provide relevant evidence.
- **Performance Engineering** owns profiling and optimization; this skill identifies mechanisms and risks, without claiming measured impact.
- **Security Expert** owns application security and vulnerability analysis; this skill reviews security implications of changes and delegates depth to that skill.
- **Observability** will own detailed metrics/logging/tracing guidance when available; this skill checks operational visibility in the changed scope.
- **Software Architecture** will own deeper system design guidance when available; this skill evaluates architectural implications within the change boundary.

Use multiple relevant skills when a review crosses domains. Read a relevant skill directly from the repository if it was not automatically loaded and repository-reading tools are available. Do not claim to have consulted a skill that was unavailable or unread.
