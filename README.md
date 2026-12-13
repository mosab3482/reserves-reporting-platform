<div align="center">

# 🛢️ Reserves Reporting Platform

**A full-stack web platform that replaces spreadsheet-based annual reporting of oil & gas fields, reserves, resources and prospects — with review workflows, final approval, archiving and Excel export.**

![Node.js](https://img.shields.io/badge/Node.js_20-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma_6-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![Source](https://img.shields.io/badge/source_code-private-lightgrey)

</div>

> 🔒 **The source code is private** (built for an oil & gas operator). This repository is a **portfolio showcase** of the architecture and engineering work. Walkthrough or code review is available on request.

## The problem

Every year, field owners had to compile reserves and resources reports by hand in spreadsheets; reviewers re-checked the same numbers manually, and summary tables were rebuilt from scratch. That meant inconsistent figures, no audit trail, and slow sign-off.

## The solution

One system of record where **field owners write reports**, **administrators review and approve them**, and **summary reports are computed automatically from approved data only** — identical on screen and in the Excel export.

## Key features

- **Role-based access** — administrator, field owner and read-only *viewer* (external reviewers) roles, with scoped data access
- **Report lifecycle** — draft → submitted → reviewed → approved / rejected, with full review history
- **Final Approve & period archive** — a reporting year is frozen into an immutable archive with its approval documents (PDF attachments with size/count limits)
- **Computed summary reports** — STOIIP/GIIP, EUR by block, contingent resources by sub-class, and year-over-year comparison with the previous archived period, filterable by block
- **Excel export** that matches the on-screen numbers exactly
- **Presentation mode** — generates a slide deck view of the year's results
- **Audit log** — every sensitive action recorded (22 event kinds)
- **Security hardening** — JWT with refresh tokens, bcrypt, login rate limiting, email-based password setup/reset, sanitized HTML input
- **Data integrity** — database-level constraints and validated integrity checks, 40+ versioned Prisma migrations
- **Realistic demo dataset** — a deterministic, fictional data set (users, fields, six years of reports, prospects, documents) loaded with one command so every page has content from the first minute

## Architecture

```mermaid
flowchart LR
    B[Browser<br/>static HTML/CSS/JS<br/>no build step] -->|HTTPS| N[Nginx]
    N -->|/api/*| A[Express 5 API]
    N -->|static| B
    A --> P[Prisma ORM]
    P --> DB[(PostgreSQL 16)]
    A --> F[(Document volume<br/>approval PDFs)]
    A --> M[SMTP<br/>notifications · password setup]
    A --> X[ExcelJS<br/>report export]
```

Only Nginx is exposed; the API is reached same-origin through `/api/*`, which removes CORS from the picture. The frontend deliberately has **no framework and no CDN scripts** — it deploys as plain static files and works in locked-down networks.

## Engineering highlights

- **Domain-driven backend modules** — `auth`, `periods`, `reports`, `submissions`, `summaryReports`, `viewer`, `audit`, `presentation`, … each with its own routes, validation and service layer
- **Calculation correctness** — reservoir quantities are stored with unlimited decimal precision and derived totals are computed server-side, so screen, Excel and archive always agree
- **Automated tests** with Node's built-in test runner against a throw-away PostgreSQL in Docker (`scripts/test.sh`)
- **Operations-ready** — backup script, one-command Docker Compose deploy, and a free hosted test deployment (Render + Neon) for stakeholders to try with demo data

## Tech stack

Node.js 20 · Express 5 · Prisma 6 · PostgreSQL 16 · JWT · bcrypt · ExcelJS · Multer · Nodemailer · Vanilla JS/HTML/CSS · Nginx · Docker Compose

## My role

Lead developer — designed and built the system end to end: database schema and migrations, API, security, frontend, automated tests, Docker deployment and documentation.

## Contact

Interested in the details? [Open an issue](../../issues) or reach me on [LinkedIn](https://www.linkedin.com/in/mosab3482/).

— [Mosab Mohammed Alawad](https://github.com/mosab3482)
