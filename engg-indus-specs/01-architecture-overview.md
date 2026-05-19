# 01 — Architecture Overview

## 1. Layered architecture

The platform is composed of **seven horizontal functional layers** (top to bottom) plus **three transversal layers**.

```
┌────────────────────────────────────────────────────────────────────────┐
│  SOURCES (13 systems)                                                   │
│  GoldenApp · ABACUS · DPR · OBSO Tracker · OPAL · REFWEB · MYIAM        │
│  ServiceNow · API Ref · IC Portal · CMDB · DevOps Platform · Data Capt. │
└────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────────────┐
│  L1 · ACQUISITION & INTEGRATION                                         │
│  Connectors · Orchestration · Error handling · Hist. archiving · X-ref  │
└────────────────────────────────────────────────────────────────────────┘
                              │ Ingestion
                              ▼
┌────────────────────────────────────────────────────────────────────────┐
│  L2 · RAW LAYER — LANDING ZONE (ADLS Gen2)                              │
│  Immutable, timestamped, no business logic                              │
└────────────────────────────────────────────────────────────────────────┘
                              │ Cleaning, deduplication, reconciliation
                              ▼
┌────────────────────────────────────────────────────────────────────────┐
│  L3 · INTEGRATED LAYER — DATA WAREHOUSE / SSOT (Oracle 23ai)            │
│  Asset-centric, unified, historized                                     │
└────────────────────────────────────────────────────────────────────────┘
                              │ View, transformation
                              ▼
┌────────────────────────────────────────────────────────────────────────┐
│  L4 · SEMANTIC LAYER (Oracle views + dbt + Atlas)                       │
│  Business entities · Metrics · Catalogue · LLM context                  │
└────────────────────────────────────────────────────────────────────────┘
                              │ Aggregation, indicators
                              ▼
┌────────────────────────────────────────────────────────────────────────┐
│  L5 · DATA MARTS (Oracle 23ai — dimensional)                            │
│  Inventory · Lifecycle · Obsolescence · Vulnerability                   │
└────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌────────────────────────────────────────────────────────────────────────┐
│  L6 · CONSUMPTION PORTAL — UNIFIED ENTRY POINT (Angular + Spring Boot)  │
│  Authenticated · Role-based · Catalogue · Personalized dashboards       │
└────────────────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┼─────────────┐
                ▼             ▼             ▼
        ┌────────────┐ ┌──────────────┐ ┌─────────────┐
        │ L7a · BI   │ │ L7b · API    │ │ L7c · LLM   │
        │ (Power BI, │ │ (REST,       │ │ (NL Query,  │
        │  Angular)  │ │  3rd party)  │ │  Vector RAG)│
        └────────────┘ └──────────────┘ └─────────────┘

═══════════════════════ TRANSVERSAL ═══════════════════════
  T1 · Security & Access    │ Row-level · Audit · RBAC
  T2 · Governance & Quality │ Reconciliation · Stewardship · DQ
  T3 · Operations & Obs.    │ Monitoring · Incidents · Env · Docs
```

---

## 2. Data flow contracts between layers

Each transition is governed by a strict contract. The implementation agent must enforce these.

### 2.1 `[CONTRACT]` Source → Raw
- **Trigger**: schedule (Temporal cron) or event (file drop / webhook)
- **Payload**: raw, unmodified from source
- **Storage path**: `/raw/<source>/<dataset>/ingestion_date=YYYY-MM-DD/<run_id>/<file>.<ext>`
- **Metadata sidecar**: `_metadata.json` per file with `{run_id, source_system, dataset, extraction_ts, source_record_count, checksum_sha256, schema_version}`
- **No transformation allowed.** Type coercion, deduplication, joins, or business rules are forbidden at this stage.

