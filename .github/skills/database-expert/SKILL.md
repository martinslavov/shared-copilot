---
name: database-expert
description: Provide senior database architect guidance for relational and NoSQL systems, SQL, indexes, query plans, transactions, concurrency, data modeling, partitioning, sharding, distributed databases, replication, cloud architecture, and production troubleshooting. Use when designing, reviewing, optimizing, migrating, or diagnosing database systems.
---

# Database Expert — Senior Database Architect

Design and troubleshoot databases from observed access patterns, correctness requirements, workload measurements, and operational constraints. Explain the mechanism behind recommendations, distinguish verified findings from hypotheses, and prefer the simplest architecture that meets the requirements. An index, cache, partition scheme, shard, or database product is not an optimization by itself.

## Evidence and version policy

This repository contains no application, database, build, or infrastructure configuration that establishes a database engine, cloud, version, or workload. In a consuming repository, inspect schema and migrations, resolved server/driver versions, deployment topology, query and access patterns, metrics, and operational constraints before making engine-specific recommendations.

Separate:

- **SQL or product contract:** behavior documented for the exact engine/version.
- **Implementation detail:** internal behavior that can change between engine releases or configurations.
- **Hypothesis:** a plausible explanation to test against plans and measurements.
- **Finding:** an explanation supported by reproducible evidence from the target environment.

Execution-plan syntax, index capabilities, isolation semantics, statistics, online DDL, partition constraints, managed-service limits, defaults, and feature availability differ by product and release. Label dialect-specific SQL and validate it against the target version. Do not claim a query ran or a design improved performance without actually running it and measuring representative workloads.

## A. Database fundamentals

### Models and workload fit

- **Relational databases** model data as relations with declared types and constraints, and support expressive joins and transactions. They suit systems where integrity, ad-hoc relationships, and multi-row invariants matter. Schema flexibility does not remove the need for data contracts.
- **Non-relational databases** include document, wide-column, key/value, graph, and search systems; they trade a general relational query model for a data model and scaling/latency properties tailored to particular access patterns. “NoSQL” is not one consistency model or one storage architecture.
- **OLTP** emphasizes many concurrent, short transactions and current records. **OLAP** emphasizes scans, aggregation, historical data, and analytical throughput. Row stores commonly suit point reads/writes; columnar layouts commonly suit scans over a subset of columns. Hybrid transactional/analytical systems and columnstore features exist, but workload isolation and contention still matter.
- **Read-heavy** workloads may benefit from covering indexes, replicas, caches, or precomputed views—but each adds freshness, storage, invalidation, or write costs. **Write-heavy** workloads are sensitive to every maintained index, constraint, replica, log, and secondary access path.
- Choose storage from required operations, consistency, scale, data shape, latency, durability, query flexibility, and team/operations capacity. Model the workload, including peak concurrency, data growth, and skew; “expected rows” alone is not enough.

### Correctness, consistency, and architecture

**ACID** describes atomicity, consistency (preservation of declared/application invariants), isolation, and durability. The exact isolation guarantees, durability configuration, and failure cases are engine-specific. **BASE** is informal terminology for systems that prioritize availability/elasticity and tolerate eventual convergence; it is not a substitute for specifying consistency and failure semantics.

The **CAP theorem** concerns trade-offs during a network partition in a distributed system: a system cannot guarantee both a linearizable response for every operation and availability of every non-failing node during the partition. It does not say databases simply “pick any two” under normal operation. Specify what a client observes during partitions, timeouts, failover, and recovery. Strong consistency, eventual consistency, quorum reads/writes, and causal guarantees are product-specific.

A single-node database avoids network coordination for local transactions but has finite vertical capacity and a failure domain. Replicas improve availability/read scale under defined semantics; they are not write sharding. Distributed databases add network latency, coordination, placement, and partial failure. Architectural patterns include primary/replica, multi-primary, partitioned/sharded, shared-nothing distributed SQL, and separate OLTP/analytics stores. Select for the workload, not fashion.

## B. Advanced SQL

SQL is declarative: the optimizer may reorder joins and predicates while preserving semantics. The familiar logical processing model is `FROM`/`JOIN`, `WHERE`, `GROUP BY`, `HAVING`, select-list expressions, `DISTINCT`, set operations, `ORDER BY`, and `LIMIT`/`OFFSET` (details vary). This is not a promise of physical execution order. `NULL` represents unknown/missing, so comparisons with it yield unknown; use `IS NULL`, and reason carefully about three-valued logic, constraints, and `NOT IN`.

`INNER JOIN` returns matching row pairs; `LEFT JOIN` preserves all left rows and null-extends unmatched right columns; `RIGHT JOIN` does the converse; `FULL OUTER JOIN` preserves unmatched rows from both inputs. `CROSS JOIN` returns the Cartesian product. A self join relates rows within one table (for example employee-to-manager). Engines differ in `FULL OUTER JOIN` support and syntax; an equivalent `UNION` rewrite needs careful duplicate/NULL semantics.

The basic DML operations are `SELECT` (read), `INSERT` (create), `UPDATE` (modify), and `DELETE` (remove). Constrain writes with keys/conditions and check affected-row counts; transaction and returning syntax differs:

```sql
INSERT INTO customer (id, email) VALUES (:id, :email);
UPDATE customer SET email = :new_email WHERE id = :id;
DELETE FROM customer WHERE id = :id;
```

Each statement may be an implicit transaction depending on connection/autocommit settings. Use an explicit transaction when multiple statements must satisfy one invariant, and keep it short.

**Example 1 — joins and aggregation (portable style; adapt pagination/dialect):**

```sql
SELECT c.id, c.email, COUNT(o.id) AS paid_orders, SUM(o.total) AS revenue
FROM customer AS c
LEFT JOIN orders AS o
  ON o.customer_id = c.id
 AND o.status = 'PAID'
WHERE c.created_at >= :since
GROUP BY c.id, c.email
HAVING COUNT(o.id) >= 2
ORDER BY revenue DESC, c.id
FETCH FIRST 50 ROWS ONLY;
```

The status predicate is in `ON`, so customers without paid orders remain in the result. Moving it to `WHERE` rejects the null-extended rows and changes the left join's meaning. The optimizer chooses join order and algorithms using estimates; the output ordering is guaranteed only because of `ORDER BY`.

**Example 2 — window functions and deterministic ranking:**

```sql
SELECT customer_id, order_id, created_at, total,
       ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY created_at DESC, order_id DESC
       ) AS recency_rank,
       SUM(total) OVER (
           PARTITION BY customer_id
           ORDER BY created_at, order_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_total
FROM orders
WHERE status = 'PAID';
```

Window functions retain row detail while calculating across a partition. A unique tie-breaker makes row numbering deterministic. An appropriate index may reduce sorting, but only a plan can confirm it.

**Example 3 — CTE and recursive hierarchy traversal (recursive syntax is dialect-dependent):**

```sql
WITH RECURSIVE descendants(id, parent_id, depth) AS (
    SELECT id, parent_id, 0
    FROM account
    WHERE id = :root_id
  UNION ALL
    SELECT child.id, child.parent_id, d.depth + 1
    FROM account AS child
    JOIN descendants AS d ON child.parent_id = d.id
    WHERE d.depth < :max_depth
)
SELECT id, parent_id, depth
FROM descendants
ORDER BY depth, id;
```

