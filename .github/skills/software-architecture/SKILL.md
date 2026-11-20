---
name: software-architecture
description: Design, evaluate, document, and evolve production software architectures for Java and distributed systems. Use for system design, architectural reviews, quality attributes, service and data boundaries, distributed/event-driven systems, deployment, modernization, and architecture trade-offs.
---

# Software Architecture Expert — Senior Java / Principal Engineer

Architecture is the set of explicit, reasoned decisions that satisfy business and technical requirements while managing complexity, constraints, risk, and long-term change. Start with requirements, not technologies. Prefer the simplest architecture that meets them; explain alternatives, trade-offs, assumptions, and operational consequences. Do not equate popularity, novelty, or distribution with quality.

## Evidence, version, and scope policy

Inspect the requirements, existing code and module boundaries, build/runtime configuration, deployment/IaC, data flows, operational practices and team constraints before making project-specific recommendations. This repository has no application, build descriptors, deployment manifests or infrastructure configuration establishing Java/Spring/cloud versions or capabilities. Examples are illustrative; confirm API/provider capabilities and version-sensitive behavior in the target system.

Separate **confirmed facts**, **assumptions**, **open questions**, **recommendations**, and **risks**. Do not invent requirements or infrastructure. Distinguish an architecture proposal from an implemented or validated architecture; do not claim deployment, scale, availability, cost or performance without evidence.

## A. Software architecture fundamentals

Architecture concerns decisions with broad impact or costly change: system boundaries, responsibilities, dependencies, data ownership, runtime interactions, deployment topology, security, and quality attributes. Design elaborates how components fulfill those decisions; implementation realizes design in code. The boundary is contextual: a choice may be architectural in a regulated system and local design in a small library.

Identify architectural drivers before selecting a style:

1. Clarify business outcomes, workflows, users, domain rules, and failure cost.
2. Elicit functional requirements and measurable non-functional requirements (NFRs).
3. Identify constraints: technical (existing systems, supported platforms, contracts and data residency) and business (team skills/ownership, timeline, budget, compliance and operating model), plus dependencies and operational capabilities.
4. Rank drivers by impact and likelihood of change. Separate hard constraints from preferences and assumptions.
5. Translate the highest-risk drivers into scenarios and use them to evaluate alternatives.

Good architecture makes **coupling** and **cohesion** deliberate: related policy/state belongs together; volatile or independently governed concerns meet at explicit boundaries. Modularity, separation of concerns and abstractions are means to control change, not goals to maximize. Dependency direction should preserve ownership of policy and limit cycles. Dependencies include not just code libraries but data schemas, deployment order, runtime calls, team coordination and shared operational systems.

Architectural complexity is the essential complexity required by the domain plus accidental complexity from unnecessary layers, distributed coordination or unclear ownership. Technical debt is a conscious or accidental future cost; track its impact, owner and repayment trigger rather than treating every compromise as equally harmful. Prefer reversible decisions while learning is high; invest in harder-to-reverse choices only with stronger evidence. Architecture evolves through incremental boundaries and measurable **fitness functions** (automated or reviewed constraints on modularity, dependency rules, performance, security, or operability).

**Example 1 — identify drivers before choosing tools:** a reservation system needs auditable inventory, 300 normal and 3,000 burst requests/second, p95 under 250 ms for reads, no overselling, and recovery within a stated window. These drive concurrency control, capacity, availability and recovery design; they do not by themselves prove that Kafka, microservices or a particular cloud is needed.

**Example 2 — architecture fitness function:** enforce that domain modules cannot import web or persistence packages and that module dependencies remain acyclic. Run the rule in CI and document justified exceptions. This guards a chosen boundary; it does not prove that the boundary is the right one.

## B. Quality attributes and non-functional requirements

A quality attribute is a property of the system under stated conditions. Define a **quality attribute scenario** with stimulus/source, environment, response and measurable response measure. Replace “fast,” “highly available,” or “scalable” with workload, percentile, time window, target, failure assumptions and measurement method.

Examples:

- **Traffic/performance:** with 300 requests/s steady and 3,000 requests/s for two minutes, 95% of eligible reads complete under 250 ms and 99% under 800 ms, with error rate below a stated threshold.
- **Availability/reliability:** during a zone loss, eligible checkout requests remain available at a stated target; define exclusions and observation window.
- **Recoverability:** after regional failure, service restores within **RTO** (maximum acceptable recovery duration) of 30 minutes and loses no more than **RPO** (maximum acceptable data loss interval) of 5 minutes, if those targets are business-approved.
- **Consistency/durability:** after an order is acknowledged, it remains durable and reads through its owner return the committed state; a search projection may lag by at most a defined interval.
- **Failure scenario:** when a payment provider times out for 10 seconds, checkout stops waiting at a bounded deadline, avoids duplicate charges, records an actionable failure and recovers without a retry storm.

Treat numbers above as examples, not defaults. Validate achievable targets and cost with representative workload, dependency and failure testing.

