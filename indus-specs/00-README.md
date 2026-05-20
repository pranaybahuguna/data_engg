# APM Indus — Data Platform Technical Specifications

> **Purpose of this document set.** These specifications describe the target architecture for the **APM Indus** (Application Portfolio Management Industrialization) data platform within the CIB IT Factory programme. They are written to be consumed by a downstream implementation agent (human or AI) responsible for building, configuring, or generating code/infrastructure for the platform.
>
> Treat each file as a contract. Where a decision is open, it is explicitly flagged as `[OPEN-DECISION]`.

---

## 1. Scope

The platform consolidates IT and application data from 13 source systems into a layered analytical data platform and exposes it through a unified consumption portal with three channels: BI, API, and LLM.

The architecture follows a **medallion pattern** (Raw → Integrated → Semantic → Marts) with three transversal concerns (Security & Access, Governance & Quality, Operations & Observability).

The reference architecture diagram is provided separately (`Application architecture` — see project assets). These specs verbalize and extend every block of that diagram.

---

## 2. File index

| # | File | Purpose |
|---|------|---------|
| 00 | `00-README.md` | This index and global conventions |
| 01 | `01-architecture-overview.md` | End-to-end layered architecture, data flow, contracts between layers |
| 02 | `02-source-systems-and-ingestion.md` | The 13 sources, ingestion patterns, connector framework |
| 03 | `03-raw-landing-zone.md` | Immutable raw storage layout, partitioning, audit trail |
| 04 | `04-integrated-warehouse-ssot.md` | Asset-centric SSOT model, deduplication, historization, DQ |
| 05 | `05-semantic-layer.md` | Business entities, metrics, data catalogue, LLM context |
| 06 | `06-data-marts.md` | Inventory, Lifecycle, Obsolescence, Vulnerability marts |
| 07 | `07-consumption-portal.md` | Angular + Spring Boot + Oracle portal specification |
| 08 | `08-consumption-channels.md` | BI canal, API canal, LLM canal (IA canal) |
| 09 | `09-orchestration.md` | Temporal + Spring Batch + Camunda orchestration design |
| 10 | `10-security-governance-operations.md` | Transversal concerns (3 bottom blocks of the diagram) |
| 11 | `11-tech-stack-reference.md` | Versions, libraries, conventions, repo layout, CI/CD |

---

## 3. Reference technology stack (summary)

| Concern | Technology | Notes |
|---|---|---|
| Frontend (all UIs) | **Angular 18+** (TypeScript 5.x) | Org reference |
| Backend services | **Java 21 LTS + Spring Boot 3.3+** | Org reference |
| Operational / portal DB | **Oracle 23ai** | Org reference |
| Analytical SSOT / Semantic / Marts | **Oracle 23ai** (relational + JSON + Vector) | See §11 for sizing thresholds where PySpark/Delta is required |
| Raw landing zone | **Azure Data Lake Storage Gen2** | Immutable object store; non-negotiable for raw |
| Heavy transformation engine | **Apache Spark (PySpark) on Azure Synapse / Databricks** | Used only where Java/Spring Batch is insufficient (volumes > 100M rows/run) |
| SQL transformations | **dbt-oracle** | Semantic + marts layer transformations |
| Scheduled batch pipelines | **Apache Airflow 2.10+** | DAG-based scheduling for all cron-driven flows |
| Event-driven & long-running workflows | **Temporal (Java SDK)** | Durable state, signals; Kafka consumers, webhooks, async exports, long backfills |
| Job execution | **Spring Batch 5** | Per-job logic, restartability, chunk processing |
| Human / governance workflows | **Camunda 8** | Data steward approvals, DQ exception escalations |
| API gateway | **Spring Cloud Gateway** | |
| Identity | **MYIAM** (federated) + **Keycloak** for service tokens | |
| Data catalogue | **Apache Atlas** | Open-source; lineage from dbt + Spark |
| BI tool | **Power BI** | Reads from Oracle via on-prem gateway |
| Vector store (LLM canal) | **Oracle 23ai AI Vector Search** | Native; no external vector DB needed |
| Observability | **Prometheus + Grafana + ELK** | |
| CI/CD | Org **DevOps Platform** (existing) | GitLab/Jenkins-based |
| Container orchestration | **Kubernetes** (on-prem or AKS) | |

---

