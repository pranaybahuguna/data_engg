# APM Indus — Data Platform Technical Specifications

Architecture and implementation specifications for the **APM Indus** (Application Portfolio Management Industrialization) data platform within the CIB IT Factory programme at BNP Paribas.

This repository contains the layer-by-layer technical contract that the platform must implement: from source ingestion through medallion storage layers to consumption channels (BI, API, LLM). It is structured to be consumable by a downstream implementation agent (human developer or AI coding agent) without further interpretation.

---

## Platform at a glance

- **Pattern:** Medallion architecture — Raw → Integrated (SSOT) → Semantic → Marts → Consumption
- **Sources:** 13 systems (GoldenApp, ABACUS, DPR, OBSO Tracker, OPAL, REFWEB, MYIAM, ServiceNow, API Ref, IC Portal, CMDB, DevOps Platform, Data Capture)
- **Four marts:** Inventory · Lifecycle · Obsolescence · Vulnerability
- **Three consumption channels:** BI (Power BI), API (REST + files), LLM (RAG with Oracle 23ai vector search)
- **Reference stack:** Angular 18 + Java 21 / Spring Boot 3.3 + Oracle 23ai, with ADLS Gen2 for the raw zone and Apache Airflow + Temporal + Spring Batch + Camunda 8 for orchestration (Airflow for scheduled batch, Temporal for event-driven and long-running)

---

## Repository structure

Every file is a self-contained specification document. Read `00-README.md` first — it indexes all the others and lists conventions that apply globally.

### `00-README.md` — Master index & global conventions
- Indexes all specification files in reading order
- Lists the full reference technology stack in one table
- Defines global naming conventions (repos, Java packages, Oracle schemas/tables, ADLS paths, APIs, workflows)
- Captures the open decisions tracker (Continuity portal placement, AppSec/Sofia migration, mart materialization, catalogue tooling)
- Explains how downstream agents should consume the specs and treat `[CONTRACT]` and `[OPEN-DECISION]` blocks

### `01-architecture-overview.md` — End-to-end architecture
- Layered architecture diagram (ASCII) showing all seven functional layers plus three transversal layers
- Inter-layer `[CONTRACT]` blocks defining payloads, transformations, and idempotency for each transition (Source→Raw, Raw→SSOT, SSOT→Semantic, Semantic→Marts, Marts→Consumption)
- Source-to-mart traceability requirements
- Environment topology (DEV / QUA / PRE / PRD)
- RACI summary by layer

### `02-source-systems-and-ingestion.md` — Sources & acquisition layer
- Inventory of all 13 source systems with patterns, frequencies, formats, and connectivity
- Java `SourceConnector` interface contract and standard request/result records
- Common base implementation with retry, circuit breaker, rate limiting, lineage emission
- Per-pattern ingestion design (REST API, SFTP, SharePoint, SOAP, Kafka CDC, webhook)
- Sub-component mapping for the Acquisition & Integration band: connectors, orchestration, error handling, historical archiving, cross-domain reference data
- `T_INGESTION_RUN` table DDL for end-to-end run tracking

### `03-raw-landing-zone.md` — Immutable raw storage
- ADLS Gen2 layout, naming conventions, and partitioning scheme
- Immutability and "no business logic" invariants
- Dual-storage pattern (original file + Parquet mirror) with format-by-source mapping
- `_metadata.json` schema written alongside every run
- Schema registry integration (Apicurio) with versioning rules
- Audit trail mechanisms and downstream read pattern (`T_RAW_CONSUMPTION`)
- Reprocessing as a first-class operation
- Lifecycle / retention policy (7-year minimum, hot → cool → archive)

### `04-integrated-warehouse-ssot.md` — Single Source Of Truth
- Asset-centric conceptual model with 15 core entities and their relationship tables
- Physical implementation on Oracle 23ai (schemas, tablespaces, partitioning, compression)
- Mandatory historization columns for SCD Type 2 (`VALID_FROM`, `VALID_TO`, `IS_CURRENT`, `SRC_HASH`, etc.)
- Asset deduplication strategy (deterministic + probabilistic with steward review)
- Declarative data quality rule framework (`T_DQ_RULE`, `T_DQ_EXCEPTION`)
- Standard Raw → SSOT loading pattern as a Spring Batch / Temporal flow
- Volume-based escalation rule to PySpark (>100M rows / >50GB)
- SCD-aware querying helper views (`V_*_CURRENT`, `V_*_AS_OF`)

### `05-semantic-layer.md` — Business translation layer
- Business entity views (`V_*`) for each core concept, with example dbt-oracle model
- Centralized metrics registry (`T_METRIC`) with seven Phase 1 metrics
- Data catalogue tables (`T_CATALOG_DATASET`, `T_CATALOG_FIELD`, `T_CATALOG_LINEAGE`)
- Apache Atlas integration for lineage capture from dbt and Spark
- LLM context preparation using Oracle 23ai AI Vector Search (`T_VECTOR_CONTEXT`)
- Glossary management for controlled business vocabulary
- Layer interface contracts to Marts, BI/API, and LLM consumers
- Testing requirements (dbt uniqueness, not-null, referential integrity tests)

### `06-data-marts.md` — Dimensional analytical projections
- Common design rules: star schema, conformed dimensions, daily full rebuild
- Conformed dimensions (`D_APPLICATION`, `D_TIME`, `D_ORG_UNIT`, `D_GEOGRAPHY`, `D_LIFECYCLE_STATE`)
- **Inventory mart** — application and infrastructure inventory facts + pre-aggregated views
- **Lifecycle mart** — state transitions, lifecycle snapshots, retirement pipeline
- **Obsolescence mart** — exposure facts, remediation progress, EOS/EOL timelines
- **Vulnerability mart** — finding-level facts, daily snapshots, aging analysis
- Mart exposure to each consumption channel
- Full rebuild guarantee with a single dbt command