Quality attributes include scalability (handle increased load), elasticity (adjust capacity dynamically), availability (serve requests when needed), reliability (perform correctly over time), resilience/fault tolerance (continue or recover under faults), performance (latency/throughput/resource use), maintainability/modifiability/extensibility, testability, security/privacy, interoperability/portability, observability, deployability, recoverability, consistency/durability and cost efficiency.

Attributes conflict: strong consistency across regions can increase latency/availability coupling; redundancy improves availability but costs more; caching reduces load but complicates freshness; encryption/security controls may affect latency and operations; abstraction can improve change isolation while obscuring behavior. Make trade-offs explicit against business value and measurable scenarios rather than maximizing every attribute.

**Example 3 — measurable latency scenario:** replace “search must be fast” with “for 500 concurrent sessions and the expected 1,000 requests/s peak, p95 search latency is under 300 ms and p99 under 900 ms for a stated index/data size.” Include error rate and measurement percentile/window; then test a candidate design under representative data.

**Example 4 — availability, RTO and RPO:** an order service target might require monthly eligible-request availability of 99.95%, RTO under 30 minutes and RPO under 5 minutes. Define what counts as eligible, how restore is measured, and whether acknowledged writes meet the RPO during regional loss; do not equate replica count with recoverability.

**Example 5 — consistency trade-off:** a product catalog can tolerate a search index that lags the source by 60 seconds, while stock reservation must reject overselling. Keep the reservation invariant with an authoritative conditional write; asynchronously update search. The split is justified by different consistency needs, not by choosing eventual consistency everywhere.

## C. Architectural styles and patterns

Patterns are trade-off tools, not recipes. Compare operational load, dependency direction, data consistency, deployment, team ownership, testing and failure behavior before adopting one.

| Style/pattern | Core idea and dependencies | Advantages | Costs, operations, use / avoid |
|---|---|---|---|
| Layered / N-tier | Organize presentation, application, domain and infrastructure; tiers may deploy separately | Familiar, approachable separation | Layer leakage and pass-through layers; good for conventional applications, avoid arbitrary layers or assuming tiers are independently scalable |
| Hexagonal / Ports and Adapters | Domain/application core defines ports; technology adapters depend inward | Testable policy, replaceable I/O | More concepts/wiring; useful with meaningful external boundaries, avoid interfaces for every class |
| Clean / Onion | Dependencies point toward stable domain/application policy; infrastructure outermost | Domain rules less coupled to frameworks | Can become ceremony or misplaced abstractions; use where domain complexity justifies, avoid for simple CRUD |
| Modular monolith | One deployable with explicit modules, APIs and ownership | Simple deployment/transactions with enforceable boundaries | Shared runtime/release; modules can erode without fitness rules; strong default for many products |
| Microservices / SOA | Independently owned/deployed services communicate through contracts; SOA often emphasizes enterprise integration/reusable services | Independent deployment/scaling and fault/ownership boundaries when real | Network, data, platform and coordination complexity; use for proven autonomy needs, avoid premature decomposition |
| Event-driven | Producers emit events; consumers react asynchronously | Decoupling in time, fan-out and load leveling | Eventual consistency, schema/replay/operations complexity; use for async workflows, avoid when immediate synchronous result is essential |
| Pipe and Filter | Independent transformations connected by streams | Composable data processing | Backpressure/error/replay handling; useful for ETL/stream pipelines, not every request flow |
| Client-Server | Clients request services from servers | Clear request/response responsibility | Server availability and network dependence; common interactive systems |
| Peer-to-Peer | Peers share responsibilities without one central server | Decentralization and potential resilience | Discovery, consistency, trust and operations are harder; use only when decentralization is a driver |
| Serverless | Provider-managed execution/platform scales from events or requests | Reduced server operations, elastic usage | Cold starts, limits, vendor coupling, observability and local testing; good for suitable bursty/event workloads, avoid when runtime/control requirements conflict |
| Space-Based | Distribute state/processing across nodes to reduce centralized bottlenecks | High throughput for selected workloads | State partitioning, replication/consistency complexity; use for measured bottlenecks, not as a speculative default |
| CQRS | Separate command model from one or more read models | Tailored reads and independent scaling | Synchronization and duplicate models; use when read/write needs differ materially |
| Event Sourcing | Store domain events as the authoritative history and derive state | Audit/history and replay capability | Schema evolution, projections, privacy/deletion and operational burden; use when event history is a core requirement, not merely for audit logs |
| DDD | Model domain language, boundaries and invariants | Aligns design to business capabilities | Requires domain collaboration; avoid tactical ceremony in simple domains |
| Reactive architecture | Message-driven, resilient and elastic system qualities; reactive APIs may support non-blocking demand | Responsiveness under suitable workloads | Does not follow from using Reactor; requires bounded queues, backpressure and failure design |
| Plugin architecture | Stable extension points load optional implementations | Extensible products/platforms | Versioning, isolation, security and lifecycle complexity; use when third-party or independently developed extensions are real |

