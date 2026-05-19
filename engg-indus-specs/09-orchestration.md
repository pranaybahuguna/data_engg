# 09 — Orchestration & Job Execution

> Implements cross-layer pipeline orchestration, individual job execution, and human/governance workflows. Stack confirmed: **Temporal + Spring Batch + Camunda 8**.

## 1. Decision recap

| Concern | Tool | Why |
|---|---|---|
| Cross-pipeline orchestration | **Temporal** (Java SDK, MIT licensed) | Durable workflows, native Java, code-as-workflow, retries / timeouts / signals first-class |
| Job execution (per-step logic) | **Spring Batch 5** | Chunk processing, restartability, transactional step semantics, Java-native |
| Human / governance workflows | **Camunda 8** | BPMN, human task UI, integrates with Java/Spring Boot, mature audit |

Spring Cloud Data Flow is **excluded** (open-source decommissioned; April 2025 confirmation).

---

## 2. Layered orchestration model

```
┌─────────────────────────────────────────────────┐
│  Temporal — cross-pipeline workflows            │
│  WF_INGEST_*, WF_RAW_TO_SSOT_*, WF_REFRESH_*    │
└─────────────────────────────────────────────────┘
                │ invokes
                ▼
┌─────────────────────────────────────────────────┐
│  Spring Batch — job/step execution              │
│  JOB_RAW_GOLDENAPP_INGEST, JOB_SSOT_HISTORIZE   │
└─────────────────────────────────────────────────┘

       ┌────────────────────────────────┐
       │  Camunda — human workflows     │
       │  process_dq_exception_review,  │
       │  process_dedup_review,         │
       │  process_api_client_onboarding │
       └────────────────────────────────┘
        (called from Temporal as activities or from APIs)
```

**Mental model:**
- **Temporal** answers "what runs and in what order, end-to-end"
- **Spring Batch** answers "how exactly does this one job process its data"
- **Camunda** answers "what does a human need to decide and approve"

---

## 3. Temporal workflows

### 3.1 Stack
- Temporal server self-hosted in Kubernetes (or Temporal Cloud — `[OPEN-DECISION]`)
- Temporal Java SDK; one worker process type per layer
- Namespaces per environment: `apmindus-dev`, `apmindus-qua`, `apmindus-pre`, `apmindus-prd`
- Task queues: `apmindus-<layer>-<purpose>` (see `00-README.md §4.5`)

### 3.2 Workflow inventory (Phase 1)

| Workflow | Trigger | Purpose |
|---|---|---|
| `WF_INGEST_<source>_<dataset>` | Cron (per source schedule) | Pull data from source → write raw |
| `WF_RAW_TO_SSOT_<entity>` | Signal from ingest workflow | Process raw → SSOT |
| `WF_REFRESH_SEMANTIC` | Cron 04:30 daily | Run dbt semantic models |
| `WF_REFRESH_MARTS` | After semantic refresh | Run dbt mart models |
| `WF_VECTOR_CONTEXT_REFRESH` | Cron 06:00 daily | Re-embed catalogue / metric / glossary |
| `WF_EXPORT` | API trigger | User-initiated async export |
| `WF_FILE_EXPORT_<contract>` | Cron per contract | Scheduled file drops to third parties |
| `WF_REPROCESS_<entity>` | Manual / API | Reprocess raw for an entity time range |

### 3.3 Workflow design rules

```java
@WorkflowInterface
public interface RawToSsotWorkflow {
    @WorkflowMethod
    SsotResult process(RawToSsotRequest request);

    @SignalMethod
    void cancel(String reason);

    @QueryMethod
    WorkflowStatus status();
}
```

- Workflows are **deterministic**: no direct I/O, no `LocalDateTime.now()`, no random — use Temporal-provided primitives
- All side-effects in **activities** (separate classes annotated `@ActivityInterface`)
- Activities call Spring Batch jobs (via JobLauncher) or Camunda processes (via Zeebe client)
- Retry policy declared per activity (default: exp backoff 1s → 10m, max 5 attempts)
- Workflow versioning with `Workflow.getVersion()` for compatible code evolution

### 3.4 Observability
- Workflow / activity status visible in Temporal Web UI
- Metrics piped to Prometheus via Temporal SDK metrics
- Workflow IDs logged in `APM_OPS.T_INGESTION_RUN`, `T_DQ_EXCEPTION`, etc., to enable cross-correlation

---

## 4. Spring Batch jobs

### 4.1 Pattern

Every Spring Batch job:
- One **Spring Boot application** packaged as a container image
- One job per container (no multi-job apps)
- Launched by Temporal activity via Kubernetes Job (preferred) **or** via JobLauncher when co-located
- Idempotent — accepts `runId` as a job parameter and rejects duplicate launches