## 4. Global naming conventions

### 4.1 Code & repositories
- Repos: `cib-apmindus-<component>` (e.g. `cib-apmindus-ingestion-goldenapp`, `cib-apmindus-portal-ui`, `cib-apmindus-mart-vulnerability`)
- Java packages: `com.bnpparibas.cib.apmindus.<component>.<subdomain>`
- Angular projects: `apmindus-<feature>` modules within a single workspace

### 4.2 Database (Oracle)
- Schemas: `APM_RAW_<source>`, `APM_SSOT`, `APM_SEM`, `APM_MART_<domain>`, `APM_PORTAL`, `APM_OPS`
- Tables: `T_<entity_in_singular>` (e.g. `T_APPLICATION`, `T_SERVER`, `T_VULNERABILITY`)
- Historization columns (mandatory on SSOT tables): `VALID_FROM`, `VALID_TO`, `IS_CURRENT`, `SRC_HASH`, `LOAD_TS`, `SRC_SYSTEM`
- Surrogate keys: `<entity>_SK` (NUMBER, GENERATED ALWAYS AS IDENTITY)
- Business keys: `<entity>_BK` (VARCHAR2)

### 4.3 Storage (ADLS Gen2)
- Container: `apmindus-raw`
- Path: `/raw/<source_system>/<dataset>/ingestion_date=YYYY-MM-DD/<file>.<ext>`
- Format priority: Parquet > Avro > CSV > JSON > native source format

### 4.4 APIs
- Base path: `/api/apmindus/v1/<resource>`
- All endpoints OpenAPI 3.1 documented
- Standard error contract per `Problem Details for HTTP APIs` (RFC 9457)

### 4.5 Workflows
- Airflow DAG names: `DAG_<LAYER>_<PURPOSE>` (e.g. `DAG_INGEST_GOLDENAPP_APPLICATIONS`, `DAG_REFRESH_MARTS`)
- Temporal workflows: `WF_<PURPOSE>` (e.g. `WF_INGEST_MYIAM_CDC`, `WF_EXPORT`)
- Temporal task queues: `apmindus-<purpose>` (e.g. `apmindus-cdc`, `apmindus-export`)
- Spring Batch job names: `JOB_<LAYER>_<PURPOSE>` (e.g. `JOB_RAW_GOLDENAPP_INGEST`)
- Camunda process keys: `process_<domain>_<action>` (e.g. `process_dq_exception_review`)

---

## 5. How to consume these specs (for the implementation agent)

1. **Start with `01-architecture-overview.md`** to internalize the data flow and inter-layer contracts.
2. **For each implementation task**, read the file matching the layer you're working on, then cross-reference `11-tech-stack-reference.md` for versions and `10-security-governance-operations.md` for transversal requirements.
3. **Treat every `[CONTRACT]` block as a hard interface** — it defines the input/output schema between layers and must not drift.
4. **Treat every `[OPEN-DECISION]` flag as a non-blocker for code generation** — the agent should produce a TODO and surface it back to the architect (Pranay) rather than guess.
5. **Acceptance criteria** are listed at the end of each layer file under `## Done criteria`.

---

## 6. Conventions for the agent's outputs

- Generated code must include javadoc / tsdoc on all public classes/methods.
- All SQL DDL must be idempotent (`CREATE TABLE IF NOT EXISTS`, or split into `create` + `alter` migration scripts under `db/migrations/V<n>__<desc>.sql` using Flyway).
- All Spring Boot services must expose `/actuator/health`, `/actuator/metrics`, `/actuator/info`.
- All transformations must emit lineage events to Atlas (via Spark/dbt connectors).
- No hardcoded credentials, endpoints, or environment-specific values — use Spring profiles + Vault.

---

## 7. Open decisions tracker

| ID | Description | Owner | Impact |
|---|---|---|---|
| OD-01 | Continuity portal placement (inside Consumption Portal or external) | Architecture task force | Scope of portal |
| OD-02 | AppSec / Sofia migration path | Pranay + GRC | Vulnerability mart sourcing |
| OD-03 | Whether marts are materialized in Oracle only, or mirrored to Delta Lake for heavy BI | Pranay | Cost / perf trade-off |
| OD-04 | Atlas vs. Oracle Data Catalog for the semantic catalogue | Pranay | Cataloguing tooling |