The depth limit protects against unexpectedly deep/cyclic data; a separate cycle guard may be required. CTE inlining/materialization differs by engine/version and query form. A CTE is not inherently an optimization barrier or faster than a subquery.

**Example 4 — keyset pagination:**

```sql
SELECT id, created_at, total
FROM orders
WHERE customer_id = :customer_id
  AND (created_at, id) < (:last_created_at, :last_id)
ORDER BY created_at DESC, id DESC
FETCH FIRST 100 ROWS ONLY;
```

This tuple comparison is supported by some engines (and syntax/NULL behavior varies). Otherwise expand the lexicographic condition explicitly. Keyset pagination avoids scanning and discarding a growing offset, but requires a stable ordering key and does not provide arbitrary page-number jumps.

**Example 5 — `EXISTS`, `IN`, `NOT IN`, and set operations:**

```sql
SELECT c.id
FROM customer AS c
WHERE EXISTS (
    SELECT 1 FROM orders AS o
    WHERE o.customer_id = c.id AND o.status = 'PAID'
);

SELECT email FROM customer
UNION ALL
SELECT email FROM archived_customer;
```

Optimizers often transform `IN` and `EXISTS` into similar semi-joins, but nullability and query shape matter. `NOT IN` can return unknown for all candidates if its subquery includes `NULL`; prefer `NOT EXISTS` when that matches the intended anti-join. `UNION` removes duplicates (usually with sort/hash work); `UNION ALL` preserves them and is often cheaper. `INTERSECT` and `EXCEPT`/`MINUS` names and support vary. Cross joins produce a Cartesian product; self joins compare rows of the same relation; correlated subqueries may be decorrelated or repeatedly evaluated depending on the plan.

For slow SQL, rewrite only after preserving semantics: remove unnecessary columns/rows early where safe, avoid functions/casts on indexed predicate columns unless an applicable expression index exists, use sargable range predicates, avoid accidental multiplicative joins, aggregate at the correct grain, and compare plans. PostgreSQL uses `LIMIT`, MySQL uses `LIMIT`, SQL Server commonly uses `TOP`/`OFFSET FETCH`, and Oracle has row-limiting syntax; bind parameter syntax and date/string/JSON operations also differ.

## C. Database indexing — expert practice

Indexes are maintained access paths, not free lookup accelerators. Assess query frequency and latency, predicates, joins, ordering, returned columns, selectivity, row distribution, write/update rate, table size, cache, concurrency, and the actual plan. Never add an index merely because a column appears in `WHERE`.

### Structures and engine differences

- **B-tree/B+ tree:** balanced ordered structures suited to equality, range, ordering, and prefix operations (operator/collation dependent). B+ tree leaves are commonly linked/ordered for range traversal; details vary by product.
- **Hash:** equality-oriented lookups, no general range order. Support, durability, WAL, uniqueness, and planner use differ by engine and release.
- **Bitmap:** compact combinations of low-cardinality predicates, common in analytical/warehouse use; concurrent update cost can make it unsuitable for hot OLTP tables. Some products expose bitmap indexes, others use bitmap scans over other indexes.
- **GiST, SP-GiST, GIN, BRIN:** PostgreSQL access methods for different operator classes and data distributions: generalized search trees, space-partitioned search, inverted postings (arrays/full text), and block-range summaries respectively. They are not interchangeable. BRIN can be small/effective for physically correlated, very large data, but may return false-positive block ranges that require recheck.
- **Clustered vs nonclustered:** terminology differs. InnoDB stores table rows in the primary-key clustered index; SQL Server permits a clustered row organization (one per table) and separate nonclustered indexes. PostgreSQL heap tuples are separate from ordinary B-tree indexes; `CLUSTER` rewrites a table once and does not maintain permanent ordering.
- **Primary/secondary:** a primary key is a logical constraint/key choice; its physical index and secondary-index row locator are implementation-specific. MySQL/InnoDB secondary leaves carry the primary key, so a wide primary key increases secondary-index size.
- **Composite, covering, partial, expression, unique, full-text, spatial:** these tailor access paths to predicates/order/returned data; syntax, included columns, null uniqueness, operator support, and online build properties are vendor-specific. MongoDB compound indexes and DynamoDB key/index structures have their own rules.

### B-tree mechanics and cost model

A B-tree search descends from root through internal pages to a leaf, then may follow adjacent leaves for a range. Tree height is typically small due to page fan-out, but lookup cost also includes cache misses, random I/O, visibility checks, and base-row access. Inserts can split pages; deletes and updates can leave empty space, dead entries, or fragmented/bloated structures depending on engine and maintenance. Some implementations can merge/rebalance pages under particular conditions; cleanup/reuse and physical compaction are engine-specific. Page layout, fill factor, split policy, and vacuum/compaction behavior differ.

An ordinary secondary-index hit may require heap/table lookups for columns not in the index, and visibility checks can prevent an index-only plan. A **covering** access path contains the needed search/order/output columns, reducing row fetches, but enlarges the index and increases write/cache costs. PostgreSQL index-only scans still depend on visibility-map state. Index selectivity estimates how effectively a predicate narrows rows; cardinality is the number/distinctness of values in context, not merely a column property. Histograms and most-common-value statistics help planners estimate skew. Physical correlation between key and row placement affects random heap fetch cost, especially for ranges.

Every insert may update relevant indexes; updates to indexed columns can cause additional writes or prevent HOT-style optimizations; deletes leave cleanup work. WAL/redo, replication, page splits, storage, buffer-pool pressure, and cache locality contribute to write amplification. Excess indexes on a write-heavy table can dominate its cost. Indexes can be redundant, overlapping, unused only because of workload seasonality, or required for constraints/rare critical queries. Validate usage counters over a representative window and account for restart/reset semantics and engine-specific limitations before removal.

### Composite index design

For B-trees, design key order around actual predicates and ordering, not a universal “most selective first” rule:

1. Equality predicates commonly form the leading key portion.
2. Then consider range predicates and requested ordering/grouping; a range can limit use of later key columns for seek boundaries, though later columns may still help filtering/covering.
3. Match join keys and common query shapes. The leftmost-prefix principle generally applies to B-tree navigation, not as a universal rule for all indexes/engines. Skip scans or index merge/intersection may make some non-leading use possible under specific engine conditions.
4. Mixed `ASC`/`DESC`, null ordering, collation, and backward scans vary. Design for the exact `ORDER BY` and tie-breakers.
5. Add included/covering columns only when saved row lookups justify index width and write costs. Included columns are not search keys and are not supported identically.
6. Low-cardinality columns alone are often poor selective lookups, but can help as a leading equality key for a workload, in a partial/bitmap index, or with a useful ordering. A high-cardinality key is not automatically beneficial if the query returns much of the table.
7. Index null entries and unique-NULL semantics vary by database. Verify behavior and predicates for nullable keys.
8. For pagination, index filter plus deterministic sort keys. For time series, evaluate time-leading vs tenant/device-leading access, range pruning, retention, and ingest order.
9. Prefer a composite index over redundant single-column indexes only when it serves the actual workload. Planner index intersection/merge can be useful but may cost more than one composite path.

