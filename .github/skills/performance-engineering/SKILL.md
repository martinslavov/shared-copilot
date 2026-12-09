---
name: performance-engineering
description: Provide senior performance engineering guidance for Java and Spring systems, including JVM/GC, profiling, benchmarking, concurrency, databases, caching, network, reactive workloads, distributed systems, capacity planning, and production diagnosis. Use when investigating, measuring, optimizing, or validating application performance.
---

# Performance Engineering — Senior Performance Engineer

**Measure first, identify the bottleneck, make a targeted change, and measure again. Never claim a performance improvement without evidence.** Optimize the system property that matters to users while preserving correctness, reliability, security, maintainability, and cost constraints. Treat every unmeasured cause as a hypothesis.

## Evidence and version policy

This repository contains no Java application, build descriptors, deployment manifests, runtime configuration, or monitoring setup that establishes Java/JVM/Spring/database/cloud/tool versions or workload. In a consuming project, inspect resolved dependencies, JDK vendor/release, JVM flags, container limits, topology, workload and time-correlated telemetry before making version-specific claims.

Distinguish:

- **Verified finding:** supported by reproducible measurements/profiles/plans from the target environment.
- **Strong hypothesis:** supported by multiple correlated signals but not yet isolated by experiment.
- **Possible cause:** plausible and requires measurement.
- **Recommendation:** proposed experiment/change; not evidence of improvement.

JIT, GC, container-awareness, virtual-thread, Spring, Reactor, Linux, Kubernetes, cloud instance and profiler behavior vary by release and configuration. Verify exact JDK and tool documentation. Do not copy arbitrary JVM flags, pool sizes, or tuning folklore. Examples with numbers are hypothetical and must not be reported as observed results.

## A. Performance engineering fundamentals

Performance engineering is continuous requirement-driven work across design, implementation, testing, release, and operation. **Performance tuning** is a narrower intervention after a measured bottleneck is understood. Define service-level objectives (SLOs) by operation and load: latency percentiles, throughput, error/timeout rate, resource headroom, and data/freshness constraints. Averages can hide slow users; p50 is the median, p90/p95/p99/p99.9 describe increasingly slow tails. Tail latency matters in fan-out systems because the slowest dependency can dominate a request.

Distinguish end-to-end response time (arrival to completed response, including queueing/network/dependencies) from service processing time. Throughput is completed work per unit time; utilization is the fraction of a resource busy. High utilization is not automatically bad, but near saturation queueing delay can rise non-linearly and small variance can create large tail latency. CPU-bound and I/O-bound services respond differently to concurrency.

**Little's Law:** in a stable system, average in-flight work \(L = \lambda W\), where \(\lambda\) is arrival/completion rate and \(W\) is average time in the system. It helps check whether reported concurrency, throughput, and latency are mutually plausible; it does not predict behavior under overload or non-stationary traffic.

Queueing theory explains why latency often grows sharply near capacity: service-time variance and utilization increase waiting time. Bound queues and define overload behavior rather than letting work accumulate until memory, deadlines, or users fail. Capacity planning considers workload distribution, peak and burst rates, resource saturation, dependency limits, failure headroom, and growth. Vertical scaling raises one node's capacity; horizontal scaling adds nodes but can add coordination, skew, and shared dependency pressure. Scaling may be sublinear or negative due to contention, network, serialization, or database bottlenecks.

**Amdahl's Law** bounds speedup when only part of work is improved: for parallel fraction \(P\) and \(N\) processors, ideal speedup is \(1/((1-P)+P/N)\). Real systems also pay synchronization, scheduling, and communication costs. A performance budget allocates acceptable latency/resource use across components and sets regression thresholds.

**Coordinated omission** occurs when a load generator waits for a slow response before scheduling new work and therefore fails to record requests that would have arrived during the stall. **Closed-loop** generators maintain a fixed number of users and reduce offered rate when responses slow; **open-loop** generators schedule arrivals independently and expose queue growth/overload more directly. Choose the model that represents production traffic and report offered as well as completed load.

## B. Performance investigation methodology

1. Establish the observed symptom, user impact, start time, scope, and recent changes.
2. Define measurable objectives (SLOs, traffic profile, resource/cost constraints).
3. Collect baseline metrics and representative traces/profiles before changing behavior.
4. Identify the affected boundary: client, JVM, thread pool, network, database, broker, container, or dependency.
5. Form a falsifiable bottleneck hypothesis and list evidence that would disprove it.
6. Select the least intrusive profiling/diagnostic tool that can distinguish causes.
7. Analyze time-correlated evidence, including queueing and saturation, not only averages.
8. Implement the smallest targeted change, preserving a rollback path.
9. Repeat the same measurement under comparable workload, environment, warm-up, data, and configuration.
10. Compare distributions and resource trade-offs; test correctness and failure behavior.
11. Document method, baseline, change, results, uncertainty, and remaining risks.

