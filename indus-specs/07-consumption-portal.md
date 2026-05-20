# 07 — Consumption Portal (Unified Entry Point)

> Implements the **CONSUMPTION PORTAL — UNIFIED ENTRY POINT** block. Single authenticated, role-based front door across BI, API, and LLM channels, with a catalog of exposed services and personalized dashboards.

## 1. Mission

The portal is the only place where business users discover, request, and consume data services. It hides the underlying multi-layer architecture and gives every user:

- A **service catalogue** of everything they're entitled to use (datasets, dashboards, APIs, LLM bots)
- A **personalized dashboard** tailored to their role and recent activity
- **Single sign-on** via MYIAM, with role-based access enforced from the URL to the data row

---

## 2. Architecture overview

```
┌──────────────────────────────────────────┐
│  Angular SPA (TypeScript)                │
│  - Service catalogue                     │
│  - Dashboards                            │
│  - Search                                │
│  - Request / approval workflows          │
└──────────────────────────────────────────┘
              │ HTTPS / JWT
              ▼
┌──────────────────────────────────────────┐
│  Spring Cloud Gateway                    │
│  - JWT verification                      │
│  - Rate limiting                         │
│  - Routing                               │
└──────────────────────────────────────────┘
              │
   ┌──────────┼─────────────┬───────────────┐
   ▼          ▼             ▼               ▼
Portal API  Catalog API  Dashboard API   Channel adapters
(Spring Boot services — see §4)
              │
              ▼
┌──────────────────────────────────────────┐
│  Oracle 23ai — APM_PORTAL schema          │
│  + reads to APM_SEM and APM_MART_*        │
└──────────────────────────────────────────┘
```

---

## 3. Frontend (Angular)

### 3.1 Stack
- **Angular 18+** (standalone components, signals)
- **TypeScript 5.x**, strict mode enabled
- **NgRx** for state (or Angular signals where simpler)
- **Angular Material** + a corporate design system tokens package (BNP Paribas green palette)
- **i18n**: French and English at minimum; framework: Angular i18n
- **Charts**: Plotly or ngx-charts; Power BI embedded for native BI tiles
- **Build**: Nx workspace if multi-app; otherwise plain Angular workspace
- **Testing**: Jest + Playwright (E2E)

### 3.2 Application structure

```
apmindus-portal-ui/
├── projects/
│   └── apmindus-portal/
│       ├── src/app/
│       │   ├── core/                # auth, http interceptors, error handling
│       │   ├── shared/              # design system wrappers, pipes, directives
│       │   ├── features/
│       │   │   ├── catalogue/       # service catalogue
│       │   │   ├── dashboard/       # personalized dashboards
│       │   │   ├── inventory/
│       │   │   ├── lifecycle/
│       │   │   ├── obsolescence/
│       │   │   ├── vulnerability/
│       │   │   ├── llm-assistant/   # LLM canal UI
│       │   │   └── admin/
│       │   └── layout/
│       └── assets/
└── design-system/                   # BNPP tokens (color, typography, spacing)
```

### 3.3 Routing & module boundaries
- Lazy-loaded feature modules
- Route guards: `AuthGuard`, `RoleGuard(role: string[])`
- Route data carries required permissions; the guard checks against the user's claims from the JWT

### 3.4 UX principles (per Pranay's preferences)
- **High contrast** by default (dark backgrounds optional, never low-contrast text)
- **Information density** appropriate for analyst users — no excessive whitespace
- **Concrete labels and plain language** — avoid abstract jargon
- Every screen has a visible **data freshness indicator** (last refresh ts of the underlying mart)
- Every dataset/metric shown links to its catalogue entry

---

## 4. Backend services (Spring Boot microservices)

All services share the same skeleton: Java 21, Spring Boot 3.3+, Spring Security with OAuth2 resource server, Springdoc OpenAPI, Micrometer + Prometheus, structured JSON logging to ELK.

### 4.1 Service inventory