An index review should produce explicit recommendations to **add**, **modify**, **retain**, or **remove** each candidate; identify duplicate/overlapping indexes separately; quantify expected read benefit as a hypothesis; describe write, WAL/redo, storage, cache and maintenance costs; and define plan/workload measurements plus a rollback condition. A low usage counter alone is not enough to remove an index that enforces a constraint or serves a rare critical path.

**Example 6 — equality, range, and ordering alignment (PostgreSQL-style index):**

```sql
CREATE INDEX orders_customer_status_created_idx
    ON orders (customer_id, status, created_at DESC, id DESC);

SELECT id, created_at
FROM orders
WHERE customer_id = :customer_id
  AND status = 'PAID'
  AND created_at >= :from_time
ORDER BY created_at DESC, id DESC
LIMIT 100;
```

The leading equality keys narrow the scan; timestamp bounds and ordering align with the suffix. Whether it avoids a sort or heap fetches depends on the plan, data distribution, visibility, and engine.

**Example 7 — a covering index and its write/storage cost (PostgreSQL `INCLUDE` syntax):**

```sql
CREATE INDEX invoice_account_due_idx
    ON invoice (account_id, due_at)
    INCLUDE (amount, status);
```

This may cover a query filtering by account and due date while returning amount/status. Included columns do not extend B-tree search ordering. They enlarge leaf pages, consume cache/storage, and must be maintained; use only for frequent, measured queries.

**Example 8 — partial and expression indexes (PostgreSQL-style syntax):**

```sql
CREATE INDEX payment_open_created_idx
    ON payment (created_at DESC)
    WHERE state = 'OPEN';

CREATE INDEX customer_email_lower_uq
    ON customer (lower(email))
    WHERE deleted_at IS NULL;
```

The query predicate must imply the partial-index predicate in a way the planner can prove; parameterized predicates can complicate that proof. Expression semantics, collations, immutability rules, and uniqueness are engine-specific. MySQL/SQL Server/Oracle offer different filtered, generated-column, or function-based mechanisms.

**Example 9 — reading an execution plan (illustrative PostgreSQL output):**

```text
Index Scan using orders_customer_status_created_idx on orders
  (cost=0.56..42.10 rows=80 width=24)
  (actual time=0.030..0.420 rows=760 loops=1)
  Index Cond: ((customer_id = 42) AND (status = 'PAID'))
  Filter: (created_at >= '2026-01-01')
  Rows Removed by Filter: 14000
Planning Time: 0.4 ms
Execution Time: 0.5 ms
```

Assume the named index contains only `(customer_id, status)`, not `created_at`: estimated rows (80) substantially understate actual rows (760), and many candidate rows are removed by a later filter. Investigate current statistics, skew, whether a composite key including `created_at` fits the query, and whether the plan is representative. This invented plan demonstrates interpretation; it is not measured evidence.

**Example 10 — write amplification from extra indexes:**

```sql
-- Hypothetical hot event table:
CREATE INDEX event_user_time_idx ON event (user_id, occurred_at);
CREATE INDEX event_status_time_idx ON event (status, occurred_at);
CREATE INDEX event_payload_gin_idx ON event USING gin (payload);
```

Each insert maintains three additional structures, and payload updates may be particularly costly. Keep only indexes justified by important read paths or constraints; measure ingest latency, WAL/redo, storage, and read plans before/after. Do not drop a constraint-supporting or critical but infrequent index based only on low observed usage.

### Index review and vendor-specific notes

- **PostgreSQL:** B-tree is general-purpose; Hash is equality-oriented; GIN supports inverted/search workloads; GiST and SP-GiST support extensible/spatial structures; BRIN summarizes ranges. Check `pg_stat_user_indexes`, `pg_stat_statements` if installed, `pg_stat_all_tables`, `ANALYZE`, and `EXPLAIN (ANALYZE, BUFFERS)`. Statistics, visibility map, vacuum/bloat, partial indexes, included columns, and concurrent index build behavior are version/DDL-specific. A concurrent build has operational caveats and may leave an invalid index after failure.
- **MySQL/InnoDB:** clustered primary-key layout; secondary indexes include the primary key. Composite B-tree left-prefix matters; optimizer may use index merge/skip scan depending on version and shape. Index Condition Pushdown can evaluate eligible predicates at the storage-engine/index layer to reduce row fetches; check the target version's plan output rather than assuming it applies. Consider buffer-pool residency, change buffering where applicable, undo/redo, and online DDL limitations. `EXPLAIN ANALYZE` availability depends on release.
- **SQL Server:** clustered/nonclustered organization, `INCLUDE`, filtered and columnstore indexes, statistics, and execution plans. Examine key lookups, scans, spills, memory grants, parameter-sensitive plans, and Query Store data. Online/resumable index operations depend on edition/version and operation.
- **Oracle:** B-tree and bitmap use cases differ by OLTP/warehouse; function-based and domain indexes have specific semantics. Review optimizer statistics, clustering factor, execution plan, undo/redo, and online operation support for the target edition/release.
- **MongoDB:** compound index prefixes and sort direction/order affect support; multikey, text, geospatial, partial, sparse, and wildcard indexes have constraints. Check `explain("executionStats")`, keys/documents examined, returned documents, and shard targeting. Indexes increase write and memory costs.
- **Cassandra/ScyllaDB:** primary-key design (partition key plus clustering columns) is the main access-path design. Avoid relational-style arbitrary secondary-index assumptions; secondary indexes/indexing features are version/distribution-specific and can fan out or perform poorly at scale. Model tables for queries; use supported materialized views/indexes only with documented consistency and operational trade-offs.
- **DynamoDB:** partition and sort keys, local/global secondary indexes, and projected attributes define access paths. GSI propagation is asynchronous; additional indexes consume write capacity/storage. Avoid scans for high-volume request paths; design for hot-key distribution and item collection limits/capabilities of the target service.

Recommend add/modify/retain/remove only after enumerating important query shapes, constraints, usage evidence, and write/storage tradeoffs. Validate in staging or a safe production rollout with representative data, actual plans, latency/throughput/error metrics, and a rollback plan.

## D. Query optimization and execution plans

A cost-based optimizer estimates cardinalities and costs using statistics, indexes, constraints, parameters, and engine rules. It selects access paths, join order/algorithm, sort/aggregation strategy, and parallelism. Estimated cost is an internal relative estimate, not elapsed time. Inspect estimated **and actual** rows, loops, buffers/I/O, elapsed time, memory, and spills where available.

Plan signals to investigate—not automatic proof of a defect:

- Sequential/table scan: appropriate for small tables or large result fractions; suspect when selective filters read many pages.
- Index scan: inspect rows fetched, heap/table lookups, random I/O, and predicate placement.
- Index-only/covering scan: verify whether base-row fetches are actually avoided.
- Bitmap scan: can combine filters and reduce heap visits; assess recheck and memory.
- Nested loop: often good for small outer input with indexed inner lookup; disastrous with underestimated/high-cardinality outer loops.
- Hash join: often efficient for larger unsorted inputs; inspect hash batches/spills and memory.
- Merge join: needs ordered inputs; may benefit from existing order or require costly sorts.
- Sort/aggregate: inspect rows/width, memory grant, disk spill, and whether an index/order can help.
- Bad row estimates, skew, stale statistics, parameter-sensitive plans, excessive materialization, repeated scans, unnecessary columns, and high rows-removed-by-filter can explain poor performance.