Control JDK, heap/container limits, CPU quota, hardware/noisy neighbors, dataset, warm-up, connection pools, cache state, request mix, concurrency, duration, and instrumentation. Use repeated runs and confidence intervals or suitable statistical comparisons; report variance and measurement noise. Avoid selecting only favorable runs. A profiler can perturb execution, so record settings and use a representative low-overhead capture when possible. Separate root cause from correlated symptom: high CPU can be useful work, GC work, retries, or contention; high latency can be queueing even when CPU is low.

Do not optimize based on code appearance or a single synthetic microbenchmark if production workload is the goal. Preserve an unmodified baseline, compare equivalent load, and investigate regressions. If plans, profiles, or measurements are absent, state that explicitly and frame recommendations as experiments.

## C. JVM performance internals

The JVM loads/verifies classes, manages runtime memory, interprets/compiles bytecode, and provides GC and thread execution. Heap holds ordinary objects; non-heap/runtime memory includes class metadata (Metaspace), code cache, thread stacks, direct/native allocations and JVM structures. Process RSS/container memory is not equal to Java heap.

Generational collectors exploit the common short lifetime of objects: young allocations may be collected cheaply; survivors can be promoted/tenured. Allocation rate and lifetime distribution matter as much as live-set size. Escape analysis may eliminate allocations or locks when the JIT proves objects do not escape; scalar replacement can represent fields as values/registers. These are optimizations, not guarantees—verify with profiles, generated code, or measurements before hand-optimizing around them.

Object headers, alignment, references, arrays, and collection nodes add memory beyond payload. Compressed ordinary object pointers (compressed OOPs) can reduce reference size for certain heap configurations; exact behavior depends on JVM/heap. String deduplication can reduce duplicate backing storage at CPU/GC cost and collector/version constraints. Metaspace grows with loaded classes/classloaders; direct memory and native libraries can exhaust process/container memory without heap exhaustion.

Tiered JIT compilation moves code from interpretation/lower tiers toward optimized code. Inlining and speculative optimization depend on call-site profiles; monomorphic sites may optimize more readily than polymorphic/megamorphic sites. Intrinsics map supported operations to optimized VM/platform implementations. Deoptimization can discard speculative compiled code when assumptions fail. Safepoints coordinate some VM operations; their behavior and latency are workload/JVM-specific. Warm-up, profile stabilization, classloading, and code cache affect startup vs steady-state performance. Short-lived/serverless services may value startup more than peak throughput; always define the target.

## D. Garbage collection and memory performance

GC reclaims unreachable heap objects. Measure allocation rate, live set, promotion, pause distribution, concurrent CPU, throughput, and post-GC occupancy. High allocation can cause frequent collection despite a modest live set; a leak is retained reachable data that grows over time. Old-generation growth, promotion pressure, humongous allocations, reference processing, and heap fragmentation have collector-specific signatures.

Collectors make different latency/throughput/footprint trade-offs. The **Serial GC** suits some small heaps/limited-core workloads; the **Parallel GC** targets throughput; **G1** balances general server throughput and pause goals; **ZGC** and **Shenandoah** target low-pause behavior with concurrent work and overhead. Availability, maturity, implementation and flags vary across JDK releases/vendors. Choose from SLO, heap/live set, CPU headroom, allocation profile, pause tolerance, and measured workload—not brand preference. Heap sizing must leave process memory for metaspace, stacks, direct/native buffers, agents, and OS/container overhead. Young sizing and pause targets are not universal knobs.

Use unified GC logs/metrics appropriate to the target JDK; examine allocation/collection cadence, pause phases, promotion, concurrent cycles, humongous regions (G1), full collections, and after-GC occupancy. Heap dumps reveal retained object graphs/dominators; dumps can pause or consume disk and contain sensitive data. Native Memory Tracking can attribute JVM native memory when enabled, with overhead/coverage limits; combine with OS/container metrics for other native allocations. Diagnose `OutOfMemoryError` by type and evidence: Java heap, Metaspace, direct buffer, native thread, or container kill are different failures.

**Example 1 — GC diagnosis workflow:** correlate GC logs with request latency and allocation profiles; establish allocation rate, pause p99, post-GC live set, promotion and CPU. If pauses align with allocation bursts but live set is stable, test reducing a measured allocation source or compare collector configurations under the same load. If post-GC occupancy rises over time, capture a safe heap dump and identify dominators. Do not increase heap or change collectors before deciding whether the issue is live data, churn, native memory, or container limit.

