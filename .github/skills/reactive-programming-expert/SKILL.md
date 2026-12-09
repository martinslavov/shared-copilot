---
name: reactive-programming-expert
description: Provide senior-level guidance for Java reactive programming with Reactive Streams, Project Reactor, Spring WebFlux, R2DBC, reactive messaging and Kafka, backpressure, testing, and production operations. Use when designing, implementing, reviewing, or debugging reactive applications and pipelines.
---

# Reactive Programming Expert

Use this skill to make deliberate reactive design decisions in Java systems. Explain subscription and demand semantics, execution boundaries, errors, cancellation, resource ownership, and operational trade-offs—not just operator syntax. A reactive type does not by itself make work asynchronous or non-blocking.

## Version and evidence policy

This repository contains no Java/Spring build files or dependency configuration, so the target Java, Spring Boot, Spring Framework, Reactor, Reactor Kafka, and R2DBC versions cannot be verified here. In a consuming repository, inspect resolved dependencies, build configuration, CI, and runtime deployment. Use those versions as authoritative; do not infer them from examples or newest documentation.

Examples use the stable Reactive Streams model and common Reactor 3.x APIs. Verify signatures and behavior against the project's exact Reactor/Spring release. Spring Boot 2.x is generally associated with Spring Framework 5 and `javax.*` APIs; Boot 3.x uses Spring Framework 6, Java 17+ baseline, and Jakarta APIs. This is general migration context, not a claim about a project's configured version. Reactor Kafka and Spring Data R2DBC APIs evolve independently; verify exact versions and supported drivers.

Virtual threads became a final Java feature in Java 21. They complement blocking-style concurrency and do not implement Reactive Streams demand. Structured concurrency APIs have been preview/version-dependent; check the target JDK before use. Do not copy snippets using newer APIs into an older project without adapting and validating them.

Distinguish specification contracts (Reactive Streams, Java, Spring APIs) from implementation details (for example, Reactor operator fusion or Netty event-loop behavior) and from measured workload observations. Treat operator fusion, prefetch defaults, scheduler internals, and driver behavior as version-specific unless specified by a public contract.

## A. Reactive programming fundamentals

### Programming and execution models

- **Imperative** code describes steps and control flow. **Declarative** code describes transformations/composition; Reactor pipelines are commonly declarative, though callbacks still execute imperative code.
- **Synchronous** work completes on the calling thread before returning. **Asynchronous** work completes later and communicates completion/failure through a callback, future, or signal. Async does not necessarily mean non-blocking: a callback can run after a thread was blocked waiting.
- **Blocking I/O** occupies the calling thread while waiting. **Non-blocking I/O** lets the thread do other work while waiting for readiness/completion. Wrapping a blocking call in `Mono` does not convert the underlying I/O into non-blocking I/O.
- **Reactive programming** composes data and control flow using asynchronous signals and demand. **Reactive systems** is a broader architectural set of qualities often described as responsive, resilient, elastic, and message-driven. A Reactor pipeline alone does not provide those system qualities.

Reactive Streams defines interoperable asynchronous stream processing with non-blocking backpressure. Its four core interfaces are:

- `Publisher<T>`: offers a subscription.
- `Subscriber<T>`: receives `onSubscribe`, then zero or more `onNext` signals followed by at most one terminal `onComplete` or `onError` signal. Cancellation can stop interest before a terminal signal.
- `Subscription`: lets the subscriber request demand and cancel.
- `Processor<T, R>`: both a subscriber and publisher.

After `onSubscribe`, a subscriber requests a positive number of elements with `request(n)`; demand may be incremented over time. A non-positive request is invalid and must be signalled as an error under the Reactive Streams protocol. Publishers must not emit more `onNext` elements than requested. `cancel()` signals that the subscriber is no longer interested, but cancellation is cooperative and does not guarantee that already-started external work can be undone.

Backpressure is the flow-control protocol that prevents a fast producer from forcing an unbounded amount of queued work on a slower consumer. It does not automatically cap every resource: queues, buffers, concurrency, database pools, and external broker prefetch still need explicit bounds.