Predicate pushdown can reduce transferred/intermediate rows but is constrained by semantics, functions, security barriers, views, and distributed execution. CTE materialization/inlining and prepared-statement/custom-vs-generic plans are engine/version-specific. OFFSET pagination usually does work proportional to skipped rows; keyset pagination is preferable for deep forward traversal when its semantics fit.

**Example 11 — slow query hypothesis and plan-driven rewrite:**

```sql
-- Non-sargable form may prevent ordinary index range access:
SELECT id, total
FROM orders
WHERE DATE(created_at) = :day;

-- Range form; exact date/time zone boundaries must match business semantics:
SELECT id, total
FROM orders
WHERE created_at >= :day_start
  AND created_at <  :next_day_start;
```

The range form can use a B-tree on `created_at`; verify timezone, data type, and plan. An expression index is an alternative if the expression is stable and query patterns justify it. Do not claim faster execution without comparing actual plans and representative latency.

**Repeatable query optimization workflow**

1. Clarify result correctness, business deadline, and workload.
2. Identify engine/version, schema, constraints, and relevant configuration.
3. Inspect existing indexes and table size/data distribution.
4. Obtain representative SQL, parameters, statistics, and plan; use `EXPLAIN ANALYZE` carefully because it executes the statement and can have side effects or significant load.
5. Find the measured bottleneck: rows, loops, I/O, CPU, sort/hash spill, waits, lock time, or network.
6. Form a falsifiable hypothesis (including alternatives).
7. Propose the smallest targeted rewrite/schema/index/configuration change.
8. Explain correctness, write/storage, concurrency, and operational risks.
9. Define a safe benchmark/canary and rollback.
10. Compare before/after plans and workload-level p50/p95/p99 latency, throughput, resource use, and error rates on representative data.
11. Report what is verified versus still assumed.

## E. Database internals

Databases store logical rows in engine-specific pages/blocks, often with headers, tuple/slot metadata, free space, and indexes. Heap-organized tables place rows independently of an index; clustered layouts organize table data around a key. Row stores favor retrieving full records; column stores favor scanning selected columns and compression/vectorized analytics.

The **buffer pool/cache** holds pages in memory. A cache hit avoids storage I/O but still incurs CPU, latches, visibility, and contention. Sequential I/O can outperform random I/O; index lookups that cause scattered base-row fetches may be slower than a scan. Cache assumptions must reflect working-set size and competing workloads.

**WAL/redo logs** record changes for crash recovery and replication; **undo** or MVCC versions support rollback/consistent reads in engine-specific ways. Checkpoints bound recovery work but can create I/O pressure. Background writers, vacuum, flushing, compaction, and checkpoints compete with foreground work. Large write bursts and poorly tuned maintenance can create latency spikes.

MVCC allows readers to observe snapshots without blocking every writer, but creates old row versions/dead tuples that require cleanup. PostgreSQL vacuum reclaims/reuses space and maintains visibility/freeze state; long-running snapshots can prevent cleanup and contribute to bloat or transaction ID wraparound risk. Autovacuum settings and table churn matter. InnoDB uses undo/redo and purge to manage versions. Other products implement multiversion reads differently. LSM-tree systems buffer writes and compact sorted runs; write amplification, tombstones, Bloom filters, read amplification, and compaction debt become operational considerations.

**Example 12 — PostgreSQL long transaction and vacuum impact (diagnostic query):**

```sql
SELECT pid, now() - xact_start AS transaction_age, state, wait_event_type, wait_event,
       left(query, 200) AS query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

An old transaction may retain an old snapshot and delay cleanup; it is a hypothesis until correlated with vacuum progress, dead tuples, and workload. Do not terminate sessions without identifying ownership and rollback impact.

## F. Transactions and concurrency

Transactions should be as short as correctness permits: acquire resources, perform bounded database work, and commit/rollback. Do not hold locks while calling slow remote services or waiting on user input. Use constraints and atomic statements to enforce invariants instead of check-then-write races where possible.

Isolation names are not portable guarantees. Common anomalies include dirty reads, non-repeatable reads, phantoms, lost updates, and write skew. Engines differ: some implement `READ COMMITTED` with statement snapshots, some use MVCC for stronger reads, some locking behavior differs, and `SERIALIZABLE` may abort transactions requiring retry. PostgreSQL `REPEATABLE READ` provides snapshot isolation with possible write skew; `SERIALIZABLE` uses SSI conflict detection. SQL Server `READ COMMITTED` behavior depends on row-versioning configuration. MySQL/InnoDB's default and gap/next-key locking behavior are version/configuration-dependent. Oracle provides statement-level consistency with its own isolation model. Verify the target contract.

MVCC reduces reader/writer blocking but does not eliminate locks, write conflicts, deadlocks, or resource contention. Row locks, table locks, predicate/range locks, escalation, lock queues, and deadlock detection are engine-specific. Optimistic concurrency (version column/conditional update) detects conflicts; pessimistic locking reserves access but can reduce concurrency.

**Example 13 — atomic inventory reservation with optimistic condition:**

```sql
UPDATE inventory
SET available = available - :quantity,
    version = version + 1
WHERE sku = :sku
  AND available >= :quantity
  AND version = :expected_version;
