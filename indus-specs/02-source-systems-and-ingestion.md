# 02 — Source Systems & Acquisition / Ingestion

> Implements the **ACQUISITION & INTEGRATION** block of the architecture diagram and feeds the **Raw Layer**.

## 1. Source systems inventory

The platform ingests from 13 source systems. Each source has its own data characteristics, connectivity profile, and ingestion pattern.

| # | Source | Description | Pattern | Frequency | Format | Connectivity |
|---|---|---|---|---|---|---|
| 1 | **GoldenApp** | Application reference repository | Batch full + delta CDC | Daily 02:00 CET + 4h delta | JSON over REST | REST API + API key |
| 2 | **ABACUS** | Risk register / control inventory | Batch full | Weekly Sun 01:00 | CSV | SFTP file drop |
| 3 | **DPR** | Data Privacy Register | Batch full + delta | Daily 03:00 | XML | SFTP file drop |
| 4 | **OBSO Tracker** | Technology obsolescence tracker | Batch full | Daily 04:00 | Excel (XLSX) | SharePoint API |
| 5 | **OPAL** | Operational application catalogue | Batch delta | Daily 02:30 | JSON | REST API + OAuth2 |
| 6 | **REFWEB** | Reference data (org units, geo, etc.) | Batch full | Daily 01:00 | XML | SOAP service |
| 7 | **MYIAM** | Identity & access management | CDC stream | Near real-time | Avro | Kafka topic |
| 8 | **ServiceNow** | ITSM (incidents, changes, CMDB CIs) | API delta polling | Hourly | JSON | REST API + OAuth2 |
| 9 | **API Ref** | Internal API catalogue | Batch full | Daily 02:00 | JSON | REST API |
| 10 | **IC Portal** | Internal Control portal | Batch delta | Daily 03:30 | JSON | REST API |
| 11 | **CMDB** | Configuration Management Database | API delta + snapshot | Hourly delta, daily snapshot | JSON | REST API |
| 12 | **DevOps Platform** | Pipelines, repos, deployments | Webhook + API | Event-driven + hourly poll | JSON | REST API + webhook |
| 13 | **Data Capture** | Manual data entry / form captures | Event-driven | Real-time | JSON | REST push |

> `[OPEN-DECISION]` (OD-02): AppSec / Sofia is **not yet listed** as a source — pending migration decision. The vulnerability mart depends on this resolution.

---

## 2. Connector framework

All source connectors are **Java Spring Boot services** implementing a common contract.

### 2.1 Connector contract (Java interface)

```java
package com.bnpparibas.cib.apmindus.ingestion.core;

public interface SourceConnector {
    /** Unique source system identifier, e.g. "GOLDENAPP". */
    String sourceSystem();

    /** Datasets exposed by this source. */
    List<String> datasets();

    /** Extract one dataset for a given run. Returns metadata about the produced raw file(s). */
    IngestionResult extract(IngestionRequest request) throws IngestionException;

    /** Health check (called by orchestrator before scheduling). */
    HealthStatus health();
}
```

### 2.2 Standard `IngestionRequest`

```java
public record IngestionRequest(
    String runId,            // UUID
    String dataset,
    Mode mode,               // FULL | DELTA | CDC
    Instant fromTimestamp,   // for DELTA / CDC
    Map<String, String> parameters
) {}
```

### 2.3 Standard `IngestionResult`

```java
public record IngestionResult(
    String runId,
    String sourceSystem,
    String dataset,
    int recordCount,
    long bytesWritten,
    List<String> rawFilePaths,   // ADLS Gen2 abfss:// URIs
    String checksumSha256,
    Instant extractionStart,
    Instant extractionEnd,
    String schemaVersion
) {}
```

### 2.4 Common base implementation

Each connector extends `AbstractSourceConnector` which provides:
- Retry with exponential backoff (Resilience4j)
- Circuit breaker on source failures
- Rate limiting per source
- Standard metric emission (`ingestion.records.count`, `ingestion.duration.ms`, `ingestion.errors.count` with tags `source`, `dataset`, `mode`)
- Automatic emission of metadata sidecar
- Lineage event emission to Atlas

### 2.5 Connector repository layout

One repo per source connector to allow independent versioning and deployment:

```
cib-apmindus-ingestion-<source>/
├── src/main/java/com/bnpparibas/cib/apmindus/ingestion/<source>/
│   ├── <Source>Connector.java
│   ├── client/                  # HTTP / SFTP / SOAP client
│   ├── mapper/                  # Source-format → standardized envelope
│   └── config/
├── src/main/resources/
│   ├── application.yml
│   ├── schemas/                 # Avro/JSON schemas registered in catalogue
│   └── connector-manifest.yml   # datasets, modes, contracts
├── src/test/
└── helm/                        # K8s deployment chart
```

---

## 3. Ingestion patterns by source type

### 3.1 REST API (GoldenApp, OPAL, ServiceNow, API Ref, IC Portal, CMDB, DevOps, Data Capture)
- Use Spring `WebClient` (reactive) for parallel paged extraction
- Pagination by `next` link or offset/limit
- Persist resume cursor in Oracle table `APM_OPS.T_INGESTION_CURSOR(source, dataset, last_cursor, last_run_ts)`
- For OAuth2: tokens from Vault, refresh handled by `SourceClientFactory`