| Service | Repo | Responsibility |
|---|---|---|
| `cib-apmindus-portal-gateway` | gateway | Spring Cloud Gateway, JWT validation, rate limiting |
| `cib-apmindus-portal-bff` | portal-bff | Backend-for-frontend; aggregates downstream APIs into UI-friendly views |
| `cib-apmindus-catalog-api` | catalog-api | Reads `APM_SEM.T_CATALOG_*`, exposes search + browse |
| `cib-apmindus-dashboard-api` | dashboard-api | Personalized dashboards: tile definitions, user preferences |
| `cib-apmindus-mart-api-<domain>` | mart-api-* | One per mart (inventory, lifecycle, obsolescence, vulnerability) |
| `cib-apmindus-llm-api` | llm-api | LLM canal entry point (see `08-consumption-channels.md`) |
| `cib-apmindus-iam-bridge` | iam-bridge | Federates MYIAM claims, maps to platform roles |
| `cib-apmindus-request-svc` | request-svc | Service / access requests; integrates Camunda for approvals |

### 4.2 Standard service skeleton

```
cib-apmindus-<service>/
├── src/main/java/com/bnpparibas/cib/apmindus/<service>/
│   ├── <Service>Application.java
│   ├── api/                    # REST controllers + DTOs
│   ├── domain/                 # business logic / services
│   ├── adapter/                # outbound: DB, downstream APIs, Kafka
│   ├── config/                 # security, observability, OpenAPI
│   └── exception/
├── src/main/resources/
│   ├── application.yml
│   ├── application-<env>.yml
│   └── db/migrations/          # Flyway SQL
├── src/test/
├── Dockerfile
├── helm/
└── openapi/<service>.yaml      # generated, committed
```

### 4.3 Cross-cutting requirements
- All endpoints documented in OpenAPI 3.1; the YAML is committed and the Angular client SDK is **generated** from it (`openapi-generator-cli`)
- All controllers protected by Spring Security; method-level `@PreAuthorize` on every endpoint
- All write operations idempotent with `Idempotency-Key` header
- All responses include `X-Request-Id`, `X-Data-Freshness-Ts` (where applicable)

---

## 5. Oracle schema — `APM_PORTAL`

Holds portal-specific operational data: users (cached), preferences, dashboards, requests, audit.

```sql
CREATE TABLE APM_PORTAL.T_USER_PROFILE (
  USER_BK            VARCHAR2(50) PRIMARY KEY,        -- MYIAM identifier
  DISPLAY_NAME       VARCHAR2(200),
  EMAIL              VARCHAR2(200),
  PRIMARY_ROLE       VARCHAR2(50),
  LAST_LOGIN_TS      TIMESTAMP,
  PREFERENCES_JSON   CLOB,
  CREATED_AT         TIMESTAMP,
  UPDATED_AT         TIMESTAMP
);

CREATE TABLE APM_PORTAL.T_DASHBOARD (
  DASHBOARD_ID       VARCHAR2(36) PRIMARY KEY,
  OWNER_USER_BK      VARCHAR2(50) NOT NULL,
  NAME               VARCHAR2(200),
  LAYOUT_JSON        CLOB,                            -- grid layout
  IS_PERSONAL        CHAR(1),                         -- Y | N (templates have N)
  IS_TEMPLATE        CHAR(1),
  ROLE_SCOPE         VARCHAR2(50),                    -- if template
  CREATED_AT         TIMESTAMP,
  UPDATED_AT         TIMESTAMP
);

CREATE TABLE APM_PORTAL.T_DASHBOARD_TILE (
  TILE_ID            VARCHAR2(36) PRIMARY KEY,
  DASHBOARD_ID       VARCHAR2(36) REFERENCES APM_PORTAL.T_DASHBOARD,
  TILE_TYPE          VARCHAR2(30),                    -- METRIC_CARD | CHART | TABLE | POWERBI_EMBED | LLM_PROMPT
  CONFIG_JSON        CLOB,                            -- query, filters, viz options
  POSITION_X         NUMBER,
  POSITION_Y         NUMBER,
  WIDTH              NUMBER,
  HEIGHT             NUMBER
);

CREATE TABLE APM_PORTAL.T_SERVICE_REQUEST (
  REQUEST_ID         VARCHAR2(36) PRIMARY KEY,
  REQUESTER_USER_BK  VARCHAR2(50),
  REQUEST_TYPE       VARCHAR2(50),                    -- ACCESS | NEW_REPORT | DATA_QUERY | INTEGRATION
  PAYLOAD_JSON       CLOB,
  STATUS             VARCHAR2(20),                    -- SUBMITTED | IN_REVIEW | APPROVED | REJECTED | FULFILLED
  CAMUNDA_PROC_ID    VARCHAR2(100),
  CREATED_AT         TIMESTAMP,
  RESOLVED_AT        TIMESTAMP
);

CREATE TABLE APM_PORTAL.T_AUDIT_EVENT (
  EVENT_ID           VARCHAR2(36) PRIMARY KEY,
  USER_BK            VARCHAR2(50),
  EVENT_TYPE         VARCHAR2(50),                    -- LOGIN | DATA_ACCESS | EXPORT | REQUEST_SUBMITTED | DASHBOARD_VIEWED
  RESOURCE           VARCHAR2(500),
  ATTRIBUTES_JSON    CLOB,
  EVENT_TS           TIMESTAMP
);
```