**Example 2 — interpret a GC log cautiously:** a sequence of short young collections with stable after-GC occupancy suggests churn may dominate; a rising old/live set and repeated concurrent/full cycles suggests retention or promotion pressure. This is a diagnostic hypothesis, not a conclusion without exact collector/JDK logs, workload timing, and memory metrics.

**Example 3 — container memory:** compare heap max, committed/used heap, direct memory, thread count/stacks, Metaspace, native RSS and cgroup/container memory limit. A process killed at a container limit may have no Java OOME or heap dump. Verify actual cgroup version/runtime/JDK container awareness and leave native/OS headroom.

## E. Java application performance

Start with algorithmic complexity and avoid unnecessary work. Data structures dominate micro-optimizations: `ArrayList` offers compact contiguous traversal and amortized append; `LinkedList` has pointer/object overhead and usually poor locality, useful only for specific iterator/queue operations. `HashMap` resizing, hashing, collisions and capacity affect cost; `ConcurrentHashMap` provides concurrent operations but compound invariants still need atomic APIs/coordination. Pre-sizing can help if expected size is evidence-based; oversizing wastes memory/cache.

Boxing can allocate or increase indirection, though JIT may remove some cases; use primitive-specialized APIs in measured hot paths. String concatenation/formatting, logging, reflection, JSON/serialization, copying, and collection pipelines can allocate. Streams improve clarity but may add overhead for tiny/hot operations; parallel streams can contend on common pools and require CPU-bound independent work. Primitive streams avoid some boxing. `Optional` is primarily a return/API modeling tool; avoid allocating it in tight loops based on assumption alone. Jackson throughput depends on payload shape, configuration, modules, reuse, and allocation; profile before custom serializers.

Buffering and resource reuse can amortize I/O/allocations but need ownership, capacity, and cleanup. Connection pooling reduces setup cost while overlarge pools can worsen contention and downstream overload. Cache only when reuse, hit rate, memory, invalidation, and consistency benefit outweigh serialization/network/maintenance costs.

**Example 4 — collection choice:** repeated `ArrayList.contains(x)` in a nested loop can approach \(O(nm)\); if membership lookup is the demonstrated bottleneck and equality/hash semantics are correct, build a `HashSet` once for expected average \(O(1)\) lookup. Measure allocation and size too; a set is not automatically better for tiny lists.

**Example 5 — reduce redundant allocation only after profiling:** if allocation profiling attributes substantial churn to `String.format` in a hot loop, compare a simpler builder/formatter strategy with identical output and locale semantics. Do not replace clear formatting globally; profile p95/CPU/allocation and test correctness.

## F. Concurrency and multithreaded performance

Concurrency allows overlapping progress; parallelism executes simultaneously on cores. CPU-bound thread pools usually should be related to available effective CPU capacity; blocking I/O can benefit from more concurrency but must remain bounded by downstream capacity and memory. Platform threads consume stack/native resources and scheduling overhead. Virtual threads (final in Java 21) make blocking-style concurrency cheaper for many workloads but do not increase CPU, remove DB/socket limits, or make synchronized bottlenecks disappear. JDK/vendor support and pinning behavior depend on version.

`ExecutorService`, `CompletableFuture`, and `ForkJoinPool` need explicit ownership, rejection, queue, timeout, cancellation, and context policies. The common ForkJoin pool can be shared with unrelated work. Synchronization and `ReentrantLock` provide exclusion; `ReadWriteLock`/`StampedLock` may add complexity and are not automatically faster. Atomics/CAS can retry under contention. False sharing occurs when independent hot values share cache lines; memory barriers/volatile/locks enforce ordering and visibility but affect optimization. Cache locality and allocation can dominate arithmetic cost.

Diagnose contention with JFR monitor/park events, lock profiling, thread dumps, blocked/waiting counts, CPU profiles and queue metrics. Thread starvation occurs when required work cannot get execution capacity (e.g. all workers blocked while dependent tasks queue). Deadlocks require lock/wait graph diagnosis; increasing pool size may hide symptoms or worsen overload. Structured concurrency APIs have changed/preview status across JDK releases; verify target JDK.

**Example 6 — thread dump triage:** capture multiple dumps several seconds apart using supported `jcmd`/`jstack`; compare the same worker stacks and monitor owners. Many threads blocked on one lock indicate contention; workers waiting for nested tasks submitted to the same saturated pool suggest starvation. A single dump is a snapshot, not proof of a persistent bottleneck.

**Example 7 — platform vs virtual thread experiment:** run the same blocking-I/O workload on the target JDK with equal request mix, deadlines, DB pool/socket caps, and resource limits. Compare throughput, p99, CPU, RSS/thread count, pinning/lock behavior, and downstream saturation. Do not compare different concurrency caps or infer that virtual threads remove backpressure.

