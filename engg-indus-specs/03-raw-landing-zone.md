# 03 — Raw Layer / Landing Zone

> Implements the **RAW LAYER — LANDING ZONE** block. Raw, immutable, timestamped data with **no business-logic transformation**.

## 1. Purpose & invariants

The Raw Layer is the platform's source of historical truth at the **source-system fidelity** level. Two invariants must never be violated:

1. **Immutability** — once a file is written, it is never modified or deleted (except by lifecycle policy after 7+ years).
2. **No business logic** — no joins, no enrichment, no cleansing. Type-encoding fixes only when strictly required to land the file safely.

If you find yourself wanting to clean data here, stop — that belongs in the SSOT layer.

---

## 2. Physical storage

- **Service**: Azure Data Lake Storage Gen2
- **Account**: `<env>apmindusraw` (e.g. `prdapmindusraw`)
- **Container**: `raw`
- **Encryption**: SSE with customer-managed keys (CMK) from Azure Key Vault
- **Access**: SAS tokens only via Vault-rotated service principals; no static account keys

---

## 3. Folder & file layout

```
abfss://raw@<env>apmindusraw.dfs.core.windows.net/
└── <source_system>/                # e.g. goldenapp, servicenow, abacus
    └── <dataset>/                  # e.g. applications, incidents, controls
        └── ingestion_date=YYYY-MM-DD/
            └── run_id=<uuid>/
                ├── data-00000.parquet
                ├── data-00001.parquet
                └── _metadata.json
```

### 3.1 Partitioning rationale
- `ingestion_date=YYYY-MM-DD` enables time-range pruning by downstream Spark / dbt jobs.
- `run_id=<uuid>` makes individual runs independently re-processable and traceable.
- Files chunked to ~256 MB Parquet for optimal Spark / Synapse performance.

---

## 4. File formats

| Source format | Raw storage format | Conversion responsibility |
|---|---|---|
| JSON | Preserve as `.json.gz` **and** mirror as Parquet | Connector |
| Avro | Preserve as `.avro` | Connector |
| CSV | Preserve as `.csv.gz` **and** mirror as Parquet | Connector |
| XML | Preserve as `.xml.gz` **and** mirror as Parquet (where structure is regular) | Connector |
| XLSX | Convert to Parquet; **also** archive original `.xlsx` | Connector |
| Source-native binary | Preserve as-is; do not convert | Connector |

The "original + Parquet" dual storage pattern means:
- The **original file** is the legal record (reprocessing in case of issues).
- The **Parquet mirror** is the performant analytical entry point used by SSOT loaders.

---

## 5. `_metadata.json` schema (per run)

```json
{
  "run_id": "f3a1...e9",
  "source_system": "GOLDENAPP",
  "dataset": "applications",
  "mode": "DELTA",
  "extraction_start_ts": "2026-05-19T02:00:01.123Z",
  "extraction_end_ts":   "2026-05-19T02:04:17.842Z",
  "source_record_count": 18472,
  "bytes_written": 73428912,
  "files": [
    {"path": "data-00000.parquet", "rows": 10000, "checksum_sha256": "..."},
    {"path": "data-00001.parquet", "rows": 8472,  "checksum_sha256": "..."}
  ],
  "schema_version": "v3",
  "connector_version": "1.7.2",
  "upstream_cursor": {"last_modified_ts": "2026-05-19T01:59:59.000Z"}
}
```

---

## 6. Schema registry

- Every dataset has a registered schema in **Apicurio Registry** (or Confluent Schema Registry).
- Schemas are versioned; `schema_version` in the metadata pins which version each run used.
- Schema evolution rules:
  - **Backward compatible** changes (new optional fields) → auto-accepted, new version
  - **Breaking** changes → must go through Camunda process `process_schema_breaking_change` with steward approval
- Downstream SSOT loaders read the schema from the registry — never hardcode column names in transformations.

---

## 7. Audit trail

Two parallel mechanisms ensure full auditability.

### 7.1 Per-file audit
Already covered by `_metadata.json` + `RAW_PATHS` in `APM_OPS.T_INGESTION_RUN`.

### 7.2 Per-source-record audit
For sources where this matters (e.g. ServiceNow incidents, MYIAM identity events), the **original source record ID and version/timestamp** are preserved as columns alongside the data. The SSOT layer uses these to detect duplicate vs. updated records.

---

## 8. Reading the Raw layer (downstream pattern)

Downstream layers MUST follow this read pattern:

1. **Read by `run_id`** (preferred): for incremental processing, query `APM_OPS.T_INGESTION_RUN` for runs in `SUCCEEDED` status not yet consumed.
2. **Read by `ingestion_date`** range: for backfills / reprocessing.
3. **Never** read raw without registering the read in `APM_OPS.T_RAW_CONSUMPTION` so that the platform can track which downstream consumers touched which raw files (privacy / audit).

```sql
CREATE TABLE APM_OPS.T_RAW_CONSUMPTION (
  CONSUMPTION_ID    VARCHAR2(36) PRIMARY KEY,
  CONSUMER          VARCHAR2(100) NOT NULL,    -- e.g. "ssot_loader_goldenapp"
  RUN_ID            VARCHAR2(36)  NOT NULL,
  CONSUMED_AT       TIMESTAMP     NOT NULL,
  RECORDS_READ      NUMBER,
  STATUS            VARCHAR2(20)              -- SUCCESS | FAILED
);
```

---

## 9. Reprocessing

Reprocessing is a first-class operation, not an exception.

- **Granularity**: a reprocessing job can target a `run_id`, an `ingestion_date` range, or an entire dataset.
- **Mechanism**: Temporal workflow `WF_REPROCESS_<DATASET>` re-invokes Raw → SSOT processing with the same idempotency guarantees as the original run.
- **Why this matters**: when a DQ rule changes, when an SSOT schema migrates, or when a downstream defect is discovered, we must rebuild the affected slice of SSOT/Semantic/Marts from Raw — without touching the source systems.

---

## 10. Lifecycle & retention

| Age | Storage tier | Cost profile |
|---|---|---|
| 0 – 90 days | Hot | Frequently accessed (DQ rules, recent backfills) |
| 90 – 365 days | Cool | Occasional access |
| 365 days – 7 years | Archive | Rare access, regulatory hold |
| > 7 years | Deletion (or extended retention per legal hold) | — |

Lifecycle policy expressed as Azure ADLS lifecycle management rule, version-controlled in `infra/adls/lifecycle.json`.

---

## Done criteria

1. ADLS container provisioned with CMK encryption, RBAC roles assigned per environment.
2. Every connector writes both the original file and Parquet mirror with valid `_metadata.json`.
3. All schemas registered in the registry, version-pinned in metadata.
4. `APM_OPS.T_INGESTION_RUN` and `APM_OPS.T_RAW_CONSUMPTION` populated for all real runs.
5. Lifecycle policy deployed and verified (test with a synthetic dataset).
