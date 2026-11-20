---
name: java-expert
description: Provide senior-level, practical guidance for Core Java, collections, concurrency, JVM internals, garbage collection, I/O, and performance. Use when implementing, reviewing, debugging, or optimizing Java-specific code.
---

# Java Expert

Use this skill for Java language, runtime, concurrency, and performance work. Explain not only which API to use, but also its contract, relevant implementation behavior, trade-offs, failure modes, and how to verify claims.

## Version and evidence policy

No Java application or Java build configuration is present in this repository, so it does not define a target Java version. In a consuming project, inspect the build toolchain and release settings, CI configuration, and runtime deployment before recommending syntax or APIs. Use that project's configured version as authoritative; do not infer it from the installed JDK or from this skill.

Examples use Java 17 as an explicitly stated syntax baseline unless annotated otherwise; this is not an assumption about a consuming project's target. Check every example against the project's configured release and adapt it when that project targets an older JDK. Records became a final language feature in Java 16; sealed classes/interfaces became final in Java 17. Virtual threads became final in Java 21. Structured concurrency has had version-dependent preview/incubator APIs; check the target JDK's official API and JEP status before using it. Mark preview APIs explicitly and do not recommend enabling preview features without a project requirement.

Distinguish:

- **Java contract:** behavior guaranteed by the Java language specification or Java SE API.
- **Implementation detail:** behavior of a particular JVM or library implementation, often OpenJDK/HotSpot. State the implementation and version when material, and never turn it into a cross-JVM guarantee.
- **Measurement:** performance evidence from the target application and environment. Do not present complexity estimates, folklore, or a microbenchmark as proof of end-to-end performance.

Prefer the official Java API documentation and specification for contract claims. Inspect implementation source or JEPs only when implementation details matter. Align recommendations with the project's configured runtime, architecture, and conventions.

## A. Java language fundamentals

### Object-oriented design and type choices

Classes define state and behavior; objects have identity and lifecycle. Interfaces define capabilities/contracts, while abstract classes can share state or implementation under a genuine subtype relationship. Encapsulation protects invariants; abstraction exposes only the contract callers need; polymorphism lets callers work through that contract.

Use composition for independently varying behavior and reuse. Use inheritance only when every subtype can honor the base contract and the hierarchy represents a stable “is-a” relationship. A class should not extend a type solely to reuse a helper. See the repository's `software-engineering-principles` skill for the authoritative general design guidance; this skill focuses on Java-specific mechanics.

Primitive values (`int`, `long`, `boolean`, and others) are not objects and cannot be `null`; reference variables can be `null` and refer to objects or arrays. Wrapper types (`Integer`, `Long`, etc.) are reference types. Autoboxing/unboxing is compiler-supplied conversion, not a change to the runtime type:

```java
Integer count = 10;       // boxes an int
int next = count + 1;     // unboxes; throws NullPointerException if count is null
```

Use primitives for primitive-valued computation when nullability is not needed. Use wrappers for generic type arguments, nullable values where genuinely meaningful, and APIs that require objects. Watch for accidental boxing in hot loops, identity comparisons on wrappers, and unboxing nullable database/API values.

### Strings and value semantics

`String` is immutable. Repeated `+` in a loop can create avoidable intermediate strings; use `StringBuilder` for iterative assembly. Compilers commonly lower concatenation expressions efficiently, but that does not make loop concatenation equivalent to one builder in all cases. `StringBuffer` synchronizes its operations; prefer `StringBuilder` for thread-confined construction. Synchronizing a builder externally is usually not a useful design.

```java
StringBuilder message = new StringBuilder("Items: ");
for (int i = 0; i < items.size(); i++) {
    if (i > 0) message.append(", ");
    message.append(items.get(i));
}
String result = message.toString();
```

Implement `equals` and `hashCode` consistently for value equality, particularly for map keys and set members. Equal objects must have equal hash codes; unequal objects may collide. Do not mutate equality-relevant key state while it is stored in a hash-based collection. `toString` is for useful diagnostics, not a stable serialization format, and should not expose secrets.

Object identity (`a == b` for references) asks whether two references designate the same object. Object equality (`a.equals(b)`) asks whether the values are equivalent under the type's contract. Use `Objects.equals(a, b)` for null-safe equality. Arrays need `Arrays.equals`/`deepEquals`; their default `equals` is identity-based.

