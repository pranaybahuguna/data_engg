# 09 — Orchestration & Job Execution

> Implements cross-layer pipeline orchestration, individual job execution, and human/governance workflows. Stack: **Apache Airflow + Temporal + Spring Batch + Camunda 8**, each used where it is strongest.

## 1. Decision recap

| Concern | Tool | Why |
|---|---|---|
| Scheduled batch pipelines | **Apache Airflow** | DAG-based scheduling, mature enterprise ecosystem, ideal for cron-style flows |
| Event-driven & long-running workflows | **Temporal** (Java SDK) | Durable state, signals, polyglot, fits the Java reference stack |
| Job execution (per-step logic) | **Spring Batch 5** | Chunk processing, restartability, transactional step semantics, Java-native |
| Human / governance workflows | **Camunda 8** | BPMN, human task UI, audit, integrates cleanly with Java/Spring Boot |

Spring Cloud Data Flow is **excluded** (open-source decommissioned; April 2025 confirmation).

---

## 2. Why two pipeline orchestrators

Airflow and Temporal solve different problems. Forcing one to do the other's job creates friction:

| | Airflow | Temporal |
|---|---|---|
| Mental model | Workflow as data (DAG in Python) | Workflow as code (deterministic function) |
| Best for | Scheduled batch pipelines | Event-driven, long-running, durable |
| Event handling | Sensors (polling) | Signals (push, first-class) |
| State on failure | Retry the failed task | Replay full workflow from event history — exact resume |
| Language | Python | Polyglot; Java SDK native fit |
| Sweet spot | "Every night at 2 AM, ingest then build" | "Consume Kafka forever; user-triggered async with state" |

**Operational cost:** two systems to monitor, two runbooks, two skill sets. Accepted because most of the platform's work is Airflow-shaped, Temporal handles the smaller event-driven surface, and BNP data teams typically already know Airflow.

---

## 3. Layered orchestration model

```
┌────────────────────────────┐    ┌─────────────────────────────┐
│  Airflow — scheduled DAGs  │    │  Temporal — event workflows │
│  DAG_INGEST_*              │    │  WF_INGEST_MYIAM_CDC        │
│  DAG_RAW_TO_SSOT_*         │    │  WF_INGEST_DEVOPS_WEBHOOK   │
│  DAG_REFRESH_*             │    │  WF_EXPORT                  │
│  DAG_FILE_EXPORT_*         │    │  WF_REPROCESS_*             │
└────────────────────────────┘    └─────────────────────────────┘
              │                                │
              └──────────────┬─────────────────┘
                             ▼
              ┌──────────────────────────────┐
              │  Spring Batch — JOB_*        │
              │  per-step chunk processing   │
              └──────────────────────────────┘

              ┌──────────────────────────────┐
              │  Camunda — process_*         │
              │  human approvals & reviews   │
              └──────────────────────────────┘
        (called from Airflow tasks or Temporal activities)
```

**Mental model:**
- **Airflow** answers "what runs on schedule and in what order"
- **Temporal** answers "what runs in response to events, or needs durable state across hours/days"
- **Spring Batch** answers "how exactly does this one job process its data"
- **Camunda** answers "what does a human need to decide and approve"

---

## 4. Airflow (scheduled batch)

### 4.1 Stack
- **Apache Airflow 2.10+** (LocalExecutor for DEV, CeleryExecutor or KubernetesExecutor for higher envs)
- **Python 3.11** runtime
- Metadata DB: **PostgreSQL** (separate from Oracle; per Airflow best practice)
- DAGs versioned in `cib-apmindus-airflow/` repo, sync'd to the scheduler via GitSync
- One Airflow instance per environment (DEV / QUA / PRE / PRD)

### 4.2 DAG inventory (Phase 1)

