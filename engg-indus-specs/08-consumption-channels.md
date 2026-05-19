# 08 — Consumption Channels (BI / API / LLM)

> Implements the three blocks under the Consumption Portal: **REPORTING & DASHBOARDS (BI canal)**, **DATA EXPOSURE (API/Files canal)**, **LLM INTEGRATION (IA canal)**.

Each channel is a distinct delivery mechanism for the same underlying semantic + mart data. The portal is the unified entry point; channels are the consumption surfaces.

---

## 1. Channel comparison

| Aspect | BI Canal | API Canal | LLM Canal |
|---|---|---|---|
| Primary user | Business analyst, manager | System / partner application | Any portal user |
| Interaction | Visual / interactive | Programmatic | Natural language |
| Output | Dashboards, reports, exports | JSON / files | Conversational answer + citations |
| Latency | Sub-second to seconds | Sub-second | 1-5 seconds |
| Data source | Mart layer (via Oracle gateway) | Mart layer (via Spring Boot APIs) | Semantic + Mart (via vector context) |

---

## 2. BI Canal — Reporting & Dashboards

### 2.1 Tooling
- **Power BI** as the primary BI tool (org-standard)
- **Power BI Service** (cloud) with **on-premises data gateway** to reach Oracle
- **Custom Angular dashboards** for tiles embedded in the portal (no Power BI license needed for portal viewers)
- **Excel export** supported from both the portal and Power BI

### 2.2 Three sub-capabilities (per diagram)

#### 2.2.1 Dashboards & reports
- One **Power BI workspace** per mart domain: `APMIndus-Inventory`, `APMIndus-Lifecycle`, `APMIndus-Obsolescence`, `APMIndus-Vulnerability`
- **Semantic model** per workspace bound to the corresponding mart via Oracle gateway (DirectQuery or Import based on volume)
- **Common dimensions** synchronized across workspaces via shared dataset (`APMIndus-CommonDimensions`)
- Standard reports per domain: executive summary, operational detail, time-trend, drill-through to row level
- Reports are also embeddable in the Portal via Power BI Embedded with row-level security passed through

#### 2.2.2 Exports (Excel)
- Power BI native export to Excel for any visual
- Portal-side export service (`cib-apmindus-export-svc`) for API canal users:
  - Exports respect row-level security
  - Large exports run async via Temporal workflow `WF_EXPORT`, dropping the file in user's secure download area
  - Format options: `.xlsx`, `.csv`, `.parquet`
  - Every export logged in `APM_PORTAL.T_AUDIT_EVENT` with `EVENT_TYPE='EXPORT'`

#### 2.2.3 Ad-hoc self-service reporting
- **Power BI Desktop** for analysts with `ROLE_ANALYST` and above
- Analysts connect via published Power BI semantic models (no raw SQL access)
- A curated **query builder** in the portal for non-Power BI users:
  - Drag-and-drop entity + filter selection
  - Generates SQL against semantic views, runs server-side, returns paginated results
  - Saved queries persist in `APM_PORTAL.T_SAVED_QUERY`

### 2.3 Semantic-model contract
Every Power BI semantic model:
- Binds only to mart views (`APM_MART_*.MV_*` or facts/dims) — never to SSOT
- Uses metric names from `APM_SEM.T_METRIC` verbatim
- Carries `DataFreshnessTimestamp` measure tied to mart refresh time
- Has role-level security defined to mirror Oracle VPD policies

---

## 3. API Canal — Data Exposure

### 3.1 Purpose
Programmatic access for third-party applications and downstream platforms. Replaces ad-hoc CSV/email exchanges.

### 3.2 Three sub-capabilities (per diagram)

#### 3.2.1 Secure REST APIs
- Each mart has a dedicated Spring Boot service (`cib-apmindus-mart-api-<domain>`)
- All endpoints follow REST conventions, OpenAPI 3.1 documented
- Authentication: OAuth2 client credentials flow for system-to-system; JWT for user-context calls
- Authorization: scope-based; e.g., `apmindus.mart.inventory:read`, `apmindus.mart.vulnerability:read`
- Rate limits enforced at the gateway: 100 req/s per client by default, configurable per client

##### Standard endpoint shape
```
GET  /api/apmindus/v1/inventory/applications?bu=...&page=...&size=...
GET  /api/apmindus/v1/inventory/applications/{id}
GET  /api/apmindus/v1/vulnerability/findings?severity=CRITICAL&status=OPEN
GET  /api/apmindus/v1/lifecycle/transitions?from=2026-01-01&to=2026-05-19
```

All collection endpoints support pagination, sorting, filtering, and field projection (`fields=id,name,status`).

#### 3.2.2 Third-party applications
- A **client registry** (`APM_PORTAL.T_API_CLIENT`) holds onboarded systems:
  - `CLIENT_BK`, `OWNER_TEAM`, `OAUTH_CLIENT_ID`, `ALLOWED_SCOPES`, `RATE_LIMIT`, `IP_ALLOWLIST`, `STATUS`
- Onboarding is a Camunda workflow (`process_api_client_onboarding`) requiring approvals
- Every call attaches `client_id` to audit logs