Records provide concise, shallowly immutable data carriers with generated accessors and value-based `equals`, `hashCode`, and `toString`. A record's component reference is final, but a referenced mutable object is not automatically immutable. Make defensive copies of mutable collections at the boundary:

```java
import java.util.List;

record SearchResult(List<String> items) {
    SearchResult {
        items = List.copyOf(items);
    }
}
```

Enums model a closed set of named constants and can safely carry behavior or fields. Do not persist `ordinal()` as an external identifier; declaration order can change. Prefer an explicit stable code when an external representation is required.

Sealed classes and interfaces restrict which types may extend or implement them. They suit a deliberately closed domain of alternatives, especially with exhaustive pattern handling where supported by the target release. They are not a replacement for an open extension contract.

Nested static classes are not tied to an enclosing instance. A non-static inner class retains an enclosing instance and may therefore keep that outer object reachable; use one only when it needs that relationship. Local and anonymous classes are useful for small scoped implementations, but named types or lambdas are clearer when behavior is substantial.

### Generics, annotations, reflection, and modules

Generics provide compile-time type safety. Due to type erasure, most parameterized type arguments are not retained as distinct runtime classes (`List<String>` and `List<Integer>` erase to the same raw class). Consequently, `new T()`, `T.class`, and `instanceof List<String>` are not generally legal. Avoid raw types and unchecked casts; isolate unavoidable unchecked operations at a narrow, validated boundary.

Use wildcards to express variance at API boundaries: **PECS** — a producer of `T` can be `? extends T`; a consumer of `T` can be `? super T`. Keep invariant concrete generic types for ordinary stored values.

```java
static <T> void copyAll(List<? extends T> source, List<? super T> target) {
    target.addAll(source);
}
```

Bounded type parameters (`<T extends Comparable<? super T>>`) express required capabilities. Avoid overly clever generic signatures whose complexity exceeds the value of their guarantees.

Annotations are metadata interpreted by compilers, tools, or runtime frameworks. Their retention (`SOURCE`, `CLASS`, `RUNTIME`) determines where metadata is available. Reflection can inspect or invoke runtime elements, but it couples code to names, access rules, module boundaries, and runtime behavior; prefer ordinary typed APIs unless dynamic discovery is a real requirement. Do not assume reflective access to non-public members works across named modules.

Java Platform Module System (JPMS) modules declare dependencies with `requires`, exported API packages with `exports`, and optionally deep-reflection access with `opens`. Modules can improve encapsulation for applications with meaningful boundaries, but adding `module-info.java` to a conventional project has migration, testing, and framework implications. Do not modularize solely for appearance.

## B. Collections Framework

Choose a collection from the required ordering, lookup, concurrency, mutation, and iteration semantics—not from habit. Big-O describes asymptotic operation counts, not allocation, memory locality, contention, or actual latency.

| Type | Typical implementation and cost | Use when / cautions |
|---|---|---|
| `ArrayList` | Resizable array; indexed get/set O(1), append amortized O(1), middle insertion/removal O(n) due to shifts | Default list for traversal and indexed access; resizing copies the backing array |
| `LinkedList` | Doubly linked nodes; add/remove at a known end or iterator position O(1), search/index O(n) | Rarely beats array-backed collections; node allocations and pointer chasing hurt locality |
| `HashMap` | Hash table; expected get/put/remove O(1) with well-distributed hashes, worst case can degrade | General-purpose key/value lookup; no ordering guarantee; not thread-safe |
| `LinkedHashMap` | Hash table plus linked encounter order; expected lookup O(1), additional per-entry links | Predictable insertion order or access-order cache behavior; eviction policy still needs careful bounds |
| `TreeMap` | Red-black tree in common JDK implementations; get/put/remove O(log n) | Sorted keys, range queries, navigation; comparator must be consistent with intended equality |
| `HashSet` | Hash-based set, implemented using a map in common JDKs; expected contains/add/remove O(1) | Unordered uniqueness; correct stable `equals`/`hashCode` required |
| `TreeSet` | Sorted-set view backed by a tree in common JDKs; operations O(log n) | Ordered uniqueness and range operations; ordering defines duplicate equivalence |
| `ConcurrentHashMap` | Concurrent hash table; scalable per-key operations, not a global lock | Shared concurrent lookup/update; null keys/values are not permitted; iterators are weakly consistent |
| `PriorityQueue` | Binary heap; peek O(1), offer/poll O(log n), contains/remove arbitrary element O(n) | Repeatedly retrieve the least (or greatest via comparator) element; iteration is not sorted |
| `ArrayDeque` | Resizable circular array; amortized O(1) operations at both ends | Usually preferred over `Stack` or `LinkedList` for a single-threaded stack/queue; rejects null |
| `CopyOnWriteArrayList` | Mutations copy the backing array, reads/iterators use a snapshot | Small, read-mostly listener/configuration lists; expensive writes and snapshot memory |
| `BlockingQueue` implementations | Queue plus blocking handoff/capacity semantics | Producer-consumer coordination; choose boundedness and ordering deliberately |