| DAG | Schedule | Purpose |
|---|---|---|
| `DAG_INGEST_GOLDENAPP_<dataset>` | `0 2 * * *` | Daily full + delta from GoldenApp |
| `DAG_INGEST_ABACUS_<dataset>` | `0 1 * * SUN` | Weekly SFTP pull |
| `DAG_INGEST_DPR_<dataset>` | `0 3 * * *` | Daily SFTP |
| `DAG_INGEST_OBSO_TRACKER` | `0 4 * * *` | Daily SharePoint download |
| `DAG_INGEST_OPAL_<dataset>` | `30 2 * * *` | Daily REST |
| `DAG_INGEST_REFWEB` | `0 1 * * *` | Daily SOAP — runs first as ref data dependency |
| `DAG_INGEST_SERVICENOW_<dataset>` | `0 * * * *` | Hourly REST |
| `DAG_INGEST_API_REF` | `0 2 * * *` | Daily REST |
| `DAG_INGEST_IC_PORTAL` | `30 3 * * *` | Daily REST |
| `DAG_INGEST_CMDB_<dataset>` | `0 * * * *` + daily snapshot | Hourly delta + nightly snapshot |
| `DAG_RAW_TO_SSOT_<entity>` | Triggered by upstream DAG success | Process raw → SSOT |
| `DAG_REFRESH_SEMANTIC` | `30 4 * * *` | Run dbt semantic models |
| `DAG_REFRESH_MARTS` | `0 5 * * *` | Run dbt mart models |
| `DAG_VECTOR_CONTEXT_REFRESH` | `0 6 * * *` | Re-embed catalogue / metrics / glossary |
| `DAG_FILE_EXPORT_<contract>` | Per contract schedule | Scheduled file drops to third parties |
| `DAG_RECONCILIATION_<entity>` | `0 7 * * *` | Daily source-vs-SSOT recon |
| `DAG_AUDIT_ARCHIVE` | `0 1 * * *` | Move old audit events to immutable archive |
| `DAG_ENV_REFRESH` | Weekly manual trigger | Mask PRD → refresh QUA / PRE |

### 4.3 DAG design rules
- One DAG = one logical pipeline; do **not** stuff multiple unrelated flows into one DAG
- Tasks invoke external work — they don't do the work themselves:
  - **`KubernetesPodOperator`** to launch a Spring Batch job pod (preferred)
  - **`BashOperator`** to run dbt
  - **`HttpOperator`** or custom hook to call a Spring Boot service
  - **`PythonOperator`** only for glue logic
- Idempotent — every task accepts `run_id` and `ds` (execution date), rejects duplicate launches
- All DAGs declare:
  - `owner`, `email_on_failure`, `retries`, `retry_delay`, `sla`
  - `tags` for filtering (e.g. `["ingestion", "goldenapp"]`)
  - `catchup=False` unless a backfill scenario explicitly needs it
- Cross-DAG dependencies expressed via **dataset-aware scheduling** (Airflow 2.4+) — downstream DAGs trigger automatically on upstream `outlets`

### 4.4 DAG repository layout
```
cib-apmindus-airflow/
├── dags/
│   ├── ingestion/
│   │   ├── dag_ingest_goldenapp.py
│   │   ├── dag_ingest_servicenow.py
│   │   └── ...
│   ├── ssot/
│   │   └── dag_raw_to_ssot_application.py
│   ├── semantic/
│   │   └── dag_refresh_semantic.py
│   ├── marts/
│   │   └── dag_refresh_marts.py
│   ├── exports/
│   └── recon/
├── plugins/                # custom operators / hooks for org systems (Vault, MYIAM, etc.)
├── tests/
│   ├── dag_validation_test.py    # DAG parsing, no import cycles
│   └── operator_unit_tests/
├── requirements.txt
└── helm/                   # K8s deployment chart
```