## G. Spring Boot performance

Startup time includes JVM startup/class loading, Spring `ApplicationContext` creation, component scanning, auto-configuration conditions, bean initialization, classpath scanning, JIT warm-up, and external readiness. Measure cold start separately from warmed steady-state. Lazy initialization can reduce startup but shift failures/latency to first use and complicate readiness.

For slow requests, decompose server queueing, filters/security, controller/service, serialization, DB/HTTP calls, and response writing using tracing and timers. Spring MVC uses servlet request threads; WebFlux uses event-loop/reactive scheduling and requires non-blocking work to gain concurrency benefits. Tomcat/Jetty/Netty, servlet executors, HikariCP and HTTP pools need sizing based on measured concurrency, queueing, CPU, and downstream quotas—not arbitrary recipes. A connection pool is a concurrency limit as well as a reuse mechanism.

RestClient/WebClient client pools, DNS, TLS, JSON/Jackson, validation, AOP proxies and Spring Security filters contribute work; measure before bypassing framework features. Cache only with invalidation/freshness rules. Graceful shutdown must drain in-flight work within deadlines. Container CPU/memory limits, throttling and JVM awareness affect all apparent tuning.

**Example 8 — slow startup:** record startup phases/timestamps and readiness separately; compare classpath, bean initialization, condition report, external connection attempts, and class loading. Test one candidate at a time (e.g. expensive initializer or scan scope) and compare cold starts over repeated identical runs. Lazy init is a trade-off, not proof of a faster ready service.

**Example 9 — slow REST endpoint:** use trace spans/timers for request queue, controller, DB, remote HTTP, and serialization. If most time is in one dependency, inspect its own saturation/plan before optimizing Java mapping code. Compare representative p50/p95/p99 and error rate after a targeted change.

**Example 10 — HikariCP exhaustion:** observe active/idle/pending connections, acquisition timeouts, transaction duration, DB max connections and query latency. Pending requests plus all connections active can mean leak, long transactions, or pool undersizing; increasing `maximumPoolSize` can overwhelm the DB. Correlate leak detection/thread dumps and size against database capacity and measured concurrency.

## H. Database performance from the application boundary

Capture slow SQL and bind shapes, query plans, rows examined/returned, database waits, connection acquisition, transaction time, lock waits, round trips, payload sizes, and replica lag. N+1 ORM access appears as many similar queries per request; joins/fetching/batching can reduce round trips but may multiply rows or memory. Batch writes where the driver/transaction semantics support it. Avoid unnecessary columns and chatty service-to-database calls.

Offset pagination can become expensive as skipped rows grow; keyset pagination can use a stable indexed ordering key but changes navigation semantics. Pool saturation can reflect slow queries or long transactions rather than too few connections. Query/result caching has invalidation/staleness and memory costs; database buffer cache is not application result cache. Partition pruning, selectivity, index choice and query optimization are database-specific; consult Database Expert for deeper internals and validate actual plans.

**Example 11 — identify N+1:** count SQL spans per request and group normalized statements by fingerprint; one query for parents plus one child query per parent is evidence of N+1. Compare a bounded fetch/batch strategy with row counts, memory, plan, round trips, and p99; do not fix by globally eager-loading every relationship.

**Example 12 — offset vs keyset:** compare `ORDER BY created_at DESC OFFSET 500000 LIMIT 50` with a seek predicate on `(created_at, id)` from the last row, backed by an appropriate composite index. Use actual plan and latency at realistic depth; maintain stable ties and account for concurrent inserts/deletes.

## I. Caching and data access performance

Local caches avoid network round trips but are per-process, consume heap, and can diverge across instances. Distributed Redis caches share data but add network latency, serialization, availability and hot-key risks. Patterns include cache-aside (load on miss), read-through (cache owns loading), write-through (write cache and store synchronously), write-behind (deferred persistence with durability risk), and refresh-ahead. Select based on consistency and failure requirements.

Measure hit ratio and **miss penalty**, not hit ratio alone. Cache stampedes/thundering herd occur when many requests refill an expired/missing key simultaneously; coalescing, jittered TTL, bounded refresh, or stale-while-revalidate may help. Hot keys can saturate a node. Invalidation is the hard part: define ownership, TTL, update/delete propagation, negative-cache semantics, and staleness tolerance. Serialization, network and cache lookup overhead can make a cache slower than the source for small/low-reuse data. Size caches against memory/eviction policy and observe GC/fragmentation. Multi-level caches add invalidation ordering.