### Hashing, capacity, and collision behavior

The API contract does not promise a particular `HashMap` representation, capacity policy, treeification threshold, or worst-case complexity. In common OpenJDK implementations, a hash is spread before selecting a bucket; a power-of-two table uses high hash bits in combination with the table mask. Colliding keys share a bucket. The table resizes when size exceeds capacity times load factor; resizing redistributes entries and can create a latency and memory spike.

OpenJDK implementations treeify sufficiently large bins only when the table is also large enough; exact thresholds are implementation details and can change. Tree bins help mitigate some collision-heavy workloads but do not excuse poor or attacker-controlled hash behavior. Keep `equals`/`hashCode` stable, choose a realistic initial capacity when bulk size is known, and avoid enormous preallocation for speculative counts.

```java
Map<String, Integer> counts = new HashMap<>();
for (String word : words) {
    counts.merge(word, 1, Integer::sum);
}
```

A high load factor saves table space but increases collisions; a lower one trades memory for expected lookup behavior. Tune only with representative measurements. Hash table operation costs are expected/amortized, not strict constant-time guarantees.

### Ordering, iteration, and comparators

`HashMap` and `HashSet` do not promise iteration order. `LinkedHashMap`/`LinkedHashSet` preserve defined encounter order; `TreeMap`/`TreeSet` use natural ordering or a supplied comparator. A comparator should be transitive and stable; when used in a sorted set/map, `compare(a, b) == 0` determines key/element equivalence and should generally agree with `equals`.

```java
Comparator<String> byLengthThenText =
        Comparator.comparingInt(String::length).thenComparing(Comparator.naturalOrder());
```

Most general-purpose collection iterators are **fail-fast** on a best-effort basis: structural modification outside the iterator may trigger `ConcurrentModificationException`. This is a bug detector, not a synchronization mechanism or a correctness guarantee under races. Use the iterator's own `remove` where supported, a concurrent collection for concurrent access, or external synchronization with a documented protocol.

### Concurrent and blocking collections

`ConcurrentHashMap` supports concurrent operations without making compound read-modify-write sequences automatically atomic. Use methods such as `putIfAbsent`, `compute`, or `merge` when their documented per-key atomicity matches the need; keep mapping functions short and avoid recursive updates to the same map. Iterators do not throw fail-fast exceptions and may reflect some concurrent updates without being a point-in-time snapshot.

`CopyOnWriteArrayList` is appropriate when reads greatly outnumber writes and snapshot iteration is useful. Every write copies the array, so it is a poor choice for frequent mutation or large lists.

`BlockingQueue` enables producer-consumer handoff. `ArrayBlockingQueue` is bounded and array-backed; `LinkedBlockingQueue` can be bounded or effectively unbounded depending on construction; `PriorityBlockingQueue` is unbounded and does not provide backpressure; `SynchronousQueue` has no storage and directly hands off elements. Prefer bounded queues when overload must be contained. Define what happens when full: block, reject, shed, or persist work. Do not let an unbounded queue conceal a throughput mismatch.

## C. Concurrency and multithreading

Processes have separate address spaces; threads in one process share heap state and have their own execution stacks. Platform threads are scheduled by the OS/runtime and have comparatively substantial per-thread resource costs. Virtual threads (final since Java 21) are lightweight Java threads designed for high-concurrency, mostly blocking workloads; they do not make CPU-bound work faster and do not remove downstream capacity limits.

Thread states exposed by `Thread.State` are diagnostic states, not a complete operating-system scheduling model. Context switches and scheduling are runtime/OS concerns; do not infer application throughput from thread count alone.

