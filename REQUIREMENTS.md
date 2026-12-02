# SupplyChainOS --- Requirements and Acceptance Criteria

**Status:** Initial baseline. Refine requirements as domain discovery
progresses.

## 1. Functional requirements

### Ingestion and provenance

-   **FR-01:** Ingest a selected public procurement dataset
    reproducibly.
-   **FR-02:** Store source publisher, licence reference, retrieval
    time, checksum, schema and ingestion run ID.
-   **FR-03:** Preserve raw source artifacts unchanged.
-   **FR-04:** Validate schemas and quarantine/report malformed records.
-   **FR-05:** Distinguish `REAL_PUBLIC_DATA` from
    `SIMULATED_OPERATIONAL_DATA` in all layers.

### Procurement domain

-   **FR-06:** Model suppliers, buyers, products/categories,
    requisitions, approvals, purchase orders, PO lines, goods receipts,
    invoices, invoice lines, contracts and payments.
-   **FR-07:** Preserve external identifiers separately from internal
    canonical identifiers.
-   **FR-08:** Support partial receipts, multiple receipts and multiple
    invoices per PO.
-   **FR-09:** Generate deterministic synthetic data using configurable
    seeds and scenarios.

### Events and streaming

-   **FR-10:** Publish versioned event envelopes with stable event IDs
    and aggregate keys.
-   **FR-11:** Preserve occurrence, ingestion and processing timestamps.
-   **FR-12:** Handle duplicate, delayed and out-of-order events.
-   **FR-13:** Support replay and route invalid events to
    quarantine/DLQ.
-   **FR-14:** Document partitioning and ordering assumptions.

### Reconciliation and analytics

-   **FR-15:** Implement PO / goods receipt / invoice three-way
    matching.
-   **FR-16:** Support configurable tolerances and partial fulfilment.
-   **FR-17:** Store match status, exception reason, evidence references
    and rule version.
-   **FR-18:** Publish tested analytical models and documented KPI
    definitions.
-   **FR-19:** Support repeatable historical backfills.

### Intelligence

-   **FR-20:** Supplier entity resolution returns candidates, confidence
    and evidence.
-   **FR-21:** Anomaly detection produces review signals, not
    accusations or fraud conclusions.
-   **FR-22:** Record model/rule version and supporting evidence.

### Operations

-   **FR-23:** Expose service and pipeline health.
-   **FR-24:** Provide structured logs and relevant metrics.
-   **FR-25:** Document backup, restore, recovery and local
    startup/shutdown procedures.

## 2. Non-functional requirements

-   **NFR-01 Correctness:** duplicate replay must not create duplicate
    business effects.
-   **NFR-02 Reliability:** connector and processor recovery must be
    tested.
-   **NFR-03 Data quality:** quality failures must be observable and
    traceable.
-   **NFR-04 Observability:** measure throughput, consumer lag, event
    latency, checkpoint duration and recovery time where relevant.
-   **NFR-05 Security:** secrets must not be committed; use
    least-privilege roles where implemented.
-   **NFR-06 Governance:** retain source provenance and licence
    information.
-   **NFR-07 Cost:** no mandatory paid dependency or service.
-   **NFR-08 Portability:** core workflows run locally from documented
    instructions.
-   **NFR-09 Resource fit:** services can be run in separate profiles on
    the 16 GB host.
-   **NFR-10 Reproducibility:** pin versions and document
    environment/configuration.

## 3. Acceptance tests

1.  Clean ingestion creates a source manifest and checksum.
2.  Raw source data remains unchanged after transformation.
3.  Synthetic procurement workflow emits versioned events.
4.  Re-delivery of the same event produces one business effect.
5.  Delayed/out-of-order event scenarios produce documented outcomes.
6.  CDC resumes after controlled interruption without silent loss.
7.  Three-way matching handles partial receipt and multiple invoices.
8.  Schema compatibility checks reject or quarantine incompatible
    events.
9.  Backfill can be rerun without duplicate curated business effects.
10. Data-quality tests detect deliberately injected defects.
11. Iceberg snapshot/history behaviour is demonstrated when integrated.
12. Backup/restore and operational runbooks are executed.
13. Benchmark reports include hardware, versions, workload,
    configuration and raw measurements.
14. Core demo works without paid cloud resources or APIs.

## 4. Benchmark reporting

Capture dataset size, event rate, throughput, consumer lag, p50/p95/p99
latency, checkpoint duration, recovery time, Spark batch duration, query
latency, CPU, RAM and disk growth as appropriate.

Never publish a performance number without its environment,
configuration and workload. Do not claim production-scale or multi-node
HA based on the local laptop.

## 5. Definition of done

A feature is complete only when its requirement is traceable to
implementation, tests pass, failure behaviour is understood,
documentation is updated and evidence is reproducible.
