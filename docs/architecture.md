# Architecture and technical overview

How the platform is built, and why. Figures on this page were counted from the private repository in December 2026.

**Contents:** [System overview](#system-overview) · [Technology choices](#technology-choices) · [Back end](#back-end) · [Data model](#data-model) · [Calculations and reports](#calculations-and-reports) · [Authentication and authorisation](#authentication-and-authorisation) · [Validation and errors](#validation-and-error-handling) · [Security](#security) · [Deployment](#deployment) · [Testing](#testing-and-quality) · [Codebase](#codebase-in-numbers) · [Known limitations](#known-limitations)

---

## System overview

```mermaid
flowchart LR
    subgraph Client
        B["Browser<br/>static pages, no framework"]
    end
    subgraph Server["Company server (Docker Compose)"]
        N["nginx<br/>static files · /api proxy<br/>security headers · gzip"]
        A["Express 5 API<br/>17 domain modules"]
        DB[("PostgreSQL 16<br/>34 tables · 12 views · 23 triggers")]
        V[("uploads volume<br/>approval documents")]
    end
    MAIL["Company SMTP server"]
    B -- HTTPS --> N
    N -- "/api/*" --> A
    A -- Prisma 6 --> DB
    A --> V
    A -. "password codes,<br/>review notices" .-> MAIL
```

Only nginx is reachable from the network. The browser calls the API on the same origin through `/api`, so there is no cross-origin traffic to configure, and the database port is not published at all.

## Technology choices

| Layer | Technology | Why |
|---|---|---|
| Front end | HTML, CSS and JavaScript without a framework or build step | Deploys as plain files, works on a closed network with no CDN, and each page stays readable for a maintainer |
| Web server | nginx | Serves the pages, proxies `/api`, sets the security headers and caches versioned assets |
| API | Node.js 20, Express 5 | Small, well-known stack; one module per business area |
| Database | PostgreSQL 16 | Exact `NUMERIC`, views, triggers, partial indexes: rules that must hold even outside the application |
| Data access | Prisma 6 | Versioned migrations and typed queries; raw SQL for the aggregate report queries |
| Exports | ExcelJS, JSZip | Formatted workbooks; JSZip adds native chart parts that ExcelJS cannot write |
| Files and mail | Multer, Nodemailer | Uploads with size limits; SMTP through the company's own server |
| Security | jsonwebtoken, bcryptjs, sanitize-html | Short-lived signed tokens, password hashing, cleaning of the one rich-text page |
| Tests | node:test, Supertest | No extra framework; tests call the real Express app against a real PostgreSQL |
| Delivery | Docker Compose, GitHub Actions | One command on the server; the test suite runs on every push |

## Back end

The API has **111 endpoints in 17 modules**: `auth`, `users`, `fields`, `periods`, `submissions`, `reservoirInputs`, `prospects`, `reports`, `summaryReports`, `clusterSummary`, `fieldReport`, `presentation`, `finalReportDefinition`, `viewer`, `email`, `audit` and `admin`. Each module keeps its routes, controller and service apart, and business rules live in the services.

A request passes through the same steps every time:

```mermaid
flowchart LR
    R[Request] --> AU["authenticate<br/>verify token, reload user<br/>from the database"]
    AU --> RO["read-only guard<br/>viewer: allow-list only"]
    RO --> AZ["authorize<br/>role and ownership"]
    AZ --> VA["validate<br/>ids, enums, numbers"]
    VA --> SV["service<br/>transaction, period lock,<br/>audit record"]
    SV --> EH["error handler<br/>no stack traces or SQL in 5xx"]
```

- The user is **reloaded from the database on every request**, so a deactivation or a role change applies to the next call, whatever the token says.
- Writes to a reporting year take a shared lock on the period row and Final Approve takes an exclusive one, so **no write can slip into a year while it is being closed**.
- Every sensitive action writes an **audit event** (50 event types) in the same transaction as the change.

## Data model

34 tables. The simplified view below shows how a year's figures hang together.

```mermaid
erDiagram
    BLOCKS ||--o{ AREAS : "groups fields into clusters"
    BLOCKS ||--o{ FIELDS : contains
    AREAS |o--o{ FIELDS : clusters
    FIELDS ||--o{ RESERVOIRS : has
    USERS ||--o{ USER_FIELD_ASSIGNMENTS : owns
    FIELDS ||--o{ USER_FIELD_ASSIGNMENTS : "one active owner"
    REPORTING_PERIODS ||--o{ SUBMISSIONS : "one report per field and year"
    FIELDS ||--o{ SUBMISSIONS : reported
    SUBMISSIONS ||--o{ OIL_RESERVES : "per reservoir"
    RESERVOIRS ||--o{ OIL_RESERVES : ""
    SUBMISSIONS ||--o{ SUBMISSION_CHANGE_INPUTS : "reasons of change"
    RESERVOIRS ||--o{ RESERVOIR_INPUTS : "properties per year"
    REPORTING_PERIODS ||--o{ PROSPECT_LEADS : "exploration register"
    BLOCKS ||--o{ PROSPECT_LEADS : ""
    REPORTING_PERIODS ||--o{ FIELD_REPORT_INPUTS : "Field Report texts"
    REPORTING_PERIODS ||--o{ PERIOD_ATTACHMENTS : "approval documents"
    USERS ||--o{ AUDIT_LOGS : "append-only"
    USERS ||--o{ REFRESH_TOKENS : "rotating sessions"
```

`OIL_RESERVES` stands for six fact tables of the same shape: oil reserves, oil contingent resources, contingent oil of tested and untested fields, associated gas, non-associated gas and condensate, one row per report and reservoir.

**Rules enforced by the database itself:**

- **23 triggers.** Among other things, reports, figures and prospects of an approved year cannot be inserted, changed or deleted, even with raw SQL. The audit log is append-only, and a CO2 value cannot be stored for a field category that has none.
- **25 check constraints and partial unique indexes,** such as: one report per field and year, one active owner per field, at most one year that is not yet archived, value ranges, and snapshot columns that are all set or all empty.
- **12 SQL views** that compute the derived quantities per reservoir and the totals per field and cluster.
- **Exact numbers.** Typed values are stored as unbounded `NUMERIC`, with every digit that was typed. They travel as exact decimal text between the page, the API and the database, never as floating-point numbers.
- **Frozen history.** Final Approve copies the field, block and cluster names onto every report of the year, so a later rename or move cannot change an archived report.

## Calculations and reports

```mermaid
flowchart LR
    L["Loaders<br/>one aggregate SQL query<br/>per dataset"] --> C["calc/<br/>pure, unit-tested<br/>formula functions"] --> B["Builders<br/>one per report type"] --> M["Report model<br/>tables, charts, notes"]
    M --> P["Page<br/>HTML tables, SVG charts"]
    M --> X["Excel<br/>same tables, native charts"]
    M --> D["Presentation<br/>slides from the same model"]
```

- **Derived, never stored.** Consolidated reports are calculated from approved reports on request. Archived years cannot change, so their results are cached in memory and served with an `ETag`.
- **One model, three outputs.** The page, the Excel workbook and the slides read the same report model, and a chart reads the cells of the table it belongs to. They cannot disagree by construction, and the project's checker verifies it: 5,713 slide-to-database checks passed in the demonstration year.
- **Reference fidelity.** The report tables follow the reference workbook used at 2B OPCO, ARPR's first user, table by table, including its colours and chart types, and the calculation check against that workbook can be repeated with a script.
- **Live preview.** When the administrator types a value on a report page, the page sends the draft to a preview endpoint that returns the report as it would be once saved, without writing anything. Only the changed cells are replaced, so focus, caret and scroll position stay where they were.
- **Native Excel charts.** ExcelJS cannot write charts, so the workbook is produced first and the chart XML parts (3-D pies, waterfalls, line and column charts) are then added to the package with JSZip.

## Authentication and authorisation

- **Three roles:** field owner, administrator and a read-only viewer for government reviewers. Write rules also check ownership: an owner can change only the fields assigned to them.
- **Short access token, rotating refresh token.** Sign-in returns a 15-minute access token (HS256, algorithm pinned) kept in the tab, and sets a refresh token in an `HttpOnly`, `SameSite=Strict` cookie. Each refresh rotates the token; only its SHA-256 hash is stored. A rotated token presented again is treated as theft and its whole token family is revoked, while two tabs refreshing at the same moment are tolerated for ten seconds. Sessions end after 8 hours without use or 7 days in total.
- **Sign-out revokes everything** on the server; a password change, a reset or a deactivation does the same.
- **Passwords:** bcrypt hashes; a rule of at least eight characters with a letter, a digit and a symbol; new users set their own password through a six-digit emailed code (single use, valid ten minutes, keyed hash only).
- **Read-only role, deny by default.** A viewer may call only the read endpoints on an allow-list. Every other request, including any endpoint added later, is refused before route code runs. Responses to a viewer have every key that names a person removed.

## Validation and error handling

- Ids, enums, sort keys and numbers are validated before a service runs. Numbers are accepted only as plain decimals within their range, with up to 100 digits on each side of the decimal point.
- Business rules that the page also shows, such as balanced changes and sharing factors that add up to 1, are checked again on the server with the same code where possible.
- Errors carry a status and a machine-readable code. A 5xx response never contains a stack trace or SQL.
- Email never blocks the action that triggered it: a failed notice is logged, and the status change stays saved.

## Security

| Concern | Measure |
|---|---|
| Brute force | Login limited per identifier and address; ten wrong passwords lock the account for 15 minutes; one bcrypt comparison per attempt, so response time does not reveal whether an account exists |
| Session theft | Short access tokens, rotating `HttpOnly` refresh cookie with reuse detection, server-side sign-out |
| Cross-site requests | `SameSite=Strict` cookie plus a required custom header on the refresh route; no credentialed cross-origin access |
| Injection and markup | Parameterised queries; output escaped in the pages; the one rich-text page cleaned on the server with an allow-list |
| Headers | Content-Security-Policy, `X-Frame-Options: DENY`, `nosniff`, Referrer and Permissions policies on every response |
| Secrets | The server refuses to start in production with placeholder secrets; the SMTP password is encrypted with AES-256-GCM and never returned |
| Uploads | Size and count limits; pictures accepted only when their bytes are PNG, JPEG or WebP; approval documents stored under random names |
| Containers | Only nginx exposed; the API runs as an unprivileged user; the database port is not published |

## Deployment

```mermaid
flowchart TB
    subgraph Compose["docker compose up"]
        FE["frontend<br/>nginx:alpine<br/>port 8080"] --> BE["backend<br/>node:20-alpine<br/>runs migrations, then the API"]
        BE --> DB[("db<br/>postgres:16-alpine")]
        BE --- UP[("uploads volume")]
        DB --- PG[("postgres_data volume")]
    end
```

- **One command** builds and starts the three services. The backend applies the database migrations before it starts, retrying until the database is ready. Health checks order the start-up.
- **No outside connection needed.** Fonts and scripts are served by the application. Every CSS and JavaScript reference carries a content hash, so browsers keep files for a year and still pick up a release on the next page load. There is no build step.
- **Backups:** a script writes a verified, compressed database dump. The Final Approve dialog asks the administrator to confirm a backup, because Final Approve cannot be undone.
- **Hosted test copy:** a single-container variant runs on a free cloud host with a managed PostgreSQL, so stakeholders can try the application with demonstration data.
- **Demonstration data:** one command loads a deterministic, fictional dataset of users, fields, five reporting years, prospects, documents and audit history. The loader refuses to run in production, or against any database that already holds real data.

## Testing and quality

- **1,711 automated tests** in 70 files, all passing (December 2026). They run with Node's built-in test runner and Supertest against the real Express application, on a throw-away PostgreSQL schema that the tests refuse to run outside of.
- **Permission matrix.** Every endpoint is called as an anonymous caller, the owner, a non-owner, an administrator and a viewer, and the expected status is asserted. The same data produces the published permission table, and a test fails if any registered route is missing from it.
- **Scenario tests** play the whole yearly cycle end to end: create, report, reject, fix, approve, Final Approve blocked and then allowed, archive read-only, next year.
- **Database rules are tested directly**, for example that a trigger refuses a change to an archived year.
- **Continuous integration:** GitHub Actions runs the suite against a PostgreSQL 16 service on every push and pull request.
- **Data checks:** a verifier compares the demonstration data with an independent calculation, and a presentation checker compares every slide with the database.

## Codebase in numbers

| Part | Size |
|---|---|
| Back end | 17 modules, 111 endpoints, about 22,000 lines of JavaScript |
| Front end | 22 pages (plus 11 redirect pages for old addresses), about 22,000 lines of HTML, CSS and JavaScript |
| Database | 45 migrations (about 4,700 lines of SQL), 34 tables, 12 views, 23 triggers |
| Tests | 70 files, 1,711 tests, about 19,000 lines |

Line counts include comments and blank lines.

## Known limitations

Stated so that nothing on these pages promises more than the application does.

- Reasons are not collected for STOIIP changes or for the contingent oil of tested and untested fields, so those change charts show the total change without the full split.
- Under-development fields (UDF) can be reported, but the national summary tables do not include them yet.
- A rejection carries no comment; the administrator tells the owner what to correct.
- The Content-Security-Policy allows inline scripts, because each page has its own inline script.
- The login rate limiter keeps its counters in memory, which suits a single API instance.

---

[Back to the overview](../README.md) · [Engineering decisions](engineering.md) · [Workflow](workflow.md)