### 4.5 Observability
- Airflow native UI for DAG / task state
- Metrics piped to Prometheus via Airflow's StatsD bridge or the `airflow-exporter`
- Task logs shipped to ELK
- Each task emits a row to `APM_OPS.T_INGESTION_RUN` (or its layer equivalent) for unified cross-tool tracking

---

## 5. Temporal (event-driven & long-running)

### 5.1 Stack
- Temporal server self-hosted in Kubernetes (or Temporal Cloud — `[OPEN-DECISION]`)
- Temporal Java SDK
- Namespaces per environment: `apmindus-dev`, `apmindus-qua`, `apmindus-pre`, `apmindus-prd`
- Task queues: `apmindus-<purpose>` (e.g. `apmindus-cdc`, `apmindus-export`)

### 5.2 Workflow inventory (Phase 1)

| Workflow | Trigger | Purpose |
|---|---|---|
| `WF_INGEST_MYIAM_CDC` | Always-running Kafka consumer | Process MYIAM identity change events into raw + SSOT |
| `WF_INGEST_DEVOPS_WEBHOOK` | Webhook POST from DevOps Platform | Process pipeline / repo / deploy events |
| `WF_INGEST_DATACAPTURE` | Push from Data Capture forms | Process manual data entry events |
| `WF_EXPORT` | API trigger from portal | User-initiated async export with progress tracking |
| `WF_REPROCESS_<entity>` | Manual / API | Long-running backfill for a raw → SSOT slice |
| `WF_LLM_SESSION` | Portal session start | Stateful conversation orchestration for the LLM canal |

### 5.3 Workflow design rules

```java
@WorkflowInterface
public interface ExportWorkflow {
    @WorkflowMethod
    ExportResult run(ExportRequest request);

    @SignalMethod
    void cancel(String reason);

    @QueryMethod
    ExportProgress progress();
}
```

- Workflows are **deterministic**: no direct I/O, no `LocalDateTime.now()`, no random — use Temporal-provided primitives
- All side-effects in **activities** (separate classes annotated `@ActivityInterface`)
- Activities call Spring Batch jobs (via Kubernetes Job launch) or Camunda processes (via Zeebe client)
- Retry policy declared per activity (default: exp backoff 1s → 10m, max 5 attempts)
- Workflow versioning with `Workflow.getVersion()` for compatible code evolution

### 5.4 When to use Temporal vs Airflow

Decision tree:
- Is it a **schedule-driven batch flow**? → **Airflow**
- Does it need to **wait for an external event** (signal, webhook, Kafka message)? → **Temporal**
- Does it have **state that must survive hours or days** across restarts? → **Temporal**
- Is it a **stream consumer** (always-running)? → **Temporal**
- Is it triggered by a **user action and needs progress tracking**? → **Temporal**

When in doubt and both could work: prefer **Airflow** for cron-shaped flows, **Temporal** for code-shaped flows.

### 5.5 Observability
- Workflow / activity state in Temporal Web UI
- Metrics piped to Prometheus via Temporal SDK
- Workflow IDs logged in `APM_OPS.T_INGESTION_RUN`, `T_DQ_EXCEPTION`, etc.

---

## 6. Spring Batch jobs

### 6.1 Pattern

Every Spring Batch job:
- One **Spring Boot application** packaged as a container image
- One job per container (no multi-job apps)
- Launched by Airflow `KubernetesPodOperator` **or** Temporal activity via Kubernetes Job
- Idempotent — accepts `runId` as a job parameter, rejects duplicate launches

### 6.2 Job skeleton

