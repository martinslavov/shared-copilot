---
name: observability
description: Design and operate production observability for Java and Spring services: metrics, structured logs, distributed traces, OpenTelemetry, Micrometer, Prometheus, dashboards, SLOs, alerting, telemetry security/cost, and evidence-based incident diagnosis.
---

# Observability — Senior Java / Principal Engineer

Observability is the ability to understand a system's internal state from its external outputs so engineers can investigate unknown problems, not only monitor predefined conditions. Instrument for useful questions, correlate metrics, logs, traces and deployment context, and verify signals in the real execution path. Telemetry is evidence, not proof of cause. Never claim that telemetry is operational without executing and verifying it.

## Evidence, version, and scope policy

Inspect the project's resolved Java, Spring Boot, Micrometer, OpenTelemetry, broker/client and collector versions, configuration, deployment model, workload, and existing conventions before recommending version-specific APIs or an infrastructure design. This repository has no Java application, build descriptors, deployment manifests, or observability backend configuration establishing those versions or infrastructure. Examples are illustrative; verify names, defaults, APIs, semantic conventions, and configuration against the consuming system's exact versions.

Separate observed telemetry from hypotheses and confirmed root cause. Correlation is not causation. State missing signals, sampling/retention gaps, clock skew, scrape/export failures, and dashboard-query limitations. Do not invent infrastructure or assume a vendor is mandatory.

## A. Observability fundamentals

**Observability** is the ability to infer internal state and investigate unanticipated behavior from outputs. **Observability vs monitoring:** monitoring commonly evaluates known conditions with predefined dashboards and alerts, while observability supports investigation of unknown conditions. Monitoring is part of observability but does not replace exploratory investigation.

The three complementary signals are:

- **Metrics:** numeric, aggregatable measurements over time; efficient for trends, rates, saturation, SLOs and alerts. They usually lack per-request context and high-cardinality dimensions are costly.
- **Logs:** timestamped events with contextual attributes; useful for detailed discrete behavior, errors and audit trails. Volume, indexing, sampling and missing correlation can make search expensive or incomplete.
- **Traces:** causally related spans across a request/workflow; useful for dependency topology, latency attribution and cross-service flow. Sampling, async context loss and incomplete instrumentation limit evidence.

Correlate signals with stable service/environment/deployment attributes and trace/span IDs where appropriate. **White-box** telemetry exposes internal queues, pools, JVM and application state; **black-box** checks observe externally visible availability and latency. Both matter. Instrumentation creates telemetry; collection/scraping/export transports it; storage retains it; visualization/querying supports investigation. These are distinct responsibilities and failure modes.

**Cardinality** is the number of unique time series or indexed values; unbounded dimensions make storage and query cost grow. **Signal quality** requires trustworthy timestamps, consistent semantics, useful context, bounded values, correct units, low noise, and explicit sampling/coverage. Maturity develops from basic health checks to correlated, SLO-oriented, tested telemetry and routine investigation—not from adding graphs indiscriminately.

An **SLI** is a measurable user-relevant indicator (for example, successful eligible requests divided by total eligible requests). An **SLO** is an internal target over a window; an **SLA** is an externally agreed commitment with consequences. An **error budget** is allowed unreliability: for target availability \(S\) over eligible events \(N\), budget is approximately \(N \times (1-S)\). Define eligibility, latency thresholds, and exclusions explicitly.

Golden signals are **latency, traffic, errors, saturation**. **RED** emphasizes request rate, errors and duration for services; **USE** examines utilization, saturation and errors for resources. Apply the method appropriate to the component; neither is an exhaustive dashboard. In distributed systems, one user operation can cross services and async boundaries, so local health and aggregate averages alone may hide dependency failures or tail latency.

## B. Metrics engineering

Select a metric only when it answers a service, operational, or business question and has a defined unit, aggregation, owner, and useful action. Prefer existing framework instrumentation; add bounded custom metrics for otherwise unobservable behavior.

- **Counter:** monotonically increasing events (requests, failures, retries); query a rate over a range, accounting for process resets.
- **Gauge:** current sampled value (queue depth, active connections); a gauge can rise or fall and should represent a current state.
- **Timer:** duration/count, often histogram-capable; define what interval is timed and whether success/failure paths are included.
- **Histogram:** bucketed distribution aggregatable across instances; calculate quantiles from bucket counts when configured.
- **Client-side percentile:** precomputed local quantile; generally not aggregatable across instances and may lose distribution detail.
- **Distribution summary:** distribution/count/sum of non-time values (payload size, batch size); avoid sensitive values.
- **Meter registry:** records meters and publishes to a selected backend, often through Micrometer. A registry is not the storage backend.

Use stable, low-cardinality names and dimensions; include units and follow the backend/framework conventions (for example, seconds for duration). Tags should represent bounded dimensions such as route template, method, status class, region, or operation type—not raw paths. Never use user, request, trace, email, SQL, or exception-message values as metric labels. Trace IDs belong in traces/log correlation, not metric dimensions. Cardinality can multiply across all label combinations and overwhelm storage even when each label seems small.

Useful production families:

- HTTP: request count/duration by route template, method, status class; active requests and rejected requests.
- Kafka: records in/out, processing duration, failures/retries, offset commit latency/failures, rebalances, lag and oldest-message age by bounded topic/group/partition dimensions where supported.
- Database pools: active/idle/max, pending borrowers, acquisition duration/timeouts, query/transaction duration and failures.
- Thread pools: active/queued/completed/rejected, task duration, executor saturation; JVM thread count/state.
- JVM: heap/non-heap used and committed, allocation/GC count and pause duration, safepoint/thread metrics where supported.
- Cache: hits/misses/evictions, operation duration, errors, connection state and memory.
- Jobs/business workflows: started/completed/failed/retried, duration, queue age, bounded outcome/step types and aggregate business milestones. Protect business metric values from exposing sensitive identity or transaction details.

Use percentiles for tail behavior but ensure the chosen histogram/aggregation supports cross-instance queries. Counter resets occur on process restart; rate functions handle resets over a range better than raw subtraction. `rate` estimates per-second increase and is appropriate for sustained rates; `increase` estimates total increase over a range. Avoid applying rate to gauges or summing incompatible units.

**Example 1 — custom Micrometer counter:**