### 4.2 Job skeleton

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
        .reader(reader)
        .processor(processor)
        .writer(writer)
        .faultTolerant()
        .retryLimit(3)
        .retry(TransientApiException.class)
        .skipLimit(100)
        .skip(ValidationException.class)
        .build();
  }
}
```

### 4.3 Standard steps for Raw → SSOT jobs

1. **read** — read from Raw Parquet via ADLS Hadoop FS driver
2. **validate** — schema validation against schema registry
3. **standardize** — type / encoding normalization
4. **applyDqRules** — emit DQ exceptions, skip / quarantine / pass-through
5. **dedup** — match against existing SSOT (deterministic + probabilistic)
6. **historize** — Oracle MERGE statement for SCD Type 2
7. **emitLineage** — publish lineage event to Atlas
8. **finalize** — update `APM_OPS.T_INGESTION_RUN`, emit metrics

Each step is fault-tolerant with skip / retry policies tuned per step.

### 4.4 Heavy-volume override (PySpark)
- If a job's input size exceeds **100M rows or 50 GB**, the equivalent PySpark job replaces the Spring Batch job
- PySpark jobs live in `cib-apmindus-spark/` and are launched as Synapse / Databricks jobs from Temporal
- Same idempotency, same `runId` parameter, same logging conventions

---

## 5. Camunda workflows (human-in-the-loop)

### 5.1 Stack
- **Camunda 8** (Zeebe) — broker, gateway, operate UI, tasklist UI, modeler
- Self-hosted in Kubernetes
- Java client integration via Spring SDK (`spring-zeebe`)

### 5.2 Process inventory (Phase 1)

| Process key | Triggered by | Purpose |
|---|---|---|
| `process_dq_exception_review` | DQ rule fires with severity ERROR | Steward reviews offending record, decides accept/reject/correct |
| `process_dedup_review` | Probabilistic match below auto-merge threshold | Steward confirms or splits merge |
| `process_schema_breaking_change` | Schema registry detects breaking change | Architect approves / rejects |
| `process_ref_data_reconciliation` | Cross-source ref data inconsistency | Steward resolves |
| `process_api_client_onboarding` | Onboarding request from portal | Product owner + security approve |
| `process_access_request` | User requests access to a dataset | Owner approves |
| `process_ingestion_incident` | Connector hits non-recoverable error | On-call triages |
| `process_metric_definition_change` | New / changed metric in semantic layer | Steward approves |

### 5.3 Process design rules
- Each process modeled in BPMN 2.0 in the Camunda Modeler, committed under `cib-apmindus-camunda/processes/`
- Service tasks invoke Spring Boot worker handlers (via `@JobWorker` annotation)
- User tasks rendered in the portal (custom UI) or Camunda Tasklist — pick per use case
- SLAs declared in BPMN timer events; breached SLAs escalate via Camunda BPMN escalation events
- All process variables logged for audit

### 5.4 Worker example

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

## 6. Scheduling matrix (Phase 1 reference)

| Time (CET) | Workflow | Notes |
|---|---|---|
| 01:00 | `WF_INGEST_REFWEB_*` | Reference data first |
| 02:00 – 03:30 | `WF_INGEST_*` for all other sources | Parallelized per source |
| 03:30 – 04:30 | `WF_RAW_TO_SSOT_*` per entity | Topologically ordered (refs before facts) |
| 04:30 | `WF_REFRESH_SEMANTIC` | dbt semantic models |
| 05:00 | `WF_REFRESH_MARTS` | dbt mart models |
| 06:00 | `WF_VECTOR_CONTEXT_REFRESH` | LLM context |
| Hourly | `WF_INGEST_SERVICENOW_*`, `WF_INGEST_CMDB_*` | Higher-frequency sources |
| Real-time | `WF_INGEST_MYIAM_*`, `WF_INGEST_DEVOPS_*` | Streaming / webhook-driven |

End-to-end SLO: data ingested at 02:00 visible in marts by **06:00 CET** in production.

---

## 7. Failure handling

### 7.1 Layered fallback
- **Activity retry** (Temporal) for transient failures
- **Step skip** (Spring Batch) for individual record failures, up to threshold
- **Workflow compensation** for cross-step cleanup
- **Camunda incident** for human review when automation gives up
- **Pager alert** for SLA breach

### 7.2 Backfill
- Any workflow can be invoked with a `targetDateRange` parameter for backfill
- Backfills run against a dedicated task queue (`apmindus-backfill`) to avoid starving regular runs

---

## Done criteria

1. Temporal cluster (or Temporal Cloud) provisioned per environment with namespaces and RBAC.
2. At least one workflow of each type (ingest, raw→SSOT, refresh, export) deployed and exercised in DEV.
3. Spring Batch job skeleton repo template created with all standard steps wired.
4. Camunda 8 self-hosted; at least `process_dq_exception_review` modeled, deployed, and tested.
5. Phase-1 scheduling matrix configured and runs without manual intervention for 7 consecutive days.
6. Failure scenarios tested: transient API failure → retry, persistent failure → Camunda incident, SLA breach → alert.