Message-driven designs communicate through explicit messages; event-driven designs react to events, often asynchronously. Reactive Streams is a local publisher/subscriber protocol and is not the same thing as a distributed messaging system. Broker acknowledgement, persistence, delivery, and ordering semantics remain governed by the broker.

Reactive design can be valuable for high concurrency with asynchronous I/O, streaming, composing independent remote calls, or naturally demand-aware pipelines. It can be unnecessary for small CRUD applications, CPU-bound jobs, low-concurrency workloads, or stacks dominated by blocking libraries. It adds subscription semantics, operator debugging, context, and cancellation complexity. Compare the complete solution, not just request-handling threads.

## B. Project Reactor fundamentals

`Mono<T>` represents zero or one value followed by completion, or one error. `Flux<T>` represents zero to many values followed by completion, or one error. They are publishers: assembling a chain normally describes work; subscribing activates it. Nothing happens for a cold pipeline until subscription (unless an API explicitly returns a hot/shared publisher).

### Composition and operator semantics

```java
Mono<OrderView> order =
        orderRepository.findById(orderId)             // Mono<Order>
                .switchIfEmpty(Mono.error(new OrderNotFoundException(orderId)))
                .flatMap(this::loadCustomer)           // async dependent lookup
                .map(this::toView);                    // synchronous transformation

Flux<OrderView> recentOrders =
        orderRepository.findRecent(customerId)         // Flux<Order>
                .filter(Order::isVisible)
                .map(this::toView);
```

`map` transforms each value synchronously and one-to-one. `flatMap` maps values to publishers and subscribes to inner publishers concurrently/interleaved within its concurrency/prefetch policy; output order is not guaranteed. `concatMap` subscribes to inner publishers sequentially and preserves source order, trading parallelism for ordering. `flatMapMany` converts a `Mono<T>` to a multi-value publisher, commonly when one value starts a `Flux`.

For an asynchronous repository, compose its publisher directly. A clearer comparison is:

```java
Flux<LineView> unordered = order.lines()
        .flatMap(line -> pricing.price(line).map(price -> toView(line, price)));

Flux<LineView> ordered = order.lines()
        .concatMap(line -> pricing.price(line).map(price -> toView(line, price)));
```

The first can overlap independent price lookups and interleave results; an inner error normally terminates the composed sequence and cancels outstanding work (delay-error variants differ). The second waits for each lookup and keeps input order. Set `flatMap` concurrency deliberately where downstream capacity matters.

Use `flatMapMany` when one value leads to many:

```java
Flux<Line> lines = orderRepository.findById(orderId)
        .flatMapMany(order -> lineRepository.findByOrderId(order.id()));
```

Other composition operators:

- `filter` keeps matching values. `handle` can synchronously emit zero/one/many values per input, but use it only when that imperative emission logic is clearer than ordinary operators.
- `transform` applies a reusable transformation at assembly. `transformDeferred` applies a transformation per subscriber. Reactor's core API uses these names; `compose` is terminology used by other reactive libraries, not an operator to assume exists in Reactor.
- `zip` combines corresponding values and completes when a source cannot provide another tuple; it is not “wait for every source to finish and collect all values.” For independent side effects, use explicit composition (`when`/`then`) rather than using `zip` for accidental subscription.
- `merge` interleaves values from publishers as they arrive. `concat` subscribes sequentially and preserves source order. `combineLatest` emits a combination when any source changes after each has produced at least one value; it is suitable for latest-state composition, not event pairing.
- `switchIfEmpty` subscribes to a fallback publisher only when the source completes empty; use `Mono.defer` if fallback construction itself must be deferred. `defaultIfEmpty` supplies a value instead of switching to another publisher.
- `then` waits for successful completion and discards values; `thenReturn` emits a supplied value after successful completion; `thenMany` continues with another publisher after successful completion. Errors short-circuit these chains.