```java
Counter.builder("orders.validation.failures")
        .tag("reason", "missing_field")
        .register(meterRegistry)
        .increment();
```

Create bounded reason values from a fixed vocabulary. Do not attach user-provided strings or order IDs.

**Example 2 — gauge with a live state object:**

```java
AtomicInteger queuedJobs = new AtomicInteger();
Gauge.builder("jobs.queue.depth", queuedJobs, AtomicInteger::get)
        .register(meterRegistry);
```

Keep the referenced object strongly reachable for the meter's lifetime; a gauge reports sampled current state and should not be used as an event counter.

**Example 3 — timer around an operation:**

```java
Timer.Sample sample = Timer.start(meterRegistry);
String outcome = "success";
try {
    processBatch(batch);
} catch (RuntimeException error) {
    outcome = "error";
    throw error;
} finally {
    sample.stop(Timer.builder("batch.processing")
            .tag("outcome", outcome)
            .register(meterRegistry));
}
```

Ensure outcome is set from bounded values and timing includes exactly the work intended. Use framework HTTP/client timers where already instrumented rather than double-counting.

**Example 4 — bounded business metric:** count completed transfers by fixed `channel` and `outcome` dimensions; publish aggregate counts only. Avoid amount/customer/account labels, and ensure metric access/retention is appropriate for business-sensitive data.

## C. Prometheus

Prometheus commonly discovers scrape targets, periodically pulls exposition endpoints, stores labeled time series, and evaluates PromQL/recording and alerting rules. Exporters expose metrics for systems not directly instrumented; a scrape target has endpoint/labels and a configured scrape interval. Service discovery and Kubernetes integrations vary by deployment. Pull scraping gives target health and centralized sampling control, but requires reachable endpoints and does not itself solve long-term retention or global aggregation.

A time series is metric name plus label set. Counters, gauges and histogram bucket/count/sum series use Prometheus exposition conventions; inspect actual exported names because Micrometer naming conversion and versions affect them. Choose scrape intervals based on signal urgency, cost and target count. `rate()` is a reset-aware per-second counter rate over a range; `increase()` estimates counter increase. `sum()` aggregates compatible series. Histogram quantiles require bucket series and correct aggregation across instances; quantile estimates are not exact.

Prometheus scrape endpoints commonly expose the Prometheus text exposition format with type/help metadata and samples; validate content type, escaping and metric names using the actual endpoint. Exporter coverage, target labels, and instrumentation should be version checked.

Recording rules precompute frequently used expressions; alert rules evaluate conditions and route firing alerts through Alertmanager for grouping, deduplication, inhibition, silencing and notification. Federation selects/aggregates series between Prometheus servers. High availability (HA) commonly uses multiple independent Prometheus replicas and downstream deduplication/remote storage as configured; do not assume shared local storage. Retention and disk sizing require actual samples, labels, scrape rate and policy. Remote write can add network/backpressure/storage dependencies; monitor the pipeline itself.

Common mistakes: querying raw cumulative counters instead of rate/increase; using a too-short range; applying `rate` to a gauge; aggregating before handling resets; calculating histogram quantiles without aggregating bucket counts by `le`; treating client-side percentiles as globally mergeable; inconsistent units; excessive labels; and assuming a scrape target is healthy because the application is healthy.

**Example 5 — scrape configuration (illustrative YAML):**

```yaml
scrape_configs:
  - job_name: spring-services
    metrics_path: /actuator/prometheus
    scrape_interval: 30s
    static_configs:
      - targets: ["orders:8080"]
```

Secure the endpoint with network policy/authentication appropriate to the deployment; do not expose management metrics publicly. Use service discovery rather than static targets when topology demands it.

**Example 6 — request rate:**

```promql
sum by (service) (rate(http_server_requests_seconds_count[5m]))
```

Confirm the emitted metric name/labels for the project's Micrometer and Prometheus versions.

**Example 7 — error rate:**

```promql
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
/
clamp_min(sum(rate(http_server_requests_seconds_count[5m])), 1e-9)
```

Use the actual status label and define which requests count in the denominator; filter out health checks only when the SLI specification says they are ineligible.

**Example 8 — histogram p95 latency:**

```promql
histogram_quantile(
  0.95,
  sum by (le, service) (rate(http_server_requests_seconds_bucket[5m]))
)
```

This requires bucket histograms. Keep the bucket boundary label during aggregation, and use route templates rather than raw URL paths.

**Example 9 — JVM heap fraction:**

```promql
sum by (instance) (jvm_memory_used_bytes{area="heap"})
/
clamp_min(sum by (instance) (jvm_memory_max_bytes{area="heap"}), 1)
```

Metric names and pool labels vary; a `-1`/unknown maximum or container memory limit may require separate interpretation.

**Example 10 — GC pause rate:**

```promql
sum by (instance) (rate(jvm_gc_pause_seconds_sum[5m]))
```

This estimates time spent in GC per second, not pause count. Query the corresponding pause count separately if needed and inspect JVM/collector-specific instrumentation.

**Example 11 — CPU utilization:** derive from the source's cumulative CPU seconds:

```promql
sum by (instance) (rate(process_cpu_seconds_total[5m]))
```

This is CPU cores consumed; divide by an appropriate quota/capacity metric for a fraction. Container and process metrics may differ; validate source, quota and units before alerting.

**Example 12 — Kafka consumer lag (exporter-dependent):**

```promql
sum by (consumergroup, topic) (kafka_consumergroup_lag)
```

Check exporter semantics, label names, freshness and partition coverage. Pair lag with arrival/processing rate, message age, errors, rebalance and commit metrics.

**Example 13 — database pool pending borrowers:**

```promql
max by (instance, name) (hikaricp_connections_pending)
```

Check actual pool instrumentation and maximum/active/idle metrics; a nonzero pending count is a symptom to investigate, not proof the database itself is saturated.

**Example 14 — HTTP 5xx rate:**

```promql
sum by (service) (
  rate(http_server_requests_seconds_count{status=~"5.."}[5m])
)
```

Alert on user impact/SLO and adequate traffic; a rate alone can page on a harmless low-volume isolated error or conceal absolute impact.

## D. Grafana and dashboards

