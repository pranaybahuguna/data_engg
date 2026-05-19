# 06 — Data Marts

> Implements the **DATA MARTS LAYER** block. Usage-oriented dimensional projections, pre-calculated aggregates — fully rebuildable from the semantic layer.

## 1. The four marts

| Mart | Schema | Primary use case |
|---|---|---|
| **Inventory** | `APM_MART_INVENTORY` | "What do we have, where, owned by whom?" |
| **Lifecycle** | `APM_MART_LIFECYCLE` | "What state are our applications in? What's transitioning?" |
| **Obsolescence** | `APM_MART_OBSOLESCENCE` | "Where are we exposed to end-of-support / end-of-life risk?" |
| **Vulnerability** | `APM_MART_VULNERABILITY` | "Where are our security exposures concentrated?" |

Each mart is independently buildable, independently consumable, and **fully rebuildable from the Semantic Layer**.

---

## 2. Common design rules

### 2.1 Modelling style
- **Star schema** (Kimball). Each mart has its own facts and dimensions.
- **Conformed dimensions** across marts where it makes sense: `D_APPLICATION`, `D_ORG_UNIT`, `D_GEOGRAPHY`, `D_TIME`, `D_LIFECYCLE_STATE`. These live in a shared `APM_MART_DIMENSIONS` schema and are referenced by all four marts.
- Surrogate keys on every dimension; degenerate dimensions allowed on facts for source IDs.

### 2.2 Refresh
- All marts rebuild **daily at 05:00 CET** via Temporal workflow `WF_REFRESH_MARTS` after SSOT + Semantic finish
- Refresh is **full rebuild by default**, incremental only for facts > 50M rows
- Refresh duration target: < 60 minutes for the full mart layer

### 2.3 Implementation
- All transformations in **dbt-oracle** under `models/marts/<mart_name>/`
- Materialization: `materialized='table'` for facts, `materialized='table'` for dims (re-built daily)
- `dbt run --select tag:mart_<name>` triggers each mart independently

### 2.4 Performance & access
- Dimensions indexed on natural keys
- Facts partitioned by `DATE_SK` (range) where time-sliced queries dominate
- All marts have **Oracle VPD policies** for row-level security based on org-unit ownership
- A read-only Oracle role per mart: `APM_MART_<name>_READER`

---

## 3. Conformed dimensions (`APM_MART_DIMENSIONS`)

```sql
-- D_APPLICATION  (conformed; SCD Type 2)
CREATE TABLE APM_MART_DIMENSIONS.D_APPLICATION (
  APP_SK            NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  APP_BK            VARCHAR2(50)  NOT NULL,
  APP_NAME          VARCHAR2(200),
  APP_CRITICALITY   VARCHAR2(20),     -- TIER_1 | TIER_2 | TIER_3 | TIER_4
  LIFECYCLE_STATE   VARCHAR2(50),
  OWNING_BU_BK      VARCHAR2(50),
  PRIMARY_COUNTRY   VARCHAR2(3),
  VALID_FROM        TIMESTAMP,
  VALID_TO          TIMESTAMP,
  IS_CURRENT        CHAR(1)
);

-- D_TIME (generated for 2010-2040)
CREATE TABLE APM_MART_DIMENSIONS.D_TIME (
  DATE_SK           NUMBER PRIMARY KEY,             -- YYYYMMDD
  CALENDAR_DATE     DATE,
  DAY_OF_WEEK       VARCHAR2(10),
  IS_WEEKEND        CHAR(1),
  IS_BUSINESS_DAY   CHAR(1),
  WEEK_OF_YEAR      NUMBER,
  MONTH_NUM         NUMBER,
  MONTH_NAME        VARCHAR2(20),
  QUARTER_NUM       NUMBER,
  FISCAL_YEAR       NUMBER,
  FISCAL_QUARTER    VARCHAR2(10)
);

-- D_ORG_UNIT, D_GEOGRAPHY, D_LIFECYCLE_STATE — analogous
```

---

## 4. INVENTORY mart

### 4.1 Purpose
"At any given date, how many applications / servers / databases / APIs exist, by attribute slice?"

### 4.2 Facts

