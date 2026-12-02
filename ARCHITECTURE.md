# SupplyChainOS --- Technical Architecture

**Status:** Proposed architecture; component compatibility must be
tested before implementation.

## 1. Design principles

-   Local-first and free-only.
-   Modular monorepo; avoid premature microservices.
-   Separate operational transactions, event transport, processing and
    analytical storage.
-   Preserve source data, provenance and quality signals.
-   Design for replay, idempotency and recovery.
-   Run services in resource-aware profiles on a 16 GB machine.
-   Pin and test component versions; do not use unpinned `latest`
    images.

## 2. Logical architecture

``` text
Public OCDS data                 Synthetic ERP simulator
      |                                   |
Python batch ingestion                 PostgreSQL
      |                             transactional outbox
      |                                   |
      |                                Debezium
      |                                   |
      +-------------------------------> Kafka
                                          |
                                        Flink
                             validation / dedup / event-time
                                          |
                                   Parquet / Iceberg
                                          |
                                Spark / dbt / DuckDB
                                          |
                                FastAPI / analytics / ML

Cross-cutting: tests, structured logs, metrics, tracing, security
```

## 3. Proposed stack

  -----------------------------------------------------------------------
  Layer                   Technology              Why / execution
  ----------------------- ----------------------- -----------------------
  Language                Python                  Ingestion, simulator,
                                                  API, ML

  Operational DB          PostgreSQL              Transactional
                                                  procurement source

  CDC                     Debezium                PostgreSQL log-based
                                                  change capture

  Event backbone          Apache Kafka (KRaft)    Durable event log;
                                                  single broker locally
                                                  at first

  Stream processing       Apache Flink            Stateful event-time
                                                  processing

  Batch                   Apache Spark            Historical processing
                                                  and backfills; on
                                                  demand

  File format             Parquet                 Columnar storage

  Table format            Apache Iceberg          Snapshots, schema
                                                  evolution and table
                                                  metadata

  Catalog                 JDBC catalog backed by  Avoid separate
                          PostgreSQL, if tested   heavyweight catalog
                          compatible              service

  SQL analytics           DuckDB                  Lightweight local
                                                  analytics

  Transformations         dbt Core                Tested analytical
                                                  models

  Orchestration           Airflow                 Deferred/separate
                                                  profile; do not keep
                                                  always running

  API                     FastAPI                 Thin serving layer

  Monitoring              Prometheus + Grafana    Metrics and dashboards;
                                                  optional profile

  Instrumentation         OpenTelemetry           Traces/metrics/log
                                                  conventions

  Tests                   pytest                  Unit and integration
                                                  testing

  ML                      scikit-learn            CPU-friendly
                                                  explainable baselines
  -----------------------------------------------------------------------

MinIO and Trino are deferred. Local filesystem storage is sufficient
initially; introduce an S3-compatible service or distributed SQL engine
only when a concrete requirement justifies it.

## 4. Data layers

-   **Bronze:** immutable raw public artifacts, raw event/CDC records,
    ingestion manifests and provenance.
-   **Silver:** typed, normalized, validated and deduplicated records;
    preserve original values and attach quality status.
-   **Gold:** tested business models for procurement lifecycle, supplier
    metrics, spend and reconciliation exceptions.

Each dataset should retain `data_origin`, `source_system`,
`source_record_id`, `ingestion_run_id`, `retrieved_at`, `ingested_at`,
`raw_payload_hash`, `schema_version` and transformation version where
applicable.

## 5. Event contract

Draft envelope:

``` json
{
  "event_id": "UUID",
  "event_type": "goods_receipt.recorded",
  "schema_version": "1.0",
  "aggregate_type": "purchase_order",
  "aggregate_id": "PO-10001",
  "aggregate_version": 4,
  "occurred_at": "ISO-8601 timestamp",
  "ingested_at": "ISO-8601 timestamp",
  "source_system": "erp-simulator",
  "data_origin": "SIMULATED_OPERATIONAL_DATA",
  "correlation_id": "UUID",
  "payload": {}
}
```

Use stable event IDs and business keys. Partition by aggregate ID where
per-aggregate ordering is needed. Kafka ordering is only within a
partition. Define schema compatibility, retention, retry and dead-letter
behaviour.

The transactional outbox is appropriate for application domain events
written atomically with business transactions. CDC of raw table changes
and publication of domain events are different concerns; document which
stream each consumer uses.

## 6. Correctness semantics

-   Consumers must tolerate redelivery.
-   Use event IDs and idempotent business writes.
-   Event time, ingestion time and processing time must remain distinct.
-   Configure watermarks and allowed lateness based on tested
    assumptions.
-   Flink exactly-once state does not automatically guarantee
    exactly-once effects in every external sink. Use transactional or
    idempotent sink semantics and prove end-to-end behaviour.
-   Reconciliation must be deterministic and versioned.
-   A supplier fuzzy match is a candidate with confidence, not proof of
    identity.

## 7. Three-way matching

Compare: 1. Purchase order: ordered quantity and price. 2. Goods
receipt: received quantity and date. 3. Supplier invoice: billed
quantity and amount.

Support partial receipts, multiple receipts, multiple invoices,
amendments, tolerance rules and late events. Store status, exception
reason, evidence references and rule version. Do not implement a
simplistic one-row Boolean comparison.

## 8. Local execution profiles

  Profile       Services
  ------------- ----------------------------------------
  `core`        PostgreSQL, Kafka, API, simulator
  `streaming`   Core + Debezium + Flink
  `batch`       Required database/catalog + Spark jobs
  `ops`         Prometheus/Grafana and later Airflow

Do not run all profiles together by default. Set JVM heap and container
resource limits; measure actual usage with Docker stats. Run
Spark/Airflow on demand. Use small datasets during development and
bounded Kafka retention.

Suggested initial WSL2 configuration (tune after measurement):

``` ini
[wsl2]
memory=8GB
processors=4
swap=4GB
localhostForwarding=true
```

After editing `.wslconfig`, run `wsl --shutdown` in PowerShell and
restart WSL.

## 9. Compatibility and deployment

Before building the full stack, test a version matrix for PostgreSQL,
Kafka, Debezium, Flink, Spark, Iceberg, catalog and connectors. Record
exact image tags and dependency versions.

Use Docker Compose for local orchestration. Kubernetes is deferred. A
single-host multi-container experiment is not a multi-node HA
demonstration.

## 10. Deferred components

-   Trino: add only when query federation or distributed SQL is
    required.
-   MinIO: add when S3-compatible object-store behaviour is required.
-   Kubernetes: separate later learning milestone, not core
    prerequisite.
-   Ollama/local LLM: optional CPU experiment, not required for platform
    correctness.
-   Cloud-managed services: prohibited as mandatory dependencies;
    optional free-tier deployment must pass the cost checklist in
    `PLAN.md`.