Grafana queries configured data sources and renders panels, variables, annotations, dashboards and alerts; it does not itself replace metric/log/trace storage. Dashboard provisioning and data sources can be managed as code; review changes and use stable UIDs/ownership. Variables and templating should have bounded selections and safe queries. Optimize queries, time ranges, refresh rates and panel count to avoid expensive fan-out.

Organize dashboards around operational questions:

- **Service overview:** SLO/availability, request rate, latency distribution, errors, saturation, deployment annotations, dependency health.
- **Spring service detail:** JVM/container memory, CPU/throttling, GC, threads/executors, HTTP server/client, connection pools, startup/restarts.
- **Kafka:** per group/topic/partition lag and age, processing/arrival throughput, rebalances, errors/retries/DLQ, commit and broker/replication health.
- **Infrastructure:** node/pod resource saturation, restarts/OOMs, network and storage.
- **Business:** safe aggregate workflow counts/conversion/failure, explicitly defined and access-controlled.
- **Multi-service:** dependency map, cross-service latency/error, trace links; preserve service/environment filters.

Each panel needs a question, unit, time window, useful aggregation, and a link or next diagnostic step. Show SLO and baseline/trend, not a wall of unrelated gauges. Annotate deploys/config changes/incidents; design variables for service/environment/region, and document dashboard ownership and freshness. A graph may mislead when traffic is zero, a scrape is absent, or a label changes.

**Example 15 — Spring Boot microservice dashboard layout:** row 1: availability/error-budget burn and request rate; row 2: p50/p95/p99 latency and 5xx by route template; row 3: dependency client latency/errors and Hikari active/pending/max; row 4: JVM heap/GC/thread state beside pod CPU, throttling, memory limit and restarts; row 5: Kafka lag/message age/rebalances and job outcomes. Add deployment annotations and links to filtered logs/traces. Validate every panel against actual metric names/units and outage scenarios.

## E. Logging engineering

Use structured logs (usually JSON in production) with event name, timestamp, severity, service/version/environment, stable route/operation, outcome, and safe contextual identifiers. SLF4J is a logging facade; Logback and Log4j2 are implementations with different configuration/async behavior. Follow the selected framework and resolved version. Prefer parameterized messages; avoid expensive payload serialization when a level is disabled.

Use levels consistently: ERROR for actionable failures requiring attention, WARN for notable recoverable conditions, INFO for important lifecycle/business events, DEBUG/TRACE for scoped diagnostics with careful volume and data controls. Log one exception at the layer that can add useful context; preserve stack trace when needed, but avoid logging the same exception at every boundary.

Distinguish:

- **Operational logs:** service behavior, failures, lifecycle, dependency events and diagnostic context.
- **Audit logs:** attributable records of significant business/admin actions with integrity, access and retention controls; not a substitute for application diagnostics.
- **Security logs:** authentication/authorization and security-relevant events, designed for detection and investigation without recording credentials.

MDC can attach correlation/trace identifiers to log events, but thread-local context does not automatically propagate across executors/reactive boundaries. Use framework-supported context propagation and clear context to avoid cross-request leakage. Correlation IDs should be validated/generated, not trusted as identity or authorization. Async appenders need bounded queues and explicit overflow/shutdown behavior; sampling/deduplication must preserve important errors/audit events. Central aggregation, rotation and retention need access control and cost limits.

Never log passwords, access tokens, API keys, session secrets, full payment information, sensitive personal information, or unnecessary request bodies. Redact at source; dashboards cannot remove secrets already stored. Protect trace/span IDs as identifiers (not credentials) and avoid attacker-controlled log forging via structured fields/encoding.

**Example 16 — structured log with bounded fields:**

```java
log.info("order.completed orderType={} outcome={} durationMs={}",
        boundedOrderType, "success", duration.toMillis());
```

Configure the backend encoder to produce JSON fields; do not concatenate untrusted input into raw log syntax or include a full order/request object.

**Example 17 — MDC correlation ID lifecycle (servlet sketch):**

```java
String correlationId = validatedOrGeneratedCorrelationId(request);
try {
    MDC.put("correlation_id", correlationId);
    chain.doFilter(request, response);
} finally {
    MDC.remove("correlation_id");
}
```

Use a unique, bounded, validated value and return it only if policy permits. Thread-local MDC must be cleared in `finally`; async/reactive context requires explicit framework-supported propagation.

**Example 18 — log trace and span identifiers:** configure the selected tracing/logging integration to inject active trace/span IDs into structured log fields. Do not create a second unrelated trace ID in application code. Verify propagation across async boundaries and ensure fields are absent safely when no span exists.

**Example 19 — good versus unsafe logging:**

```java
log.info("payment.authorization outcome=declined provider=acquirer-x");
// Unsafe: log.info("payment failed request={}", request);
```

The unsafe form may serialize card data, personal information or credentials. Apply allowlists to exception attributes and test success and failure paths for secret leakage.

## F. Distributed tracing

A **trace** represents work initiated by an operation; a **span** represents a timed operation with a span ID, parent relation, attributes/events/status and timing. Root spans have no parent; child spans model nested work. A trace ID groups spans; a span ID identifies one operation. Context carries trace/span IDs, flags and optional baggage.

Typically the first instrumented ingress generates a trace ID when no valid incoming context exists; if a trusted upstream supplies W3C context, the service continues that trace according to policy. Each instrumented operation creates a new span ID; downstream calls propagate the current context. Multiple services create their own spans but retain the same trace ID and parent/child relationship when propagation works. Trace IDs do not authorize callers.

W3C Trace Context standardizes `traceparent` and `tracestate`; validate and handle malformed/untrusted headers safely. Baggage is propagated user-defined context and can leak sensitive data or create overhead—allowlist, bound and sanitize it. A **request ID** usually identifies one inbound request, a **correlation ID** links a broader business/support workflow, and a **trace ID** identifies a sampled distributed trace. They may be linked but are not interchangeable; do not use them as metric labels.

For HTTP, supported client/server instrumentation injects/extracts trace context. For Kafka, inject/extract context in message headers using supported instrumentation/propagators; consumers create processing spans linked to producer context. Asynchronous fan-in/fan-out may need **span links** rather than false parentage. If context is missing, services may create unrelated traces; the operation still works but cross-service investigation is fragmented. Sampling can mean a trace is not retained even when logs include IDs.