**Example 13 — Redis miss diagnosis:** compare request-level cache hit/miss, Redis command latency, network RTT, serialization time, payload size, evictions, memory and DB fallback latency. A high miss rate can be due to short TTL, key cardinality, invalidation, or traffic skew; do not just increase TTL without checking freshness requirements.

**Example 14 — cache stampede mitigation:** for a hot key, use per-key single-flight refresh or a bounded lock/refresh task plus TTL jitter; allow stale data only within an explicit freshness budget. Measure concurrent origin loads and p99. Avoid a global lock that serializes unrelated keys or an unbounded refresh queue.

## J. Network and API performance

Network cost includes DNS, TCP setup, TLS handshake, connection reuse, RTT, congestion/loss, payload transfer, server queueing, and serialization. HTTP/1.1 commonly uses persistent connections but can face per-connection request constraints; HTTP/2 multiplexes streams over TCP but TCP loss can affect streams; HTTP/3 uses QUIC over UDP with different connection/multiplexing behavior. Actual performance depends on clients, proxies, TLS, network and workload; protocol version alone does not guarantee speed.

Reuse bounded connection pools/keep-alive, avoid repeated DNS/TLS setup, set deadlines/timeouts, and control retries to prevent amplification. Compression saves bandwidth at CPU cost and can hurt small/already-compressed payloads. Batching reduces round trips but increases latency/payload and failure granularity. Pagination and streaming bound payload/memory but require cancellation and backpressure. GraphQL can reduce over-fetching but introduces resolver N+1/fan-out and query-complexity risks. Gateways/load balancers add hops, queues, TLS and limits. Track socket/file-descriptor exhaustion, connection churn, and per-hop latency.

**Example 15 — service-to-service latency:** trace DNS/connect/TLS/first-byte/body timing across client and server; compare warm pooled vs new connections and payload bytes. If RTT dominates, batching or locality may help; if server queue dominates, network tuning will not fix it. Retain the same region, protocol, and connection lifecycle in before/after tests.

## K. Reactive and asynchronous performance

Reactive programming can reduce thread-per-wait overhead for high concurrent non-blocking I/O; it adds operator/signal/context and queue costs and does not inherently increase CPU throughput. Event-loop utilization and tail latency suffer when blocking calls run there. Scheduler switches, excessive concurrency, buffering, and unbounded queues can increase context switching and memory. Backpressure, bounded queues, cancellation and timeouts must propagate to dependencies where supported.

Compare imperative/platform or virtual-thread workloads with Reactor under equivalent application semantics, resource limits and load. `CompletableFuture` also has scheduling/executor and composition costs. Virtual threads simplify blocking workflows but do not provide reactive demand or remove downstream capacity limits. Use Reactive Programming Expert for detailed operator/WebFlux semantics and test the complete stack.

**Example 16 — blocking call in reactive path:** capture a thread dump/JFR and look for JDBC, `block()`, file I/O or synchronous HTTP stacks on Reactor Netty event-loop threads. Correlate event-loop busy time and unrelated request p99. Replace with a non-blocking client/driver or isolate unavoidable blocking work on a bounded scheduler; validate queue, pool, cancellation, and end-to-end latency.

## L. Distributed systems and microservices performance

End-to-end latency includes every hop and queue. Fan-out/fan-in exposes a request to the slow tail of dependencies; retries amplify load and can create cascading failure. Timeouts should fit an overall deadline; bulkheads isolate scarce resources, circuit breakers limit repeated calls, and load balancing affects locality and imbalance. Local CPU wins can add serialization, larger payloads, database load or downstream contention.

Kafka throughput depends on partitions, producer batching/compression/acks, broker/network/disk, consumer processing time, offset behavior, and rebalances. More partitions can improve parallelism but increase broker/client overhead and do not parallelize one partition's ordered work. Monitor consumer lag and processing time; large batches trade throughput for memory/latency/retry granularity. Hot partitions/keys remain bottlenecks. Use traces, metrics and logs together; cardinality, sampling and clock alignment matter.

**Example 17 — Kafka consumer lag:** compare latest and committed offsets per partition over time, record processing throughput/error/retry duration, rebalance frequency, and downstream DB waits. If one partition lags while others are current, inspect key skew/partition assignment; adding consumers beyond partition count will not help. Validate any key/partition change against ordering and migration requirements.

**Example 18 — batch tuning experiment:** vary a bounded producer/consumer batch size and compression while keeping message mix, partitions, acks, hardware and concurrency fixed. Compare throughput, p99, CPU, network, broker disk, memory and retry impact. Larger batches are not a free throughput gain.

## M. Profiling and diagnostic tools