Layered and N-tier differ: layers are logical responsibility groupings; tiers are physical/deployment boundaries. Hexagonal, Clean and Onion share inward dependency intent but differ in vocabulary and emphasis; do not force all three. SOA and microservices both distribute capabilities; service size, ownership, deployment autonomy and governance vary. Event notification says “something happened”; event-carried state transfer includes data and changes coupling/privacy; event sourcing makes events the source of truth. CQRS does not require event sourcing.

**Example 6 — layered architecture:** a Spring API controller validates transport shape and invokes an application service; the service enforces use-case policy; a repository adapter persists domain state. This is useful when each boundary protects a real responsibility; avoid controller/service/repository wrappers that only forward calls.

**Example 7 — hexagonal architecture:** define `PaymentAuthorizer` as an application port, implement a provider adapter outside the domain, and inject it at composition time. The core can be tested without provider access. Do not add a port for a deterministic in-memory helper with no boundary or variation.

**Example 8 — Clean Architecture dependency direction:** domain policy owns a `ReservationRepository` interface; an adapter implements it using PostgreSQL. The dependency points from adapter to policy, not from domain to JPA. Keep abstractions aligned with stable policy and avoid duplicating framework types into needless wrappers.

**Example 9 — modular monolith structure:** modules `catalog`, `orders`, and `inventory` expose narrow application APIs and own their persistence tables; code checks forbid cross-module entity access. Deploy as one application while boundaries mature; extract only where independent deployment/ownership becomes valuable.

## D. Monolith vs modular monolith vs microservices

A **traditional monolith** is one deployable whose internal boundaries may be weak. A **modular monolith** retains one deployable but enforces module APIs, ownership and data rules. **Microservices** split deployment and usually data ownership, communicating over networks. The latter trades local calls/transactions for latency, partial failures, versioned contracts, distributed consistency and separate operations.

Choose based on team size and domain complexity; need for independent deployment/scaling; availability and isolation requirements; data ownership; operational maturity/infrastructure; release coordination; development speed; testing/debugging cost; and long-term maintenance. A small team or immature operations may gain more from a modular monolith. Microservices are justified by concrete autonomy, scaling, isolation, regulatory or organizational drivers—not fashion. Shared databases and synchronous call chains can erase their benefits.

**Example 10 — monolith vs microservices decision:** a five-person team owns a transactional order and inventory product with one release cadence and moderate traffic. Prefer a modular monolith with explicit inventory/order boundaries first; extract a service only if measured scaling, isolation or team autonomy needs outweigh network, data and operations cost.

**Example 11 — module versus deployment boundary:** isolate reporting in a module and queue-heavy worker first. If reporting later needs independent scaling, separate deployment can reuse its stable contract; do not split solely because modules are different business nouns.

## E. Domain-Driven Design

Strategic DDD discovers **subdomains** and **bounded contexts**. The **core domain** differentiates the business; supporting subdomains enable it; generic subdomains are common capabilities that may be bought/reused. A bounded context is a boundary within which a model and **ubiquitous language** have consistent meaning. Context maps document relationships: **partnership**, **customer-supplier**, **shared kernel**, **conformist**, or **anti-corruption layer (ACL)**. These are collaboration/integration choices, not just code packages.

Tactical DDD models behavior: **entities** have identity; **value objects** are defined by values and should be immutable where practical; **aggregates** define transactional consistency boundaries with an **aggregate root** enforcing invariants. Repositories load/save aggregates; factories construct complex valid objects; domain services express domain operations not naturally owned by an entity/value; application services coordinate use cases, authorization and I/O but should not swallow domain rules. **Domain events** describe meaningful facts within a model; integration events are stable external contracts published after committed state.

Find boundaries by interviewing domain experts, identifying distinct language/rules, ownership, change cadence, data lifecycle and invariants, then mapping dependencies and handoffs. A service boundary should own a capability and its data lifecycle; do not split an aggregate simply because it has many tables.

**Example 12 — bounded contexts:** in commerce, `Ordering` treats a product as a purchased line snapshot, `Catalog` owns descriptions/prices, and `Fulfillment` models warehouse pick/ship status. Map how price changes flow and who owns each language; “Product” need not be the same shared entity in every context.

**Example 13 — aggregate boundary:** an `Order` aggregate enforces that a submitted order has at least one valid line and a legal state transition; inventory is a separate aggregate with its own reservation invariant. Avoid loading and locking an entire customer history into one aggregate.

**Example 14 — domain vs integration event:** `OrderSubmitted` inside the ordering model may contain rich domain references; publish a versioned `OrderPlaced` integration event with only consumer-needed contract fields after commit. This avoids leaking internal model shape and prevents consumers seeing uncommitted state.

## F. Microservices architecture

Decompose by business capability/domain ownership, not technical layers. Each service should own its API, data lifecycle, deployment and on-call responsibility where autonomy is a goal. Prefer database-per-service ownership; sharing a physical database can be an interim choice only with explicit schema/table ownership and no cross-service writes. Use synchronous HTTP/gRPC for immediate request-response needs; use asynchronous messages for temporal decoupling, fan-out, buffering or long-running workflows.