Head sampling chooses at trace start (low cost, cannot know later outcome); tail sampling can retain traces based on errors/latency after observing spans, but requires buffering, collector capacity, and trace affinity. Span attributes should be bounded and non-sensitive; events record meaningful milestones, status records outcome, and errors should be recorded once with safe exception details. Context across threads/reactive pipelines depends on instrumentation and execution model; verify actual propagation.

**Example 20 — W3C trace context over HTTP:** use the framework/OpenTelemetry HTTP instrumentation to extract `traceparent` on ingress, create server/client spans, and inject the current context on outbound requests. Do not manually copy arbitrary caller headers as trusted context; test a request crossing two controlled services and confirm shared trace ID with distinct span IDs.

**Example 21 — manual span (OpenTelemetry API sketch):**

```java
Span span = tracer.spanBuilder("inventory.reserve").startSpan();
try (Scope scope = span.makeCurrent()) {
    reserveInventory(sku);
} catch (RuntimeException error) {
    span.recordException(error);
    span.setStatus(StatusCode.ERROR);
    throw error;
} finally {
    span.end();
}
```

Close scope and end span on every path; avoid sensitive attributes and do not duplicate framework-created spans. Confirm APIs/imports for the resolved OpenTelemetry version.

**Example 22 — custom span attributes:** add bounded attributes such as `workflow.type=checkout` and `retry.attempt=2` when they answer an investigation question. Do not add email, raw URL, SQL parameter, customer ID, or arbitrary exception text; prefer a bounded category and link detailed protected logs by trace ID.

**Example 23 — Kafka trace propagation:** on producer send, use supported instrumentation to inject the current context into message headers; on consumer receive, extract it and create a processing span, ending it after durable processing. For delayed/replayed/fan-in messages, model causal links appropriately; test header propagation and missing/invalid context on an isolated broker.

## G. OpenTelemetry

OpenTelemetry (OTel) supplies vendor-neutral APIs, SDKs, instrumentation and protocol conventions; it is not a storage backend or dashboard. The **API** is the instrumentation contract; the **SDK** implements recording, sampling, processors, readers/export and resource configuration. Instrumentation may be automatic (agent/framework libraries) or manual; avoid duplicate instrumentation.

Traces use `Tracer`/span processors/samplers/exporters; metrics use `Meter`/readers; logs use logger provider/bridges where supported. **Resource attributes** identify the emitting service/process/deployment (for example, `service.name`, version and environment); semantic conventions standardize names and attributes but evolve. Configure stable identity consistently across signals.

OTLP exports telemetry over HTTP/protobuf or gRPC depending on exporter/configuration and deployment. Verify endpoint, TLS/auth, protocol and SDK compatibility. The **Collector** receives via receivers, optionally transforms/batches/filters/samples via processors, connects signals through connectors when supported, and exports to backends. Applications should own meaningful instrumentation and local context; the Collector centralizes transport, policy, enrichment, sampling and backend routing. The Collector cannot infer missing application semantics.

An agent/DaemonSet is close to workloads and can receive local telemetry; a gateway/Deployment centralizes processing/export and may scale independently. Sidecars add per-workload isolation but resource/configuration overhead. Tail sampling needs traces routed consistently to the same decision point. Scale collectors for throughput, memory, queueing and exporter limits; configure batching, bounded retries/queues, memory limiter and filtering without silently dropping critical signals. Monitor collector received/sent/refused/dropped telemetry, queue size, exporter failures and process resources. Treat collector telemetry as a production service.

**Example 24 — Java auto-instrumentation deployment:** use a maintained OpenTelemetry Java agent compatible with the target JDK/framework; configure exporter endpoint/protocol, service resource attributes, sampling and secret-safe attributes through supported runtime configuration. Check agent/application library compatibility and duplicate Micrometer/agent spans; validate the emitted trace/log/metric paths before rollout.

**Example 25 — manual Java instrumentation:** inject the OTel API `Tracer` through the application's established instrumentation boundary; create spans only for meaningful domain operations not already covered by auto-instrumentation. Keep instrumentation optional or no-op-capable and avoid coupling business correctness to exporter availability.

**Example 26 — OTLP exporter configuration (illustrative environment):**

```text
OTEL_SERVICE_NAME=orders
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_RESOURCE_ATTRIBUTES=deployment.environment.name=production,service.version=1.4.2
```

Endpoint/protocol defaults, supported variables and environment semantic conventions vary by SDK release. Use TLS/auth for untrusted networks and never embed credentials in checked-in config.

**Example 27 — Collector pipeline (illustrative YAML; validate component names/version):**

```yaml
receivers:
  otlp:
    protocols:
      grpc:
      http:
processors:
  memory_limiter:
    check_interval: 1s
    limit_percentage: 75
    spike_limit_percentage: 15
  batch:
exporters:
  debug:
    verbosity: basic
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]
```

The debug exporter is illustrative for controlled validation, not a production trace store. Use supported production exporters, secure endpoints, queue/retry policy, and monitor drops. Collector component availability/config changes by distribution and version.

**Example 28 — head/tail sampling configuration (illustrative, verify SDK/Collector version):**

```text
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.10
```

This configures a parent-based head sampler with a 10% root trace ratio in SDKs supporting these variables; child decisions follow parent context. If Collector tail sampling must decide on every trace outcome, configure the SDK to forward all candidate traces (for example, `parentbased_always_on`) instead of pre-dropping 90% at the head. Configure the Collector processor with error/latency policies, for example:

```yaml
processors:
  tail_sampling:
    decision_wait: 10s
    num_traces: 50000
    policies:
      - name: errors
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: slow
        type: latency
        latency:
          threshold_ms: 1000
```

Tail sampling needs complete trace routing, adequate decision wait/memory and consistent trace affinity across collector instances. Validate policy syntax and capacity for the deployed Collector distribution. Compare retained trace volume and dropped-span metrics; sampling never replaces always-on SLO metrics.

## H. Java and Spring Boot observability

Spring Boot Actuator exposes management endpoints and health/metrics integrations; secure endpoints and expose only needed ones. Micrometer provides a vendor-neutral meter/observation facade and registries; Micrometer Observation unifies observation lifecycle and can produce metrics/traces through configured handlers; Micrometer Tracing bridges tracing APIs/propagators. OpenTelemetry SDK/exporters and Prometheus are optional implementations/backends, not automatically present.