### Data races and the Java Memory Model

A race occurs when concurrent access to shared mutable state is not correctly coordinated and at least one access writes. Thread safety requires a defined protocol for visibility, atomicity, and ordering. The Java Memory Model (JMM) defines legal observations and **happens-before** relations; it does not guarantee that unsynchronized code sees updates promptly.

Important happens-before edges include monitor unlock before a later lock of the same monitor, a volatile write before a subsequent read of that field, and actions before `Thread.start()` becoming visible to the started thread. Successful completion of a thread happens-before another thread returns from `join()`. Final-field semantics provide special initialization guarantees when construction is correct and `this` does not escape; they do not replace safe publication of the reference or synchronization for later mutation.

`volatile` provides visibility and ordering for a field, but does not make compound operations such as `count++` atomic:

```java
final class StopSignal {
    private volatile boolean stopped;

    void requestStop() {
        stopped = true;
    }

    boolean isStopped() {
        return stopped;
    }
}
```

Use volatile for independent state flags or single-value publication when the invariant is simple. Use locks or atomics when an invariant spans multiple operations or fields.

### Monitors, locks, atomics

`synchronized` acquires an object's intrinsic monitor, provides mutual exclusion and happens-before visibility, and is reentrant. Keep critical sections small; do not call unknown/blocking external code while holding a lock. Synchronize on private lock objects rather than public objects, strings, or boxed values.

Atomic classes use compare-and-set (CAS) operations and memory-ordering guarantees. They are useful for independent counters, references, and simple state transitions. Retrying CAS loops must be side-effect-safe. `LongAdder` can improve high-contention statistics by spreading updates across cells, but `sum()` is not an atomic snapshot; do not use it when a linearizable exact total is required.

```java
import java.util.concurrent.atomic.AtomicInteger;

final class RequestCounter {
    private final AtomicInteger count = new AtomicInteger();

    int recordRequest() {
        return count.incrementAndGet();
    }
}
```

`ReentrantLock` supports explicit lock/unlock, timed or interruptible acquisition, optional fairness, and `Condition`s. Always unlock in `finally`; prefer `synchronized` when those capabilities are not needed.

```java
lock.lock();
try {
    updateInvariant();
} finally {
    lock.unlock();
}
```

`ReadWriteLock` can help when reads are frequent, writes are rare, and read sections are long enough to amortize coordination; it may add overhead or starve writers depending on policy. `StampedLock` supports optimistic reads but is non-reentrant and has more complex usage; validate an optimistic read before relying on its values. Avoid either until contention measurements justify the added complexity.

### Deadlock and liveness

- **Deadlock:** participants wait cyclically for locks/resources.
- **Livelock:** participants keep reacting but make no useful progress.
- **Starvation:** a participant is indefinitely denied required resources or scheduling.

Use a global lock ordering, minimize nested locks, bound waits, handle interruption, and avoid invoking callbacks while holding locks. Fair locks may reduce starvation but can lower throughput; fairness is not a universal cure.

### Executors, futures, and parallel work

Use `ExecutorService` to own task execution and lifecycle. Select a bounded queue and explicit rejection/backpressure policy for service workloads. Fixed thread pools commonly use unbounded queues, which can accumulate work under overload. Size CPU-bound pools based on measurement and available processors; size blocking workloads based on concurrency limits and downstream capacity rather than a single formula.

```java
import java.util.concurrent.*;

ExecutorService executor = Executors.newFixedThreadPool(4);
try {
    Future<Integer> result = executor.submit(() -> calculate());
    int value = result.get();
} finally {
    executor.shutdown();
    try {
        if (!executor.awaitTermination(5, TimeUnit.SECONDS)) {
            executor.shutdownNow();
        }
    } catch (InterruptedException e) {
        executor.shutdownNow();
        Thread.currentThread().interrupt();
    }
}
```

The pool above is illustrative, not a universal sizing or queueing recommendation. In production, define task timeout, cancellation, rejection, metrics, and shutdown behavior. Preserve interrupt status when catching `InterruptedException`.

`CompletableFuture` composes asynchronous stages. Async methods without an explicit executor generally use the common `ForkJoinPool`; blocking work there can starve unrelated tasks. Pass an appropriate executor for blocking I/O, handle exceptional completion, and avoid creating async stages that add no concurrency or clarity:

```java
CompletableFuture<Result> result =
        CompletableFuture.supplyAsync(this::fetchRemoteData, ioExecutor)
                .thenApply(this::transform)
                .exceptionally(this::recover);
```

`ForkJoinPool` uses work stealing and is suited to decomposable CPU work. Do not block its workers on long I/O unless using a supported managed-blocking strategy. Parallel streams also commonly use shared fork/join infrastructure; use them only for sufficiently large, independent, CPU-bound work with safe side effects and measured benefit. Preserve encounter order only when required.

Virtual threads are useful for large numbers of concurrent blocking tasks when libraries cooperate with interruption and cancellation:

```java
// Java 21+
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<Response> response = executor.submit(this::callBlockingService);
    consume(response.get());
}
```

Do not pool virtual threads merely to cap their count. Bound scarce resources separately (connections, permits, request quotas); a semaphore or bounded downstream client may be appropriate. Virtual threads are not faster for CPU work. Blocking/pinning behavior and runtime optimizations can vary by JDK release and library; check the target JDK documentation and profile before drawing conclusions.

Structured concurrency can make task lifetimes, cancellation, and failure aggregation explicit for related subtasks. Its API has been preview/incubator and version-dependent; verify the exact target JDK status, required flags, and compatibility before use. Do not introduce preview APIs into a project without explicit acceptance.

## D. JVM internals

The JVM specification defines the abstract machine, bytecode, verification, and runtime areas. A concrete JVM such as HotSpot supplies its class loaders, object layout, JIT tiers, and collectors; those details are not automatically portable guarantees.

### Loading, linking, initialization

Class loading locates bytecode and creates a runtime `Class`. Built-in loader relationships commonly include bootstrap, platform, and application loaders; custom loaders are used by containers, plugins, and application servers. Parent delegation is the conventional model but can be overridden. Class identity is the binary name **and defining class loader**, which explains many `ClassCastException` and class-unloading problems.

Linking consists of verification, preparation, and resolution (resolution may be lazy). Initialization executes static field initializers and static blocks under the class-initialization rules, typically on first active use. Avoid expensive or failure-prone static initialization that makes startup and error handling difficult.

### Runtime areas and object memory

The specification describes per-thread program counters and JVM stacks, a shared heap, a method area, and native method stacks. “Metaspace” is a HotSpot implementation detail for class metadata storage; it is not the specification's required name or representation for the method area. The heap stores objects and arrays conceptually; a Java stack frame holds method state and references but does not imply every referenced object resides on that thread's stack.

Object headers, alignment, compressed references, field layout, and array headers depend on JVM, architecture, flags, and release. Avoid fixed “bytes per object” claims without measuring the exact runtime. Allocation on a thread-local allocation buffer can be cheap, but allocation is not free: it creates initialization, memory bandwidth, and eventual reclamation work.

### Interpretation, JIT, and escape analysis

The JVM executes bytecode using interpretation and may compile hot code to native instructions. HotSpot commonly uses tiered compilation and multiple compiler tiers; other JVMs can differ. The JIT uses runtime profiling and may deoptimize if assumptions change. A cold benchmark and a warmed-up service can behave very differently.

Escape analysis may prove an object does not escape a method/thread and enable optimizations such as scalar replacement or lock elimination. These are implementation optimizations, not guarantees that an object is stack-allocated. Do not contort readable code based on assumed escape-analysis outcomes.

## E. Garbage collection and memory management

Garbage collectors reclaim objects that are no longer reachable from GC roots (such as live thread stacks, static references, and JVM/internal references). Garbage collection does not prevent logical memory leaks: an object retained by an unintended reference remains reachable.

“Minor,” “major,” and “full” collection terminology and exact scope vary by collector and JVM. Stop-the-world pauses occur for some GC work; concurrent collectors reduce some pause work but still have safepoints and other pauses. Collector choice is a latency/throughput/footprint trade-off, not a universal ranking.