Most composition operators fail fast on an error and cancel other active sources/inner publishers; delay-error variants change that behavior. `concat` stops before later publishers after an error, while `merge` can interleave values until an error terminates the composition.

### Subscription, cold/hot behavior, and side effects

Most source publishers are cold: each subscription starts a fresh execution and may repeat I/O or side effects. Hot publishers can emit independently of an individual subscriber; late subscribers may miss earlier signals. Operators such as `share`, `publish`, and replay/cache variants alter sharing and lifecycle. Understand ref-counting, cancellation, and cache invalidation before sharing a publisher.

`doOnNext`, `doOnSuccess`, `doOnError`, `doFinally`, and `doOnEach` are observation hooks, not transformations:

- `doOnNext` sees each `onNext`.
- `doOnSuccess` observes successful `Mono` completion; for an empty `Mono`, its value argument is `null`.
- `doOnError` observes an error without recovering from it.
- `doFinally` observes termination/cancellation with a signal type; it must not change the result.
- `doOnEach` observes all signal types.

Use `doOn...` for bounded logging/metrics and diagnostics, not hidden business side effects that must happen exactly once. Side effects can repeat on resubscription, retry, or multiple subscriptions.

`subscribe()` starts work and returns a `Disposable`; application request handlers should normally return/compose a publisher rather than manually subscribing and discarding lifecycle control. Manual subscription is appropriate at a deliberate process boundary with owned error handling and disposal. `block()` waits synchronously and must not run on a WebFlux/Netty event loop. `toFuture()` bridges to `CompletableFuture` but still starts/represents a subscription; cancellation and error semantics cross the boundary and should be handled.

Use `checkpoint()` to add assembly context to errors, especially around meaningful boundaries. Reactor debug/assembly tracing can be expensive; enable targeted diagnostics in development or controlled investigations. Avoid verbose operator-level logging in hot production paths.

Reactor `Context` carries subscriber-scoped metadata across asynchronous boundaries, unlike ordinary `ThreadLocal`. It is immutable, propagated through Reactor subscription context, and accessed with `deferContextual`/context operators. Context writes are associated with subscription direction and operator placement; test that the intended downstream portion sees the value.

## C. Backpressure and flow control

Reactive Streams demand is expressed in elements: the subscriber requests `n`, and upstream may produce no more than requested until more demand arrives. `Long.MAX_VALUE` is effectively unbounded demand. Operators may prefetch and maintain internal queues, so a pipeline can still retain memory even when it respects the protocol.

When a producer cannot be slowed or demand cannot be propagated, choose a deliberate overflow policy:

| Strategy | Behavior | Appropriate use / risk |
|---|---|---|
| `BUFFER` | Queue values until consumed | Only with a defensible bound and overflow policy; unbounded buffers can exhaust heap |
| `DROP` | Discard values when downstream cannot keep up | Loss-tolerant telemetry or latest-independent samples; count/report dropped events |
| `LATEST` | Keep only the newest pending value | State snapshots/UI updates where intermediate states are obsolete |
| `ERROR` | Fail on overflow | Preserve correctness by surfacing overload; caller must handle/reject/retry safely |

`onBackpressureBuffer`, `onBackpressureDrop`, `onBackpressureLatest`, and `onBackpressureError` address overflow at their position in the chain; they are not interchangeable performance switches. Buffer size, TTL, overflow callback, and implementation overloads vary by Reactor version. A backpressure operator may request unboundedly upstream and apply its own queue policy, so inspect its semantics for the exact release.

```java
Flux<Event> handled = hotEventSource
        .onBackpressureBuffer(
                1_000,
                dropped -> metrics.increment("events.dropped"),
                BufferOverflowStrategy.DROP_OLDEST)
        .concatMap(this::persistEvent);
```

This example intentionally drops the oldest event on a bounded overflow; it is valid only if loss of stale events is acceptable and monitored. If every event must be durable, use a durable queue/broker or upstream flow control rather than dropping or buffering without limit.