Service discovery, API gateway, Backend for Frontend (BFF), mesh and distributed configuration address specific routing, client tailoring, policy or traffic-management needs; they add dependency and operational layers. They do not replace service authorization, compatibility or resilience. Version APIs/events deliberately, support rolling mixed-version operation, define independent deployment/testing, and keep orchestration ownership explicit.

Anti-patterns: **distributed monolith** with coordinated releases; **shared database** with hidden ownership; chatty calls; excessive decomposition; cyclic dependencies; shared mutable state; synchronous call chains; tight runtime coupling; unclear service/team ownership. A service boundary must match business capability, data ownership, failure semantics and team operation—not merely a class/package boundary.

**Example 15 — service decomposition:** split `Pricing` from `Ordering` only if pricing rules, ownership, release or scale differ enough to justify remote contracts. Define price quote freshness, timeout, fallback and order-time snapshot semantics before moving code.

**Example 16 — API Gateway:** place authentication edge termination, routing and coarse traffic controls at a gateway; keep object-level authorization and business policy in the owning service. Avoid a gateway that becomes a shared business-logic monolith or a single unscalable bottleneck.

**Example 17 — BFF:** mobile clients need a compact view and web clients need a different composition; use separate BFFs to tailor response shape and reduce client fan-out. Keep domain decisions in services and avoid duplicating authorization/business rules between BFFs.

**Example 18 — sync vs async:** use synchronous REST when checkout requires an immediate, bounded answer from a stable dependency. Use an event for post-order analytics or fulfillment initiation when independent processing and buffering matter; define acceptance status, eventual-consistency window and failure/replay path.

## G. Distributed systems architecture

Networks fail partially: timeouts, partitions, latency spikes, DNS/TLS errors and ambiguous outcomes occur even when the caller cannot tell whether a remote side effect committed. Local locks, memory and transactions do not coordinate processes. Define deadlines, retries only for safe/transient failures, exponential backoff with jitter, circuit breakers, bulkheads, rate limits, load shedding and backpressure. Every retry policy needs a total deadline and duplicate-effect strategy.

Delivery is commonly **at-most-once** (may lose, no redelivery) or **at-least-once** (may duplicate). “Exactly once” is scoped to a system/transaction boundary and usually does not guarantee exactly-once external side effects across arbitrary services. Use idempotency keys, durable deduplication and transaction design. Ordering is usually scoped to a partition/key, not global.

Distributed locks and leader election need leases, fencing/epochs and failure semantics; a timeout alone cannot prove an owner is dead. Consensus/quorums trade latency/availability for agreement under defined failure assumptions. **CAP** describes consistency vs availability during a network partition for a distributed data system; **PACELC** highlights latency/consistency trade-offs during normal operation too. Choose required consistency: strong, eventual, causal, or read-your-writes, and specify which operations need it. Split brain, clock synchronization limits, and imperfect failure detectors make wall-clock ordering unsafe; use sequence/version/causal metadata or logical clocks where required.

**Example 19 — timeout and retry budget:** a service has a 900 ms end-to-end deadline; allocate 300 ms to a dependency, one retry only for a safe idempotent request, exponential backoff with jitter, and leave time for response handling. Do not configure three retries at each of four layers, which can multiply load.

**Example 20 — partial failure and circuit breaker:** when a recommendation dependency times out, fail fast after a bounded threshold and return a clearly marked optional omission while core checkout continues. Do not fallback for authorization or payment outcomes where it could violate correctness; monitor open/half-open transitions and test recovery.

**Example 21 — duplicate delivery:** a consumer stores processed event IDs with the business update in one database transaction. A redelivery becomes a no-op. Retention and key scope must cover the replay horizon; external side effects need their own idempotency boundary.

## H. Event-driven architecture and messaging

Distinguish a **command** (requested action) from an **event** (fact that happened); domain events model internal business facts; integration events are versioned external contracts. Event notification carries a reference/notice, while event-carried state transfer includes consumer-relevant data and reduces lookups at the cost of duplication and privacy/schema obligations. Brokers provide buffering/routing/retention, not automatic correctness.

Kafka is typically a partitioned durable log suited to replay, throughput and consumer groups; ordering is per partition, and retention/replay are central design dimensions. RabbitMQ commonly routes messages through exchanges/queues with acknowledgements, flexible routing and queue-level delivery; semantics, persistence and throughput depend on configuration. Choose by replay/log requirements, routing, ordering, scale, latency, team operations and failure recovery—not brand. Define schema evolution/versioning, partition keys, consumer groups, retries, DLQ ownership, message age, retention and replay authorization.

The **transactional outbox** stores business change and publish intent atomically; a relay publishes at least once. **Inbox/idempotent consumer** deduplicates durable processing. **Saga** coordinates multi-service business steps/compensations; choreography couples through event reactions, orchestration centralizes workflow state/decision. Retry topics can isolate delayed retries but require bounded attempts, ordering and poison-message policy. CDC can publish database changes but requires schema and operational governance. Exactly-once broker semantics do not automatically include a database or external provider.

**Example 22 — Kafka partition strategy:** partition order events by `orderId` when per-order ordering is required; this distributes different orders while retaining one key's order. Watch key skew/hot partitions and avoid a high-cardinality metric per order.