| Collector | General characteristics | Consider when / caveats |
|---|---|---|
| Parallel GC | Throughput-oriented, stop-the-world collection | Throughput is the priority and pause targets permit it; verify runtime defaults |
| G1 | Region-based, generational, aims for pause-time goals while reclaiming incrementally | Balanced general-purpose server workloads; goals are not hard real-time guarantees |
| ZGC | Low-pause, mostly concurrent collection in supported configurations | Large heaps or strict pause objectives; check JDK/platform support and CPU/memory trade-offs |
| Shenandoah | Concurrent evacuation/compaction with low-pause goals | Available on supported builds/platforms; assess support, throughput, and footprint in the target environment |

G1, ZGC, and Shenandoah capabilities and defaults change between JDK releases and vendors. Consult the target runtime's documentation and actual startup flags. Do not assume a collector is available or enabled.

Common retention/leak sources include static maps, unbounded caches, listener registrations never removed, `ThreadLocal` values on long-lived pool threads, retained class loaders, queues with unconsumed work, and accidental object graphs held by closures. Excessive allocation can come from temporary objects in hot loops, repeated parsing/conversion, boxing, large buffers, or over-copying; reduce it only after profiling identifies a meaningful cost.

### GC investigation and tuning

1. Establish symptoms and service-level targets: pause distribution, allocation rate, live set, throughput, latency, and container/JVM memory limits.
2. Capture GC logs using flags documented for the target JDK (for modern HotSpot, commonly `-Xlog:gc*`); flags and output formats vary.
3. Use Java Flight Recorder (JFR), `jcmd`, supported heap histograms/dumps, and a profiler to correlate allocation, pauses, and retention. Treat heap dumps as sensitive data.
4. Distinguish a naturally high allocation rate from a retained live-set leak. Compare post-GC live set over time and inspect retaining paths.
5. Change one relevant setting at a time; compare under representative load and identical runtime/heap/container conditions.

Do not start by increasing heap or changing collectors blindly. Heap limits, container memory, native memory, direct buffers, thread stacks, and metaspace all contribute to process memory. Record exact JDK build, flags, workload, and measurements.

## F. Streams and functional programming

Lambdas implement functional interfaces; method references are concise lambda forms when they improve readability. Streams describe pipelines: intermediate operations are lazy, and a terminal operation initiates traversal. Stateless operations such as `map` are easier to parallelize than stateful operations such as `sorted` or `distinct`, which may require buffering or coordination.

```java
List<String> names = users.stream()
        .filter(User::active)
        .map(User::name)
        .sorted()
        .toList(); // unmodifiable result since Java 16
```

`Stream.toList()` returns an unmodifiable list; use `Collectors.toCollection(ArrayList::new)` when a mutable result is required. `Collectors.toList()` does not promise a particular concrete type or mutability contract. Verify the target JDK before using newer terminal operations.

Use `Optional` primarily to represent a possibly absent return value, not as a universal replacement for nullable fields, parameters, or every conditional. Avoid `Optional.get()` without a presence check; prefer `map`, `flatMap`, `orElseGet`, or explicit branching. Note that `orElse` evaluates its argument eagerly.

Collectors should express aggregation without shared mutable side effects. Parallel streams require independent, associative operations and may cost more than they save due to splitting, merging, ordering, and scheduling. Avoid parallelizing I/O or small collections by default. A loop is often clearer when it has early exits, complex state transitions, checked exception handling, or performance characteristics that need direct control. Benchmark representative workloads before choosing based on speed.

## G. Exception handling

`Throwable` branches into `Error` and `Exception`; application code normally should not catch `Error`. Checked exceptions require declaration or handling; unchecked exceptions (`RuntimeException`) can propagate without declaration. Choose checked exceptions for recoverable conditions callers are expected to handle when that fits the existing API; use unchecked exceptions for violated preconditions or programming errors. Do not convert every failure to a generic runtime exception.

Create domain-specific exceptions when callers need to distinguish meaningful failure conditions. Preserve causes when adding context. Catch an exception only when the current layer can recover, translate to a contract it owns, or add useful context. Avoid log-and-rethrow duplication and swallowed failures.

Try-with-resources closes `AutoCloseable` resources in reverse initialization order, including when the body fails:

```java
try (var reader = Files.newBufferedReader(path, StandardCharsets.UTF_8)) {
    return reader.lines().toList();
}
```

If both the body and close fail, the close failure is recorded as a suppressed exception on the primary exception. Inspect `getSuppressed()` when diagnosing cleanup failures. Preserve thread interruption: when catching `InterruptedException` and unable to propagate it, restore the interrupt flag with `Thread.currentThread().interrupt()`.

