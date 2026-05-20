# 10 — Security & Access, Governance & Quality, Operations & Observability

> Implements the three **transversal blocks** at the bottom of the architecture diagram. These concerns cut across every layer.

---

## PART A — SECURITY & ACCESS

The diagram lists three sub-components: Row-level security, Audit log, Role-based access control.

### A.1 Identity & authentication

- **Identity provider**: MYIAM (org-standard, OIDC)
- **Federation**: Portal and all services trust MYIAM-issued JWTs
- **Service-to-service**: OAuth2 client credentials flow via internal token service (Keycloak)
- **Vault**: HashiCorp Vault for secrets (DB credentials, API keys, encryption keys); no plaintext secrets anywhere

### A.2 Role-based access control (RBAC)

#### Platform roles (coarse)
Defined in `07-consumption-portal.md §6.2`:
- `ROLE_VIEWER`, `ROLE_ANALYST`, `ROLE_STEWARD`, `ROLE_ARCHITECT`, `ROLE_ADMIN`

#### API scopes (fine)
For programmatic access, finer scopes:
- `apmindus.mart.inventory:read`
- `apmindus.mart.lifecycle:read`
- `apmindus.mart.obsolescence:read`
- `apmindus.mart.vulnerability:read`
- `apmindus.catalog:read`
- `apmindus.catalog:write` (steward+)
- `apmindus.metric:write` (architect+)
- `apmindus.admin:*` (admin only)

#### Role-scope mapping
Maintained in `APM_PORTAL.T_ROLE_SCOPE` and synced to the IdP. The user's effective scopes are emitted as JWT claims at login.

### A.3 Row-level security (RLS)

Enforced at the **Oracle layer** via **Virtual Private Database (VPD)** policies. This means RLS applies regardless of how data is accessed (Power BI, API, ad-hoc SQL).

#### VPD policy example
```sql
CREATE OR REPLACE FUNCTION APM_SEC.fn_org_unit_filter (
  schema_name IN VARCHAR2,
  object_name IN VARCHAR2
) RETURN VARCHAR2 IS
  v_user VARCHAR2(100) := SYS_CONTEXT('USERENV','SESSION_USER');
  v_authorized_bus VARCHAR2(4000);
BEGIN
  SELECT AUTHORIZED_BUS_CSV
    INTO v_authorized_bus
    FROM APM_SEC.T_SESSION_CONTEXT
   WHERE USER_BK = SYS_CONTEXT('APMINDUS','USER_BK');
  RETURN 'OWNING_BU_BK IN (' || v_authorized_bus || ')';
END;
/

BEGIN
  DBMS_RLS.ADD_POLICY(
    object_schema    => 'APM_MART_INVENTORY',
    object_name      => 'F_APPLICATION_INVENTORY',
    policy_name      => 'POL_RLS_APP_INV_BU',
    function_schema  => 'APM_SEC',
    policy_function  => 'fn_org_unit_filter',
    statement_types  => 'SELECT'
  );
END;
/
```

Session context (`APMINDUS.USER_BK`) is set by the connection pool via `DBMS_SESSION.SET_IDENTIFIER` after JWT validation in the API gateway, so every Oracle query carries the user's identity.

#### Sensitive-data tagging
- Fields tagged `PII_FLAG='Y'` in `T_CATALOG_FIELD` are masked by default
- `APM_SEC.T_MASKING_POLICY` defines per-field rules (full mask, partial mask, hash, format-preserving)
- Spring Boot DTO mappers apply masking when the requesting user lacks `apmindus.pii:read` scope

### A.4 Audit log

#### What is audited
- All authentication events (login, logout, token refresh, failure)
- All data access (every API call, dashboard view, export, LLM interaction)
- All write operations (catalogue edits, metric definitions, configuration changes)
- All workflow & process state changes (Temporal & Camunda already capture this; we mirror critical events into our audit table for unified querying)

#### Storage
- Operational audit in `APM_PORTAL.T_AUDIT_EVENT` (defined in `07-consumption-portal.md §5`)
- Long-term archive shipped to **Azure Blob immutable storage** with 10-year retention and legal hold capability
- Daily export job (`DAG_AUDIT_ARCHIVE`) moves older audit events to archive