Buffering and batching can amortize database/network overhead, but increase latency and memory and need a flush policy (size/time/termination). Rate limiting controls request frequency and may reject, delay, or queue; align it with downstream quotas and define queue bounds. Producer-consumer mismatch must ultimately become one of: slower demand, bounded queue, rejection/drop, or durable storage.

In broker integrations, protocol demand is separate from broker polling, prefetch, outstanding acknowledgements, and commits. Bound each layer and understand how cancellation affects in-flight records.

## D. Schedulers and concurrency

Concurrency means multiple tasks can make progress in overlapping time; parallelism means work executes simultaneously on multiple cores. Reactor operators do not automatically create threads. Schedulers define where work executes:

- `Schedulers.immediate()` runs on the current thread without scheduling.
- `Schedulers.single()` uses a shared single-thread scheduler; do not block it.
- `Schedulers.parallel()` is intended for parallel CPU-bound work with a bounded worker set.
- `Schedulers.boundedElastic()` is intended to isolate blocking work with bounded resources. Defaults and virtual-thread integration options vary by Reactor version/JDK; do not assume it is unlimited.

`subscribeOn` schedules the subscription process; unlike `publishOn`, its placement does not define a downstream execution boundary. Multiple `subscribeOn` calls usually add unnecessary thread switches. `publishOn` shifts downstream signal processing after its position:

```java
Mono<Result> result = readAsync()
        .publishOn(Schedulers.parallel())
        .map(this::cpuBoundTransform)
        .publishOn(Schedulers.boundedElastic())
        .map(this::callLegacyBlockingApi);
```

Prefer isolating blocking work at its source using `subscribeOn` on a deferred publisher; use `publishOn` when a downstream segment must change execution context:

```java
Mono<String> legacy = Mono.fromCallable(legacyClient::fetch)
        .subscribeOn(Schedulers.boundedElastic());
```

Do not add `subscribeOn` to already non-blocking work without a reason. Multiple `publishOn` boundaries introduce scheduling/queue costs. `parallel()` on a `Flux` partitions work and requires a subsequent `runOn(scheduler)` for rail execution; do not confuse the `parallel()` operator with the scheduler or assume it improves small workloads.

### Blocking integrations and event loops

WebFlux servers such as Reactor Netty use a small number of event-loop threads to serve many connections. Blocking one event-loop thread can stall unrelated requests. Never call `block()`, JDBC/JPA, synchronous HTTP clients, file APIs, or other blocking calls on an event-loop path. Use non-blocking drivers/clients or isolate unavoidable blocking work in a bounded scheduler/executor:

```java
Mono<LegacyRecord> record = Mono.fromCallable(() -> legacyDao.load(id))
        .subscribeOn(Schedulers.boundedElastic());
```

This offloads a blocking call; it does not make the legacy DAO non-blocking. Bound concurrency and pool capacity, propagate timeouts/cancellation where possible, and verify that the call is not nested inside other blocking work. A separate bounded `ExecutorService` may be preferable when workload isolation and explicit queue/rejection policy are required.

Shared mutable state remains shared across scheduler threads. Avoid mutating unsynchronized collections in `flatMap` callbacks or parallel rails. Prefer immutable values, per-subscriber state, and concurrency-limited operators.

Virtual threads offer a compelling alternative for many blocking I/O applications and can simplify code. They do not provide Reactive Streams demand, non-blocking drivers, or automatic resource bounds. Choose virtual-thread-based MVC/imperative I/O versus Reactor according to the entire stack and team operational experience; do not mix the models casually.

Thread-local context (security, tracing, MDC) is not reliably available across arbitrary scheduler hops. Use Reactor Context and supported context-propagation integrations; configure and verify propagation for the actual library versions. Avoid copying sensitive context into long-lived shared state.

## E. Spring WebFlux

Spring MVC is the Servlet-based imperative web stack. Spring WebFlux is a reactive web stack that can run on non-blocking runtimes such as Reactor Netty or on supported Servlet containers. WebFlux uses Reactor types and a `DispatcherHandler`/handler-adapter architecture; MVC uses `DispatcherServlet`. Netty event loops are designed for non-blocking work, not blocking a thread per wait.