## H. Java I/O and NIO

`InputStream`/`OutputStream` handle bytes; `Reader`/`Writer` handle characters and encoding. Specify a charset explicitly at text boundaries, usually UTF-8 where the protocol/project requires it. Buffering reduces small system calls but adds memory; use buffered streams/readers for repeated small operations where the underlying API is not already buffered.

Use `Path` and `Files` for filesystem operations and try-with-resources for owned handles. Validate path boundaries when handling untrusted paths; string concatenation is not a safe path policy. For large files, stream data rather than loading it all into memory.

NIO channels transfer data to/from buffers. A `ByteBuffer` has position, limit, and capacity; `flip()` prepares written bytes for reading, and `clear()` prepares for another write (it does not zero memory). `Selector` multiplexes readiness across non-blocking selectable channels and requires careful state management; do not choose it when blocking I/O is simpler or virtual threads better fit the target runtime.

Blocking I/O occupies a platform thread while waiting; non-blocking I/O uses readiness/completion mechanisms but increases state-machine complexity. Virtual threads can make blocking-style code practical for high-concurrency I/O on supported JDKs, but downstream pools and file/socket behavior still impose limits. Select based on workload, runtime, and measured operational complexity.

## I. Java performance and optimization

Treat performance as a measured property of a workload and environment. Separate CPU-bound from I/O-bound latency; identify whether the bottleneck is CPU, allocation/GC, lock contention, I/O, queueing, or a dependency. Optimize the dominant cause and preserve correctness.

### Benchmarking and profiling

Use JMH for JVM microbenchmarks requiring warmup, forks, controlled measurement, and protection from common dead-code/constant-folding mistakes. JMH is an external benchmark dependency and should not be added to an application merely to justify an unmeasured optimization. Benchmark representative inputs and compare equivalent semantics on the target JDK and hardware. Microbenchmarks do not predict end-to-end service performance.

Use JFR and supported profilers to inspect CPU, allocation, locks, GC, and I/O in realistic runs. Common diagnostic tools include `jcmd`, `jstack`, and `jfr`; availability and command options vary by JDK/vendor. Capture baseline and post-change profiles. Avoid diagnosing from a single noisy sample.

### Common performance pitfalls

- Boxing/unboxing in hot numeric paths or generic collections where primitive-specialized alternatives are justified.
- Repeated string concatenation in loops; use a builder when measurement/code structure warrants it.
- Choosing linked collections for assumed O(1) insertion while ignoring search, allocation, and cache locality.
- Oversized eager data structures, unbounded queues/caches, or unnecessary defensive copies of large values.
- Holding locks across blocking calls; over-synchronization or a contended global lock.
- Excessive thread creation, pool starvation, blocking the common fork/join pool, or treating virtual threads as a resource limit.
- Parallel streams on small, ordered, stateful, or I/O workloads.
- Repeated regex compilation, parsing, serialization, or database/network round trips in a hot path.
- Premature caching that increases memory retention, invalidation complexity, or stale data.

Do not prescribe manual object pooling for ordinary short-lived objects without evidence: modern JVM allocation and GC are optimized, and pools can add synchronization and retain memory. Do not recommend `System.gc()`, finalizers, or deprecated mechanisms as routine tuning strategies. Prefer `AutoCloseable` for deterministic resource release; cleaner-based cleanup is a fallback, not a substitute for ownership.

## Practical problem-solving checklist

For Java implementation, review, debugging, or performance work:

1. Identify the exact target JDK, compiler release, JVM/vendor, deployment limits, and relevant libraries. If unavailable, state what is unknown and keep recommendations version-neutral or version-labeled.
2. Reproduce the behavior or establish a representative workload. Inspect contracts and existing code before changing it.
3. Select APIs based on semantics first, then compare complexity, memory, concurrency, and maintainability.
4. Separate specification guarantees from implementation observations. Cite the applicable JDK/JEP or state the implementation/version when a claim depends on it.
5. For concurrency, identify shared mutable state, ownership, synchronization, visibility, cancellation, interruption, and shutdown behavior.
6. For performance, capture a baseline and use an appropriate profiler/benchmark before and after the smallest relevant change.
7. Verify compatibility, tests, and operational behavior. Do not claim a speedup or safety property that was not measured or proven.
