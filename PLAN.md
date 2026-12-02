# SupplyChainOS --- Master Project Plan

**Project:** Enterprise Procurement Intelligence Platform\
**Status:** Phase 0 --- planning\
**Architecture:** Local-first, event-driven lakehouse\
**Budget:** Free-only; no mandatory paid software, APIs, datasets or
infrastructure

This file is the project's **single source of truth** for goals, scope,
phases, constraints, decisions and current status. Avoid creating
additional planning documents unless a genuine need emerges.

## 1. Vision

Build a technically defensible procurement data platform that integrates
public procurement records and controlled synthetic operational events;
processes batch and streaming data; maintains trustworthy analytical
datasets; reconciles procurement activity; and produces explainable
intelligence.

The goal is to demonstrate design, implementation, testing, deployment
and operations---not to simulate a startup launch or claim actual
customers.

## 2. What the platform does

Core procurement lifecycle: 1. Supplier onboarding and master-data
changes. 2. Requisitions and approvals. 3. Purchase orders and
amendments. 4. Shipment and delivery updates. 5. Goods receipts. 6.
Supplier invoices and invoice lines. 7. Payment status and
reconciliation.

Primary analytical problems: - Supplier identity resolution. -
Purchase-order / goods-receipt / invoice three-way matching. - Delivery
and supplier performance measurement where data supports it. - Duplicate
invoice and price anomaly detection. - Spend and procurement process
analysis.

## 3. Scope and boundaries

### In scope

-   Public procurement data ingestion (initial candidate: Germany
    federal procurement dataset via Open Contracting Data Registry,
    subject to re-verifying licence, schema, availability and quality).
-   Synthetic ERP/procurement simulator for requisitions, POs, receipts,
    invoices and payment events.
-   PostgreSQL, CDC, Kafka, Flink, Spark and a Parquet/Iceberg
    lakehouse.
-   dbt transformations, local SQL analytics, data quality and
    reconciliation.
-   Reliability, replay, fault injection, observability, security,
    testing and operational runbooks.
-   Explainable ML after the data platform is reliable.
-   Optional free-tier cloud demonstration, never required for core
    operation.

### Out of scope initially

-   Paid services, paid APIs, paid datasets or GPU rentals.
-   Private enterprise data or claims that synthetic records are real.
-   Kubernetes as an initial dependency.
-   Large-model training or GPU-dependent AI.
-   Production procurement decisions or actual payment execution.
-   Premature microservices and unnecessary technology proliferation.

## 4. Data policy

Maintain two explicit data origins throughout ingestion, storage,
analytics and UI: - `REAL_PUBLIC_DATA`: public records whose reuse
licence has been checked. - `SIMULATED_OPERATIONAL_DATA`: generated
transactions/events.

Never infer invoices, goods receipts, payments or delivery performance
from public notices if those fields are absent. Preserve raw source data
and document missingness, duplicate IDs and other source-quality issues.
Synthetic events must have reproducible seeds and scenario IDs.

Candidate public-data registry: https://data.open-contracting.org/\
OCDS standard: https://standard.open-contracting.org/

Before ingestion, record publisher, dataset, licence, coverage, schema,
retrieval date, checksum and known limitations. Re-verify dataset facts
at download time.

## 5. Free-only policy

-   No mandatory paid software, API, dataset, hosting or cloud resource.
-   Prefer open-source software running locally.
-   Cloud is optional and adopted only after checking current plan
    limits, region, card requirement, overage behaviour, egress and
    deletion controls.
-   Do not rely on free trials, credits or services that silently
    convert to paid usage.
-   Keep a complete local fallback.
-   Record software licences and pin tested versions.
-   No paid AI inference endpoint; local CPU inference is optional.

## 6. Hardware and execution constraints

Development machine: - Windows host; use WSL2 + Ubuntu. - Intel Core
i5-13420H. - 16 GB RAM. - 512 GB SSD. - Integrated GPU only.