```sql
CREATE TABLE APM_MART_INVENTORY.F_APPLICATION_INVENTORY (
  DATE_SK                 NUMBER  NOT NULL,         -- daily snapshot
  APP_SK                  NUMBER  NOT NULL,
  ORG_UNIT_SK             NUMBER,
  GEOGRAPHY_SK            NUMBER,
  LIFECYCLE_STATE_SK      NUMBER,
  CRITICALITY             VARCHAR2(20),
  IS_ACTIVE_FLAG          CHAR(1),
  IS_CLOUD_HOSTED_FLAG    CHAR(1),
  CONSTRAINT FK_INV_DATE  FOREIGN KEY (DATE_SK)        REFERENCES APM_MART_DIMENSIONS.D_TIME,
  CONSTRAINT FK_INV_APP   FOREIGN KEY (APP_SK)         REFERENCES APM_MART_DIMENSIONS.D_APPLICATION
) PARTITION BY RANGE (DATE_SK) INTERVAL (NUMTOYMINTERVAL(1,'MONTH'));

CREATE TABLE APM_MART_INVENTORY.F_INFRASTRUCTURE_INVENTORY (
  DATE_SK                 NUMBER,
  ASSET_TYPE              VARCHAR2(20),              -- SERVER | DATABASE | API
  ASSET_SK                NUMBER,
  ENVIRONMENT             VARCHAR2(10),              -- PRD | PRE | QUA | DEV
  HOSTING_TYPE            VARCHAR2(20),              -- ON_PREM | AZURE | OCI | AWS | OTHER
  CRITICALITY             VARCHAR2(20),
  IS_DECOMMISSIONED_FLAG  CHAR(1)
);
```

### 4.3 Pre-aggregated views
- `MV_INVENTORY_BY_BU_DAILY` — count of active applications per business unit per day
- `MV_INVENTORY_HOSTING_DISTRIBUTION` — counts by hosting type
- `MV_INVENTORY_CRITICALITY_HEATMAP` — by criticality × BU

---

## 5. LIFECYCLE mart

### 5.1 Purpose
"How are applications transitioning through their lifecycle? Where are we stuck? What's coming up?"

### 5.2 Facts

```sql
CREATE TABLE APM_MART_LIFECYCLE.F_LIFECYCLE_STATE_TRANSITION (
  TRANSITION_ID           VARCHAR2(36) PRIMARY KEY,
  APP_SK                  NUMBER  NOT NULL,
  FROM_STATE_SK           NUMBER,
  TO_STATE_SK             NUMBER  NOT NULL,
  TRANSITION_DATE_SK      NUMBER  NOT NULL,
  DAYS_IN_FROM_STATE      NUMBER,
  TRIGGERED_BY            VARCHAR2(100),             -- USER | AUTO | MIGRATION
  CHANGE_REQUEST_BK       VARCHAR2(50)
);

CREATE TABLE APM_MART_LIFECYCLE.F_APPLICATION_LIFECYCLE_SNAPSHOT (
  DATE_SK                 NUMBER,
  APP_SK                  NUMBER,
  CURRENT_STATE_SK        NUMBER,
  DAYS_IN_CURRENT_STATE   NUMBER,
  PLANNED_RETIREMENT_DATE_SK NUMBER,
  EXPECTED_NEXT_STATE_SK  NUMBER
);
```

### 5.3 Pre-aggregated views
- `MV_LIFECYCLE_BACKLOG` — applications by current state with age buckets
- `MV_LIFECYCLE_TRANSITIONS_LAST_30D`
- `MV_LIFECYCLE_RETIREMENT_PIPELINE` — planned retirements next 12 months

---

## 6. OBSOLESCENCE mart

### 6.1 Purpose
"Where are we exposed to obsolete technology — and which applications carry the risk?"

### 6.2 Facts

