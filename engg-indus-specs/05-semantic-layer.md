# 05 — Semantic Layer

> Implements the **SEMANTIC LAYER** block. Business translation, centralized metrics, data catalogue, and LLM context preparation.

## 1. Purpose

SSOT speaks in technical, source-derived terms. The Semantic Layer **translates SSOT into business language** and centralizes the definitions, metrics, and lineage that every consumer (BI / API / LLM) shares. It is the single place where "What is an *active application*?" or "How do we count *critical vulnerabilities*?" is defined.

The layer is **purely transformational and rebuildable** — no source-of-truth data lives here.

---

## 2. Physical implementation

- **Schema**: `APM_SEM`
- **Engine**: Oracle 23ai
- **Materialization strategy**:
  - **Views** (`V_*`) for lightweight transformations
  - **Materialized views** (`MV_*`) for heavy aggregations refreshed on schedule
  - **Tables** (`T_*`) reserved for the data catalogue, metric registry, and vector context (which need indexing and CRUD operations)

- **Tooling**: **dbt-oracle** orchestrates all view/MV definitions. dbt project in repo `cib-apmindus-semantic`.

---

## 3. Four sub-components (per diagram)

### 3.1 Business entity layer

Each business entity is a `V_<EntityBusinessName>` view that joins the relevant SSOT tables and exposes **business-named attributes**.

#### Example: business view for "Application"

```sql
-- models/semantic/application/v_application.sql  (dbt)
{{ config(materialized='view') }}

SELECT
    a.SK                          AS application_id,
    a.BK                          AS application_code,
    a.NAME                        AS application_name,
    a.STATUS                      AS lifecycle_status,
    ou.NAME                       AS owning_business_unit,
    geo.COUNTRY_CODE              AS primary_country,
    CASE WHEN a.STATUS = 'ACTIVE'
         THEN 'Y' ELSE 'N' END    AS is_active,
    a.VALID_FROM                  AS effective_from,
    a.VALID_TO                    AS effective_to,
    a.IS_CURRENT                  AS is_current
FROM   {{ source('ssot', 't_application') }} a
LEFT JOIN {{ source('ssot', 't_rel_app_org_unit') }} rel
       ON rel.APP_SK = a.SK AND rel.IS_CURRENT = 'Y'
LEFT JOIN {{ source('ssot', 't_ref_org_unit')      }} ou
       ON ou.SK = rel.ORG_UNIT_SK
LEFT JOIN {{ source('ssot', 't_ref_geography')     }} geo
       ON geo.SK = a.GEOGRAPHY_SK
WHERE a.IS_CURRENT = 'Y'
;
```

#### Standard business entities to deliver
- `V_APPLICATION`
- `V_SERVER`
- `V_DATABASE`
- `V_API`
- `V_DEPLOYMENT`
- `V_VULNERABILITY`
- `V_OBSOLESCENCE_ITEM`
- `V_INCIDENT`
- `V_CHANGE`
- `V_CONTROL`
- `V_IDENTITY`
- `V_ORG_UNIT`
- Each entity also gets a `V_<entity>_HISTORY` view for time-travel access (drops the `IS_CURRENT = 'Y'` filter).

### 3.2 Centralized metrics

Metrics are registered **once** with a name, definition, formula, and owner. No dashboard or report defines its own metric.

