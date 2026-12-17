<div align="center">

# Reserves Reporting Platform

### Annual oil and gas reserves reporting, from field entry to the approved final report

**ARPR** (Annual Review of Petroleum Resources) is a full-stack web application that replaces a spreadsheet-based annual review of petroleum reserves and resources. Field engineers enter and explain their figures, an administrator reviews and approves them, and the final report, the year-on-year change analysis and the review deck are calculated from the approved data. ARPR is an independent product; its first deployment is in use at **2B Operating Company (2B OPCO)**.

![Node.js 20](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white) ![Express 5](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white) ![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white) ![Prisma 6](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white) ![Tests](https://img.shields.io/badge/tests-1%2C711%20passing-2E7D5B) ![Source](https://img.shields.io/badge/source%20code-private-lightgrey)

**[Product tour](docs/product-tour.md) · [Reports](docs/reports.md) · [Workflow](docs/workflow.md) · [Architecture](docs/architecture.md) · [Engineering decisions](docs/engineering.md) · [Gallery](docs/gallery.md)**

</div>

<p align="center"><img src="docs/images/hero-overview.png" alt="The administrator's Overview: what still blocks the year, key figures, report progress by block and the reports waiting longest for review" width="100%"></p>

> **Note.** **ARPR is an independent product.** The software and all rights to it belong to its developers; it is not owned by, or made exclusively for, any company that uses it. 2B Operating Company (2B OPCO) is the first company to use ARPR, and its name and logo appear here with permission.
> **The source code is private.** This repository presents the product, its workflows and its engineering without the code.
> Every screenshot comes from the running application, filled with **fictional demonstration data**: the fields, people and figures are invented and are not 2B OPCO's actual reserves. A walkthrough or a code review is available on request.

## At a glance

| Area | Detail |
|---|---|
| **Status** | Independent product owned by its developers; in use at 2B OPCO, its first user, and planned for other operators |
| **Users** | Three roles: field owners (reservoir engineers), an administrator, and a read-only account for government reviewers |
| **Domain** | PRMS reserves and contingent resources for producing, under-development, tested and untested fields, plus prospects and leads |
| **Reporting** | 9 report types, including a final report of 33 numbered tables and a generated review deck of 61 slides in the demonstration year |
| **Control** | Two-step approval, a balance check on every year-on-year change, and a year that locks for good once it is archived |
| **Back end** | 111 REST endpoints in 17 domain modules; 34 tables, 12 SQL views and 23 triggers in PostgreSQL |
| **Quality** | 1,711 automated tests, including a permission test of every endpoint for five kinds of caller; CI on every push |
| **Delivery** | Docker Compose (web server, API, database) for an on-premises server; no build step and no outside connection needed |

## The problem

Every year each field owner compiled reserves and resources figures by hand in spreadsheets. Reviewers checked the same numbers again by hand, and the summary tables of the yearly workbook were rebuilt from scratch for the final report and the review meeting. The result was slow sign-off, figures that could differ between the report, the workbook and the slides, and no record of who changed what.

A credible annual review needs more than storage. Every change against last year has to be explained, a reviewer has to approve each field before it counts, and once the year is signed off nobody should be able to change it, not even an administrator.

## The solution

One system of record with a controlled yearly cycle:

```mermaid
flowchart LR
    A([Open the year]) --> B[Field owners enter volumes<br/>and reservoir properties]
    B --> C[Every change against last year<br/>is explained and must balance]
    C --> D{First approval<br/>by the administrator}
    D -- rejected or pending --> B
    D -- approved --> E[Final report, change analysis<br/>and deck are recalculated]
    E --> F[Final Approve<br/>with approval documents]
    F --> G([Archive: the year<br/>becomes read-only])
```

- **Enter once.** Each field report starts from last year's approved values. The engineer changes what moved, and the gas and condensate figures follow from the oil volumes and the reservoir properties.
- **Explain every change.** Production, revision, reclassification and new inclusion must add up to the difference from last year, or the report cannot be submitted.
- **Approve in two steps.** The administrator approves each field. Later the whole year receives Final Approve with its approval documents and is then archived.
- **Publish from one source.** Final report tables, change analysis, slides, Excel files and PDFs are produced from the same approved figures, so a total is the same wherever it appears.

## Three roles

<table>
<tr>
<td width="33%" valign="top"><a href="docs/images/presentation/owner/owner-home.png"><img src="docs/images/thumbs/owner/owner-home.png" alt="Field owner's Home page listing six fields with their category, report status and next action"></a><br><sub>Home: each owner sees their own fields, the status of each report and the one action that comes next.</sub></td>
<td width="33%" valign="top"><a href="docs/images/presentation/admin/admin-overview.png"><img src="docs/images/thumbs/admin/admin-overview.png" alt="Administrator Overview with key figures, report progress by block and attention lists"></a><br><sub>Overview: what still blocks the year, key figures, progress by block, and the reports waiting longest.</sub></td>
<td width="33%" valign="top"><a href="docs/images/presentation/reviewer/reviewer-home.png"><img src="docs/images/thumbs/reviewer/reviewer-home.png" alt="Read-only reviewer home with the status of the year and links to every report"></a><br><sub>The reviewer's home: year status and every report, read-only.</sub></td>
</tr>
</table>

| Role | What they do |
|---|---|
| **Field owner** | Enters and submits the report of each assigned field, explains the changes, maintains reservoir properties and writes the Field Report of the cluster. |
| **Administrator** | Maintains blocks, clusters, fields and users, reviews every report, prepares the final report and the deck, and closes the year. |
| **Government reviewer** | Reads approved reports, the final report and the deck online, and exports them. The account cannot change anything and never sees people's names. |

## Modules

| Module | Used by | Purpose |
|---|---|---|
| [Field report entry](docs/product-tour.md#2-field-report-entry) | Field owner | Volumes, production and resources per reservoir, with calculated totals |
| [Summary Changes](docs/product-tour.md#4-summary-changes-and-its-balance-check) | Field owner | The reasons for every change against the previous year, checked for balance |
| [Properties](docs/product-tour.md#5-reservoir-properties) | Field owner | Reservoir and fluid properties that feed the gas, condensate and CO2 figures |
| [Field Report](docs/product-tour.md#6-field-report) | Field owner | The written report of a cluster: narrative, pictures and calculated tables |
| [Prospects and leads](docs/product-tour.md#7-prospects-and-leads) | Owner, administrator | The exploration register with prospective and risked resources |
| [Structure and users](docs/product-tour.md#8-structure-and-ownership) | Administrator | Blocks, clusters, fields, reservoirs, ownership and accounts |
| [Overview](docs/product-tour.md#10-overview-dashboard) | Administrator | Progress of the year and what still blocks it |
| [First approval](docs/product-tour.md#11-first-approval) | Administrator | Review queue: approve, reject or set pending, alone or in bulk |
| [Consolidated reports](docs/reports.md) | Administrator, reviewer | Final report tables, change analysis, exploration reconciliation, review deck |
| [Year close](docs/product-tour.md#12-closing-the-year) | Administrator | Final Approve with documents, archive, opening the next year |
| [Reviewer access](docs/product-tour.md#13-government-reviewer) | Government reviewer | Read-only access to approved reports, with Excel and PDF |

The [product tour](docs/product-tour.md) explains each module with annotated screenshots.

## Reporting capabilities

| Report | Prepared by | Output |
|---|---|---|
| [Field summary](docs/reports.md#1-field-summary) | Field owner, reviewed by the administrator | Screen; Excel from the reviewer account |
| [Summary Changes](docs/reports.md#2-summary-changes) | Field owner, part of the same report | Screen; feeds the Field Report and the Change reports |
| [Field Report](docs/reports.md#3-field-report) | Field owner, submitted without approval | Screen, print to PDF |
| [Cluster Summary](docs/reports.md#4-cluster-summary) | Calculated | Screen; Excel and PDF from the reviewer account |
| [Summary of ARPR](docs/reports.md#5-summary-of-arpr-the-final-report) (final report) | Calculated, with a few typed paragraphs | Screen, Excel; PDF from the reviewer account |
| [Change Report](docs/reports.md#6-change-report) | Calculated from the approved Summary Changes | Screen; Excel with native charts and PDF from the reviewer account |
| [Change Detail](docs/reports.md#7-change-detail) | Calculated | Screen; Excel and PDF from the reviewer account |
| [Exploration reconciliation](docs/reports.md#8-exploration-reconciliation) | Administrator | Screen |
| [Presentation](docs/reports.md#9-presentation-the-annual-review-deck) (review deck) | Calculated, with editable texts | Full-screen mode, PDF |

<table>
<tr>
<td width="33%" valign="top"><a href="docs/images/presentation/reports/change-report.png"><img src="docs/images/thumbs/reports/change-report.png" alt="Waterfall chart of 2P developed reserves from 218.66 to 230.20 MMSTB with production and reasons, and the same movement by block"></a><br><sub>Change Report: developed reserves from one year to the next, by reason and by block.</sub></td>
<td width="33%" valign="top"><a href="docs/images/presentation/reports/summary-of-arpr.png"><img src="docs/images/thumbs/reports/summary-of-arpr.png" alt="Summary of ARPR page with year and block selection, Excel export, editable introduction and Table 1"></a><br><sub>Summary of ARPR: the numbered tables of the final report, calculated from approved reports only.</sub></td>
<td width="33%" valign="top"><a href="docs/images/presentation/reports/deck-slide-01.png"><img src="docs/images/thumbs/reports/deck-slide-01.png" alt="Generated slide 01: Title slide"></a><br><sub>Generated slide 01: Title slide.</sub></td>
</tr>
</table>

## End-to-end workflow

<table>
<tr>
<td width="33%" valign="top"><a href="docs/images/presentation/owner/new-report-prefilled.png"><img src="docs/images/thumbs/owner/new-report-prefilled.png" alt="A new report whose cells are filled in light blue from the previous year's approved report, with a notice about missing reservoir properties"></a><br><sub>A new report starts from last year's approved values (light blue) and warns about missing reservoir properties.</sub></td>
<td width="33%" valign="top"><a href="docs/images/presentation/owner/changes-unbalanced.png"><img src="docs/images/thumbs/owner/changes-unbalanced.png" alt="A change row in red because the typed reasons do not add up to the difference"></a><br><sub>A row whose reasons do not add up turns red.</sub></td>
<td width="33%" valign="top"><a href="docs/images/presentation/owner/submit-refused.png"><img src="docs/images/thumbs/owner/submit-refused.png" alt="Dialog saying nothing was submitted because one row does not add up"></a><br><sub>Submitting is refused and the first row to correct is named.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="docs/images/presentation/admin/review-panel.png"><img src="docs/images/thumbs/admin/review-panel.png" alt="First approval queue with the review panel of a submitted report"></a><br><sub>First approval: the review panel with approve, reject, set pending and the timeline.</sub></td>
<td width="33%" valign="top"><a href="docs/images/presentation/close/final-approval-ready.png"><img src="docs/images/thumbs/close/final-approval-ready.png" alt="Final approval page with both conditions met and the Final Approve and Archive steps"></a><br><sub>Final approval: two gates and two irreversible steps.</sub></td>
<td width="33%" valign="top"><a href="docs/images/presentation/close/archive-page.png"><img src="docs/images/thumbs/close/archive-page.png" alt="Archive page of 2026 with the approval record, documents and reports"></a><br><sub>The archive: who approved and archived the year, its documents and every report.</sub></td>
</tr>
</table>

The [workflow page](docs/workflow.md) follows one reporting year step by step, from a field with no report to an archived year. Every step was carried out in the running application.

## Technical overview

```mermaid
flowchart LR
    B["Browser<br/>static HTML, CSS, JavaScript<br/>no framework, no build step"] -->|HTTPS| N[nginx<br/>static files, security headers]
    N -->|/api| A["Express 5 API<br/>17 domain modules"]
    A --> P[Prisma 6] --> DB[("PostgreSQL 16<br/>constraints, views, triggers")]
    A --> F[("Document volume<br/>approval files")]
    A --> X["Excel export<br/>ExcelJS + native chart XML"]
    A --> M[SMTP<br/>password codes, review notices]
```

- **Rules live in the database as well as the API.** Approved and archived years are protected by triggers, invariants by check constraints and partial unique indexes, so even a direct SQL statement cannot change a closed year.
- **Reports are derived, never stored.** Summary reports are calculated from approved data by SQL aggregates and pure functions, and one report model feeds the page, the Excel export and the slides.
- **Numbers are exact.** Every typed value is stored as an unbounded PostgreSQL `NUMERIC` and never passes through a floating-point number between the browser and the database.
- **Access is checked on the server for every request.** The user is reloaded from the database on each call, and the read-only role is enforced by a deny-by-default allow-list.
- **Deployable on a closed network.** Only nginx is exposed, fonts and scripts are served locally, and one Docker Compose command starts the system with migrations applied.

Read the [architecture page](docs/architecture.md) for the data model, API, security, deployment and testing.

## Engineering challenges

A few of the problems that shaped the design. The [engineering page](docs/engineering.md) describes each one in full.

- **One set of numbers everywhere.** Screen, Excel and the 61-slide deck read the same report model. In the demonstration, the project's own checker compared every slide with the database: 5,713 checks passed, none failed.
- **Closing a year for good.** Final Approve snapshots names, moves the uploaded documents and changes the status in one transaction, and database triggers then refuse any write to that year.
- **A change report engineers fill in themselves.** The page and the server use the same rule to check that every change balances, at the precision the page shows.
- **Charts the Excel library cannot write.** The export adds native chart parts to the finished workbook, so the Excel file carries the same charts as the page.

## Business value

- **Centralised reporting:** one place for every field, year, prospect and approval document.
- **Consistent figures:** the final report, the change analysis, the deck and the exports use the same approved data.
- **Less manual assembly:** last year's values are filled in, and 33 tables and 61 slides are calculated instead of typed.
- **Traceable changes:** every movement of reserves carries a reason, and every sensitive action is recorded in an append-only audit log.
- **Visible progress:** each field has one responsible owner, and the Overview shows who is waiting and for how long.
- **Controlled sharing:** government reviewers read approved reports online instead of receiving working files by email.

## About the developer

I'm **Mosab Mohammed Alawad**, a full-stack developer. ARPR is my own product, co-owned with a partner, and I was its lead developer. I designed and built it end to end: the database schema and migrations, the API, security, the frontend, the automated tests, the Docker deployment and the documentation.

The first set of requirements came from the material used at 2B OPCO, ARPR's first user: the yearly workbook, the Word field report and the review slide deck. The application reproduces them table by table as calculated reports, and the comparison was documented and checked against the reference workbook. The core of the work was turning those reporting rules (reserves and contingent resources by field category, and the reasons behind every year-on-year change) into calculated reports, checks and an approval process.

## Contact

- **LinkedIn:** [linkedin.com/in/mosab3482](https://www.linkedin.com/in/mosab3482/)
- **GitHub:** [github.com/mosab3482](https://github.com/mosab3482)
- **Questions about this project:** [open an issue](https://github.com/mosab3482/reserves-reporting-platform/issues)

A live walkthrough of the application, or a code review session, can be arranged on request. Companies interested in using ARPR for their own annual review are welcome to get in touch.