```sql
CREATE TABLE APM_MART_OBSOLESCENCE.F_OBSOLESCENCE_EXPOSURE (
  DATE_SK                 NUMBER,
  APP_SK                  NUMBER,
  OBSO_ITEM_SK            NUMBER,
  COMPONENT_TYPE          VARCHAR2(50),              -- OS | DBMS | LANG_RUNTIME | LIBRARY | HW | NETWORK
  COMPONENT_NAME          VARCHAR2(200),
  COMPONENT_VERSION       VARCHAR2(50),
  EOS_DATE_SK             NUMBER,                    -- end-of-support
  EOL_DATE_SK             NUMBER,                    -- end-of-life
  EXPOSURE_STATE          VARCHAR2(30),              -- ON_TRACK | AT_RISK | OVERDUE
  REMEDIATION_DUE_DATE_SK NUMBER,
  REMEDIATION_OWNER       VARCHAR2(100)
);

CREATE TABLE APM_MART_OBSOLESCENCE.F_OBSO_REMEDIATION_PROGRESS (
  WEEK_SK                 NUMBER,
  ORG_UNIT_SK             NUMBER,
  ITEMS_OPENED            NUMBER,
  ITEMS_CLOSED            NUMBER,
  ITEMS_OVERDUE           NUMBER,
  AVG_DAYS_TO_REMEDIATE   NUMBER
);
```

### 6.3 Pre-aggregated views
- `MV_OBSO_TOP_EXPOSED_APPS` — top 100 applications by EOS-overdue components
- `MV_OBSO_TIMELINE` — count of components by EOS date bucket (next quarter, year, etc.)

---

## 7. VULNERABILITY mart

> `[OPEN-DECISION]` OD-02: source binding (AppSec / Sofia) pending. Schema below assumes a CVE-style feed.

### 7.1 Purpose
"Where are our security exposures, by severity and ownership?"

### 7.2 Facts

```sql
CREATE TABLE APM_MART_VULNERABILITY.F_VULNERABILITY_FINDING (
  FINDING_ID              VARCHAR2(36) PRIMARY KEY,
  APP_SK                  NUMBER,
  ASSET_SK                NUMBER,
  CVE_ID                  VARCHAR2(30),
  SEVERITY                VARCHAR2(10),              -- CRITICAL | HIGH | MEDIUM | LOW | INFO
  CVSS_SCORE              NUMBER(3,1),
  DISCOVERED_DATE_SK      NUMBER,
  REMEDIATED_DATE_SK      NUMBER,
  STATUS                  VARCHAR2(20),              -- OPEN | IN_PROGRESS | REMEDIATED | ACCEPTED_RISK
  AGE_DAYS                NUMBER,
  SLA_BREACHED_FLAG       CHAR(1)
);

CREATE TABLE APM_MART_VULNERABILITY.F_VULN_DAILY_SNAPSHOT (
  DATE_SK                 NUMBER,
  APP_SK                  NUMBER,
  OPEN_CRITICAL           NUMBER,
  OPEN_HIGH               NUMBER,
  OPEN_MEDIUM             NUMBER,
  OPEN_LOW                NUMBER,
  SLA_BREACHED            NUMBER,
  AVG_AGE_DAYS_OPEN       NUMBER
);
```

### 7.3 Pre-aggregated views
- `MV_VULN_BY_BU_SEVERITY`
- `MV_VULN_AGING_BUCKETS` — open findings by age (0-30, 31-90, 91+)
- `MV_VULN_TREND_LAST_90D`

---

## 8. Mart exposure to consumers

| Consumer | Access mechanism |
|---|---|
| Power BI | DirectQuery / Import via Oracle on-prem gateway, scoped to mart views |
| API canal | Spring Boot service `cib-apmindus-api-mart-<name>` exposing read endpoints; reads use the `APM_MART_<name>_READER` role |
| LLM canal | Mart aggregates are embedded into `T_VECTOR_CONTEXT` (semantic layer) for question-answering |
| Portal | Personalized dashboards (Angular) query the API canal — never the marts directly |

---

## 9. Rebuild guarantee

A mart can be dropped and rebuilt with a single command:

```bash
dbt run --select tag:mart_inventory --full-refresh
```

This re-derives the entire mart from the Semantic Layer. No mart row contains data that cannot be re-derived. If you find such a row, it belongs in SSOT, not a mart.

---

## Done criteria

1. Conformed dimensions deployed in `APM_MART_DIMENSIONS` with `D_TIME` populated 2010-2040.
2. All four mart schemas exist with facts, dims, and at least three pre-aggregated views each.
3. Daily `WF_REFRESH_MARTS` workflow rebuilds the full mart layer within the 60-minute budget.
4. Read-only Oracle roles created and granted appropriately to API and BI service accounts.
5. Sample queries from each consumption channel return expected results in QUA.
6. Rebuild-from-scratch test successful in DEV.
