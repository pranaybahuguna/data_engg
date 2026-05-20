# 04 — Integrated Layer / Data Warehouse (SSOT)

> Implements the **INTEGRATED LAYER — DATA WAREHOUSE (SSOT)** block. Global asset-centric model, unified, reliable, historized — the Single Source Of Truth.

## 1. Mission

After this layer, every downstream consumer (Semantic, Marts, Portal, BI, API, LLM) trusts a **single reconciled representation** of each business entity. No consumer ever needs to query the source systems directly again.

The SSOT answers questions like: "What is the authoritative record for application `APP-001234` right now? What was it on 1 March 2025? Which source contributed which attribute?"

---

## 2. Physical implementation

- **Engine**: Oracle 23ai (Enterprise Edition with Partitioning and Advanced Compression options)
- **Schema**: `APM_SSOT`
- **Tablespace**: `TBS_APM_SSOT_DATA`, `TBS_APM_SSOT_IDX` (separated)
- **Compression**: HCC `QUERY HIGH` on historized partitions
- **Partitioning**: range-partitioned on `LOAD_TS` (monthly) for large fact-like SSOT tables

---

## 3. Conceptual model

The SSOT is **asset-centric**. The platform's core concept is the **Asset** (any tracked IT element: application, server, database, API, vulnerability, identity, control, etc.). Assets relate to each other through typed relationships.

### 3.1 Core entities (singular, normalized)

| Entity | Description | Primary sources |
|---|---|---|
| `T_APPLICATION` | Business or technical application | GoldenApp, OPAL, API Ref |
| `T_SERVER` | Physical / virtual server | CMDB, ServiceNow |
| `T_DATABASE` | Database instance | CMDB |
| `T_API` | Internal / external API | API Ref, DevOps Platform |
| `T_DEPLOYMENT` | Application deployment unit | DevOps Platform |
| `T_VULNERABILITY` | Known vulnerability instance | (AppSec/Sofia — pending OD-02) |
| `T_OBSOLESCENCE_ITEM` | Obsolete technology component | OBSO Tracker |
| `T_IDENTITY` | Person / service identity | MYIAM |
| `T_ROLE` | Access role | MYIAM |
| `T_INCIDENT` | ITSM incident | ServiceNow |
| `T_CHANGE` | ITSM change | ServiceNow |
| `T_CONTROL` | Internal control | ABACUS, IC Portal |
| `T_DATA_PROCESSING` | DPR entry | DPR |
| `T_ORG_UNIT` | Organizational unit (reference) | REFWEB |
| `T_GEOGRAPHY` | Geographic dimension (reference) | REFWEB |

### 3.2 Core relationships (each in its own associative table)
- `T_REL_APP_SERVER` — application hosted on servers
- `T_REL_APP_DATABASE` — application uses databases
- `T_REL_APP_API` — application exposes/consumes APIs
- `T_REL_APP_VULNERABILITY` — application affected by vulnerabilities
- `T_REL_APP_OBSOLESCENCE` — application contains obsolete components
- `T_REL_APP_CONTROL` — controls applicable to application
- `T_REL_IDENTITY_ROLE` — identity-role assignments
- `T_REL_APP_ORG_UNIT` — application owned/managed by org unit

All relationships are also **historized** with `VALID_FROM` / `VALID_TO`.

---

## 4. Layered modelling (per diagram)

The diagram lists six sub-components for the integrated layer. Each maps to an artifact below.

### 4.1 Conceptual & logical data model
- Stored as a **PlantUML** + **dbdiagram.io** asset in `cib-apmindus-data-model/`
- Reviewed and signed off by domain stewards
- Versioned (`v1.0`, `v1.1`, ...) — changes require ADR (Architecture Decision Record)

### 4.2 Unified physical data model
- Materialized as Oracle DDL under `cib-apmindus-data-model/sql/ssot/`
- Generated from the logical model via Liquibase / Flyway forward-only migrations
- Naming per `00-README.md §4.2`

### 4.3 Asset deduplication
- Each entity has a **matching key strategy** documented in `T_DEDUP_RULE_<entity>`:
  - Deterministic match (e.g., `applicationId` is the same)
  - Probabilistic match (e.g., name + owner + environment fuzzy match)
- Implemented as Spring Batch step with deterministic phase first, probabilistic phase second
- Probabilistic matches above threshold → auto-merge; below threshold → Camunda steward review queue
- Match decisions persisted in `APM_SSOT.T_DEDUP_DECISION` for audit and re-application

### 4.4 Complete historization (SCD Type 2)

Mandatory columns on every SSOT entity table:

```sql
SK                  NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
BK                  VARCHAR2(200) NOT NULL,           -- business key
... business attributes ...
VALID_FROM          TIMESTAMP NOT NULL,
VALID_TO            TIMESTAMP DEFAULT TIMESTAMP '9999-12-31 23:59:59' NOT NULL,
IS_CURRENT          CHAR(1) DEFAULT 'Y' NOT NULL CHECK (IS_CURRENT IN ('Y','N')),
SRC_SYSTEM          VARCHAR2(50) NOT NULL,
SRC_RUN_ID          VARCHAR2(36) NOT NULL,
SRC_RECORD_ID       VARCHAR2(200),
SRC_HASH            VARCHAR2(64) NOT NULL,            -- SHA-256 of source payload
LOAD_TS             TIMESTAMP DEFAULT SYSTIMESTAMP NOT NULL,
LAST_UPDATED_TS     TIMESTAMP
```