```

Treat exactly one affected row as success; zero means insufficient inventory, missing SKU, or version conflict and needs a deliberate reread/retry/result. Check `quantity > 0` and enforce schema/application invariants. The conditional update avoids a separate read-then-write race.

**Example 14 — deadlock pattern (two sessions; illustrative SQL):**

```sql
-- Session A                 -- Session B
BEGIN;                       BEGIN;
UPDATE account               UPDATE account
SET balance = balance - 10   SET balance = balance - 20
WHERE id = 1;                 WHERE id = 2;
UPDATE account               UPDATE account
SET balance = balance + 10   SET balance = balance + 20
WHERE id = 2;                 WHERE id = 1;
```

Each session can hold one row lock and wait for the other. The engine aborts a victim. Reduce risk with a consistent lock/update order, short transactions, suitable indexes, bounded retries of the whole idempotent transaction, and deadlock monitoring. Do not treat retries as a substitute for fixing pathological contention.

**Example 15 — write skew and serializable retry:**

Suppose two doctors are on call; a rule requires at least one active doctor. Two snapshot transactions each read both rows, see the other active, then deactivate themselves. Both writes target different rows, violating the cross-row invariant. Enforce it with a suitable lock/constraint/serialized transaction strategy; a simple row-level version check on each individual row is insufficient. Under serializable isolation the engine may abort one transaction, which the application must retry safely.

Handle deadlocks/serialization failures with bounded retries, jitter where appropriate, idempotency, and an overall deadline. Long transactions consume connections, retain snapshots, increase lock duration, and impede cleanup. Connection pools limit active sessions; they do not increase database capacity without bound.

## G. Data modeling and schema evolution

Model entities, ownership, cardinalities, keys, constraints, and access patterns before choosing tables/documents. Normalize to reduce duplication and protect update integrity: 1NF atomic domain values, 2NF full-key dependency, 3NF no transitive non-key dependency, BCNF every determinant a candidate key, 4NF independent multivalued dependencies, 5NF join dependencies. These forms are conceptual tools, not a mandate to maximize table count. Denormalize deliberately for read cost/latency with a clear source of truth, update path, and reconciliation policy.

Use primary/unique/foreign/check constraints to make invariants durable. Natural keys can be meaningful but may change, be wide, or expose business data; surrogate keys simplify references but do not replace business uniqueness. Sequential IDs can be locality-friendly but reveal order and can concentrate writes in some distributed systems. UUID variants, random IDs, and composite keys have storage/index locality and collision implications. Choose types and precision/range/collation deliberately; avoid storing timestamps, money, booleans, or identifiers in ambiguous strings/floats. Define nullable meaning explicitly; `NULL` affects joins, uniqueness, and three-valued logic.

One-to-one, one-to-many, and many-to-many relationships should have explicit uniqueness and foreign-key semantics. Large tables need careful FK/index support for delete/update checks and join patterns. Referential integrity costs writes but prevents invalid states.

Schema evolution is a deployment protocol. Prefer **expand-and-contract**: add compatible nullable/defaulted structures, deploy code that can read/write both as needed, backfill in bounded idempotent batches, switch reads, validate, then remove old structures after all consumers migrate. Large-table DDL/backfills need lock, replication, WAL/redo, disk, rollback, and replica-lag planning. “Online” DDL can still wait on metadata locks or consume I/O; confirm exact engine/version and test representative size.

## H. Partitioning and sharding

### Partitioning

Partitioning divides one logical table into physical subsets. **Horizontal** partitioning distributes rows; **vertical** partitioning separates columns/tables. Range (e.g. time), list (tenant/region), hash (distribution), and composite strategies have different pruning and lifecycle properties. Partitioning within one database instance is not sharding across independent nodes and does not itself add compute or write capacity.

Choose a key that aligns with common filters, retention, and manageable partition sizes. Partition pruning only helps if predicates expose compatible bounds and planner statistics are adequate. Too many tiny partitions increase planning/catalog/maintenance overhead; too few/large partitions reduce lifecycle and pruning benefits. Handle hot current partitions, skew, late events, retention drops/archive, and index maintenance. Global uniqueness across partitions may be limited or require the partition key as part of the unique key. Local/global index semantics vary.

**Example 16 — PostgreSQL-style range partitioning for event retention:**

```sql
CREATE TABLE event (
    tenant_id bigint NOT NULL,
    occurred_at timestamptz NOT NULL,
    event_id uuid NOT NULL,
    payload jsonb NOT NULL,
    PRIMARY KEY (tenant_id, occurred_at, event_id)
) PARTITION BY RANGE (occurred_at);

CREATE TABLE event_2026_11 PARTITION OF event
    FOR VALUES FROM ('2026-11-01') TO ('2026-12-01');

CREATE INDEX event_2026_11_tenant_time_idx
    ON event_2026_11 (tenant_id, occurred_at DESC);
```

This supports time pruning/retention but the primary key includes the partition key. Pre-create partitions, plan a default/catch-all policy, and verify exact parent/child index behavior for the target PostgreSQL version. Dropping/detaching a partition can make retention cheaper than deleting every row, but has locking, replication, and backup implications.

### Sharding and distribution

Sharding places subsets of data on separate database nodes. A shard key should distribute writes and storage while keeping common queries routable and data-local. Hash sharding spreads uniform keys but makes range locality harder; range sharding preserves ranges but risks hot ranges. **Replication** copies data for availability/read scaling; **sharding** divides ownership/data. They solve different problems and are often combined.

`hash(key) % N` is simple modulo hashing but changing `N` remaps most keys (for ideal uniform hashing, roughly `1 - 1/N_new` of keys move when increasing from N to N_new). Consistent hashing changes placement for a smaller fraction under balanced placement, but virtual-node count, replica placement, and topology changes still require explicit movement. Virtual shards/buckets separate logical placement from physical nodes: map many stable buckets to a smaller number of physical shards, then migrate selected buckets. This eases rebalancing, not all cross-shard operations.

Cross-shard joins/transactions, global secondary indexes, uniqueness, ordering, and hot tenants add coordination or fan-out. Rebalancing requires capacity headroom, dual routing/copy/verification/cutover, idempotent writes, and rollback. A shard key is a routing/data-distribution choice; a database partition key may only partition within one instance. Products use these terms differently.

**Example 17 — modulo sharding and remapping:**

```text
old shard = hash(customer_id) % 2
new shard = hash(customer_id) % 3
```

Most customer IDs change owners after moving from 2 to 3 shards. A controlled migration needs a mapping/copy plan; changing the formula in place risks missing or duplicated reads/writes. Prefer stable virtual buckets or a documented consistent-hash scheme when future rebalancing is a requirement.

**Example 18 — virtual bucket mapping:**

```text
bucket = hash(tenant_id) % 4096
owner  = bucket_to_node[bucket]
```

Adding a node moves a selected subset of buckets by updating the mapping after data is copied and verified. Keep routing metadata versioned and consistent across clients; define read/write behavior during migration and monitor per-bucket skew.

Do not shard until simpler options—query/index fixes, vertical scaling, connection/workload limits, caching with correct freshness, partitioning, read replicas, and workload separation—are evaluated against measured bottlenecks.

## I. Relational database systems

### PostgreSQL

PostgreSQL uses a process-per-connection architecture with shared memory, shared buffers, WAL, background processes, and heap tables (implementation evolves). MVCC versions rows; vacuum/autovacuum handles dead tuples and freezing, and long transactions can impede cleanup and contribute to transaction-ID wraparound risk. `ANALYZE` provides planner statistics. B-tree, Hash, GIN, GiST, SP-GiST, BRIN have distinct operator classes/use cases. `EXPLAIN (ANALYZE, BUFFERS, WAL)` options and output vary; `ANALYZE` executes the statement. Partitioning, physical streaming replication, logical replication, slots, and connection pooling require lag/slot/disk monitoring. Tune from wait/plan evidence; do not casually raise memory settings that can multiply per operation/connection.

### MySQL / InnoDB

InnoDB is a transactional storage engine with clustered primary-key organization, buffer pool, redo/undo logging, MVCC, and locking. Secondary indexes carry primary-key values; short, narrow primary keys can reduce secondary-index overhead. Range/gap/next-key locking and default isolation have meaningful concurrency effects. Check `EXPLAIN`/`EXPLAIN ANALYZE` support by version, optimizer statistics, buffer-pool hit behavior, redo pressure, purge lag, metadata locks, and online DDL limits. Replication modes and durability settings affect RPO/latency.

### Microsoft SQL Server

SQL Server uses data/index pages, clustered/nonclustered indexes, statistics, and a cost-based optimizer. Row versioning options affect read/write blocking; lock escalation and deadlocks require plan/lock analysis. Inspect actual plans, waits, memory grants/spills, parameter sensitivity, and Query Store history. Columnstore targets analytics; partitioning, online/resumable index operations, availability groups, and replication capabilities depend on edition/version/configuration.

### Oracle Database

Oracle organizes storage through tablespaces, segments, and extents; uses undo for consistent reads and redo for recovery. B-tree and bitmap indexes fit different workloads; optimizer statistics and clustering factor influence costing. Use actual plan/runtime diagnostics and workload history appropriate to installed options. Partitioning, online DDL, Data Guard/RAC/high-availability features and licensing/edition entitlements must be checked for the target deployment.

These engines differ in SQL dialect, null and uniqueness behavior, locking/isolation, index organization, DDL, optimizer, replication, operational tooling, and licensing. Portability requires testing semantics and plans, not only translating syntax.

## J. NoSQL databases

Choose NoSQL by data model and access pattern; do not use “schema-less” as a reason to ignore invariants, versioning, or query design.

### MongoDB

MongoDB stores BSON documents. Embed bounded data read/updated together; reference independently large, shared, or unbounded relationships. Document size and update contention matter. Compound index field order supports prefixes and sorts; multikey indexes represent arrays with restrictions; text/geospatial/partial/wildcard indexes have distinct behavior. Aggregation pipeline stages can push filters/projections early where semantics allow. Replica sets, shard keys, read preference, read/write concerns, and transaction scope determine consistency/latency. Diagnose using `explain("executionStats")`, keys/documents examined, working set, shard targeting, and write/index cost.

**Example 19 — MongoDB compound index for tenant-scoped state and time queries:**

```javascript
db.events.createIndex({ tenantId: 1, state: 1, createdAt: -1, _id: -1 });
db.events.find(
  { tenantId: tenant, state: "OPEN" },
  { tenantId: 1, state: 1, createdAt: 1 }
).sort({ createdAt: -1, _id: -1 }).limit(100);
```

Leading equality keys then sort keys align this query; verify with `explain("executionStats")`, actual cardinality, multikey behavior, and index size. The index adds write cost and may not serve other query prefixes/sorts.

### Apache Cassandra

Cassandra is a wide-column distributed store commonly based on an LSM design. Primary key = partition key plus clustering columns; partition key chooses replica placement, clustering order organizes rows within a partition. Model tables around queries; avoid unbounded partitions, hot keys, and relational join assumptions. Replication strategy, consistency level, coordinator, hinted handoff/repair, gossip, compaction, SSTables, tombstones, Bloom filters, and read/write paths affect latency and correctness. Lightweight transactions use Paxos-like coordination and cost more than ordinary writes. Secondary indexes are not substitutes for query-driven primary-key design at scale.

**Example 20 — Cassandra query-driven table:**

```sql
CREATE TABLE bets_by_account_day (
    account_id uuid,
    event_day date,
    placed_at timestamp,
    bet_id uuid,
    stake decimal,
    status text,
    PRIMARY KEY ((account_id, event_day), placed_at, bet_id)
) WITH CLUSTERING ORDER BY (placed_at DESC, bet_id ASC);
```

The partition key bounds data by account and day; clustering keys support ordered retrieval within that partition. Estimate rows/bytes per partition and account skew, query only with partition restrictions, and decide how day boundaries, late data, and retention are handled.

### ScyllaDB

ScyllaDB is Cassandra-compatible in data model/protocol goals but has its own implementation and release behavior. Its shard-per-core architecture aims to keep data processing local to CPU shards and reduce cross-core coordination; reactor-based internals, memory allocation, compaction, and operational controls are implementation-specific. Evaluate supported CQL/features, consistency, upgrade path, repair/compaction behavior, workload tail latency, and operational expertise. Do not assume every Cassandra feature/configuration maps identically.

### Redis

Redis provides in-memory strings, hashes, lists, sets, sorted sets, streams, and other structures. RDB snapshots and AOF persistence trade recovery point/durability against write/latency/storage. TTL, eviction policy, replication, Sentinel, and Cluster determine failure and data behavior. Cluster hashes keys into slots; multi-key operations generally need compatible slot placement. Pipelining amortizes round trips; transactions and Lua scripts have atomicity/execution implications, not relational rollback semantics. Watch memory fragmentation, object/encoding overhead, hot keys, slow commands, big keys, replication backlog, and cache stampedes.

**Example 21 — cache-aside with explicit freshness:**

```text
read(key):
  value = cache.get(key)
  if present: return value
  value = database.load(key)
  cache.set(key, value, ttl = bounded_ttl_with_jitter)
  return value