---

## 6. Authentication & authorization

### 6.1 SSO flow
- MYIAM is the IdP (OIDC)
- Portal uses Authorization Code + PKCE flow
- Spring Cloud Gateway validates the JWT; downstream services trust the gateway and revalidate the JWT as resource servers

### 6.2 Role model

Roles are coarse-grained at the portal level; fine-grained authorization happens via row-level security in Oracle and field-level filtering in DTOs.

| Role | Description |
|---|---|
| `ROLE_VIEWER` | Read-only access to dashboards, catalogue, marts via API |
| `ROLE_ANALYST` | Adds ad-hoc reporting, exports, LLM canal |
| `ROLE_STEWARD` | Adds DQ exception management, catalogue editing |
| `ROLE_ARCHITECT` | Adds lineage admin, metric registration |
| `ROLE_ADMIN` | Adds user/role management, platform configuration |

### 6.3 Row-level security
- Oracle VPD policies on mart views enforce filtering by user's authorized org units
- The user's authorized org units come from MYIAM claims, cached in `APM_PORTAL.T_USER_PROFILE.PREFERENCES_JSON` and refreshed on every login

### 6.4 Audit
- Every data access through the portal writes an event to `T_AUDIT_EVENT`
- Audit retention: 10 years

---

## 7. Personalized dashboards

### 7.1 Templates by role
- `template_viewer_default` — high-level inventory + lifecycle KPIs
- `template_analyst_default` — detailed mart explorers + saved queries panel
- `template_steward_default` — DQ exception queue, stewardship tasks
- `template_architect_default` — lineage browser, schema diff, change log

A new user is provisioned with the relevant template; they can clone & customize into a personal dashboard.

### 7.2 Tile types
- **Metric card** — single KPI from semantic metric registry
- **Chart** — line / bar / pie backed by mart query
- **Table** — paginated mart query
- **Power BI embed** — embedded report or tile
- **LLM prompt** — pre-defined LLM question (e.g., "Summarize this week's obsolescence changes")

---

## 8. Service catalogue UI

- Faceted search over `APM_SEM.T_CATALOG_DATASET` and `T_CATALOG_FIELD`
- Filters: layer, classification, owner, tag, PII
- Each entry shows: definition, lineage upstream/downstream, metrics derived from it, sample query, "Request access" button (triggers Camunda)

---

## Done criteria

1. Angular shell deployed in DEV with MYIAM SSO functioning end-to-end.
2. All 8 backend services deployed with `/actuator/health` green; OpenAPI YAMLs published.
3. `APM_PORTAL` schema deployed; Flyway migrations idempotent across environments.
4. At least one role-template dashboard renders correctly for `ROLE_VIEWER`.
5. Service catalogue searchable; faceting works against seeded data.
6. Audit events captured for login, dashboard view, and a sample export.
7. Row-level security verified: a `ROLE_VIEWER` from BU-A cannot see BU-B applications.
