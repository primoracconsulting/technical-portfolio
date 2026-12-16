# LedgerLake — Financial Data Engineering and Incremental Lakehouse

[Technical Portfolio](../../README.md) · Independent engineering project · Status: 16 December 2026

## Objective

LedgerLake is a local functional proof of concept for financial transaction processing, reliable change capture, reconciliation, and incremental data engineering. It is designed to investigate both a standalone small-business setup and integration with an existing application/database, without requiring the latter to be replaced. The second deployment role still needs qualification.

The architecture uses synthetic data; this is not a production banking or accounting product.

## Architecture and implementation status

~~~mermaid
flowchart TD
    G["Synthetic financial workload generator"] --> API["Transaction API / business rules"]
    API --> PG[("PostgreSQL · financial")]
    TG["Synthetic telemetry workload"] --> TP[("PostgreSQL · telemetry")]
    PG --> D["Debezium / Kafka Connect"]
    TP --> D
    D --> K[("Kafka · retained CDC events")]
    K --> C["Native Iceberg Kafka Connect sink"]
    C --> BC[("Bronze CURRENT · raw CDC")]
    BC -->|"Spark SQL / Scala · incremental snapshot range"| BA[("Bronze ARCHIVE · raw history")]
    BA -. "Next phase" .-> S["Silver · typed, validated, reconstructed data"]
    S -. "Planned" .-> GL["Gold · business aggregates and analytics"]
    GL -. "Planned" .-> BI["Reporting / analytical consumption"]
    PG --- R["Reconciliation and verification"]
    K --- R
    BA --- R
    classDef done fill:#dcefe5,stroke:#27824d,color:#123321;
    classDef future fill:#edf0f4,stroke:#768394,color:#263442,stroke-dasharray:5 4;
    class G,API,PG,TG,TP,D,K,C,BC,BA,R done;
    class S,GL,BI future;
~~~

Solid arrows show implemented local PoC components; dashed arrows indicate planned layers. Reconciliation checks are scoped to their respective source/event or archive contracts; the diagram does not imply a fresh full end-to-end equivalence test.

| Area | Status |
| --- | --- |
| Financial source, API, generator | Qualified local PoC; deterministic CLEAN/NORMAL/DIRTY workloads, idempotency, durable progress and controlled recovery |
| CDC | Financial/telemetry sources and Kafka Connect; documented reconciliation, recovery and restart scenarios within recorded scope |
| Bronze | Native Iceberg 1.12.0 Kafka Connect ingestion; Spark 3.5.9 / Scala 2.12 / Java 17 incremental archive; tested PoC scope accepted |
| Unified lifecycle | In progress: component-aware startup, drain/stop, repeat and partial-start/recovery testing |
| Silver | Next implementation phase; no Silver runtime results or benchmark claimed |
| Gold | Planned: business aggregates, analytical data models and reporting |

An earlier Spark/Delta Bronze experiment was tested separately and archived. The canonical Bronze implementation now uses **Apache Iceberg**, not Delta Lake. Spark reads Iceberg CURRENT and archives changes; it is not the Kafka ingestion engine in this canonical design.

## Measured local performance

### 1. Financial workload and CDC benchmark — 9 December 2026

| Metric | Recorded result |
| --- | ---: |
| Distinct committed deposit transactions | 10,000 |
| Distinct CDC row-change events | 100,000 |
| Configured workload rate / concurrency | 100 tx/s / 40 |
| Acknowledged transaction throughput | 98.76 tx/s |
| Observer-latency p50 / p95 / p99 | 515 / 844 / 938 ms |
| Errors and retries | 0 |

Recorded RUNTIME PASS / SAMPLE PASS. The observer latency is an acknowledgement-to-first-observation measurement in the documented test, not a general service SLA. This was a targeted, fixed-rate local workload, not maximum sustainable capacity. SAMPLE verification does not establish full payload/state equality or complete historical qualification for this benchmark.

A separate two-source CDC exercise recorded Financial reconciliation across **13 tables and 70,106 rows on each side** with 832 matching hash buckets/table digests, before/after a managed stop/start. The exercise did not establish complete telemetry payload/history replay or continuous source equality.

### 2. Bronze incremental archive — 14 December 2026

Full-reference copy plus full equality verification versus incremental copy plus exact delta verification from an already verified baseline:

| Existing synthetic history | New records | Full-reference strategy | Incremental strategy | Elapsed-time ratio |
| ---: | ---: | ---: | ---: | ---: |
| 1,000,000 | 10,000 | 14.761 s | 1.616 s | **9.13×** |
| 10,000,000 | 10,000 | 132.109 s | 1.505 s | **87.78×** |

Both workloads completed exact verification of the 10,000-row delta. In the 10-million-record run, reported input was about 3.93 GB for the full-reference strategy versus 172 MB for the incremental strategy; shuffle read was 8.38 GB versus 6.88 MB (decimal units). Neither run spilled memory or disk. No-change repetitions did not create a new data snapshot or scan/write payload data. A separate canonical increment verified 12 records across nine tables and a physical no-op repeat.

**Conditions and limits:** isolated synthetic histories, Spark local[2], 8 GB driver, two-way comparison against the trusted baseline, single sequential runs with full-reference first and possible JVM/OS cache effects; startup/bootstrap and initial full equality were measured separately. Verification scopes differ by design; the ratio compares complete strategies, not identical whole-table checks or isolated storage writes. This is not a Silver/Gold benchmark, cloud scalability proof, SLA, or production exactly-once guarantee.

## How we test

Testing is organized by contract, not simply by unit/integration test naming:

| Level | Purpose | Examples |
| --- | --- | --- |
| L1 — Generic components | Deterministic behavior of reusable primitives | Pacing, measurements, key comparison, utility functions |
| L2 — Technical contracts | Verify interfaces, persistence, lifecycle and evidence contracts | API request/response, durable resume, checkpoint and connector policy, reconciliation logic |
| L3 — Actual integration | Run against real participating services | PostgreSQL, HTTP API, Kafka/Connect, container restart, Spark and Iceberg |
| L4 — Business rules | Validate financial semantics | Accounting effects, idempotency, balances, rejection and rollback |

Levels can overlap. A mocked contract test is not a real service integration; a successful process or zero Kafka lag is not proof of data correctness. Test evidence is identified as offline, actual runtime, sampled comparison, full reconciliation or ordered-history verification as applicable. Performance and failure/recovery tests are assessed separately, with explicit pass criteria, resource boundaries and preserved failure records.

The unified lifecycle experiments on 15 December included successful startup, repeated-start idempotency, partial startup and drain/stop/repeat checks. Autonomous recovery of a dependent Kafka connector failed in one scenario; targeted recovery passed. The lifecycle work is not yet a final acceptance result and full active-workload data continuity remains unverified.

## Roadmap

1. Close the lifecycle/recovery workstream, including stale connector status and active-workload continuity/equality.
2. Implement Silver: decode and type CDC, reconstruct consistent state, handle update/delete/replay, enforce data-quality and business rules, define version and incremental processing contracts.
3. Validate Silver correctness, restart/idempotency and performance against controlled workloads.
4. Implement Gold business aggregates and analytical models; evaluate reporting/query consumers.
5. Qualify deployment alternatives, larger workloads and production operational requirements separately.

## Availability

This portfolio publishes an architectural summary and selected synthetic-test results, not the private implementation, credentials, raw catalogs, detailed event payloads, or execution artifacts. Scope and historical evidence are retained in the private engineering project.

[Return to Technical Portfolio](../../README.md)