#### Querying
- Audit UI in the portal (admin-only) with filtering and CSV export
- All audit queries are themselves audited (yes, audit-on-audit) to detect misuse

---

## PART B — GOVERNANCE & QUALITY

The diagram lists three sub-components: Data reconciliation process, Cross-domain management, Data stewardship.

### B.1 Stewardship model

- Every business entity has a **designated steward** (recorded in `APM_SEM.T_CATALOG_DATASET.OWNER`)
- Stewards are responsible for:
  - Approving schema and metric changes
  - Resolving DQ exceptions and dedup reviews
  - Maintaining business definitions in the catalogue and glossary
- A **chief data steward** owns cross-domain reference data (REFWEB-sourced dimensions)

### B.2 Data reconciliation process

Reconciliation ensures the platform's numbers tie back to source systems for trust-building.

#### Reconciliation jobs
- `JOB_RECON_<entity>` — daily Spring Batch jobs that compare counts and key metrics between source and SSOT
- Output: `APM_OPS.T_RECONCILIATION_RESULT(date, entity, source_count, ssot_count, delta, delta_pct, status, notes)`
- Alerts when delta exceeds tolerance thresholds (configurable per entity)
- Reconciliation report consumable via the portal under "Governance"

#### Cross-channel reconciliation
- Quarterly: same metric value retrieved via API, BI, and LLM canals — should match exactly
- Test suite in `tests/recon/cross_channel.py` runs in CI

### B.3 Cross-domain management

When data spans multiple domains (e.g., an application owned jointly by two BUs), conflicts arise.

#### Resolution mechanisms
- **Authoritative source ranking** per attribute: declared in `APM_SSOT.T_SOURCE_PRIORITY(entity, attribute, source_system, priority)`. Higher-priority wins on conflict.
- **Cross-domain conflict resolution workflow**: Camunda `process_cross_domain_conflict` engages affected domain stewards
- **Master data management committee**: monthly cadence to review unresolved cross-domain issues

### B.4 Data quality framework

(Already specified in `04-integrated-warehouse-ssot.md §4.5`. Cross-references below.)

- **Rule registration**: `APM_SSOT.T_DQ_RULE`
- **Exception capture**: `APM_OPS.T_DQ_EXCEPTION`
- **Exception resolution**: Camunda `process_dq_exception_review`
- **DQ scorecard**: per-entity scorecard in the portal (% records passing, trend over time, top failing rules)

#### Categorization
Rules are categorized into **six dimensions** for reporting:
1. Completeness
2. Uniqueness
3. Validity
4. Consistency
5. Accuracy
6. Timeliness

The DQ scorecard breaks down passes/fails by dimension per entity.

### B.5 Stewardship UI

Portal feature under `features/stewardship`:
- DQ exception queue with filters
- Dedup review queue
- Catalogue editing
- Glossary editing
- Metric definition workspace

---

## PART C — OPERATIONS & OBSERVABILITY

The diagram lists four sub-components: Data pipelines monitoring, Incident & rejection management, Environment management, Technical & functional documentation.

### C.1 Data pipelines monitoring

#### Three pillars

**1. Metrics (Prometheus + Grafana)**

Standard metric names emitted by every job / service:
| Metric | Type | Tags |
|---|---|---|
| `apmindus.ingestion.records.count` | Counter | source, dataset, mode, status |
| `apmindus.ingestion.duration.ms` | Histogram | source, dataset |
| `apmindus.ingestion.errors.count` | Counter | source, dataset, error_category |
| `apmindus.ssot.merge.duration.ms` | Histogram | entity |
| `apmindus.dq.exceptions.count` | Counter | entity, severity |
| `apmindus.workflow.duration.ms` | Histogram | workflow |
| `apmindus.mart.refresh.duration.ms` | Histogram | mart |
| `apmindus.api.request.duration.ms` | Histogram | service, endpoint, status |
| `apmindus.llm.interaction.tokens` | Counter | model, status |
| `apmindus.export.bytes` | Counter | format, mart |

Grafana dashboards: one per layer + one platform overview.

**2. Logs (ELK stack)**

- Every service emits **structured JSON logs** to stdout
- Logback / Logstash forwarders ship to Elasticsearch
- Required log fields: `timestamp`, `level`, `service`, `request_id`, `user_bk`, `run_id`, `workflow_id`, `message`, `error.type`, `error.stack`
- Retention: 90 days hot, 1 year warm, archive after