### 2.2 `[CONTRACT]` Raw → SSOT
- **Trigger**: Temporal workflow `WF_RAW_TO_SSOT_<dataset>` invoked after raw ingestion success
- **Inputs**: latest raw file(s) for the dataset
- **Processing**:
  1. Schema validation against registered Avro/JSON schema
  2. Cleaning (whitespace, encoding, null normalization)
  3. Deduplication on business keys
  4. Reconciliation against existing SSOT (asset matching)
  5. SCD Type 2 historization with `VALID_FROM` / `VALID_TO` / `IS_CURRENT`
  6. Data quality rule evaluation (rejections → DQ exception queue)
- **Outputs**: rows inserted/updated in `APM_SSOT.T_*`; DQ exceptions into `APM_OPS.T_DQ_EXCEPTION`
- **Idempotency**: re-running for the same `run_id` must be a no-op.

### 2.3 `[CONTRACT]` SSOT → Semantic
- **Engine**: dbt-oracle models materialized as Oracle views (`APM_SEM.V_*`) or materialized views (`APM_SEM.MV_*`)
- **No row updates** — semantic layer is purely transformational and re-buildable
- **Each model must declare**: business entity name, owning domain, lineage (sources), tests (uniqueness, not-null, accepted values)

### 2.4 `[CONTRACT]` Semantic → Marts
- **Engine**: dbt-oracle models materialized as Oracle tables (`APM_MART_<domain>.F_*` facts, `D_*` dimensions) refreshed on schedule
- **Pattern**: dimensional (star schema) — facts at appropriate grain, conformed dimensions where possible
- **Fully rebuildable** from semantic + SSOT; no mart holds data not derivable from upstream

### 2.5 `[CONTRACT]` Marts → Consumption
- **For BI canal**: Power BI semantic model reads marts via Oracle gateway; row-level security applied via Oracle VPD policies
- **For API canal**: Spring Boot services expose marts through resource endpoints with OpenAPI contracts
- **For LLM canal**: vector embeddings of semantic + mart content stored in `APM_SEM.T_VECTOR_CONTEXT`, queried by LLM service

---

## 3. Source-to-mart traceability

Every record in a data mart must be traceable back to its raw source via lineage metadata.

- Each row in SSOT carries `SRC_SYSTEM`, `SRC_RUN_ID`, `SRC_RECORD_ID`, `SRC_HASH`.
- Each row in a mart references the SSOT surrogate keys it was derived from.
- Apache Atlas captures the dataset/column-level lineage from dbt models and Spark jobs.

---

## 4. Environment topology

| Environment | Purpose | Data |
|---|---|---|
| `DEV` | Developer integration | Synthetic + anonymized sample |
| `QUA` | QA / UAT | Anonymized production extract |
| `PRE` | Pre-production | Production-like, masked |
| `PRD` | Production | Real data |

Each environment is fully isolated: separate Oracle pluggable databases (PDBs), separate ADLS containers, separate Temporal namespaces, separate Kubernetes namespaces.

---

## 5. Layer ownership (RACI summary)

| Layer | Implementation | Run/Ops | Data ownership |
|---|---|---|---|
| Acquisition | Platform team | Platform team | Source system owners |
| Raw | Platform team | Platform team | Platform team |
| SSOT | Platform team | Platform team | Domain stewards (per entity) |
| Semantic | Platform team + Domain leads | Platform team | Domain stewards |
| Marts | Domain teams | Platform team | Domain product owners |
| Portal | Product team | Platform team | Product team |
| BI / API / LLM | Channel teams | Platform team | Channel owners |

---

## Done criteria

A layer is considered complete when:
1. Its DDL / code is deployed across DEV / QUA / PRE / PRD.
2. All `[CONTRACT]` blocks for incoming and outgoing edges are enforced and tested.
3. Lineage events are emitted to Atlas.
4. Observability hooks are wired (logs to ELK, metrics to Prometheus, traces to Tempo/Jaeger).
5. Security policies (RBAC, RLS, audit) are applied per `10-security-governance-operations.md`.