Annotated WebFlux controllers can return `Mono<T>` or `Flux<T>`:

```java
@RestController
@RequestMapping("/api/orders")
class ReactiveOrderController {
    private final ReactiveOrderService orders;

    ReactiveOrderController(ReactiveOrderService orders) {
        this.orders = orders;
    }

    @GetMapping("/{id}")
    Mono<OrderView> find(@PathVariable UUID id) {
        return orders.findById(id)
                .switchIfEmpty(Mono.error(new OrderNotFoundException(id)));
    }
}
```

WebFlux subscribes to the returned publisher as part of request handling and writes signals to the response. Returning a publisher composes work and permits cancellation when a client disconnects; manually subscribing in the controller detaches work from the response lifecycle.

Functional endpoints use `RouterFunction<ServerResponse>` and handlers returning `Mono<ServerResponse>`. They can make routing/handler composition explicit, but are not inherently more reactive or faster than annotated controllers. Select based on project convention and routing complexity.

Reactive validation can use Jakarta Bean Validation with the annotations and controller argument support provided by the target Spring version. Validation errors should map to stable client responses; imperative validation calls or blocking custom validators can still block an event loop. Keep domain invariants enforced independently of transport validation.

WebFlux uses `WebExceptionHandler`/`@ControllerAdvice` mechanisms according to controller style and version. `WebFilter` runs in the reactive web chain; it must compose and return `Mono<Void>`, not block or subscribe manually. Spring Security integrates through a reactive `SecurityWebFilterChain`; do not use Servlet `Filter`/`SecurityFilterChain` assumptions in a reactive application.

`WebClient` is a non-blocking HTTP client when used with a non-blocking connector. Reuse a configured client/connection pool, define connect/response/read timeouts, bound in-flight requests, handle status/error bodies, and avoid `.block()` on event loops:

```java
Mono<Customer> customer = webClient.get()
        .uri("/customers/{id}", customerId)
        .retrieve()
        .onStatus(HttpStatusCode::isError,
                response -> response.bodyToMono(String.class)
                        .defaultIfEmpty("")
                        .map(body -> new RemoteServiceException(response.statusCode(), body)))
        .bodyToMono(Customer.class)
        .timeout(Duration.ofSeconds(2));
```

The example assumes a configured `WebClient`, `HttpStatusCode` API generation, and domain exception; older Spring versions use different status APIs. Do not include unbounded response bodies in exception messages/logs.

Streaming `Flux` responses can be encoded as streaming media types; `text/event-stream` supports Server-Sent Events, and WebSocket APIs provide bidirectional messaging. Streaming holds connections and resources for longer, requires cancellation cleanup, heartbeat/idle timeout policy, and bounded per-client buffers. Client disconnect should cancel upstream work where supported; side effects already committed cannot be undone.

WebFlux is appropriate when the end-to-end stack has substantial concurrent I/O and non-blocking clients/drivers, or when streaming is a core requirement. MVC is often simpler and equally suitable when dependencies are blocking, concurrency is moderate, CPU dominates, or the team benefits from direct imperative flows. WebFlux does not automatically improve throughput or latency; blocking one event loop can make it worse.

## F. Reactive data access

Reactive persistence keeps database I/O asynchronous from application code through the driver. **R2DBC** defines reactive relational connectivity and Spring Data R2DBC provides mapping/repository support. It is not JDBC made asynchronous. JDBC and JPA/Hibernate are blocking APIs; wrapping them in `Mono` does not change their I/O semantics.

```java
interface ReactiveOrderRepository extends ReactiveCrudRepository<Order, UUID> {
    Flux<Order> findByCustomerIdOrderByCreatedAtDesc(UUID customerId);
}

Mono<Order> createOrder(CreateOrder command) {
    return orderRepository.save(Order.from(command));
}
```

Repository signatures and query derivation depend on Spring Data version and driver. Reactive repositories expose `Mono`/`Flux`; compose them instead of calling `block()`. Relational transaction support, generated values, batching, locking, and feature coverage depend on R2DBC driver/database support and may differ from JDBC/JPA.