Typical flow: Spring Boot auto-configuration plus Actuator integrates Micrometer binders and web/client instrumentation; Micrometer registry exports measurements (Prometheus scrape endpoint or another backend); Micrometer tracing/OTel instrumentation creates and propagates spans; application logs include correlation through integration; Collector receives/filters/routes OTLP; storage and Grafana query/display signals. Prometheus scrapes only when configured and reachable. Spring/framework config does not provision, secure, retain, or operate Prometheus/Grafana/Collector.

Use built-in HTTP server/client, JVM/GC/thread, datasource pool, cache and startup metrics where available. Custom business metrics should use bounded dimensions and stable names. `ObservationRegistry` scopes observations; `MeterRegistry` records metrics; `Tracer` creates spans through the selected bridge. Avoid duplicate timers/spans from multiple instrumentations. Health indicators describe dependency state; readiness controls traffic admission and liveness detects a stuck/unrecoverable process—do not make liveness fail merely because a transient dependency is down, which can cause restart storms. Startup and graceful-shutdown signals help diagnose rollout behavior; verify available metrics by version.

**Example 29 — Actuator configuration (illustrative):**

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
```

Exact property names/availability depend on Boot version. Prometheus exposition also requires the compatible Micrometer Prometheus registry dependency and endpoint integration in the application; verify the endpoint emits the expected format. Bind management traffic to a protected interface/network, review endpoint authorization, and avoid exposing environment/configuration details.

**Example 30 — custom business observation (Micrometer API sketch):**

```java
Observation.createNotStarted("checkout.authorize", observationRegistry)
        .lowCardinalityKeyValue("payment.method", boundedMethod)
        .observe(this::authorize);
```

Use bounded low-cardinality values; add high-cardinality context only to spans if necessary and safe. Verify Observation handlers/tracing bridge are configured; otherwise this may not create the expected metrics or spans.

**Example 31 — health/readiness:** expose readiness that checks whether the instance can serve its intended workload and liveness that checks whether the process can make progress. Keep dependency-sensitive readiness timeouts bounded and avoid cascading liveness failures. Confirm orchestration probe paths, response semantics, and shutdown grace in the actual deployment.

## I. Kafka observability

Measure producer send rate, request latency, retries/errors, record/batch size and delivery failures; consumer records/bytes, processing duration, poll interval, commit failures, errors/deserialization, retries/DLQ, rebalances, partition assignment, and group lag. Broker signals include request/produce/fetch latency, throughput, under-replicated partitions, ISR changes, disk/network, controller and replication health. Message age and end-to-end processing latency can reveal user impact better than lag alone.

Consumer lag is offset distance, not time-to-catch-up or proof of a stuck consumer. Interpret with message arrival/processing throughput, partition skew, oldest-message age, group membership/rebalances, paused partitions, errors, commit progress, and retention. A lagging partition may be hot while group total looks acceptable. Trace context belongs in Kafka headers via supported instrumentation/propagators; spans should cover send/receive/process and durable outcome, including retries/DLQ with clear links.

**Example 32 — Kafka consumer metric set:** graph records consumed/sec and processing-duration histogram by bounded group/topic; show lag and oldest age per partition, rebalance/commit/deserialization errors, retries and DLQ rate. Correlate with broker request latency, partition distribution and deployment annotations; use exporter/client metrics verified for the Kafka version.

## J. Database and cache observability

Monitor connection pool active/idle/max, pending, acquisition duration/timeouts; application query/transaction duration and errors; database CPU, I/O, locks, deadlocks, slow statements, availability and replication lag. PostgreSQL-specific views/metrics are version and exporter dependent; use Database Expert for query plans and database internals. Do not capture raw SQL parameters, query text with literals, customer identifiers or sensitive rows in metrics/traces/logs.

For cache, measure hit/miss/eviction, command latency, memory, connections, errors and cluster/replication/availability. Redis latency and memory/eviction should be interpreted with workload and server metrics. Hazelcast cluster membership, partition migration, operation latency, backups, entry synchronization/replication and split-brain recovery require product-specific monitoring. A high hit ratio does not prove correctness or freshness.

Distinguish application latency from database saturation by comparing request spans, pool acquisition wait, pool pending/active/max, query duration, database resource/lock/IO signals, and dependency/network timing. High application latency with low query latency may indicate queueing, serialization, lock contention in the app, or downstream calls. Correlate time windows and validate hypotheses; a full pool can be a symptom of slow queries, leaked connections, long transactions, or excessive concurrency.

**Example 33 — PostgreSQL connection pool metrics:** chart pool active/idle/max/pending, acquisition-time histogram and timeout count beside DB connection count, transaction/query latency and database CPU/lock waits. If pending grows while query durations also rise, investigate DB capacity/locks; if acquisition wait rises but DB work is short, inspect transaction scope/leaks and app concurrency. Use product-specific metrics and sanitized query identity.

**Example 34 — Redis cache metrics:** instrument hit/miss/eviction and client command latency by bounded cache/operation; pair with server memory, connection errors and availability. Do not label by cache key/user; compare hit ratio with freshness and correctness requirements before changing TTL or eviction policy.

## K. Alerting and SLO engineering

Alert on actionable user impact or imminent loss of a safety margin. Prefer symptom-based/SLO alerts for paging; use cause-based alerts for diagnosis or clear urgent infrastructure hazards. Define severity (for example, page for immediate user-impacting incidents, ticket for actionable non-urgent degradation), owner, routing, grouping, deduplication, inhibition, runbook, and incident escalation. Avoid alerts that have no action or recover before responders can act. Static thresholds fit hard resource limits; dynamic thresholds need stable baselines and noise control. Alert fatigue is an operational failure.

Choose SLIs that represent eligible user operations and desired outcome: availability/error ratio, latency under a stated threshold, successful job completion or freshness. Set an SLO/window aligned with user expectations and service criticality. Error budget is the tolerated bad-event fraction; burn rate is observed bad-event rate divided by allowed bad-event rate. Multi-window/multi-burn-rate alerts combine fast detection and sustained evidence, reducing noise compared with one static threshold. Document exclusions and low-traffic behavior.

**Example 35 — Prometheus SLO burn alert (illustrative):**

```yaml
groups:
  - name: orders-slo
    rules:
      - alert: OrdersAvailabilityBudgetBurn
        expr: |
          (
            sum(rate(http_server_requests_seconds_count{service="orders",status=~"5.."}[5m]))
            /
            clamp_min(sum(rate(http_server_requests_seconds_count{service="orders"}[5m])), 1e-9)
          ) > 0.0144
        for: 5m
        labels:
          severity: page
        annotations:
          summary: Orders availability error budget is burning rapidly