#### Metric registry table
```sql
CREATE TABLE APM_SEM.T_METRIC (
  METRIC_ID         VARCHAR2(80) PRIMARY KEY,           -- e.g. METRIC_APP_ACTIVE_COUNT
  METRIC_NAME       VARCHAR2(200) NOT NULL,
  DOMAIN            VARCHAR2(50)  NOT NULL,             -- INVENTORY | LIFECYCLE | OBSOLESCENCE | VULNERABILITY | CROSS
  DESCRIPTION       CLOB,
  BUSINESS_DEF      CLOB,                               -- Plain-language definition
  FORMULA_SQL       CLOB,                               -- The canonical SQL expression
  GRAIN             VARCHAR2(100),                      -- e.g. "1 row per application"
  UNIT              VARCHAR2(50),                       -- COUNT | RATIO | DAYS | PERCENT
  REFRESH_CADENCE   VARCHAR2(20),                       -- REAL_TIME | HOURLY | DAILY
  OWNER             VARCHAR2(100),                      -- steward
  TAGS              VARCHAR2(500),                      -- comma-separated
  VERSION           VARCHAR2(20),
  ACTIVE            CHAR(1) DEFAULT 'Y',
  CREATED_AT        TIMESTAMP,
  UPDATED_AT        TIMESTAMP
);
```

#### Metric materialization
Each metric is also implemented as a dbt model under `models/semantic/metrics/`. Pattern:

```sql
-- models/semantic/metrics/m_app_active_count.sql
{{ config(materialized='view', tags=['metric','inventory']) }}
SELECT COUNT(*) AS value
FROM   {{ ref('v_application') }}
WHERE  is_active = 'Y'
```

A registry row references the model name. Marts then call `SELECT value FROM m_app_active_count` rather than recomputing.

#### Required initial metrics (Phase 1)
| Metric ID | Domain | Description |
|---|---|---|
| `METRIC_APP_ACTIVE_COUNT` | Inventory | Count of active applications |
| `METRIC_APP_BY_LIFECYCLE_STATE` | Lifecycle | Application count by lifecycle state |
| `METRIC_APP_OBSO_EXPOSURE` | Obsolescence | Applications using obsolete components |
| `METRIC_APP_VULN_CRITICAL` | Vulnerability | Applications with at least one critical vulnerability |
| `METRIC_VULN_OPEN_BY_SEVERITY` | Vulnerability | Open vulnerabilities by severity |
| `METRIC_SERVER_EOS_RISK` | Obsolescence | Servers past or near end-of-support |
| `METRIC_APP_INCIDENT_RATE` | Cross | Incidents per active application, last 90 days |

### 3.3 Data catalogue

Two-pronged: a **runtime catalogue** (queryable by services) and an **enterprise catalogue UI** (Apache Atlas).

#### Runtime catalogue tables (`APM_SEM.T_CATALOG_*`)
```sql
CREATE TABLE APM_SEM.T_CATALOG_DATASET (
  DATASET_ID       VARCHAR2(80) PRIMARY KEY,
  NAME             VARCHAR2(200) NOT NULL,
  LAYER            VARCHAR2(20)  NOT NULL,    -- SSOT | SEMANTIC | MART
  SCHEMA_NAME      VARCHAR2(100),
  OBJECT_NAME      VARCHAR2(100),
  DESCRIPTION      CLOB,
  OWNER            VARCHAR2(100),
  CLASSIFICATION   VARCHAR2(50),              -- PUBLIC | INTERNAL | CONFIDENTIAL | RESTRICTED
  PII_FLAG         CHAR(1),                   -- Y | N
  TAGS             VARCHAR2(500),
  CREATED_AT       TIMESTAMP,
  UPDATED_AT       TIMESTAMP
);

CREATE TABLE APM_SEM.T_CATALOG_FIELD (
  FIELD_ID         VARCHAR2(120) PRIMARY KEY,
  DATASET_ID       VARCHAR2(80)  NOT NULL REFERENCES APM_SEM.T_CATALOG_DATASET,
  FIELD_NAME       VARCHAR2(100) NOT NULL,
  DATA_TYPE        VARCHAR2(50),
  BUSINESS_DEF     CLOB,
  EXAMPLE_VALUE    VARCHAR2(500),
  IS_NULLABLE      CHAR(1),
  PII_FLAG         CHAR(1),
  TAGS             VARCHAR2(500)
);

CREATE TABLE APM_SEM.T_CATALOG_LINEAGE (
  LINEAGE_ID       VARCHAR2(36) PRIMARY KEY,
  UPSTREAM_FIELD   VARCHAR2(120) NOT NULL,
  DOWNSTREAM_FIELD VARCHAR2(120) NOT NULL,
  TRANSFORMATION   CLOB,
  JOB_NAME         VARCHAR2(200),
  CAPTURED_AT      TIMESTAMP
);
```