JPA/Hibernate provides identity map/persistence context, dirty checking, entity lifecycle, and a mature ORM ecosystem, but is fundamentally imperative/blocking in the usual stack. R2DBC uses explicit asynchronous query execution and does not provide JPA's same persistence-context/dirty-checking model. Choose based on required ORM semantics, driver maturity, transactions, team expertise, and measured workload—not “reactive is faster.”

Never wrap JDBC/JPA on the event loop. If migration is not feasible, isolate bounded blocking calls on a dedicated bounded executor or `boundedElastic`, enforce pool limits/timeouts, and acknowledge the stack is hybrid rather than fully reactive. Do not mix JPA and reactive transactions as though they shared one atomic transaction.

Reactive transactions use Reactor context. `TransactionalOperator` can wrap a publisher:

```java
Mono<Order> createAtomically(CreateOrder command) {
    Mono<Order> work = orderRepository.save(Order.from(command));
    return transactionalOperator.transactional(work);
}
```

The operator must use a transaction manager for the same reactive resource, and the composed publisher must be subscribed in the intended context. Use `as(transactionalOperator::transactional)` where the generic composition is convenient. Do not escape the publisher with manual `subscribe()` or block inside the transaction. Cancellation/error behavior and rollback are governed by the reactive transaction manager and resource driver; verify with integration tests.

Reactive MongoDB similarly exposes reactive publishers and is appropriate when the driver and operation model fit. It does not make blocking MongoDB clients reactive; use the supported reactive driver and verify session/transaction requirements.

Connection pools still bound database concurrency. High reactive request concurrency can overwhelm a small DB pool; set limits, observe pending acquisition/timeout metrics, and avoid queuing unlimited publishers around a constrained pool.

## G. Reactive errors and resilience

Errors are terminal publisher signals. Once `onError` occurs, that publisher cannot emit more values; recovery operators replace the failed sequence with another publisher/value:

```java
Mono<Customer> customer = customerClient.find(id)
        .onErrorMap(TimeoutException.class,
                ex -> new CustomerLookupException(id, ex))
        .onErrorResume(CustomerNotFoundException.class,
                ex -> customerCache.find(id))
        .switchIfEmpty(Mono.error(new CustomerNotFoundException(id)));
```

`onErrorReturn` supplies a fixed fallback value; `onErrorResume` switches to a fallback publisher; `onErrorMap` translates and preserves cause; `doOnError` observes but does not recover. Place handlers deliberately: an upstream handler sees a different portion of the chain than a downstream handler. Avoid converting outages into success-shaped defaults unless the domain explicitly defines that fallback.

Retry resubscribes to the upstream publisher. Side effects can therefore run again:

```java
Mono<PaymentReceipt> receipt = paymentClient.charge(command)
        .retryWhen(Retry.backoff(3, Duration.ofMillis(200))
                .maxBackoff(Duration.ofSeconds(2))
                .jitter(0.5)
                .filter(this::isTransientFailure));
```

Only retry transient, classified failures; cap attempts and delay, add jitter, respect an overall deadline, and coordinate with service-level retry policies. Retrying non-idempotent writes may duplicate effects unless the remote operation supports idempotency keys or deduplication. Avoid nested retries that create retry storms.

Use `timeout` to bound waiting and compose a fallback only when that fallback is safe. A timeout/cancellation does not prove the remote side stopped processing. Cancellation propagates upstream cooperatively; clean up resources with appropriate `using`/`usingWhen` patterns or `doFinally` where correct. Do not use `doFinally` as a substitute for asynchronous cleanup that must itself complete.

Circuit breakers, bulkheads, and rate limiters (for example via a version-compatible Resilience4j Reactor integration) protect dependencies but require deliberate ordering and metrics. Bound concurrency with operator limits or a bulkhead, and define queue/rejection behavior. Verify that fallbacks do not overload a secondary system.

## H. Testing reactive applications