**Example 23 — transactional outbox:** in one PostgreSQL transaction update the order and insert `OrderPlaced` into an outbox table; a relay publishes rows and marks delivery. Expect duplicate publish on crash/retry; consumers must be idempotent, and relay lag/retention needs operations.

**Example 24 — inbox and idempotent consumer:** insert `(consumer, eventId)` under a unique constraint and apply the business update in the same transaction. On duplicate key, acknowledge without repeating the effect. Define dedupe retention for delayed replay and handle poison messages separately.

**Example 25 — saga choreography:** order emits `OrderPlaced`; inventory reserves and emits result; payment reacts; failures emit compensating events. Use when steps are few and ownership is clear; monitor stalled workflows and avoid implicit event cycles.

**Example 26 — saga orchestration:** a workflow coordinator records state and commands reserve/pay/ship, with timeouts and compensations. Use for long, complex workflows needing explicit visibility; the orchestrator becomes a durable critical component and must recover/replay safely.

## I. Data architecture

Data boundaries often determine service boundaries. **Database per service** means logical ownership and independent schema evolution; it need not mean a dedicated database server for every small service. Shared databases reduce infrastructure cost but create deployment/schema coupling and accidental cross-owner queries. Polyglot persistence is justified by workload/model needs but increases skills, backup, security and operations burden. Define each data set's lifecycle, retention, archival, deletion, legal hold and restore requirements, including how replicated/projection copies follow those rules.

CQRS separates command and read models; materialized views/projections can optimize reads but introduce lag, rebuild and reconciliation paths. Event sourcing stores events as canonical history, unlike ordinary event-driven integration. Synchronization needs ownership, conflict handling and deletion/retention policy. Partitioning/sharding improve scale for a demonstrated bottleneck but create hot-key, rebalancing and query complexity; replication improves read capacity/recovery with lag and failover semantics. Distributed SQL changes placement/consistency/latency trade-offs, not the need to model them. Plan migrations with compatibility, backfill, validation, dual-read/write window and rollback limits.

**Example 27 — database per service:** Orders owns order state; Catalog publishes product changes; Orders stores a price/name snapshot needed for historical correctness rather than joining Catalog's tables at request time. Define reconciliation for catalog corrections.

**Example 28 — CQRS read model:** write order transitions to the authoritative order store and asynchronously update a customer order-history projection. Display projection freshness and use the authoritative path for decisions requiring current state.

**Example 29 — distributed transaction alternative:** instead of a cross-database ACID transaction between order and inventory services, use reservation plus saga compensation, or consolidate the invariant into one transactional owner. Choose based on whether temporary reservation states are acceptable and how compensation is audited.

## J. API and integration architecture

Select protocol from interaction semantics, client constraints, latency, streaming, schema/tooling, compatibility and observability:

- **REST/HTTP** suits resource-oriented request/response, broad interoperability and OpenAPI contracts.
- **GraphQL** supports client-selected graphs/composition but needs query cost/depth controls, authorization at fields/data boundaries, caching and schema governance.
- **gRPC/Protobuf** suits typed service-to-service contracts and streaming; consider browser/proxy support, tooling and version evolution.
- **WebSockets** provide bidirectional sessions with connection lifecycle/backpressure; **SSE** provides simpler server-to-client streams with reconnect semantics.
- Messaging suits asynchronous delivery and buffering, but not a transparent replacement for immediate response.

Use contract-first OpenAPI/Protobuf where shared consumer expectations warrant it; consumer-driven contracts test actual interactions. Define backward/forward compatibility for field additions, unknown enum values, defaults and required fields. Pagination, idempotency keys, rate/size limits and authentication/authorization boundaries belong in contracts and implementation. Integration adapters and ACLs isolate external systems' concepts and failures.

**Example 30 — API mechanism choice:** a browser dashboard needs live one-way job progress: SSE may be simpler than a bidirectional WebSocket. A low-latency internal typed streaming contract may favor gRPC. A durable order-created signal belongs on messaging; explain reconnect, authorization and delivery semantics for each.

**Example 31 — compatibility:** add an optional response field and ensure old consumers ignore unknown fields; for a Protobuf change, preserve field numbers and do not reuse removed numbers. Validate with schema/consumer contract tests before rollout.

## K. Scalability and high availability

**Scalability** is capacity to handle increased work; **elasticity** is adjusting capacity with demand; **availability** is readiness to serve; **resilience** is maintaining/recovering function after faults. Vertical scaling adds resources to a node; horizontal scaling adds nodes but introduces coordination and state-placement needs. Stateless services ease horizontal scaling; stateful services need explicit partition, replication and recovery plans.

Load balancers/reverse proxies distribute requests but health checks and connection behavior matter. Active-active uses multiple serving sites and requires conflict/data consistency strategy; active-passive simplifies write ownership but has failover/RTO and standby costs. Replicas, read replicas, caches/CDN and queue-based load leveling address different bottlenecks and freshness constraints. Autoscaling needs signals, startup time, capacity quotas and downstream headroom. Capacity planning includes peak/burst, failure-mode capacity, data skew, dependency limits and cost.