### `07-consumption-portal.md` — Unified entry point
- Frontend stack (Angular 18+, NgRx, Material, BNP Paribas design tokens)
- Application structure and feature module layout
- Backend microservices inventory (gateway, BFF, catalog API, dashboard API, mart APIs, LLM API, IAM bridge, request service)
- Standard Spring Boot service skeleton and cross-cutting requirements
- `APM_PORTAL` Oracle schema (user profiles, dashboards, tiles, requests, audit)
- Authentication flow (MYIAM OIDC) and platform role model (`ROLE_VIEWER` → `ROLE_ADMIN`)
- Row-level security mechanism via Oracle VPD
- Personalized dashboards by role and tile-type catalogue
- Service catalogue UI design

### `08-consumption-channels.md` — BI, API, and LLM channels
- Side-by-side channel comparison
- **BI canal:** Power BI workspaces per mart, semantic models, embedded tiles, export service, ad-hoc self-service reporting
- **API canal:** REST endpoint shapes, OAuth2 scopes, third-party client onboarding via Camunda, versioned interface contracts with Pact testing, companion file-drop exposure
- **LLM canal:** RAG architecture with Oracle 23ai vector search, prompt assembly flow, guardrails (scope, PII, hallucination, prompt injection), interaction logging table, golden-question regression evaluation
- Cross-channel contract: same definitions, same freshness, same security

### `09-orchestration.md` — Workflow & job execution
- Layered orchestration model (Airflow for scheduled batch, Temporal for event-driven & long-running, Spring Batch for per-job logic, Camunda for human workflows)
- Side-by-side Airflow vs Temporal comparison and decision tree for which to use
- Airflow DAG inventory (`DAG_INGEST_*`, `DAG_RAW_TO_SSOT_*`, `DAG_REFRESH_*`, `DAG_FILE_EXPORT_*`, `DAG_RECONCILIATION_*`)
- Temporal workflow inventory (`WF_INGEST_MYIAM_CDC`, `WF_INGEST_DEVOPS_WEBHOOK`, `WF_EXPORT`, `WF_REPROCESS_*`)
- DAG / workflow design rules and repository layouts
- Spring Batch job skeleton and the 8-step Raw → SSOT pattern
- PySpark override rule for high-volume processing
- Camunda 8 process inventory (DQ exception review, dedup review, schema changes, onboarding, access requests, etc.) and how it's called from either orchestrator
- End-to-end scheduling matrix (data ingested at 02:00 visible in marts by 06:00 CET)
- Layered failure handling (retry → skip → compensation → incident → alert) and backfill mechanism

### `10-security-governance-operations.md` — Transversal concerns
- **Part A — Security:** MYIAM SSO, RBAC with platform roles and API scopes, Oracle VPD row-level security with example policy, sensitive-data masking, audit log architecture with 10-year archival
- **Part B — Governance & Quality:** stewardship model, reconciliation jobs and cross-channel reconciliation, cross-domain conflict resolution via authoritative source ranking, data quality framework across six dimensions (completeness, uniqueness, validity, consistency, accuracy, timeliness)
- **Part C — Operations:** Prometheus + Grafana metrics with standard `apmindus.*` metric names, ELK structured logging, OpenTelemetry tracing, alerting matrix, ServiceNow incident integration, environment provisioning via Terraform, environment refresh masking pipeline, documentation locations and ADR practice

### `11-tech-stack-reference.md` — Pinned versions & conventions
- Pinned language and runtime versions (Java 21 LTS, Spring Boot 3.3, Angular 18 LTS, Oracle 23ai, Temporal 1.24+, Camunda 8.5+, etc.)
- Java / Spring Boot library catalogue across core, data access, observability, resilience, orchestration, messaging, cloud, testing, API doc
- Angular library catalogue
- Polyrepo layout with shared `cib-apmindus-common-java` and `cib-apmindus-common-angular`
- Standard Spring Boot service skeleton structure
- Coding conventions (Java, TypeScript, SQL, dbt)
- CI/CD pipeline stages and branching strategy
- Naming convention summary table
- Quality gates per environment promotion
- Non-functional targets (mart refresh window, portal load p95, API p95, LLM p95, RTO, RPO, availability)
- Glossary of platform terms

---

## How to use this set

1. **Read `00-README.md`** to absorb conventions and the open decisions tracker.
2. **Read `01-architecture-overview.md`** to internalize the data flow and inter-layer contracts.
3. **For implementation work**, open the file matching the layer you're building, then cross-reference `11-tech-stack-reference.md` for versions and `10-security-governance-operations.md` for transversal requirements.
4. **Treat every `[CONTRACT]` block as a hard interface** — it defines the input/output schema between layers and must not drift.
5. **Treat every `[OPEN-DECISION]` flag as a non-blocker for code generation** — surface a TODO and escalate rather than guessing.

---

## Open decisions tracker

| ID | Description | Impact |
|---|---|---|
| OD-01 | Continuity portal placement (inside Consumption Portal or external) | Scope of portal |
| OD-02 | AppSec / Sofia migration path | Vulnerability mart sourcing |
| OD-03 | Marts materialized in Oracle only, or mirrored to Delta Lake for heavy BI | Cost / performance trade-off |
| OD-04 | Apache Atlas vs Oracle Data Catalog for the semantic catalogue UI | Catalogue tooling |

---

## Status

Phase 1 specifications — ready for downstream implementation. Versioned through Git history; substantive changes recorded as ADRs in `cib-apmindus-architecture/adr/`.