A new version is inserted when `SRC_HASH` changes; previous current row's `VALID_TO` is set and `IS_CURRENT` becomes `N`.

### 4.5 Data quality rules

DQ rules are **first-class, declarative artifacts**, not hardcoded in transformations.

#### Rule definition table
```sql
CREATE TABLE APM_SSOT.T_DQ_RULE (
  RULE_ID         VARCHAR2(50) PRIMARY KEY,
  ENTITY          VARCHAR2(100) NOT NULL,
  RULE_NAME       VARCHAR2(200) NOT NULL,
  RULE_TYPE       VARCHAR2(30)  NOT NULL,   -- NOT_NULL | UNIQUE | RANGE | REGEX | FK | CUSTOM_SQL
  EXPRESSION      CLOB,                     -- SQL or rule body
  SEVERITY        VARCHAR2(10)  NOT NULL,   -- ERROR | WARN | INFO
  ACTION          VARCHAR2(20)  NOT NULL,   -- REJECT | QUARANTINE | LOG
  OWNER           VARCHAR2(100),            -- data steward
  ACTIVE          CHAR(1) DEFAULT 'Y',
  CREATED_AT      TIMESTAMP,
  UPDATED_AT      TIMESTAMP
);
```

#### Exception table
```sql
CREATE TABLE APM_OPS.T_DQ_EXCEPTION (
  EXCEPTION_ID    VARCHAR2(36) PRIMARY KEY,
  RULE_ID         VARCHAR2(50) NOT NULL,
  ENTITY          VARCHAR2(100) NOT NULL,
  SRC_RUN_ID      VARCHAR2(36)  NOT NULL,
  RECORD_PAYLOAD  CLOB,                     -- JSON of the offending record
  MESSAGE         VARCHAR2(2000),
  STATUS          VARCHAR2(20),             -- OPEN | IN_REVIEW | RESOLVED | WAIVED
  CREATED_AT      TIMESTAMP,
  RESOLVED_AT     TIMESTAMP,
  RESOLVED_BY     VARCHAR2(100),
  CAMUNDA_PROC_ID VARCHAR2(100)
);
```

DQ rules are evaluated during the Raw → SSOT step. `REJECT` rules block the offending row from entering SSOT; `QUARANTINE` rules let it in but flag it; `LOG` rules only record.

### 4.6 Shared repository

A small set of universally-used reference tables co-located in SSOT but logically transversal:

- `T_REF_CALENDAR` — business days, fiscal periods (loaded from REFWEB)
- `T_REF_CURRENCY` — currency master + FX rates
- `T_REF_GEOGRAPHY` — country / region / city hierarchy
- `T_REF_ORG_UNIT` — global org structure
- `T_REF_LIFECYCLE_STATE` — enumeration of lifecycle states across asset types

---

## 5. Loading pattern (Raw → SSOT)

```
Raw Parquet (run_id)
        │
        ▼
[1] Spring Batch step  — Read & validate against registry schema
        │
        ▼
[2] Spring Batch step  — Standardize (encoding, types, nulls)
        │
        ▼
[3] Spring Batch step  — Apply DQ rules
        │      ├── REJECT → APM_OPS.T_DQ_EXCEPTION
        │      └── pass-through
        ▼
[4] Spring Batch step  — Dedup against existing SSOT + within-batch dedup
        │      └── Ambiguous matches → Camunda steward review
        ▼
[5] Spring Batch step  — SCD Type 2 merge (Oracle MERGE statement)
        │
        ▼
[6] Spring Batch step  — Emit lineage to Atlas, update T_INGESTION_RUN
```

The whole pipeline is wrapped as an **Airflow DAG** `DAG_RAW_TO_SSOT_<entity>` (scheduled to run after upstream ingest DAGs succeed). Each Spring Batch step is restartable; the DAG handles cross-step orchestration. For long-running reprocessing of historical slices, a Temporal workflow `WF_REPROCESS_<entity>` wraps the same Spring Batch jobs with durable state.

> **Volume thresholds**: if a step's input exceeds **100M rows** or **50 GB**, the step is implemented in **PySpark on Synapse / Databricks** instead of Spring Batch, but with the same idempotency contract.

---

## 6. SSOT as the canonical query target

- All Semantic and Mart transformations read **only from SSOT**, never from Raw.
- For ad-hoc analyst access (rare, audited), Oracle role `APM_SSOT_READER` grants `SELECT` with row-level security based on org-unit ownership.

---

## 7. SCD-aware querying helpers

To shield consumers from historization mechanics, two helper views are provided per entity:

- `V_<entity>_CURRENT` — `WHERE IS_CURRENT = 'Y'`
- `V_<entity>_AS_OF(d)` — table function returning the state of the entity as of date `d`

Example:
```sql
CREATE OR REPLACE VIEW APM_SSOT.V_APPLICATION_CURRENT AS
SELECT * FROM APM_SSOT.T_APPLICATION WHERE IS_CURRENT = 'Y';
```

---

## Done criteria

1. All 15 core SSOT entity tables + their relationship tables exist with full historization columns.
2. Logical and physical data models documented and signed off by domain stewards.
3. DQ rules registered for every entity with at least: BK not-null, BK uniqueness on current, foreign-key referential checks.
4. Deduplication strategy implemented and exercised on at least 3 entities (`T_APPLICATION`, `T_SERVER`, `T_IDENTITY`).
5. SCD Type 2 verified end-to-end: known-changing source record produces a new version with correct `VALID_FROM` / `VALID_TO`.
6. Lineage from Raw to SSOT visible in Atlas.