```java
@Configuration
@EnableBatchProcessing
public class RawGoldenAppIngestJobConfig {

  @Bean
  public Job jobRawGoldenAppIngest(JobRepository repo, Step extractStep, Step writeStep, Step finalizeStep) {
    return new JobBuilder("JOB_RAW_GOLDENAPP_INGEST", repo)
        .incrementer(new RunIdIncrementer())
        .start(extractStep)
        .next(writeStep)
        .next(finalizeStep)
        .build();
  }

  @Bean
  public Step extractStep(JobRepository repo, PlatformTransactionManager tx,
                          ItemReader<ApplicationRecord> reader,
                          ItemProcessor<ApplicationRecord, ApplicationRecord> processor,
                          ItemWriter<ApplicationRecord> writer) {
    return new StepBuilder("extractStep", repo)
        .<ApplicationRecord, ApplicationRecord>chunk(1000, tx)
        .reader(reader).processor(processor).writer(writer)
        .faultTolerant()
        .retryLimit(3).retry(TransientApiException.class)
        .skipLimit(100).skip(ValidationException.class)
        .build();
  }
}
```

### 6.3 Standard steps for Raw → SSOT jobs

1. **read** — from raw Parquet via ADLS Hadoop FS driver
2. **validate** — schema validation against schema registry
3. **standardize** — type / encoding normalization
4. **applyDqRules** — emit DQ exceptions, skip / quarantine / pass-through
5. **dedup** — match against existing SSOT (deterministic + probabilistic)
6. **historize** — Oracle MERGE for SCD Type 2
7. **emitLineage** — publish lineage event to Atlas
8. **finalize** — update `APM_OPS.T_INGESTION_RUN`, emit metrics

Each step fault-tolerant with skip / retry policies tuned per step.

### 6.4 Heavy-volume override (PySpark)
- If a job's input size exceeds **100M rows or 50 GB**, the equivalent PySpark job replaces the Spring Batch job
- PySpark jobs live in `cib-apmindus-spark/` and run as Synapse / Databricks jobs launched from the same orchestrator (Airflow or Temporal)
- Same idempotency, same `runId` parameter, same logging conventions

---

## 7. Camunda workflows (human-in-the-loop)

### 7.1 Stack
- **Camunda 8** (Zeebe) — broker, gateway, Operate UI, Tasklist UI, Modeler
- Self-hosted in Kubernetes
- Java integration via Spring SDK (`spring-zeebe`)

### 7.2 Process inventory (Phase 1)

| Process key | Triggered by | Purpose |
|---|---|---|
| `process_dq_exception_review` | DQ rule fires (ERROR severity) | Steward reviews offending record, decides accept / reject / correct |
| `process_dedup_review` | Probabilistic match below auto-merge threshold | Steward confirms or splits the merge |
| `process_schema_breaking_change` | Schema registry detects breaking change | Architect approves / rejects |
| `process_ref_data_reconciliation` | Cross-source ref data inconsistency | Steward resolves |
| `process_api_client_onboarding` | Onboarding request from portal | Product owner + security approve |
| `process_access_request` | User requests dataset access | Owner approves |
| `process_ingestion_incident` | Connector hits non-recoverable error | On-call triages |
| `process_metric_definition_change` | New / changed metric proposed | Steward approves |

### 7.3 Process design rules
- BPMN 2.0 in Camunda Modeler, committed under `cib-apmindus-camunda/processes/`
- Service tasks invoke Spring Boot worker handlers (`@JobWorker`)
- User tasks render in the portal (custom UI) or Camunda Tasklist — pick per use case
- SLAs declared as BPMN timer events; breached SLAs escalate via BPMN escalation events
- All process variables logged for audit

### 7.4 How Camunda is called
- **From Airflow:** the relevant DAG task uses an `HttpOperator` (or custom `CamundaOperator`) to start a process via the Zeebe REST API, then waits or branches based on outcome
- **From Temporal:** an activity uses the Zeebe Java client to start a process and uses signals to receive completion
- **From Spring Boot directly:** for portal-driven workflows (access requests, onboarding), the `request-svc` service starts the process directly