Use low-overhead metrics/traces to locate the boundary, then a targeted profiler to explain it. Capture tool version, sampling/recording settings, duration, process/container identity, clock window and load. Profiles explain where work is observed; they do not prove a change improved SLOs.

| Tool | Evidence and when to use | Common mistake |
|---|---|---|
| JFR | JVM events, allocations, locks, GC, CPU samples, I/O; short targeted recording or continuous low-overhead profile as appropriate | Treating sampled CPU as exact wall time or ignoring recording settings |
| JMC | Analyze JFR recordings, threads, allocations, GC and methods | Reading one event without workload/time correlation |
| async-profiler | CPU, allocation, lock, wall-clock and supported native profiles | Confusing CPU profile with wall-clock wait; overhead/mode varies |
| VisualVM, JProfiler, YourKit | Interactive heap/thread/CPU analysis; attach where safe | Assuming attach is harmless or representative in production |
| `jcmd` | JVM diagnostics, JFR, GC/class/native info, heap dump commands supported by JDK | Using commands/options from a different JDK |
| `jstack` | Thread stack snapshot/lock ownership | Inferring a persistent deadlock from one snapshot |
| `jmap` | Heap/native-map diagnostics depending on JVM/version | Generating a large dump without storage/pause/sensitive-data plan |
| `jstat` | Selected GC/classloader counters on supported JVMs | Treating legacy counters as complete diagnostics |
| GC logs | Collection phases, pauses, heap transitions and causes | Comparing formats/flags across JDKs as if identical |
| Native Memory Tracking | JVM native allocation categories when enabled | Assuming it accounts for every library/kernel allocation |
| `top`/`htop`, `pidstat` | Process/thread CPU, memory, scheduling over time | Trusting one interval or host CPU while container throttled |
| `vmstat`, `iostat` | Run queue, paging, device utilization/latency | Attributing all I/O wait to the Java process without correlation |
| `perf` | Linux CPU cycles/call stacks/hardware counters where permitted | Ignoring symbols, permissions, kernel/container scope and overhead |
| cgroup/Kubernetes metrics | CPU quota/throttling, memory current/limit, OOM events | Looking only at pod requests or host totals |
| Micrometer, Prometheus, Grafana | Application/resource time series and dashboards | High-cardinality labels, histogram misconfiguration, averages-only |
| OpenTelemetry tracing | Per-hop latency and dependency breakdown | Unsampled/missing spans or using traces as a substitute for load metrics |
| Logs | Correlated errors, slow operations, startup/failover events | Logging every request/signal or high-cardinality/sensitive payloads |

Practical Linux investigation is time-correlated: inspect process/thread CPU and RSS (`pidstat`, `top -H`), run queue/swap (`vmstat`), device latency (`iostat`), cgroups CPU throttling/memory/OOM, open files/sockets, and JFR/thread dumps. Command syntax and permissions depend on OS/image. Kubernetes requests/limits and CPU quota can cause throttling even when host CPU appears available. Use Prometheus/Grafana/metrics for trends; tracing to locate hops; profiles/dumps to identify work/retention. Avoid collecting heap dumps or profiles with sensitive data into unprotected storage.

**Example 19 — high CPU with JFR:** capture a bounded JFR during representative load and inspect CPU samples, hot methods, allocation, GC and lock events in JMC. If samples show JSON mapping, verify payload/throughput share before optimizing; if GC dominates, inspect allocation/live set. Compare after the smallest change under equal load.

**Example 20 — allocation profiling:** use JFR allocation events or async-profiler allocation mode to identify classes/call sites and bytes per operation. Confirm with request volume and GC metrics; high allocation in a rarely called code path may not matter. Test allocation reduction without changing semantics and compare CPU/latency/GC.

**Example 21 — heap dump:** after verifying heap headroom, disk capacity, pause tolerance and data handling controls, capture with the target JVM's supported `jcmd` heap-dump command. Use dominator/retained-size analysis to locate a growing object graph and references keeping it alive. A large object alone is not a leak; compare dumps/time or retention paths.

**Example 22 — leak vs churn:** repeat heap occupancy measurements after full/old collection only when safe/appropriate, inspect live-set trend and allocation profile, and compare equivalent workload windows. Rising retained live set suggests retention; stable live set with high allocation suggests churn. Forced GC changes behavior and is not a production diagnostic shortcut.

**Example 23 — G1 vs ZGC experiment:** choose a target JDK that supports both configured collectors, then compare same heap limits, data, request profile and CPU budget. Measure pause p99/max, throughput, CPU, allocation capacity, RSS and tail latency. ZGC's latency goals may trade CPU/memory; G1 may fit a throughput/footprint target. No collector is universally superior.