**3. Traces (OpenTelemetry → Tempo / Jaeger)**

- All HTTP / gRPC calls instrumented via Spring Boot OTel starter
- Trace context propagated through Kafka headers, Temporal activities, Camunda variables
- Service map visible in Grafana Tempo

#### Alerting

| Alert | Condition | Channel |
|---|---|---|
| Ingestion failure | Workflow status FAILED | PagerDuty on-call |
| SLA breach | Marts not refreshed by 06:30 CET | PagerDuty + email |
| DQ critical exception spike | > 100 critical exceptions / hour | Steward Slack + email |
| API error rate | > 5% 5xx over 5min | On-call |
| LLM latency | p95 > 10s | LLM team Slack |

### C.2 Incident & rejection management

#### Incidents (infra / pipeline failures)
- Triggered by alerting → ServiceNow ticket auto-created via integration → assigned to platform on-call
- Post-incident review for severity ≥ 2; outcomes tracked in `APM_OPS.T_INCIDENT_PIR`

#### Rejections (data quality)
- Rejected records flow to `APM_OPS.T_DQ_EXCEPTION`
- Camunda workflow handles steward resolution
- Weekly rejection report per source / per entity automated via portal

### C.3 Environment management

#### Environments
| Env | Compute | Data | Notes |
|---|---|---|---|
| `DEV` | Shared K8s namespace | Synthetic | Developers self-serve |
| `QUA` | Dedicated K8s namespace | Anonymized prod extract | QA + integration |
| `PRE` | Dedicated, prod-sized | Masked prod | Performance + UAT |
| `PRD` | Dedicated, prod-sized | Real | Production |

#### Provisioning
- All infrastructure as code (Terraform modules in `cib-apmindus-infra/`)
- Modules: ADLS, Oracle PDB, Kubernetes namespaces, Temporal namespaces, MYIAM clients, network rules
- Promotion: GitOps; PRs merged to `env/<env>` branches trigger Terraform apply through the org's DevOps Platform

#### Configuration
- Application config in `application-<env>.yml` + Spring Cloud Config / Consul KV
- Secrets in Vault, scoped per env, accessed via Vault Agent sidecar

#### Data refresh between environments
- QUA / PRE refreshed from PRD nightly via masking pipeline (`DAG_ENV_REFRESH`)
- Masking rules per `APM_SEC.T_MASKING_POLICY`

### C.4 Technical & functional documentation

#### What lives where
| Doc type | Location |
|---|---|
| Architecture (these MD files) | `cib-apmindus-architecture/` (this repo) |
| Per-service technical docs | Each service repo `/docs` (auto-generated from javadoc + AsciiDoc) |
| API contracts | `cib-apmindus-api-contracts/` (OpenAPI files) |
| Data model | `cib-apmindus-data-model/` (logical + physical + ERD) |
| ADRs (Architecture Decision Records) | `cib-apmindus-architecture/adr/` (markdown, numbered) |
| User documentation | Confluence space `APMINDUS` |
| Runbooks (on-call) | `cib-apmindus-runbooks/` |

#### Documentation rules
- Every architectural decision → ADR in MADR format
- Every new service → ADR + runbook before go-live
- ADRs reviewed in monthly architecture forum
- Functional docs updated by product owners; technical docs maintained by service owners; both audited quarterly

---

## Done criteria

### Security
1. MYIAM SSO functioning across portal and all services.
2. VPD policies deployed on all mart fact tables; tested with users from two different BUs.
3. Audit table populated with every key event type; 10-year archival tested.
4. Vault integration: zero plaintext secrets in any repo or config map.

### Governance & quality
5. At least one reconciliation job per entity, results visible in portal.
6. DQ rule library covers all minimum rules (BK not-null, uniqueness, ref integrity) for every SSOT entity.
7. Steward UI functional for DQ exception review.
8. Cross-channel reconciliation passes for at least one metric.

### Operations
9. Grafana dashboards published per layer; alerts wired to PagerDuty.
10. Logs from every service reach ELK; sample trace from API call to mart query visible in Tempo.
11. Terraform modules apply cleanly to a new environment from scratch.
12. ADR repository initialized with at least the 10 foundational decisions documented.