Use `StepVerifier` to subscribe and assert signals, including values, terminal behavior, and demand:

```java
StepVerifier.create(service.findRecent(customerId))
        .expectNextMatches(order -> order.customerId().equals(customerId))
        .expectNextCount(1)
        .verifyComplete();
```

For errors and retries, verify the final signal and number of subscriptions when relevant. `TestPublisher` can control emissions, completion, error, and protocol behavior; use compliant mode unless specifically testing violations. `PublisherProbe` verifies whether a fallback/branch was subscribed, requested, or cancelled without coupling assertions to internal implementation.

Virtual time avoids sleeping for time-based operators:

```java
StepVerifier.withVirtualTime(() -> retryingService.load())
        .thenAwait(Duration.ofSeconds(5))
        .expectNext(expected)
        .verifyComplete();
```

Create time-dependent publishers inside the supplier so virtual scheduler hooks apply before assembly. Virtual time only controls compatible Reactor schedulers/operators; external timers, executors, or real I/O may not use it.

Test cancellation and backpressure with controlled demand:

```java
StepVerifier.create(Flux.range(1, 10), 0)
        .thenRequest(2)
        .expectNext(1, 2)
        .thenCancel()
        .verify();
```

Use `WebTestClient` for WebFlux endpoint tests; it can test an application context or bind directly to a handler/server depending on the test. `@SpringBootTest` is suitable for full integration; Testcontainers helps verify actual driver/database/broker behavior when configured. Keep unit-level publisher tests independent of the full Spring context.

Common mistakes include calling `block()` in tests instead of asserting signals, using sleeps for async timing, forgetting to subscribe/verify, asserting only values but not errors/cancellation, relying on real scheduler timing, and testing a mocked publisher while ignoring transaction/driver semantics. Do not assert incidental thread names unless thread selection is the contract.

## I. Reactive messaging and Kafka

Reactive Kafka libraries adapt publisher/consumer APIs but Kafka still has its own broker protocol: consumers poll, track partitions and offsets, and commit progress. Reactive Streams demand is not Kafka offset commit or delivery semantics. The adapter may need to poll independently and buffer records while mapping downstream demand; check library/version behavior and configuration.

Reactor Kafka commonly exposes a `KafkaReceiver` whose `receive()` returns a `Flux<ReceiverRecord<K,V>>`. Process each record and commit its offset after the processing result succeeds:

```java
Flux<Void> processing = receiver.receive()
        .concatMap(record ->
                process(record.value())
                        .then(record.receiverOffset().commit()));
```

This serializes processing in the composed sequence and commits after successful processing. It is illustrative: configure receiver options, poll/ack settings, error policy, concurrency, and shutdown for the chosen Reactor Kafka version. A commit failure and process failure need explicit handling; `concatMap` alone does not define a dead-letter or retry strategy.

The sender API is also publisher-based. Bound in-flight sends in `SenderOptions`, inspect per-record results, and compose completion instead of subscribing and discarding errors:

```java
Flux<SenderRecord<String, String, String>> outbound = events.map(event ->
        SenderRecord.create(
                new ProducerRecord<>(topic, event.key(), event.payload()),
                event.id()));

Mono<Void> sent = kafkaSender.send(outbound)
        .concatMap(result -> result.exception() == null
                ? Mono.empty()
                : Mono.error(result.exception()))
        .then();
```

`SenderOptions`, `SenderRecord`, and result APIs are Reactor Kafka version-specific; configure serializers and a finite `maxInFlight` on the sender options before creating the sender. Observing completion of `send` is not a transaction with an external database.

For independent records, bounded `flatMap` can increase concurrency, but partition ordering and commit progression must be preserved according to the chosen acknowledgement/commit mode. Committing a later offset can acknowledge earlier records in that partition, so unordered processing can lose unprocessed records after a crash. At-least-once delivery permits duplicates; make processing idempotent or deduplicate. Exactly-once guarantees require a compatible Kafka transaction/read-process-write design and do not automatically include external databases.