Sharding/partitioning need key distribution and operational rebalance plans. Consistent hashing/virtual nodes (virtual shards) can reduce remapping when nodes change but do not prevent hot keys. Multi-region design must specify data residency, consistency, routing, failover fencing, replication lag and disaster drills. Availability zones improve fault-domain separation only when dependencies and deployment are also resilient.

**Example 32 — cache-aside:** read service checks Redis, loads PostgreSQL on miss, and populates with a bounded TTL. Define invalidation/freshness, stampede protection, cache failure behavior and whether stale data is acceptable; never treat cache as the authoritative source without an explicit design.

**Example 33 — consistent hashing and virtual shards:** map a large stable set of virtual partitions to current nodes; moving a node remaps fewer partitions than naive modulo hashing. Track skew and rebalance bandwidth; virtual shards do not remove hot-key load or data migration risk.

**Example 34 — active-active vs active-passive:** choose active-active for independently serving regions only if writes can be partitioned or conflicts reconciled within business rules. Choose active-passive when a single writer simplifies invariants and the RTO allows failover; rehearse fencing and promotion to avoid split brain.

**Example 35 — high availability design:** run stateless API instances across zones, use replicated durable storage, bounded queues and dependency timeouts, and retain capacity for one-zone loss. Test that routing, credentials, DNS, storage and operational responders survive the same failure; replicas alone do not establish an availability target.

## L. Cloud-native and deployment architecture

Cloud-native emphasizes automation, replaceable instances, declarative infrastructure, observable operations and failure-aware scaling; containers are one packaging option, not a requirement. Docker isolates packaging/runtime but does not provide orchestration or security by itself. Kubernetes offers a broad control plane, scheduling, service discovery and ecosystem at operational cost. AWS ECS/Fargate reduces cluster management with AWS integration and task model; EKS provides managed Kubernetes control plane while retaining Kubernetes operations; serverless abstracts more runtime while imposing provider limits/coupling.

Choose Kubernetes when workload/platform requirements justify its capability and the organization can operate its complexity. Choose ECS/Fargate for suitable AWS task workloads where simpler orchestration is valuable. Choose serverless for supported event/request workloads with acceptable limits, startup and execution model. Compare team skills, compliance, networking, state, cost predictability, observability, portability and failure modes.

Rolling, blue-green and canary strategies require backward-compatible schema/API, readiness, capacity, telemetry and rollback. Feature flags separate deployment from exposure but need owner/expiry and safe default. Manage service discovery, health checks, graceful shutdown, environment-specific configuration, secrets, IaC, resource requests/limits and autoscaling explicitly.

**Example 36 — Kubernetes deployment architecture:** deploy stateless Spring replicas across failure domains, use startup/readiness/liveness probes with distinct semantics, request/limit CPU and memory, externalize config/secrets, and drain work on shutdown. Add database connection limits and autoscaling headroom; verify the platform and policies actually support these settings.

**Example 37 — ECS/Fargate vs Kubernetes:** a small AWS-only team running a few stateless APIs may choose ECS/Fargate for simpler task operations; choose EKS when Kubernetes APIs/ecosystem, portability or platform standardization provide concrete value and there is capacity to run the control-plane integration, upgrades and policies. Compare full labor and networking/observability costs, not just compute price.

**Example 38 — blue-green deployment:** run old and new compatible versions concurrently, shift traffic after health/SLI checks, and retain old capacity until data and contract compatibility permit rollback. Database changes must support overlap; routing back cannot undo irreversible writes.

## M. Security architecture

Design security boundaries alongside system boundaries: classify data, identify actors/trust zones, authenticate every relevant principal, authorize actions/resources explicitly, and apply least privilege. Zero Trust rejects implicit trust based on network location. Defense in depth includes identity, network segmentation, workload permissions, safe interfaces, data encryption, auditability and recovery. Threat modeling informs architecture and failure behavior.

Choose identity architecture (OAuth2/OIDC, JWT or opaque tokens, mTLS/workload identity) based on clients, revocation, key ownership, trust relationships and operations. A JWT is not automatically safer; validate issuer/audience/lifetime and avoid overbroad claims. Plan secret provisioning/rotation, at-rest/in-transit encryption, key custody, audit trails, data residency/privacy and supply-chain provenance. Use Security Expert for concrete vulnerability and control implementation; this skill focuses on placement, trust and ownership decisions.

**Example 39 — trust boundaries:** an API gateway authenticates external clients, but each service independently authorizes access to its owned resources and authenticates service-to-service calls. Network reachability is not authorization; validate identity propagation and service audience at every boundary.

## N. Observability and operational architecture

Architecture must make critical workflows, dependencies, ownership and failure states observable from the beginning. Define required SLIs/SLOs, metrics, structured logs, trace context, health/readiness, deployment annotations, service maps, alert ownership, runbooks and incident paths for each critical capability. Plan how traces/metrics/logs flow through instrumentation such as OpenTelemetry to suitable backends (for example, Prometheus/Grafana), while treating those as options rather than mandatory infrastructure. Instrument async boundaries and data freshness. Do not let telemetry design leak secrets/PII or create unbounded cardinality. Use Observability for implementation, signal semantics and diagnosis.