#### Atlas integration
- dbt-atlas plugin pushes model + column lineage on each dbt run
- Spark Atlas connector pushes Spark lineage
- Connector services emit Atlas events via REST when writing raw files
- `[OPEN-DECISION]` OD-04: Atlas vs Oracle Data Catalog as the user-facing UI

### 3.4 LLM context description

Prepares structured + vector context for the **LLM channel** (see `08-consumption-channels.md §4`).

#### Context catalogue table (vector-augmented, Oracle 23ai AI Vector Search)

```sql
CREATE TABLE APM_SEM.T_VECTOR_CONTEXT (
  CONTEXT_ID       VARCHAR2(80) PRIMARY KEY,
  CONTEXT_TYPE     VARCHAR2(30),              -- DATASET_DOC | METRIC_DOC | ENTITY_DOC | GLOSSARY
  REF_ID           VARCHAR2(120),             -- references catalogue / metric / glossary
  TITLE            VARCHAR2(500),
  CONTENT_TEXT     CLOB,                      -- The textual description
  EMBEDDING        VECTOR(1024, FLOAT32),     -- Native Oracle 23ai
  TAGS             VARCHAR2(500),
  CREATED_AT       TIMESTAMP,
  UPDATED_AT       TIMESTAMP
);

CREATE VECTOR INDEX IDX_VECTOR_CONTEXT_EMB
ON APM_SEM.T_VECTOR_CONTEXT(EMBEDDING)
ORGANIZATION INMEMORY NEIGHBOR GRAPH
WITH DISTANCE COSINE
WITH TARGET ACCURACY 95;
```

#### Embedding pipeline
- Triggered nightly by Temporal workflow `WF_VECTOR_CONTEXT_REFRESH`
- For each updated catalogue / metric / glossary entry, generate a concise descriptive paragraph (template-based) and embed it via the org-approved embedding service
- The LLM canal RAG service queries this table — never directly hits source data

### Glossary

A controlled business glossary (`APM_SEM.T_GLOSSARY`) holds approved business term definitions. Glossary terms link to fields in `T_CATALOG_FIELD` to enforce consistent vocabulary.

---

## 4. Layer interface contracts

### `[CONTRACT]` Semantic → Marts
- Marts MUST consume from `V_*`, `MV_*`, or registered metric models
- Marts MUST NOT bypass and query SSOT directly (enforced by Oracle role-based grants: mart loader user has no grants on `APM_SSOT`)

### `[CONTRACT]` Semantic → BI / API
- BI semantic models bind to `V_*` and metric models
- API services expose only catalogued datasets (`T_CATALOG_DATASET` rows with `LAYER='SEMANTIC'` and an `API_EXPOSED='Y'` flag)

### `[CONTRACT]` Semantic → LLM
- LLM RAG queries only `T_VECTOR_CONTEXT`
- Results in turn reference catalogue entries; LLM responses include source citations to dataset/field IDs

---

## 5. Testing requirements

Every dbt model in the semantic layer ships with at least:
- One uniqueness test on the entity primary key
- One not-null test on the business key
- One referential-integrity test against an SSOT reference

dbt test runs are part of CI; deployment to higher environments is blocked on green tests.

---

## Done criteria

1. dbt-oracle project initialized; CI/CD configured to build and test on PR.
2. All 12+ business entity views deployed in DEV.
3. Initial 7 metrics registered in `T_METRIC` and implemented as dbt models.
4. Catalogue tables populated from dbt metadata + manual stewardship for business definitions.
5. Atlas receiving lineage from dbt and Spark jobs.
6. Vector context table populated for at least all metrics and 5 key business entities; LLM RAG smoke test succeeds.