Retrying a poison message indefinitely blocks progress; use bounded retries and a deliberate dead-letter/parking-lot policy, retaining key, headers, failure metadata, and original payload safely. Define offset commit frequency, rebalance handling, max poll interval, in-flight work, and shutdown drain behavior. Do not infer exactly-once processing from reactive consumption or backpressure.

## J. Performance and production engineering

Reactive pipelines can reduce thread-per-wait costs but introduce allocations, operator/subscription machinery, queues, context propagation, and debugging overhead. Reactor fusion may optimize compatible operator chains, but fusion is implementation-specific; do not design around it without profiling the target version.

Investigate slow/overloaded systems by measuring request latency distributions, throughput, error/cancel rates, queue depth, scheduler/event-loop utilization, downstream pool acquisition, connection saturation, allocation/GC, and broker lag. Use Micrometer/Actuator and supported tracing integration; tag metrics with bounded-cardinality dimensions. Reactor Context can carry trace context, but validate context propagation across scheduler boundaries and library versions.

Event-loop saturation signs include high latency across unrelated requests, blocked-thread warnings, and event-loop threads stuck in synchronous calls. Use thread dumps/JFR/profilers and BlockHound in suitable test/development environments to detect blocking calls; instrumentation compatibility and false positives need review.

Common anti-patterns:

- `block()` or blocking JDBC/JPA/synchronous HTTP on event-loop threads.
- Wrapping blocking work in `Mono.just(...)` (the call executes eagerly during assembly) rather than `fromCallable` plus a bounded scheduler.
- `subscribe()` inside service/controller methods, losing error/cancellation ownership.
- Unbounded `onBackpressureBuffer`, unbounded queues, unlimited `flatMap`, or oversized client pools.
- Sharing mutable state across concurrent callbacks.
- Using `parallel()` without CPU-bound independent work or measurements.
- Retrying non-idempotent operations or layering retries without a total deadline.
- High-cardinality metric tags, logging every signal, and swallowing cancellation/errors.
- Converting every application layer to reactive while JDBC, SDKs, or remote clients still block.

Compare throughput and tail latency under realistic load, with identical dependency limits and deployment resources. A microbenchmark of an operator is not proof of system-level improvement.

## K. Architecture and design decisions

Reactive microservices can compose non-blocking remote calls and stream data, but distributed failures remain: timeouts, partial results, duplicate delivery, ordering, and cancellation. A client timeout does not roll back a remote side effect. Define idempotency, deadlines, retry budgets, bulkheads, and observability at service boundaries.

Reactive API design should expose publishers only where asynchronous/stream semantics are valuable. Make empty results, errors, cancellation, ordering, and streaming/backpressure expectations clear. Avoid leaking infrastructure-specific `Flux` through every domain boundary if it does not help the domain or consumers.

Hybrid systems are valid: keep an imperative core and use reactive adapters for selected high-concurrency I/O, or use blocking APIs on bounded workers when migration cost is unacceptable. Make blocking boundaries explicit and prevent accidental event-loop execution.

### Spring MVC vs Spring WebFlux decision framework

Choose **Spring MVC** when:

- The application mostly uses blocking JDBC/JPA or blocking vendor SDKs.
- Typical concurrency is manageable with a well-sized servlet thread pool.
- The workload is CPU-bound or request/response CRUD rather than streaming.
- The team benefits from simpler imperative debugging and transaction flow.

Consider **Spring WebFlux** when:

- High concurrent I/O or streaming is a demonstrated requirement.
- The HTTP, database, messaging, and downstream client stack can remain non-blocking end to end (or blocking boundaries are bounded and isolated).
- Cancellation, demand, context propagation, and reactive testing are understood operationally.
- Load tests show an advantage that matters for latency, throughput, or resource efficiency.

Do not choose WebFlux merely because it is newer, because a method returns `Mono`, or because virtual threads/reactive are assumed to be universally faster. Compare service complexity, driver support, observability, team expertise, and measured resource behavior. Explain the trade-off before proposing a migration.