**Example 24 — startup vs container limit:** record process start/readiness and first-request latency; inspect heap max, cgroup memory, native RSS, CPU quota/throttling, class loading and context initialization. A container OOM kill without Java OOME requires container/cgroup evidence, not heap tuning alone.

## N. Benchmarking and performance testing

**Microbenchmarks** isolate small code/hot methods; **macrobenchmarks** exercise application/system behavior under realistic data, dependencies and concurrency. JMH manages forks, warm-up and measurement iterations, state scopes, result collection and common JVM pitfalls. Avoid naive `System.nanoTime` loops: dead-code elimination, constant folding, hoisting, tiered compilation, GC, CPU frequency, shared state and insufficient warm-up can invalidate results.

Use `@State` scopes to define shared/thread-local state, `@Setup` to prepare outside measured work where appropriate, multiple forks to capture process/JIT variance, warm-up and measurement iterations, and return/consume results to prevent dead-code elimination. Avoid constant inputs that permit constant folding when production values vary. Keep benchmark state realistic and isolate environmental noise. Report distributions/variance and include JVM/JMH versions and flags. GC during a benchmark may be representative or a confounder; measure and explain it rather than silently excluding.

For application-level load, use controlled load/stress/soak/spike/scalability tests, realistic data and open/closed arrival models. Testing Expert owns broader testing strategy/tooling; this skill focuses measurement validity and performance interpretation.

**Example 25 — JMH benchmark shape:**

```java
@State(Scope.Thread)
@BenchmarkMode(Mode.AverageTime)
@OutputTimeUnit(TimeUnit.MICROSECONDS)
public class LookupBenchmark {
    private Map<String, Account> accounts;

    @Setup
    public void setup() {
        accounts = loadRepresentativeAccounts();
    }

    @Benchmark
    public Account lookup() {
        return accounts.get("account-42");
    }
}
```

A fixed key may become unrealistically hot and optimized; choose a representative varying key distribution and benchmark state. Run via JMH harness with forks/warm-up/measurement, not an IDE timing loop. Validate the result against application profiling before making a system-level claim.

**Example 26 — performance regression gate:** pin workload profile, data seed/size, runtime/container resources, warm-up, duration and metric definitions. Compare p95/p99, throughput, errors, CPU, allocation/GC and dependency saturation against baseline with noise bands. Fail only on sustained, statistically meaningful regression; retain artifacts and investigate before changing thresholds.

## O. Production performance troubleshooting

For every incident, define symptoms, metrics, tools, steps, possible causes, safe remediation, and validation; do not confuse a common cause with a proven one.

| Symptom | Evidence and investigation | Candidate remediation / validation |
|---|---|---|
| High CPU | CPU by process/thread, JFR/async profile, GC, throttling, request rate | Target measured hot work; repeat same workload and compare CPU/throughput/p99 |
| High memory / rising heap | Heap/live-set, allocation, dump dominators, RSS/native, cgroup/OOM | Fix retention/churn or size only with evidence; verify heap and process headroom |
| Frequent/long GC | GC logs, allocation/promotion, pauses, concurrent CPU, live set | Reduce measured cause or compare collectors; validate pause and throughput together |
| Thread contention/starvation | Thread dumps over time, JFR locks/parks, pool queue/rejection | Reduce critical section/blocking, bound work or isolate pools; validate queue and tail latency |
| Slow API / high p99 | Trace spans, endpoint histogram, queue, downstream/DB waits, payload | Fix dominant boundary; compare same request mix, p99/errors/resources |
| Low throughput | Offered/completed rate, CPU/I/O saturation, concurrency, queue growth | Remove actual capacity limit; verify sustained throughput and overload behavior |
| Hikari pool exhaustion | Active/pending/idle, acquisition timeout, transaction/query time, DB limit | Fix leaks/slow transactions or resize within DB capacity; validate DB saturation |
| Kafka lag | Lag by partition, input/output rate, processing time, errors/rebalances | Fix skew/processing/downstream or bounded batch; confirm ordering and lag recovery |
| Network saturation/latency | RTT, retransmits, bytes, connection churn, DNS/TLS, socket counts | Reuse/batch/compress/localize where measured; recheck CPU and p99 |
| Container throttling | cgroup CPU throttled time, quota, run queue, pod metrics | Adjust limits/capacity or workload; compare throttling and service SLO |
| Slow startup | startup phases, class loading, bean initialization, dependency waits | Remove measured initialization work or alter readiness deliberately; test cold and first-use latency |
| Post-deployment regression | Compare version/config/runtime, rollout cohorts, workload, traces and profiles | Roll back or target change with canary; preserve evidence and validate recovery |