#### 3.2.3 Interface contract management
- Each external interface has a versioned contract YAML stored in `cib-apmindus-api-contracts/`
- Contract changes follow semantic versioning (`v1`, `v2`); breaking changes require parallel-running v2 for a deprecation period
- Consumer-driven contract testing (Pact) runs in CI to prevent inadvertent breakage
- Contract diff posted to API client owners 30 days before any v-bump

### 3.3 File exposure (companion to API)
- Where APIs aren't a good fit (very large extracts, third parties without API capability), the platform exposes **scheduled file drops**
- Files generated by Temporal workflow `WF_FILE_EXPORT_<contract>` → encrypted, dropped to dedicated SFTP path per consumer
- Same contract management, same audit

---

## 4. LLM Canal (IA Canal)

### 4.1 Purpose
Natural-language access to the platform's data and metadata, with traceable citations to the catalogue.

### 4.2 Two sub-capabilities (per diagram)

#### 4.2.1 Natural language querying
- Portal exposes a chat UI (`features/llm-assistant`)
- `cib-apmindus-llm-api` Spring Boot service mediates between the UI and the LLM
- **Pattern: Retrieval-Augmented Generation (RAG)**, not direct SQL generation, to keep traceability

Flow:
```
1. User question →
2. Embed question →
3. Vector search APM_SEM.T_VECTOR_CONTEXT for top-K relevant catalogue / metric / glossary entries →
4. For metric/dataset hits, optionally run pre-defined parameterized SQL against marts →
5. Assemble prompt: [system instructions + retrieved context + parameterized data + user question] →
6. Call LLM →
7. Return answer + source citations (catalogue IDs, metric IDs, freshness timestamps) →
8. Log full exchange in APM_OPS.T_LLM_INTERACTION
```

#### 4.2.2 Context catalogue
- The vector context table (`APM_SEM.T_VECTOR_CONTEXT`, defined in `05-semantic-layer.md §3.4`) is the LLM's grounded knowledge
- Refresh pipeline (`WF_VECTOR_CONTEXT_REFRESH`) nightly: any updated metric/dataset/glossary entry → regenerate description + embedding
- Manual override: stewards can add curated FAQ entries directly into the context catalogue

### 4.3 LLM service architecture

```
┌──────────────────────────────────────┐
│  LLM API (Spring Boot)               │
│  - Conversation state mgmt           │
│  - Retrieval (Oracle Vector Search)  │
│  - Prompt assembly                   │
│  - Model adapter (Claude / GPT /     │
│    org-internal LLM gateway)         │
│  - Guardrails (PII, scope)           │
│  - Citation extraction               │
└──────────────────────────────────────┘
              │
              ▼
┌──────────────────────────────────────┐
│  Org-approved LLM gateway            │
│  (proxies external LLM calls)        │
└──────────────────────────────────────┘
```

### 4.4 Guardrails
- **Scope guardrail**: questions outside APM Indus domain are refused with a polite message
- **PII guardrail**: responses do not include personally identifiable data unless the user has `ROLE_STEWARD` or higher
- **Hallucination control**: every numeric figure in a response must trace to a citation; the service rejects model outputs that don't satisfy this and re-prompts
- **Prompt injection defense**: user inputs are sanitized; system prompt is signed and version-pinned

### 4.5 Operational logging

```sql
CREATE TABLE APM_OPS.T_LLM_INTERACTION (
  INTERACTION_ID    VARCHAR2(36) PRIMARY KEY,
  USER_BK           VARCHAR2(50),
  SESSION_ID        VARCHAR2(36),
  QUESTION          CLOB,
  CONTEXT_IDS_USED  CLOB,                            -- JSON array of vector context IDs
  PROMPT_TOKENS     NUMBER,
  COMPLETION_TOKENS NUMBER,
  MODEL             VARCHAR2(50),
  RESPONSE          CLOB,
  CITATIONS_JSON    CLOB,
  LATENCY_MS        NUMBER,
  FEEDBACK          VARCHAR2(20),                    -- THUMBS_UP | THUMBS_DOWN | NONE
  CREATED_AT        TIMESTAMP
);
```

### 4.6 Evaluation
- Golden question set (`tests/llm/golden_questions.yaml`) — at minimum 100 questions across all four marts
- Regression tests in CI: similarity threshold against expected answers + presence of correct citations

---

## 5. Cross-channel contract

Regardless of channel, three guarantees hold:

1. **Same definitions** — a metric returns the same number whether queried via Power BI, API, or LLM
2. **Same freshness** — every response carries a data freshness timestamp
3. **Same security** — row-level security is enforced at the data layer, not duplicated per channel

---

## Done criteria

### BI canal
1. At least one Power BI workspace per mart published, with one signed-off report each.
2. Power BI on-prem gateway connected and refreshing on schedule.
3. Embedded Power BI tile renders in the portal with RLS applied.
4. Export service produces a 1M-row CSV without timing out.

### API canal
5. One Spring Boot service per mart deployed; OpenAPI 3.1 published.
6. Pact contract tests green for at least 2 consumer scenarios.
7. API client onboarding workflow tested end-to-end in QUA.

### LLM canal
8. Vector context table populated; nightly refresh workflow runs.
9. LLM service responds to a smoke-test question with valid citations.
10. Golden question regression suite > 80% accuracy on a baseline run.