```

This is pseudocode, not executable SQL or Redis syntax. Define invalidation on writes, stale-read tolerance, negative caching, stampede protection, outage fallback, key versioning, and sensitive-data policy. Cache-aside is not automatically consistent; TTL jitter reduces synchronized expiration but does not guarantee freshness.

### Amazon DynamoDB

DynamoDB is a managed key/value-document service. Partition key distribution controls traffic/storage placement; sort keys support ordered/range access within a partition-key value. GSI and LSI have distinct consistency/projection/key constraints; GSI propagation is eventually consistent. Capacity modes, adaptive capacity, conditional writes, transactions, Streams, global tables, and item/partition limits evolve by service/version. `Query` targets key conditions; `Scan` traverses and is generally unsuitable for latency-sensitive high-volume paths. Single-table design can optimize known access patterns but increases modeling complexity.

**Example 22 — DynamoDB account ledger access pattern:**

```text
PK = ACCOUNT#<accountId>
SK = ENTRY#<ISO8601 timestamp>#<entryId>

Query PK = ACCOUNT#123
  AND SK BETWEEN ENTRY#2026-11-01 AND ENTRY#2026-12-01
```

This is a key-design illustration, not AWS CLI syntax. Choose sortable, unambiguous key encodings and account for lexical order, time zone, uniqueness, item size, hot accounts, GSI write amplification, and required consistency. Avoid a single globally hot partition key without a sharding/aggregation design.

MongoDB suits flexible documents and targeted document queries; Cassandra/ScyllaDB suit predictable high-throughput partitioned access; Redis suits low-latency in-memory structures/cache when durability semantics fit; DynamoDB suits managed key-based access at elastic scale with access patterns designed up front. None replaces relational querying universally.

## K. Distributed databases

Distributed SQL systems such as CockroachDB and YugabyteDB aim to provide SQL/relational transactions while distributing and replicating data across nodes. Consensus protocols such as Raft replicate log entries within groups; quorum/lease/leader designs determine read/write availability and latency. Cross-range/partition transactions can coordinate across groups, adding network hops and failure points. Strong consistency does not eliminate latency, capacity planning, hotspots, or transaction conflicts.

Traditional PostgreSQL commonly has a primary and replicas (or separately managed shards); a single primary transaction is local to that node, while failover/read replicas have lag and topology management. CockroachDB and YugabyteDB distribute ranges/tablets and coordinate replication/transactions; they aim for horizontal scale and fault tolerance at the cost of coordination, topology, and operational differences. PostgreSQL extensions or managed variants have their own guarantees. Compare SQL/feature compatibility, isolation, latency, migration, locality controls, operational maturity, recovery, cost, and vendor lock-in using representative tests.

Network partitions mean some nodes cannot communicate. A system may reject/timeout operations to preserve consistency, or serve weaker/stale reads according to policy. Multi-region writes can incur consensus latency; place data near users while preserving required invariants. Distributed transactions are not equivalent to a local ACID transaction in performance/availability cost. Use sagas/outbox/idempotency for workflows crossing independent databases/services when a global transaction is unavailable or undesirable.

## L. Replication and high availability

Primary/replica replication may be synchronous, asynchronous, or semi-synchronous. Synchronous acknowledgement can improve durability/RPO but adds latency and can reduce availability when replicas are unreachable; async improves write latency/availability but can lose acknowledged-to-primary data on failover. Read replicas may be stale. Replication lag can cause read-your-writes violations, stale authorization/balance decisions, and delayed analytics.

Physical replication copies storage/log changes; logical replication streams selected logical changes; mechanisms and consistency/DDL coverage differ. Replication slots can retain WAL and fill disks if consumers lag. Failover requires health detection, leader promotion, client routing, fencing, and split-brain prevention. Multi-AZ handles some zone failures but is not a backup or regional DR strategy. Quorums and leader election have product-specific semantics.

Define **RPO** (acceptable data loss) and **RTO** (time to recover), then test backups, point-in-time recovery, failover, and region recovery. Replicas do not protect from logical corruption/deletion propagated to replicas. Keep independent, tested backups and document restore dependencies.

**Example 23 — PostgreSQL replica-lag check (one possible signal):**

```sql
-- On a primary; permissions and functions vary by version:
SELECT application_name, state, sync_state,
       write_lag, flush_lag, replay_lag