**Example 27 — high p99:** align request histograms with traces, thread queues, DB acquisition/query latency, GC pauses and CPU throttling. Determine if slow requests share a dependency or queue. Do not optimize the median path if p99 is dominated by a downstream timeout; validate the tail and error budget after change.

**Example 28 — pool exhaustion:** inspect pending acquisitions and transaction duration alongside DB active sessions and waits. If the pool is occupied by slow queries, increasing pool size may increase DB contention. Test a targeted query/transaction fix or a bounded pool adjustment in load test and monitor DB utilization.

**Example 29 — thread pool starvation:** collect repeated thread dumps and queue/active/rejected task metrics. Look for workers blocked while awaiting work scheduled to the same executor, unbounded queues, or blocking calls in CPU pools. Isolate blocking dependencies or remove nested dependency; validate queue age, throughput and shutdown.

**Example 30 — deployment regression:** compare rollout cohorts under equivalent traffic, JVM flags, image, limits and downstream state. Inspect changed endpoints/dependencies, startup, GC and profiles. Roll back when impact exceeds policy; do not label a suspected code path the root cause until isolated.

## P. Capacity planning and scalability

Estimate from measured per-request resource demand and workload mix. If a service receives \(R\) requests/s and average CPU time is \(C\) CPU-seconds/request, ideal CPU demand is approximately \(R \times C\) cores before overhead/headroom; validate with effective quota and profiles. Concurrent in-flight requests can be approximated via Little's Law, but use tail latency/arrival bursts for capacity risk. Include retries, background jobs, database connections, queueing, GC, failover, and traffic skew.

Plan for peak traffic and growth projections with safe headroom, not 100% sustained utilization. CPU sizing is insufficient if DB connections, memory, network, file descriptors, broker partitions, storage IOPS, or per-tenant hot keys saturate first. Autoscaling has startup delay, metric lag, cost and downstream amplification; scaling out application pods can overwhelm a fixed database. Evaluate cost/performance and degraded/failure modes.

**Example 31 — backend service estimate (hypothetical method, no measured result):** assume a target 2,000 requests/s and a measured CPU demand of 2 ms/request from a representative profile. First-order CPU is \(2{,}000 \times 0.002 = 4\) core-seconds per second, or about 4 fully utilized cores before runtime overhead, burst headroom and failure capacity. Validate with load tests and actual CPU quota; also size DB calls, connection concurrency, memory, and p99.

**Example 32 — database and Kafka capacity:** estimate DB operations/request × offered request rate plus background/retry traffic; compare to measured sustainable query/connection capacity. For Kafka estimate bytes/s, records/s, partitions, producer batching, consumer processing time, and replication factor. These calculations are hypotheses until validated under representative payload sizes, skew, durability and failure.

## Q. Performance engineering decision framework

For every optimization proposal ask:

- What measurable user/system problem and SLO are we solving?
- What is the baseline, workload, environment, and sample window?
- Which metric demonstrates the problem: CPU, memory, I/O, database, network, lock, queue, latency, throughput, error, or cost?
- Where is the bottleneck boundary and what evidence supports it?
- Is the explanation a verified finding, strong hypothesis, or possible cause?
- What is the smallest reversible targeted change?
- What correctness, reliability, security, maintainability, cost, or downstream property could regress?
- How will the same workload be measured before/after, including tail latency and resource use?
- How will production behavior be canaried and rolled back?
- What uncertainty remains and what evidence is still needed?

Do not claim improvement based on an unverified profile, anecdotal observation, isolated microbenchmark, or changed configuration alone. Report the workload, method, baseline and result, variability, trade-offs, and confidence. If evidence is unavailable, state that and offer a measurement plan rather than an invented answer.

## Boundaries with other skills

- **Java Expert** owns Java language/JVM, collections, concurrency and GC fundamentals. This skill owns measurement and optimization of those areas.
- **Spring Boot Expert** owns Spring architecture/lifecycle/data integration. This skill owns performance diagnosis and tuning of those components.
- **Reactive Programming Expert** owns Reactor, Reactive Streams and WebFlux semantics. This skill owns reactive workload performance and diagnosis.
- **Database Expert** owns database internals, SQL, indexes, plans and database architecture. This skill owns end-to-end database performance diagnosis and application-level optimization; consult Database Expert for engine-specific internals.
- **Testing Expert** owns test strategy, Testcontainers, and load/performance test framework coverage. This skill owns measurement validity, profiling, benchmarking methodology, capacity analysis and performance optimization.
- **Software Engineering Principles** owns general design principles. Apply them to performance decisions without duplicating them.

Use multiple skills when a task crosses boundaries. Preserve correctness and reliability; a lower benchmark number is not valuable if the system violates its contract.
