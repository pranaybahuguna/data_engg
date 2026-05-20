# 11 — Tech Stack Reference

> Pinned versions, library choices, repository layout, CI/CD conventions. This file is the implementation agent's lookup table.

---

## 1. Language & runtime versions

| Component | Version | Notes |
|---|---|---|
| Java | **21 LTS** (Eclipse Temurin) | All backend services |
| Spring Boot | **3.3.x** | latest GA in the 3.3 line |
| Spring Cloud | **2024.0.x** | aligned with Spring Boot 3.3 |
| Spring Batch | **5.1.x** | |
| TypeScript | **5.4+** | strict mode mandatory |
| Angular | **18 LTS** | standalone components, signals |
| Node.js | **20 LTS** | build only; never production runtime |
| Python | **3.11** | Airflow DAGs, PySpark jobs, scripts |
| PySpark | **3.5+** | on Synapse / Databricks |
| dbt-core | **1.8+** | with `dbt-oracle 1.8+` adapter |
| Oracle | **23ai (23.5+)** | AI Vector Search required |
| Apache Airflow | **2.10+** | scheduled batch orchestration; CeleryExecutor or KubernetesExecutor for QUA+ |
| Airflow metadata DB | **PostgreSQL 15+** | dedicated; not Oracle |
| Temporal Server | **1.24+** | self-hosted or Cloud `[OPEN-DECISION]`; event-driven workflows only |
| Temporal Java SDK | **1.26+** | |
| Camunda | **8.5+** (Zeebe) | human / governance workflows |
| Apache Atlas | **2.4+** | |
| Apache Kafka | **3.7+** | for CDC / event streams |
| Apicurio Registry | **3.0+** | schema registry |
| HashiCorp Vault | **1.17+** | |
| Kubernetes | **1.30+** | AKS or on-prem |
| Helm | **3.15+** | |
| Terraform | **1.9+** | |

---

## 2. Library catalogue (Java / Spring Boot)

### 2.1 Core
- `org.springframework.boot:spring-boot-starter-web`
- `org.springframework.boot:spring-boot-starter-webflux` — for reactive connectors
- `org.springframework.boot:spring-boot-starter-security`
- `org.springframework.boot:spring-boot-starter-oauth2-resource-server`
- `org.springframework.boot:spring-boot-starter-actuator`
- `org.springframework.boot:spring-boot-starter-data-jpa`
- `org.springframework.boot:spring-boot-starter-validation`

### 2.2 Data access
- `com.oracle.database.jdbc:ojdbc11` — Oracle JDBC driver (21c+ compatible with 23ai)
- `org.flywaydb:flyway-database-oracle` — schema migrations
- `com.zaxxer:HikariCP` — connection pool (bundled with Spring Boot)

### 2.3 Observability
- `io.micrometer:micrometer-registry-prometheus`
- `io.opentelemetry:opentelemetry-api`
- `net.logstash.logback:logstash-logback-encoder`

### 2.4 Resilience
- `io.github.resilience4j:resilience4j-spring-boot3`

### 2.5 Orchestration & workflow
- `io.temporal:temporal-sdk`
- `io.temporal:temporal-spring-boot-starter`
- `io.camunda:spring-zeebe-starter`

### 2.6 Messaging
- `org.springframework.cloud:spring-cloud-stream-binder-kafka`

### 2.7 Cloud / storage
- `com.azure:azure-storage-file-datalake`
- `com.azure:azure-identity`
- `com.azure:azure-security-keyvault-secrets`

### 2.8 Testing
- `org.springframework.boot:spring-boot-starter-test`
- `org.testcontainers:oracle-xe`, `org.testcontainers:kafka`
- `au.com.dius.pact.consumer:junit5` — Pact consumer
- `au.com.dius.pact.provider:junit5spring` — Pact provider

### 2.9 API doc
- `org.springdoc:springdoc-openapi-starter-webmvc-ui`

### 2.10 Excel / Office
- `org.apache.poi:poi-ooxml` — XLSX
- For very large XLSX: `com.monitorjbl:xlsx-streamer`

---

## 3. Library catalogue (Angular)

- `@angular/*` — 18.x
- `@angular/material`
- `@ngrx/store`, `@ngrx/effects` — where state complexity warrants
- `rxjs` — bundled
- `@auth0/angular-jwt` — JWT helpers
- `openapi-generator-cli` — client SDK generation from API contracts
- `plotly.js-dist-min` — charts (or `ngx-charts`)
- `powerbi-client-angular` — Power BI embed
- `@playwright/test` — E2E
- `jest` — unit testing

---

## 4. Repository layout (monorepo or polyrepo)