Operational readiness includes on-call ownership, backups/restore, capacity, dependency limits, incident response, upgrade/patch process and cost. Telemetry backends and collectors are dependencies with their own availability, retention and data-governance decisions.

**Example 40 — observability as an architectural requirement:** for an order workflow spanning API, Kafka, inventory and payment, require correlation/trace propagation, order-state transition events, processing-age metrics, dependency timeouts and a runbook before launch. Observability does not imply putting order IDs in metric labels or logging payment payloads.

## O. Resilience and reliability patterns

Patterns solve distinct failure modes; combine them only with explicit semantics:

| Pattern | Problem solved | Failure modes/trade-offs |
|---|---|---|
| Timeout/deadline | Bound waiting and resource occupancy | Too short creates false failures; too long ties capacity; propagate an end-to-end budget |
| Retry/backoff/jitter | Recover transient faults | Duplicate effects and load amplification; retry only safe operations, bound attempts/deadline |
| Circuit breaker | Stop calls to persistently failing dependency | False opening, slow recovery; fallback may be semantically unsafe |
| Bulkhead | Limit one workload/dependency's resource impact | Partitioned capacity can be underused; isolate pools and bound queues |
| Rate limiter/load shedding | Protect capacity under overload | Rejection harms callers; define priority/fairness and clear signals |
| Backpressure/queue load leveling | Match producer to consumer capacity | Queues add latency/storage and can grow without limits; define overflow and age bounds |
| Fallback/graceful degradation/fail fast | Preserve essential behavior or stop unsafe work | Stale/incomplete output or hidden failure; identify essential versus optional results |
| Cache-aside/write-through/write-behind | Reduce read/write load or decouple writes | Staleness, consistency, write loss/recovery; choose authoritative store and invalidation policy |
| DLQ/retry topic | Isolate poison/transient messages | Replay can duplicate/execute stale commands; ownership, retention and controlled replay required |
| Outbox/inbox/idempotent consumer | Bridge DB/message boundary and deduplicate | Relay/consumer lag, storage growth, external effects remain separate |
| Saga | Coordinate multi-service long-lived transaction | Compensation is not rollback; partial states and operator recovery are required |
| Leader election/distributed lock | Coordinate singleton work/ownership | Lease expiry, split brain and stale owner; use fencing and explicit failure semantics |
| Health-based routing | Avoid known-unhealthy instances | Bad probes can flap/remove capacity; distinguish readiness/liveness and dependency impact |

**Example 41 — queue-based load leveling:** accept a durable job and return an operation ID, then process at bounded concurrency. Define queue-age SLO, expiry, retry/DLQ and admission limits; an unbounded queue only converts overload into delayed failure.

**Example 42 — write-through vs write-behind:** write-through updates cache and source synchronously for simpler read-after-write semantics at added latency; write-behind acknowledges before persistence and risks data loss/reordering unless backed by durable queue and recovery. Choose from durability/freshness requirements, not cache throughput alone.

## P. Architecture documentation and decision records

Use documentation to answer a decision or operate/change a system. C4 context diagrams show users/external systems and scope; container diagrams show deployable/runtime responsibilities; component diagrams add internal structure; code diagrams/UML are useful only at the needed detail. Sequence diagrams show interaction/failure order; deployment diagrams show topology/fault domains; data-flow diagrams expose trust/data movement. Keep diagrams linked to owners and update triggers.

An ADR records a consequential decision and rationale, not every implementation detail. Mark proposed/accepted/superseded status, alternatives and consequences; link code/config and revisit triggers. Architecture runway is the minimal enabling capability for near-term planned change, not speculative infrastructure. Fitness functions make important constraints observable. Keep documentation proportionate, versioned with the system where practical, and reviewed when boundaries/contracts change.

**Example 43 — C4 documentation:** create a context view for actors and external services, a container view for API, worker, broker and data stores, and a deployment view for regions/zones and telemetry/security boundaries. Add a sequence diagram for order placement including timeout/retry/compensation; omit class diagrams unless a code-level design question requires them.

**Example 44 — ADR template:**

```markdown
# ADR-004: Use an outbox for order events

- Status: Accepted
- Context: Order persistence and event publication must not diverge on process failure.
- Decision: Store publish intent in the order database transaction and relay it at least once.
- Alternatives considered: Dual write; distributed transaction; synchronous broker publish.
- Consequences: Consumers deduplicate; relay lag and outbox retention are operated.
- Risks: Backlog or duplicate delivery; monitor lag and test replay.
- Follow-up actions: Define event schema, retention, alert owner and replay runbook.
```

Keep ADRs concise; record the rejected alternative's reason and conditions that would trigger reconsideration.

## Q. Architecture evaluation and trade-off analysis

Use a systematic evaluation:

1. Restate business goals, scope, actors and success measures.
2. Rank measurable quality scenarios and identify hard constraints.
3. Document facts, assumptions, unknowns, failure domains and capacity bounds.
4. Generate a small set of viable alternatives, including simplest/current architecture.
5. Compare each against scenarios: behavior, boundaries, data consistency, security, availability, performance, operations, testability, cost, skills and migration.
6. Identify risks, mitigations, reversibility, lock-in and decision owner.
7. Prototype or measure the most uncertain/high-impact assumption.
8. Record decision/rationale and define validation/fitness functions and revisit triggers.

Technology selection includes build-vs-buy, integration, lifecycle, licensing/support, upgrade path, skill availability, TCO (compute, storage, network, licenses, labor, incident and migration cost), and exit path. Architecture evaluation is not a popularity contest; no single score should conceal critical risks.

**Example 45 — architecture trade-off analysis:** for a report workload, compare (a) synchronous query on the transactional database, (b) a read replica, and (c) an asynchronously refreshed projection. Score each against freshness, peak load isolation, complexity, failure behavior and cost. Choose only after the required freshness and measured DB headroom are known.

**Example 46 — build vs buy / lock-in:** a managed workflow service may reduce operations but constrain runtime, portability and data location. Compare service limits, failure/debugging model, migration/export path, labor and compliance. Adopt only if the total benefit outweighs exit and coupling risk.

## R. Legacy modernization and architecture evolution

Modernize incrementally when feasible: map behavior/data/contracts, establish tests/telemetry, reduce risk at a seam, and preserve rollback. **Strangler Fig** routes selected capabilities to a new implementation while the legacy system remains; **Branch by Abstraction** introduces a stable interface and switches implementations gradually; an **ACL** translates legacy concepts. Service extraction requires independent data ownership, migration/reconciliation, contract compatibility and operational ownership—not just moving code.

Database modernization may use expand-and-contract schema changes, backfill/validation, dual-read/write only with reconciliation rules, parallel run/shadow comparison, and controlled cutover. Plan idempotent migration, rollback limits, data synchronization, privacy/retention, and ownership at each stage. A rewrite loses undocumented behavior and compounds delivery/integration risk; rewrite only when incremental change is infeasible and evidence justifies the cost.

**Example 47 — Strangler migration:** route a bounded “invoice PDF” capability through a facade to the legacy system, then gradually to a new worker while preserving the same external contract. Compare outputs, add telemetry, and retain a tested rollback route; avoid dual writes without a reconciliation plan.

**Example 48 — branch by abstraction:** introduce an internal `TaxCalculator` boundary, run legacy/new implementations against shadow inputs, compare results, then switch behind a controlled flag. Remove the old path only after correctness, observability and rollback criteria pass.

## S. Architecture review and design workflow

For architecture design/review, follow this workflow:

1. Understand the business problem, actors, workflows and outcome.
2. Identify functional requirements and invariants.
3. Identify non-functional requirements as measurable quality scenarios.
4. Record constraints and assumptions, labeling unknowns explicitly.
5. Identify and rank architectural drivers.
6. Define system, trust, data and operational boundaries.
7. Define responsibilities, data and team ownership.
8. Select a suitable architectural style, including the simplest viable option.
9. Define components, contracts, dependencies and interaction flows.
10. Define data ownership, consistency, durability and migration.
11. Define failure handling, retry/idempotency and resilience.
12. Define security identities, trust boundaries and threat-model needs.
13. Define capacity, scaling and availability strategy against scenarios.
14. Define deployment, release, rollback and recovery architecture.
15. Define observability, SLOs, incident ownership and operational readiness.
16. Evaluate credible alternatives.
17. Document material trade-offs and decision reversibility.
18. Identify risks, mitigations and open questions.
19. Define incremental migration/rollout and validation strategy.
20. Validate each decision against the requirements; state what evidence/prototype is still needed.

Every design/review should distinguish **confirmed facts**, **assumptions**, **open questions**, **recommendations**, and **risks**. Do not fill missing infrastructure, traffic, compliance, team, or availability requirements with invented facts.

## Skill boundaries

- **Software Engineering Principles** owns general engineering principles and coding practices; this skill owns system-level boundaries and architecture decisions.
- **Java Expert** owns Java language, JVM and concurrency internals; use it for implementation/runtime specifics.
- **Spring Boot Expert** owns Spring framework and application-level implementation.
- **Reactive Programming Expert** owns Reactor and reactive execution semantics.
- **Database Expert** owns database internals, indexing and query optimization; this skill owns system-wide data ownership/consistency decisions.
- **Testing Expert** owns testing strategy and implementation.
- **Performance Engineering** owns profiling and performance optimization; architecture sets measurable performance requirements and options.
- **Security Expert** owns application security controls and vulnerability analysis; this skill defines trust boundaries and security architecture.
- **Code Review** owns systematic change review; architecture review evaluates system-level decisions and trade-offs.
- **Observability** owns telemetry implementation and production diagnostics; this skill makes observability requirements architectural.

Reference related skills rather than copying their detailed guidance. Apply multiple skills when a design spans implementation, data, security, performance, testing or operations.