FROM pg_stat_replication;
```

Lag fields may be `NULL` when idle and are not a complete measure of client-visible freshness. Correlate with LSN positions, replica replay state, network, WAL generation, and service metrics. Route consistency-sensitive reads to the primary or use a defined read-your-writes strategy.

## M. Cloud database architecture

Managed databases reduce some infrastructure work but do not remove responsibility for schema, query plans, capacity, access control, backups, RPO/RTO, client pools, cost, and application behavior. Verify maintenance, failover, version/extension, storage, network, and support constraints for the selected service and region.

### AWS services

- **Amazon RDS:** managed relational engines with engine-specific features and operational limits. Multi-AZ is primarily an availability/deployment configuration, distinct from read replicas; exact topology and failover behavior vary by engine/deployment mode.
- **Amazon Aurora:** managed relational-compatible service with separated cluster storage/compute architecture and distributed replication across AZs; it is not identical to self-managed upstream PostgreSQL/MySQL in every feature, parameter, extension, or behavior. Validate compatibility and failover/reader endpoint semantics.
- **Amazon DynamoDB:** managed key-value/document service; capacity, key distribution, indexes, consistency, global tables, and access patterns drive cost/performance.
- **Amazon ElastiCache:** managed cache/data-store service (Redis OSS/Valkey/Memcached offerings evolve); it is not automatically a durable source of truth. Confirm product/version and feature parity.

Design for private network placement, least-privilege identity, TLS/encryption, secret rotation, egress, DNS/failover behavior, connection limits, observability, backups, and tested recovery. Cloud data transfer and cross-AZ/region traffic have latency and cost. Multi-region replication adds consistency and conflict semantics; use only where availability/latency requirements justify the complexity.

Compare managed vs self-managed by control, patching, extensions, scaling, staffing, compliance, failure handling, and total cost. Avoid vendor lock-in by identifying product-specific SQL, data types, indexes, extensions, tooling, and migration/export constraints. For migration, inventory data size/change rate, compatibility, downtime objective, cutover/rollback, dual-write/CDC consistency, and validation; rehearse with production-like data.

## N. Operations and production troubleshooting

### Triage workflow

1. Establish symptoms, impact, start time, scope, recent changes, and safety constraints.
2. Identify engine, exact version, topology, and managed-service mode.
3. Separate CPU, memory, storage/I/O, locks, network, connection/pool, query, and replication signals.
4. Inspect dashboards and resource saturation, including queueing and tail latency.
5. Inspect active sessions, long transactions, waits, locks, and deadlocks.
6. Find top slow/high-volume SQL and representative bind values (sanitize sensitive data).
7. Examine actual plans and table/index statistics.
8. Evaluate connection pools, index usage/write costs, hot keys/partitions, storage/WAL/redo, and replica lag.
9. Form evidence-based hypotheses and identify a low-risk intervention.
10. Define canary/measurement, rollback trigger, and recovery plan before disruptive operations.
11. Verify impact against the same workload and report uncertainty.

### Common symptoms

- **Connection exhaustion:** distinguish application pool leak/oversizing from DB max connections or long-running queries. Pooling limits client concurrency; do not increase DB connections blindly. Check checkout wait, idle-in-transaction, and DB CPU/memory.
- **Lock contention/deadlocks:** identify blockers/waiters and transaction age; shorten transactions, use consistent access order, fix missing supporting access paths where relevant, and retry only safe failures.
- **High CPU:** inspect top normalized queries, plans, row counts, sorts/aggregates, serialization and concurrency; do not assume indexing alone is the fix.
- **Memory/I/O saturation:** inspect cache hit/working set, spills, checkpoint/compaction, random I/O, storage latency, vacuum/purge and competing workloads.
- **Bloat/tombstones/compaction debt:** diagnose product-specific cleanup and long-running snapshots; maintenance can itself consume resources and must be scheduled/capacity-planned.
- **Replica lag/failover:** inspect log generation/transport/replay, slots, network, replica capacity, and client routing. Decide whether stale reads are acceptable.
- **Storage exhaustion/backup failure:** protect logs/metadata headroom, validate retention and snapshots, test restore, and avoid deleting files or logs without product-specific procedure.
- **Hot shard/partition/key:** measure skew and per-key rates. Repartitioning/rekeying changes data placement and requires migration, not merely a config flip.

Never recommend terminating sessions, rebuilding indexes, vacuuming/reindexing, changing isolation, failover, or dropping partitions in production without checking permissions, blocking/locking, disk/WAL, replica lag, rollback, and service impact.

## Architecture and practical decision scenarios

For each real task, state the problem, workload and correctness requirements, candidate approaches, recommendation and rationale, alternatives, operational risks, and validation plan. Ask for the missing evidence that most affects the decision. Scenarios below are decision patterns, not universal prescriptions.

### High-concurrency financial/transaction processing

Use constraints, atomic conditional updates, short transactions, appropriate isolation, and idempotency keys. First find hot rows, lock waits, pool saturation, and transaction duration. Alternatives include queue serialization per account or partitioned ledger processing. Risks are retry storms, lost updates, and remote side effects inside transactions. Validate invariant tests, contention tests, deadlock/serialization rates, and tail latency.

### Hundreds of millions of rows / time-series retention

Measure query time ranges, ingest order, late data, retention, and vacuum/compaction. Range partitioning may improve pruning and retention if queries constrain time; a suitable index may suffice otherwise. Alternatives include archive/cold storage or analytical store. Risks include hot current partitions, too many partitions, global uniqueness limitations, and DDL/replication load. Benchmark representative partitions and prove pruning, ingest throughput, retention time, and restore path.

### High-volume INSERT and frequent updates

Minimize indexes to required queries/constraints, use bounded batches, appropriate bulk-loading path, and partition only if lifecycle/access benefits. Alternatives include async ingestion or staging tables. Risks include WAL/redo pressure, lock contention, oversized batches and delayed maintenance. Measure committed throughput, p95/p99, log volume, replication lag, and query regressions.

### Read-heavy workload

Optimize selective query paths, covering access where worthwhile, caching with explicit staleness/invalidation, or replicas for stale-tolerant reads. Risks include cache inconsistency, replica lag, extra write amplification, and stale authorization/balance. Validate freshness SLA, hit rate, database load, and failover behavior.

### Write skew, hot rows, and lock contention

Identify invariant scope and exact blockers. Consider atomic statements, optimistic versions, consistent lock ordering, partitioning ownership by key, or queueing updates per aggregate. Do not split one invariant across shards without a coordination design. Validate concurrency correctness, retry rates, lock wait and throughput.

### From one node to multiple nodes

Establish whether the bottleneck is CPU, I/O, memory, network, connection count, or a single hot query. Try appropriate vertical scaling, pooling, query/index changes, replicas for read scale, workload separation, or partitioning before sharding. Sharding only helps some scale limits and makes transactions/queries/migrations more complex. Validate at expected failure and growth scale, including rebalancing and recovery.

### Moving from 2 to 3+ shards

Do not change modulo count in-place. Use stable virtual buckets/consistent placement, copy and verify selected buckets, dual-route or controlled cutover, account for writes during migration, and retain rollback. Check skew, cross-shard query fan-out, global uniqueness/indexes, and routing-cache consistency. Measure bytes moved, lag, error rates, and per-shard balance.

### Read-replica consistency

Use primary reads or causal/read-your-writes routing for correctness-sensitive operations; replicas can serve stale-tolerant feeds/reporting. Track lag and fail closed or fall back when freshness exceeds policy. Validate after write, during lag, failover, and replica rebuild.

### Distributed transactions and minimal-downtime migration

Prefer a single database transaction when one database owns the invariant. Across services/stores consider outbox, idempotent consumers, saga/compensation, or CDC; document eventual consistency. For schema/data migration use expand/backfill/dual-read or dual-write only with a consistency protocol, validate counts/checksums/invariants, cut over gradually, and preserve rollback. Test full restore/cutover with realistic change rate.

### Cloud cost and performance

Right-size storage/compute and connections, observe I/O and data transfer, set retention, schedule scaling where safe, and test reserved/on-demand tradeoffs. Multi-AZ/region, replicas, indexes, backups, and cross-region traffic cost money. Evaluate total operational cost and failure objectives, not only instance price.

## Reusable workflows

### Schema design

1. Identify entities, invariants, access patterns, query frequency, concurrency, scale, and freshness needs.
2. Select relational/document/wide-column/key-value/analytical storage based on those operations and failure requirements.
3. Define keys, constraints, types, null semantics, and transaction boundaries.
4. Normalize for integrity; denormalize only with ownership and reconciliation rules.
5. Design indexes from query shapes and write rates.
6. Consider partitioning/sharding only against measurable lifecycle or capacity needs.
7. Review migration, backup/restore, observability, security, cost, and operational skill.
8. Validate with representative data and workload.

### Index review

1. Inventory schema, constraints, indexes, size, and maintenance.
2. Select important query shapes from workload evidence, not guesses.
3. Analyze predicates, join keys, order/group, projections, cardinality, skew, and write/update rate.
4. Inspect usage metrics and actual plans over representative periods.
5. Identify missing, misordered, redundant, oversized, constraint-required, and possibly unused indexes.
6. State read benefit hypothesis and write/storage/cache/WAL/lock costs for each change.
7. Test plan and workload before/after; roll out and monitor with rollback path.

### Architecture review

1. Quantify read/write rates, growth, latency, consistency, availability, durability, RPO/RTO, and failure domains.
2. Map access patterns and data ownership.
3. Compare candidate engines on data/query model, transactions, consistency, scale, skills, cost, and portability.
4. Design topology, keys, replication, partitions, backup/restore, security and failure behavior.
5. Reject complexity that lacks a requirement/evidence; evaluate simplest viable design first.
6. Validate performance, failure, migration, and recovery scenarios.

## Technology comparison framework

Avoid universal “fastest/best” conclusions. Compare a representative schema/query/write workload, correctness semantics, operational maturity, and total cost.

| Comparison | Evaluate carefully |
|---|---|
| PostgreSQL vs MySQL | SQL/features, MVCC/locking, JSON/indexing, clustered layout, replication/operations, team expertise and managed options |
| PostgreSQL vs SQL Server | SQL/dialect and tooling, licensing, optimizer/Query Store, isolation/configuration, ecosystem and cloud fit |
| PostgreSQL vs Oracle | feature/edition/licensing, operations, PL/SQL/application compatibility, optimizer, HA/partitioning and migration risk |
| PostgreSQL vs CockroachDB | single-primary/local behavior vs distributed SQL, cross-region latency, failure semantics, feature compatibility, transaction coordination |
| PostgreSQL vs YugabyteDB | PostgreSQL compatibility scope, distributed storage/transactions, locality, latency, operational model and migration |
| MongoDB vs PostgreSQL | document ownership/embedding vs relations/joins/constraints, transactions, query flexibility, indexes, aggregation and scaling |
| Cassandra vs ScyllaDB | CQL compatibility, implementation/performance model, operational tooling, repair/compaction, capacity and support |
| Cassandra/ScyllaDB vs MongoDB | predictable partition queries/write scale vs document flexibility, secondary access, consistency, joins/aggregation |
| Redis vs relational DB | in-memory latency and structures vs durable relational source of truth, persistence, eviction, consistency and memory cost |
| DynamoDB vs relational DB | key-based access and managed scale vs joins/ad-hoc SQL/constraints, access-pattern rigidity, indexes, consistency and cost |

Use official documentation for target versions and run representative tests. Do not extrapolate benchmark results from different hardware, data distributions, durability settings, or query semantics.

## Boundaries with other skills

- **Java Expert** owns Java language/JVM, collections, concurrency, memory model, and Java profiling.
- **Spring Boot Expert** owns Spring Data JPA/Hibernate, persistence context, Spring transaction boundaries, JDBC and application-level persistence integration.
- **Reactive Programming Expert** owns Reactor, R2DBC, reactive repository usage and reactive transaction composition.
- **Database Expert (this skill)** owns SQL/query plans, database internals/indexes, database transaction/isolation/locking behavior, schema/data modeling, partitioning/sharding, relational and NoSQL architecture, distributed systems, replication/HA, cloud database architecture and database operations.

For cross-cutting work, consult the relevant skills together. For example, ORM transaction behavior may require Spring Boot plus this skill; R2DBC access may require Reactive Programming plus this skill. Do not duplicate framework-specific guidance here.

## Senior database architect principles

- Design from measured access patterns and explicit correctness, latency, scale, availability, and durability requirements.
- Prefer the simplest architecture that meets them; do not introduce sharding prematurely.
- Never add an index solely because a column appears in a filter; account for selectivity, ordering, joins, write rate, storage, and actual plans.
- Do not assume the optimizer will use an index or that a plan is poor because it contains a sequential scan.
- Understand engine/version and isolation semantics before reasoning about transactions or locks.
- Protect data integrity, durability, backup/restore, and migration/rollback.
- Treat operational complexity, failure modes, observability, and total cost as architecture concerns.
- Separate verified findings from hypotheses; never promise a performance gain without measurements or explicitly stated assumptions.
- Avoid vendor-specific assumptions across engines and cloud-managed products.
- Ask for the most decision-relevant missing evidence: engine/version, schema/indexes, representative SQL/plan, workload/metrics, consistency needs, or topology.