**Recommendation**: polyrepo (per-service) for backend services + dbt; single Nx workspace for the Angular portal.

```
cib-apmindus-architecture/              # this MD set + ADRs + diagrams
cib-apmindus-data-model/                # logical + physical model, Flyway base DDL
cib-apmindus-infra/                     # Terraform
cib-apmindus-airflow/                   # Airflow DAGs (Python)
cib-apmindus-orchestration/             # Temporal workflows (Java)
cib-apmindus-camunda/                   # BPMN processes
cib-apmindus-semantic/                  # dbt-oracle project (semantic + marts)
cib-apmindus-spark/                     # PySpark heavy jobs
cib-apmindus-api-contracts/             # OpenAPI YAMLs
cib-apmindus-portal-ui/                 # Angular workspace
cib-apmindus-portal-gateway/            # Spring Cloud Gateway
cib-apmindus-portal-bff/
cib-apmindus-catalog-api/
cib-apmindus-dashboard-api/
cib-apmindus-mart-api-inventory/
cib-apmindus-mart-api-lifecycle/
cib-apmindus-mart-api-obsolescence/
cib-apmindus-mart-api-vulnerability/
cib-apmindus-llm-api/
cib-apmindus-iam-bridge/
cib-apmindus-request-svc/
cib-apmindus-export-svc/
cib-apmindus-ingestion-<source>/        # one per source (13+)
cib-apmindus-batch-<entity>/            # one per SSOT entity batch job
cib-apmindus-runbooks/
```

Shared internal libraries:
```
cib-apmindus-common-java/               # Maven BOM, shared DTOs, audit lib, observability lib
cib-apmindus-common-angular/            # design system tokens, shared components
```

---

## 5. Service skeleton structure (Java/Spring Boot)

```
cib-apmindus-<service>/
├── README.md                # service overview, runbook link, owner
├── pom.xml or build.gradle.kts
├── Dockerfile
├── helm/
│   ├── Chart.yaml
│   ├── values.yaml
│   ├── values-dev.yaml
│   ├── values-qua.yaml
│   ├── values-pre.yaml
│   └── values-prd.yaml
├── openapi/                 # API contract YAMLs (for API-exposing services)
├── src/main/java/com/bnpparibas/cib/apmindus/<service>/
│   ├── <Service>Application.java
│   ├── api/                 # REST controllers, DTOs, exception handlers
│   ├── domain/              # business logic
│   ├── adapter/             # outbound integrations (DB repos, downstream clients, kafka producers/consumers)
│   ├── config/              # SecurityConfig, OpenApiConfig, ObservabilityConfig
│   └── exception/
├── src/main/resources/
│   ├── application.yml
│   ├── application-<env>.yml
│   ├── db/migrations/V<n>__<desc>.sql
│   └── logback-spring.xml
└── src/test/
    ├── unit/
    ├── integration/
    └── contract/            # Pact tests
```

---

## 6. Coding conventions

### 6.1 Java
- Google Java Format (enforced via Spotless)
- Checkstyle and SpotBugs in CI; warnings break the build
- No `null` returns; use `Optional` or empty collections
- No checked exceptions in API; map to RFC 9457 problem details
- Records for DTOs; `@Builder` (Lombok) for complex builders only

### 6.2 TypeScript / Angular
- ESLint + Prettier
- Strict TS, `noImplicitAny`, `strictNullChecks`
- Smart / dumb component pattern; signals for local state, NgRx for shared
- All HTTP calls go through generated OpenAPI client; no `HttpClient` direct use in components

### 6.3 SQL
- Uppercase keywords, snake_case identifiers
- All DDL idempotent (Flyway forward-only)
- Every table has audit columns (`CREATED_AT`, `UPDATED_AT`, optionally `CREATED_BY`, `UPDATED_BY`)
- No vendor-specific syntax outside of Oracle-targeted code (`MERGE`, `CONNECT BY` OK)

### 6.4 dbt
- Models snake_case, prefix `v_`, `mv_`, `f_`, `d_`
- All models documented in `schema.yml` (description, columns, tests)
- Tags applied to every model (`tag:semantic`, `tag:mart_<name>`, etc.)
- `dbt test` must be green before any merge

---

## 7. CI/CD

### 7.1 Pipeline stages (per service)
1. **Validate** — lint, format check, dependency vulnerability scan (Snyk / OWASP DC)
2. **Build** — compile, unit tests, code coverage threshold (80% minimum)
3. **Integration test** — Testcontainers-backed tests
4. **Contract test** — Pact verification (consumer & provider as relevant)
5. **Package** — container image, push to org registry
6. **Deploy DEV** — Helm upgrade in DEV namespace (auto)
7. **Deploy QUA** — on tag (auto)
8. **Deploy PRE** — manual approval
9. **Deploy PRD** — manual approval + change ticket