### 7.5 Worker example
```java
@Component
public class DqExceptionWorker {

  @JobWorker(type = "fetch-dq-exception-context")
  public Map<String, Object> fetchContext(@Variable String exceptionId) {
    DqException ex = dqService.find(exceptionId);
    return Map.of(
        "entity", ex.getEntity(),
        "ruleName", ex.getRuleName(),
        "recordPayload", ex.getPayload(),
        "stewardOrgUnit", stewardResolver.resolveFor(ex)
    );
  }
}
```

---

## 8. Scheduling matrix (Phase 1 reference)

| Time (CET) | Workflow | Engine | Notes |
|---|---|---|---|
| Always on | `WF_INGEST_MYIAM_CDC` | Temporal | Kafka consumer |
| Event-driven | `WF_INGEST_DEVOPS_WEBHOOK`, `WF_INGEST_DATACAPTURE` | Temporal | Push-triggered |
| 01:00 | `DAG_INGEST_REFWEB` | Airflow | Reference data first |
| 02:00 – 03:30 | `DAG_INGEST_*` for other sources | Airflow | Parallelized per source |
| 03:30 – 04:30 | `DAG_RAW_TO_SSOT_*` per entity | Airflow | Topologically ordered (refs before facts) |
| 04:30 | `DAG_REFRESH_SEMANTIC` | Airflow | dbt semantic models |
| 05:00 | `DAG_REFRESH_MARTS` | Airflow | dbt mart models |
| 06:00 | `DAG_VECTOR_CONTEXT_REFRESH` | Airflow | LLM context |
| 07:00 | `DAG_RECONCILIATION_*` | Airflow | Source-vs-SSOT recon |
| Hourly | `DAG_INGEST_SERVICENOW_*`, `DAG_INGEST_CMDB_*` | Airflow | Higher-frequency sources |
| On user action | `WF_EXPORT`, `WF_REPROCESS_*` | Temporal | Stateful, progress-tracked |

**End-to-end SLO:** data ingested at 02:00 visible in marts by **06:00 CET** in production.

---

## 9. Failure handling

### 9.1 Layered fallback (works the same across orchestrators)
- **Task / activity retry** (Airflow retries, Temporal retry policy) for transient failures
- **Step skip** (Spring Batch) for individual record failures, up to threshold
- **Workflow compensation** (Temporal) or **DAG branch on failure** (Airflow trigger rules) for cross-step cleanup
- **Camunda incident** for human review when automation gives up
- **Pager alert** for SLA breach

### 9.2 Backfill
- **Airflow backfills**: `airflow dags backfill` with a date range; runs on a dedicated worker pool to avoid starving regular runs
- **Temporal backfills**: invoke `WF_REPROCESS_<entity>` with a date range; runs on a dedicated task queue `apmindus-backfill`

---

## 10. Naming convention recap

| Artifact | Prefix | Example |
|---|---|---|
| Airflow DAG | `DAG_` | `DAG_INGEST_GOLDENAPP_APPLICATIONS` |
| Temporal workflow | `WF_` | `WF_INGEST_MYIAM_CDC` |
| Spring Batch job | `JOB_` | `JOB_RAW_GOLDENAPP_INGEST` |
| Camunda process | `process_` | `process_dq_exception_review` |

---

## Done criteria

1. Airflow deployed per environment with metadata Postgres; GitSync to `cib-apmindus-airflow/` working.
2. Temporal cluster (or Temporal Cloud) provisioned per environment with namespaces and RBAC.
3. At least one DAG of each type (ingest, raw→SSOT, refresh) deployed and exercised in DEV via Airflow.
4. At least one Temporal workflow of each type (Kafka consumer, webhook, async export) deployed and exercised.
5. Spring Batch job skeleton repo template created with all standard steps wired.
6. Camunda 8 self-hosted; at least `process_dq_exception_review` modeled, deployed, and callable from both Airflow and Temporal.
7. Phase-1 scheduling matrix configured; runs without manual intervention for 7 consecutive days.
8. Failure scenarios tested across both orchestrators: transient failure → retry, persistent → Camunda incident, SLA breach → alert.