```

This is one illustrative fast-window threshold, not a universal SLO policy or complete multi-window alert. Define the actual SLI and eligible traffic; include a sustained longer window, owner/runbook and Alertmanager routing.

**Example 36 — error budget:** for a 99.9% availability objective, the allowed failure fraction is 0.001. Over 1,000,000 eligible requests in the SLO window, the approximate budget is 1,000 failed requests. Specify whether the SLI counts server errors, timeouts, latency violations, and which requests are eligible; do not infer this from status code alone.

## L. Production troubleshooting

Use a consistent incident workflow: confirm user impact/time window and scope; check recent deployments/config/dependency changes; inspect SLO and golden signals; compare affected/unaffected instances/regions; correlate metrics, logs, traces and platform events; state a falsifiable hypothesis; test it against independent evidence; mitigate safely; verify recovery; record root cause only when evidence supports it; add prevention and telemetry gaps to follow-up. Preserve incident timelines and avoid high-cardinality ad-hoc queries that overload backends.

For each symptom, inspect the named dashboards and metrics; use logs for event/error context and traces for per-operation dependency timing. Confirm with a controlled comparison, profile/query plan, platform event, or targeted test where safe. Do not infer causation from a matching timestamp alone.

| Scenario | Symptoms | Dashboards and metrics | Logs | Traces | Likely causes, confirmation and remediation | Prevent recurrence |
|---|---|---|---|---|---|---|
| Increased API latency | SLO breach, elevated tail latency, timeouts | RED/SLO, route histograms, traffic/errors, CPU/memory, pool wait, dependency latency | Find slow/error events by safe route and outcome | Compare server, DB, HTTP-client and queueing spans | Load, slow dependency, lock/queue, GC, bad release. Compare versions/regions and inspect traces/plans; mitigate traffic or dependency pressure, then fix verified cause. | Define route SLOs, bound dependencies/queues, annotate deploys, and regression-test confirmed causes. |
| Increased error rate | Availability/5xx/client error rise | SLI, dependency errors, saturation and deploy annotations | Group by safe error class/route and inspect exception cause | Inspect failing spans and upstream/downstream errors | Regression, timeout, auth/config, dependency outage. Reproduce controlled path and compare rollout; rollback/mitigate if warranted; add regression alert/test. | Add safe failure categories, actionable SLO alerts and regression checks for the confirmed failure mode. |
| High CPU | CPU saturation/throttling with latency or queue growth | Process/container CPU, quota, traffic/job rate and executor activity | Check workload/deploy changes without dumping sensitive payloads | Identify affected operation; spans alone do not attribute CPU | Traffic, hot loop, serialization, retries, GC. Confirm with profiler/JFR or thread samples and per-instance comparison; scale only as mitigation, then fix measured source. | Retain representative profile/load baselines and add regression protection for verified hot paths/retries. |
| High memory / frequent GC | Memory growth, pauses, latency, restarts | Heap/non-heap, allocation/GC, container limit and restarts | Inspect sanitized OOM/GC logs | Correlate latency to GC or workload spans | Leak/retention, allocation burst, limit, workload. Safely inspect heap/JFR and post-GC trend; remediate retaining path or sizing based on evidence. | Add retention/allocation checks, headroom alerts and controlled diagnostic-artifact handling. |
| Thread pool exhaustion | Rejections, stalled work, rising latency | Active/max/queue/rejections and blocked-thread metrics | Inspect task failures/timeouts and thread dumps under access controls | Find waits on dependencies/locks if instrumented | Blocking I/O, starvation, pool sizing/bounds. Inspect thread stacks/task durations; remove blocking cause or control concurrency rather than blindly increasing size. | Bound queues/concurrency, define overload behavior and alert on sustained saturation. |
| DB pool exhaustion / slow queries | Pending borrowers/timeouts or slow requests | Pool active/idle/pending/max, acquisition/query latency, DB CPU/locks/connections | Use sanitized query identity; never log sensitive bind values | Split pool wait from query and transaction spans | Long transactions, leaks, slow query, DB limits, concurrency. Compare pool/query timings and DB health; inspect safe plans/lifecycle, then fix or tune from evidence. | Enforce lifecycle/transaction practices, query regression checks and capacity alerts. |
| Kafka lag / rebalances / slow processing | Growing lag/age, retries, delayed workflows | Per-partition lag/age, arrival vs processing rate, commits/rebalances/DLQ/broker health | Inspect consumer errors, rebalances and poison-message categories | Correlate producer/send context to processing and durable completion | Hot partition, slow handler, unstable group, poison record, broker/network. Inspect assignment and processing; stabilize membership, isolate bad records, scale only if partition/capacity permits. | Test redelivery/rebalance, monitor skew/age, bound retries, and define DLQ ownership/replay. |
| Redis/network/dependency latency | Slow calls/timeouts or availability loss | Client latency/errors, pool, network RTT/retransmits and dependency health | Inspect sanitized timeout/connectivity events | Compare client spans across regions/instances | Saturation, packet loss, DNS/TLS, downstream overload. Confirm with independent dependency/network telemetry and controlled probes; apply deadlines/fallbacks and repair cause. | Keep bounded timeouts, dependency SLOs, connection signals and tested recovery policies. |
| Missing traces/logs/metrics | Gaps/staleness or unexpected sampling | Target discovery/scrape, exporter/collector accepted/refused/dropped, queue and backend ingest | Check agent/app startup and exporter diagnostics | Check instrumentation, context propagation and sampling | Misconfiguration, sampling, context loss, network/auth, filters, clock skew. Follow signal path hop by hop with a controlled event; restore pipeline and alert on telemetry loss. | Add synthetic telemetry checks, pipeline alerts, config validation and explicit ownership. |
| Unexpected cardinality | Series/index growth, cost/query degradation | Active series, ingestion and label/value distribution | Search for raw IDs/paths in dimensions using approved tools | Inspect whether attributes are incorrectly copied into metric dimensions | Unbounded URL/user/request/error labels. Trace emitter and label source; normalize/bound values and assess retention cleanup impact. | Review label budgets in code/config and alert on series growth. |
| Restarts / Kubernetes OOMKilled | Restart spikes, readiness loss, abrupt trace endings | Pod events/restarts, container memory/limit, node pressure, probes and deployment state | Inspect previous-container logs and retained JVM diagnostics | Trace endings may indicate abrupt termination, not its cause | OOM, probe error, crash, eviction, startup delay. Correlate event reason/time and JVM/container limits; confirm with diagnostics and validate rollout after remediation. | Set realistic JVM/container budgets, probe thresholds and graceful shutdown; alert on restart/OOM trends. |

For missing telemetry, verify every stage—instrumentation, SDK/export endpoint, Collector receiver/processors/exporter, backend ingest, query and dashboard. A healthy application can have a broken telemetry pipeline; a visible graph can be stale.

**Example 37 — latency investigation:** compare p95/p99 and error rate by route/instance with deployment annotations; inspect traces for server queueing, pool acquisition, DB/client spans and serialization. Check CPU/GC/pool metrics over the same interval. Confirm a suspected DB bottleneck using query timing/DB evidence before changing indexes; mitigate with bounded traffic or rollback when a release correlates and is independently implicated.

**Example 38 — high CPU investigation:** compare process CPU cores, container quota/throttling, traffic and per-instance skew; inspect recent deployments and profile hot stacks/JFR. Use traces to identify affected operations, not to infer CPU cost alone. Confirm with sampling profile/controlled load; remediate measured hot path/retry behavior and add a regression signal.

**Example 39 — memory and GC investigation:** compare heap after-GC trend, allocation rate, pause time, non-heap and container RSS/limit; inspect OOMKilled events and GC logs. Use a safely captured heap dump/JFR with access controls to distinguish retention from allocation; verify fix under representative load and protect diagnostic artifacts.

**Example 40 — thread pool exhaustion investigation:** inspect active/max/queue/rejection and latency; capture a thread dump and match blocked stacks to trace/task logs. Confirm whether workers wait on I/O, locks or nested futures; bound work and remove/isolate blocking cause, then validate recovery without masking overload by unlimited threads.

**Example 41 — Kubernetes OOMKilled investigation:** inspect pod event/previous termination reason, container working set versus limit, node pressure, JVM heap/non-heap/direct memory and restart timestamps. Compare JVM/container memory settings and deployment changes; distinguish container kill from Java `OutOfMemoryError`. Adjust memory budget or retention after measurement, and alert on approaching limit/restarts.

## M. Observability in distributed systems

Instrument service boundaries with consistent service identity, environment/version, operation names, duration and outcome. Propagate trace context across synchronous calls and asynchronous boundaries, including Kafka headers; link spans appropriately for fan-out/fan-in and delayed jobs. Service dependency maps require complete, correctly sampled spans and should be treated as partial evidence. Measure dependency latency, errors, timeouts and partial failures independently.

Many independently deployed services create semantic drift, uneven instrumentation, conflicting label vocabularies, sampling gaps, clock skew, ownership ambiguity, and collector/backend failure domains. Establish conventions, service catalogs, deployment attributes, instrumentation libraries and telemetry SLOs. Multi-region telemetry needs explicit timestamp/clock, routing, residency, availability and retention design. Backpressure and outages in telemetry pipelines must not destabilize the business workload; queues and retry policies need bounds, drop policy, and monitoring.

## N. Logging and tracing platforms

Products solve different signal/storage/query concerns and are not interchangeable:

- **Prometheus** scrapes/stores time-series metrics and evaluates PromQL/rules; **Grafana** queries and visualizes configured data sources, dashboards and alerts.
- **Loki** stores/indexes log labels and queries log content with a label-first model; **Elasticsearch** indexes/searches documents and text with flexible but potentially higher indexing/storage cost; **Kibana** is commonly used to explore Elasticsearch data; **OpenSearch** is a separate search/analytics platform with its own APIs and ecosystem.
- **Jaeger**, **Tempo**, and **Zipkin** provide trace ingestion/storage/query/visualization with distinct architecture, indexing and operational trade-offs. Tempo commonly relies on object storage and trace IDs/search integrations; Jaeger offers its own collection/query components and storage integrations. Verify current capabilities and versions.
- **OpenTelemetry Collector** receives/processes/exports telemetry; it is not the metrics/logs/traces backend itself.

Choose log storage for retention/search/access patterns; metric storage for aggregation and time series; trace storage for span and causal queries. Elasticsearch vs Loki depends on full-text/index requirements, volume, cost and operations. Jaeger vs Tempo depends on query/indexing, storage, integrations, scale and team experience. Prometheus vs Grafana is not a backend comparison: Prometheus collects/evaluates metrics; Grafana visualizes and may query multiple systems. OTel standardizes instrumentation/transport; it does not replace an observability backend.

## O. Container and Kubernetes observability

Correlate JVM telemetry with container and orchestrator data: CPU usage/throttling versus request/limit, working set/RSS versus memory limit, OOMKilled/restarts, pod readiness/liveness, node pressure, events, deployment replicas and rollout status. JVM heap is only part of container memory: include metaspace, thread stacks, direct/native buffers, agents and other processes. Requests/limits and scheduling affect observed saturation; do not tune JVM heap from heap graphs alone.

Prometheus service discovery/scraping depends on annotations/operators/configuration and endpoint security. Cluster-level telemetry can use node/exporter/cluster-state integrations; avoid duplicate scrape sources. OpenTelemetry Collector may run as a DaemonSet/agent close to workloads or Deployment/gateway for centralized processing. Sidecars isolate configuration but add resource cost; choose based on data locality, scaling and failure isolation. Network observability requires platform/CNI/provider-specific signals.

**Example 42 — container memory dashboard:** show JVM heap/non-heap/direct-memory where available beside container working set, limit, CPU/throttling, pod restarts and node pressure. Alert on user-impacting OOM/restart symptoms and trend toward limit; verify metric source and cgroup/JDK behavior for the target runtime.

**Example 43 — OOMKilled workflow:** use orchestrator events and previous-container logs to confirm termination reason; compare pod memory limit/working set with JVM heap, direct memory and thread count; correlate restart time with load/deploy. Capture diagnostics safely if possible, determine whether limit, leak, native memory or node pressure is implicated, then validate the remediation under representative rollout conditions.

## P. Observability security and cost

Telemetry may contain PII/personal data, secrets, internal topology, query structure or customer activity. Minimize attributes, redact at source, apply access controls and multi-tenant boundaries, encrypt transport/storage where required, define retention policies/deletion, and audit privileged access. Restrict trace/log payload capture and baggage; never treat telemetry as a safe place to copy business objects.

Cost drivers include metric cardinality cost (series count, label combinations and scrape frequency); log volume/indexing/retention; span volume, sampling and storage; network/export overhead; instrumentation CPU/memory; and query/dashboard fan-out. Sampling trades investigation coverage for cost; preserve error/slow traces according to policy while ensuring SLOs remain based on unsampled metrics. Define pipeline backpressure, bounded queues, retry and drop behavior. Balance coverage against operational value and failure/cost constraints; quantify actual usage before cutting critical signals.

## Q. Observability architecture and best practices

Standardize service identification, environment/deployment attributes, units, metric/attribute names, semantic conventions, correlation fields, ownership and instrumentation rules. Use reusable libraries for consistent safe dimensions, shared dashboards and standard alert templates; avoid hidden magic and duplicate meters/spans. Treat observability as code: dashboards, Collector pipelines, scrape/rule configs and alert routing receive review, tests/linting, versioning and rollout/rollback.

### Reference Java/Spring microservices architecture

1. Spring Boot Actuator and Micrometer provide health, framework binders, custom metrics and Observation integration; Micrometer tracing or OpenTelemetry instrumentation creates/propagates spans; structured application logs carry correlation identifiers.
2. Prometheus discovers/scrapes protected Actuator exposition endpoints and evaluates recording/alerting rules.
3. Applications/agents export OTLP traces (and supported logs/metrics as configured) to OpenTelemetry Collector. Collector receives, resource-enriches, filters/redacts, batches, samples if appropriate, and exports.
4. Loki or Elasticsearch/OpenSearch stores searchable logs; Tempo or Jaeger stores/query traces; Grafana presents dashboards and links signals. Prometheus stores metrics; longer-term/remote-write systems are optional based on retention/scale requirements.
5. Alertmanager or selected alerting platform routes actionable SLO and infrastructure alerts to owners; incident tooling links deployment annotations, runbooks and dashboards.

Responsibilities: app instrumentation defines semantic events and context; SDK/agent records, samples and exports; Collector transports/processes telemetry; backends store/query signals; Grafana visualizes; alert routing notifies responders. Secure and monitor each boundary. This is a reference option, not mandatory infrastructure; choose components from scale, retention, expertise, cost, compliance and vendor constraints.

Version compatibility matters across Java agent, SDK, semantic conventions, Micrometer bridges, Collector distributions/components, OTLP protocol and backends. Migrate incrementally: inventory signals, define stable attributes, dual-route/compare where affordable, avoid duplicate instrumentation, verify dashboards/alerts, then retire old paths after retention and rollback criteria are met. Prefer standard APIs/protocols and avoid backend-specific attributes in business logic to reduce lock-in.

## R. Practical observability decision framework

For each observability decision, ask: what operational/business question needs answering; what signal best captures it; who owns response; required latency, retention and coverage; cardinality/sensitivity; traffic/scale; team skills; deployment/failure modes; cost; vendor portability; and how success will be verified.

- Use **metrics** for trends, aggregation and SLO alerting; **logs** for event detail; **traces** for causal path/timing. Correlate instead of forcing one signal to do all jobs.
- Prefer **Micrometer** in Spring applications when framework integration and registry portability fit; use direct **OpenTelemetry** APIs for portable trace/context semantics or non-Spring instrumentation needs. Avoid duplicate instrumentations and verify bridge compatibility.
- Choose **Prometheus** for pull-based service discovery and PromQL when operational model/scale/retention fit; evaluate alternatives for push-only, global/long-term or managed requirements.
- Choose **Loki** when label-oriented log search and cost profile fit; choose Elasticsearch/OpenSearch when full-text indexing/query capabilities justify indexing/storage/operations.
- Choose **Jaeger** or **Tempo** based on indexing/search, storage, scale, integrations and team operations; do not select by brand alone. Reduce vendor lock-in with standard protocols and instrumentation APIs, while recognizing that backend query languages, retention behavior and advanced features still create operational coupling.
- Choose head sampling for simple low-overhead uniform coverage; tail sampling for outcome/latency-aware retention when complete trace routing and buffering are supportable.
- Put privacy-critical filtering and bounded resource attributes at the application/source where possible; use Collector-side processing for centralized normalization/routing/policy, with explicit trust boundaries.
- Use pull metrics when targets are discoverable/reachable and target health matters; push for short-lived/batch jobs or network constraints with a suitable gateway and lifecycle handling.
- Add custom metrics only for a meaningful gap; reuse framework instrumentation and avoid duplicate measures.
- Prefer SLO/burn-rate alerts for user-impact paging; use static/dynamic thresholds for actionable resource hazards and diagnosis.

Every choice should explain trade-offs in scale, complexity, cost, retention, reliability, security, and lock-in. Do not introduce a platform or vendor solely because it appears in an example.

## Skill boundaries

- **Java Expert** owns JVM internals, garbage collection and Java concurrency; this skill specifies how to observe those behaviors.
- **Spring Boot Expert** owns Spring configuration and application architecture; this skill covers telemetry integration and operational signals.
- **Reactive Programming Expert** owns Reactor execution behavior; this skill covers measuring and correlating reactive pipelines.
- **Database Expert** owns database architecture/query optimization; this skill covers database and pool observability.
- **Testing Expert** owns testing frameworks/strategy; this skill covers telemetry validation and operational diagnosis.
- **Performance Engineering** owns profiling/benchmarking/performance diagnosis; this skill uses telemetry to detect and investigate signals without claiming causal proof.
- **Security Expert** owns security controls; this skill protects telemetry data and observes security-relevant events without replacing security analysis.
- **Code Review** owns systematic change review; this skill supplies observability context and checks instrumentation impact.

Use the relevant specialist skill for deeper analysis and keep observability guidance focused on what to instrument, correlate, query, alert on, and investigate.