### 7.2 Branching
- `main` is always deployable to DEV
- Tag `vX.Y.Z` triggers QUA deploy
- Release branches `release/<version>` cherry-pick fixes
- Conventional Commits format enforced

### 7.3 Artifact registry
- Container images: org-internal OCI registry, immutable tags
- Maven / npm: org-internal Nexus / Artifactory

---

## 8. Naming convention summary

| Artifact | Convention | Example |
|---|---|---|
| Repo | `cib-apmindus-<component>` | `cib-apmindus-mart-api-inventory` |
| Service / app | same as repo | |
| Container image | `cib-apmindus/<component>:<version>` | `cib-apmindus/mart-api-inventory:1.2.0` |
| Java package | `com.bnpparibas.cib.apmindus.<component>` | |
| Oracle schema | `APM_<purpose>` | `APM_SSOT`, `APM_MART_INVENTORY` |
| Oracle table | `T_<entity_singular>` | `T_APPLICATION` |
| Oracle view | `V_<entity>` | `V_APPLICATION_CURRENT` |
| Oracle materialized view | `MV_<purpose>` | `MV_INVENTORY_BY_BU_DAILY` |
| dbt model | snake_case with prefix | `v_application`, `mv_obso_top_exposed_apps` |
| Airflow DAG | `DAG_<LAYER>_<PURPOSE>` | `DAG_INGEST_GOLDENAPP_APPLICATIONS`, `DAG_REFRESH_MARTS` |
| Temporal workflow | `WF_<PURPOSE>` | `WF_INGEST_MYIAM_CDC`, `WF_EXPORT` |
| Spring Batch job | `JOB_<LAYER>_<PURPOSE>` | `JOB_RAW_GOLDENAPP_INGEST` |
| Camunda process key | `process_<domain>_<action>` | `process_dq_exception_review` |
| Temporal task queue | `apmindus-<purpose>` | `apmindus-cdc`, `apmindus-export` |
| K8s namespace | `apmindus-<env>` | `apmindus-prd` |
| ADLS container | `apmindus-<purpose>` | `apmindus-raw` |
| ADLS path (raw) | `/<source>/<dataset>/ingestion_date=YYYY-MM-DD/run_id=<uuid>/` | |

---

## 9. Quality gates

Before any environment promotion:

| Gate | DEV → QUA | QUA → PRE | PRE → PRD |
|---|---|---|---|
| Unit tests green | ✓ | ✓ | ✓ |
| Integration tests green | ✓ | ✓ | ✓ |
| Coverage ≥ 80% | ✓ | ✓ | ✓ |
| Contract tests green | ✓ | ✓ | ✓ |
| Security scan clean | ✓ | ✓ | ✓ |
| Performance test passed | — | ✓ | ✓ |
| Manual smoke test signed off | — | ✓ | ✓ |
| Change ticket approved | — | — | ✓ |
| Architect sign-off | — | — | ✓ |

---

## 10. Sizing & non-functional targets (Phase 1)

| NFR | Target |
|---|---|
| Daily mart refresh window | 04:30 – 06:00 CET |
| Portal page load (p95) | < 2 s |
| API response (p95, single-resource read) | < 200 ms |
| API response (p95, mart collection query) | < 1 s |
| LLM canal response (p95) | < 5 s |
| Ingestion job restart time | < 5 min |
| RTO (platform outage) | < 4 h |
| RPO | < 24 h (daily backup) for SSOT; loss-tolerant for marts (rebuildable) |
| Availability target (PRD) | 99.5% business hours |

---

## 11. Glossary

| Term | Meaning |
|---|---|
| APM | Application Portfolio Management |
| SSOT | Single Source Of Truth |
| Medallion | Layered data architecture: raw → integrated → semantic → marts |
| CDC | Change Data Capture |
| SCD | Slowly Changing Dimension |
| DQ | Data Quality |
| RLS | Row-Level Security |
| VPD | (Oracle) Virtual Private Database |
| PII | Personally Identifiable Information |
| MV | Materialized View |
| BU | Business Unit |
| EOS / EOL | End-of-Support / End-of-Life |
| RAG | Retrieval-Augmented Generation |
| BFF | Backend-For-Frontend |
| ADR | Architecture Decision Record |

---

## Done criteria

1. All version pins agreed and documented in this file (or its successor ADRs if changes occur).
2. Service skeleton template repo (`cib-apmindus-service-template`) created with the §5 structure.
3. CI/CD pipeline template available; new services bootstrap from it.
4. Quality gates enforced in pipelines (not documentary only).
5. Sizing targets baselined with a load test against a representative mart query.