Initial operating approach: - Start with approximately 8 GB WSL2 memory
cap; tune based on measurements. - Keep the repository in the WSL Linux
filesystem, e.g. `~/projects/SupplyChainOS`. - Use Docker Compose
profiles; do not run every component simultaneously. - Run Spark and
Airflow on demand. - Avoid large local LLMs. - Record actual memory, CPU
and disk use before expanding concurrency.

A single laptop can demonstrate distributed processing concepts and
controlled multi-process experiments. It cannot prove genuine multi-node
high availability or production-scale resilience.

## 7. Delivery phases and exit criteria

### Phase 0 --- Requirements and design

Define scope, workflows, requirements, source-data assessment, component
compatibility and resource budgets.

**Exit:** requirements reviewed; assumptions and unresolved risks
visible.

### Phase 1 --- Public data foundation

Download one selected public procurement dataset; verify licence and
schema; create checksummed manifests; preserve raw data; profile
quality.

**Exit:** repeatable ingestion and a source-quality report.

### Phase 2 --- Operational simulator and Kafka

Build PostgreSQL procurement schema, deterministic synthetic data
generator, versioned event contracts, outbox and Kafka topics.

**Exit:** business transaction and event publication are consistent;
replay does not duplicate business effects.

### Phase 3 --- CDC and streaming

Integrate Debezium and Flink; implement validation, deduplication,
event-time/watermarks, late-event handling and three-way matching.

**Exit:** duplicate, delayed, out-of-order, restart and recovery tests
pass with evidence.

### Phase 4 --- Lakehouse and analytics

Implement Bronze/Silver/Gold, Parquet/Iceberg, Spark batch/backfills,
dbt models/tests and DuckDB analytics.

**Exit:** repeatable transformations, data tests, snapshot demonstration
and query benchmarks.

### Phase 5 --- Reliability and operations

Add observability, CI, security controls, backup/restore, failure
injection and performance tests.

**Exit:** documented operational exercises and reproducible
measurements.

### Phase 6 --- Intelligence

Add supplier entity resolution, explainable anomaly detection, risk
indicators and optional document extraction/RAG.

**Exit:** evaluation data, baseline metrics, evidence and model/rule
provenance.

### Phase 7 --- Demonstration and optional cloud

Produce a reproducible demo, architecture explanation, public repository
and optional free hosting after verifying current terms.

**Exit:** reviewer can clone, run documented tests and reproduce the
demo without paid services.

## 8. Success criteria

-   Reproducible public-data ingestion with source manifest and
    checksum.
-   Source and synthetic data are clearly distinguished.
-   Schema and data-quality checks detect injected defects.
-   Duplicate event replay creates no duplicate business effect.
-   Late/out-of-order events follow documented rules.
-   CDC restart has no silent data loss.
-   Three-way matching handles partial receipts and multiple invoices.
-   Backfills are deterministic and repeatable.
-   Lakehouse snapshots and historical inspection are demonstrated.
-   Benchmarks include hardware, versions, workload and configuration.
-   Backup/restore and failure runbooks are executable.
-   Core demo runs locally without paid dependencies.

## 9. Current next actions

1.  Finalise initial functional and non-functional requirements in
    `REQUIREMENTS.md`.
2.  Finalise the resource-aware stack and service profiles in
    `ARCHITECTURE.md`.
3.  Verify candidate dataset licence, availability, schema and
    limitations.
4.  Create repository skeleton and `.gitignore`.
5.  Establish hardware/WSL/Docker baseline.
6.  Start Phase 1 only after Phase 0 exit criteria are met.

## 10. Change control

For any material change, update this file or `ARCHITECTURE.md` with: -
What changed. - Why it changed. - Alternatives considered. -
Cost/licence implications. - Hardware/resource implications. - How the
change will be verified.

Do not create a separate ADR file for every minor choice. Record
significant decisions inline here or in the architecture document.