### 3.2 SFTP file drop (ABACUS, DPR)
- Polled by Temporal cron workflow
- Move-on-read pattern: pulled file is moved to `processed/` on the SFTP server
- File hash compared with `_metadata` for integrity

### 3.3 SharePoint (OBSO Tracker)
- Microsoft Graph SDK with service principal authentication
- Download `.xlsx`, convert to Parquet in raw using Apache POI streaming reader

### 3.4 SOAP (REFWEB)
- Spring-WS client with WSDL-generated stubs
- Response XML written to raw as-is, plus a derived Parquet representation

### 3.5 Kafka CDC (MYIAM)
- Spring Cloud Stream consumer with Kafka binder
- Avro deserialization with Confluent Schema Registry (or Apicurio if on-prem)
- Micro-batched into Parquet files in raw (one file per 5-minute window)

### 3.6 Webhook (DevOps Platform)
- Spring Boot REST endpoint receives events; events buffered into Kafka topic `apmindus.events.devops`
- Batch consumer flushes to raw every 5 minutes

---

## 4. Acquisition & Integration sub-components (per diagram)

The yellow band of the architecture diagram lists five concerns. Each maps to a concrete component below.

### 4.1 Connector to asset sources
- Per §2 above. One Spring Boot service per source.

### 4.2 Orchestration / scheduling of ingestion
- **Scheduled sources (cron-driven)**: Airflow DAG per dataset — `DAG_INGEST_<SOURCE>_<DATASET>` (GoldenApp, ABACUS, DPR, OBSO Tracker, OPAL, REFWEB, ServiceNow, API Ref, IC Portal, CMDB)
- **Event-driven sources**: Temporal workflow per dataset — `WF_INGEST_<SOURCE>_<DATASET>` (MYIAM Kafka CDC, DevOps Platform webhooks, Data Capture push events)
- Schedules defined in `cib-apmindus-airflow/dags/*` for DAGs and `cib-apmindus-orchestration/` for Temporal workflows
- Dependencies (e.g., "REFWEB must complete before GoldenApp processing") declared as Airflow dataset outlets or Temporal upstream signals
- See `09-orchestration.md` for the decision tree on which engine to use

### 4.3 Ingestion error handling
- All connector exceptions → `IngestionException` with category enum: `CONNECTIVITY`, `AUTH`, `SCHEMA`, `RATE_LIMIT`, `DATA`, `UNKNOWN`
- Errors logged with full context to ELK and written to `APM_OPS.T_INGESTION_ERROR`
- For non-recoverable errors: Camunda process `process_ingestion_incident` is triggered, assigning a ticket to the platform on-call

### 4.4 Historical archiving
- Raw files retained indefinitely in ADLS Gen2 with **Archive tier** transition after 90 days, then **Cold** after 365 days
- Retention policy: 7 years minimum (regulatory) — applied via Azure lifecycle management

### 4.5 Cross-domain reference data
- Shared reference dimensions (`D_ORG_UNIT`, `D_GEOGRAPHY`, `D_TIME`, `D_CURRENCY`) sourced primarily from REFWEB
- Loaded into `APM_SSOT.T_REF_*` tables first; all other datasets join against these
- Inconsistencies routed to Camunda process `process_ref_data_reconciliation` for steward review

---

## 5. Ingestion run model

Every ingestion is tracked end-to-end via a `Run` record.

```sql
CREATE TABLE APM_OPS.T_INGESTION_RUN (
  RUN_ID            VARCHAR2(36) PRIMARY KEY,        -- UUID
  SOURCE_SYSTEM     VARCHAR2(50) NOT NULL,
  DATASET           VARCHAR2(100) NOT NULL,
  MODE              VARCHAR2(10) NOT NULL,           -- FULL | DELTA | CDC
  STATUS            VARCHAR2(20) NOT NULL,           -- PENDING | RUNNING | SUCCEEDED | FAILED | PARTIAL
  STARTED_AT        TIMESTAMP NOT NULL,
  ENDED_AT          TIMESTAMP,
  RECORDS_EXTRACTED NUMBER,
  BYTES_WRITTEN     NUMBER,
  RAW_PATHS         CLOB,                            -- JSON array
  ERROR_MESSAGE     CLOB,
  TRIGGERED_BY      VARCHAR2(50),                    -- SCHEDULE | MANUAL | UPSTREAM
  TEMPORAL_WF_ID    VARCHAR2(200)
);
```

---

## Done criteria

The acquisition / ingestion layer is complete when:
1. All 13 sources have a deployed connector in DEV.
2. Each connector passes integration tests against a mocked/recorded source.
3. Temporal schedules are active and produce raw files for at least 7 consecutive days without manual intervention.
4. Ingestion error rate is observable in Grafana and alerts are wired in PagerDuty / Opsgenie.
5. Lineage events from every successful run reach Apache Atlas.
