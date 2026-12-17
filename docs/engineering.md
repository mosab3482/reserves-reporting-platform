# Engineering decisions

Eight problems that shaped the platform, each with the reason it was hard and what was built. They come from the project's own requirements, documentation and test suite.

**Contents:** [1 One set of numbers](#1-one-set-of-numbers-on-screen-in-excel-and-on-the-slides) · [2 Exact decimals](#2-exact-decimals-from-the-keyboard-to-the-database) · [3 Closing a year](#3-closing-a-year-for-good) · [4 Explained changes](#4-a-change-report-the-engineers-fill-in-themselves) · [5 Read-only reviewers](#5-a-read-only-account-for-government-reviewers) · [6 Sessions](#6-sessions-that-survive-new-tabs-without-long-lived-tokens) · [7 Excel charts](#7-native-excel-charts-the-library-cannot-write) · [8 Permissions under test](#8-proving-the-permissions-of-every-endpoint)

---

## 1. One set of numbers on screen, in Excel and on the slides

**Problem.** The same totals appear on the report pages, in the Excel workbook and on a 61-slide review deck. In the old process each one was built separately, so they could disagree.

**Why it was hard.** The calculations follow the reference workbook of ARPR's first user, including some rules that are not obvious. For example, the recovery factor of a data row is not calculated the same way as the recovery factor of its subtotal. Three renderers each have their own constraints: HTML tables and SVG charts, Excel sheets and charts, and fixed-size slides.

**Approach.** Calculate once and render many times. Loaders run one aggregate SQL query per dataset; pure functions apply the formulas; a builder per report type assembles a single report model of tables, charts and notes. The page, the Excel exporter and the slide generator only read that model, and a chart reads the cells of the table it belongs to rather than recalculating them.

**Result.** The outputs cannot disagree by construction. A separate checker compares every slide with the database for every year: 5,713 checks passed in the demonstration data, with no failure.

## 2. Exact decimals, from the keyboard to the database

**Problem.** Reserves figures are typed with many decimals, and reviewers compare them digit by digit with their own spreadsheets.

**Why it was hard.** A JavaScript number is a binary floating-point value. Sent through an ORM into a decimal column, `0.567` can arrive as `0.5669999999999999`. Fixed-scale columns, in turn, silently rounded after six decimals.

**Approach.** Never let a typed value become a float. The page sends the exact text of each cell, the API parses it as an exact decimal, and PostgreSQL stores it in an unbounded `NUMERIC` column. Values come back in plain notation, never as `1e-24`. Only computed cells are rounded, and only for display.

**Result.** A value is stored and returned with every digit it was typed with, and tests guard the round trip.

## 3. Closing a year for good

**Problem.** Once the government approves the figures, the year must become a permanent record that nobody can change, not even an administrator, while the Field Reports stay open until they are all submitted.

**Why it was hard.** Locking a button is not enough: the rule must hold for every endpoint, for scripts and for direct database access. Final Approve also moves uploaded approval documents into permanent storage, and a crash halfway must not leave a half-closed year or orphaned files.

**Approach.** Two steps with their own gates (Final Approve, then Archive), enforced in three layers:

- **Service:** writes take a shared lock on the period row and Final Approve takes an exclusive lock, so no write can slip in while a year is being closed.
- **Transaction:** the snapshot of names, the attachment rows, the file moves and the status change happen in one transaction; on failure it rolls back and the moved files are deleted again.
- **Database:** triggers refuse any insert, update or delete on the reports, figures and prospects of an approved year, and a partial unique index allows at most one year that is not yet archived.

**Result.** An approved year cannot drift, and the archive shows who approved and archived it, with its documents, exactly as it was.

## 4. A change report the engineers fill in themselves

**Problem.** Reviewers need the reasons behind every movement of reserves, by field and by block, every year.

**Why it was hard.** The reasons are typed by engineers, and a total built from typed reasons is only useful if each field's reasons add up to its actual change. The check also has to be fair: the page shows two decimals, so a row must not be rejected for a difference the engineer cannot see.

**Approach.** Each field report has a Summary Changes tab whose previous-year figures, production and current figures are calculated. The engineer types revision, reclassification and new inclusion. One shared rule decides whether a row balances, at the precision shown (half a unit of the last digit, twice that on the row that includes production). The page colours the row and the server repeats the check on every submit.

**Result.** The change reports are added up from explained, balanced field figures instead of being typed a second time by the administrator.

## 5. A read-only account for government reviewers

**Problem.** Government reviewers should read the reports online instead of receiving files, without being able to change anything or see who wrote what.

**Why it was hard.** The reviewer uses the same pages as the administrator, so a missed check anywhere would leak write access or names. New endpoints keep being added.

**Approach.** Deny by default. Before any route code runs, a middleware refuses every request from a viewer that is not a read endpoint on an explicit allow-list, so a new endpoint is closed to viewers until it is added. Responses to a viewer have every key that names a person removed. In an open year the viewer sees only reports with First approval, and statuses are reduced to "approved" or "not approved", so a draft is never distinguished from a rejected report.

**Result.** One set of pages serves both roles. The rule is covered by the permission matrix, and every viewer export of an open year is marked PRELIMINARY.

## 6. Sessions that survive new tabs without long-lived tokens

**Problem.** Users open reports in several tabs and expect to stay signed in, but a long-lived token in the browser is a security risk.

**Why it was hard.** Rotating refresh tokens protect against theft, but two tabs refreshing at the same moment look exactly like a stolen token being replayed.

**Approach.** A 15-minute access token per tab and a refresh token in an `HttpOnly`, `SameSite=Strict` cookie that rotates on every use. Only a hash of it is stored. A rotated token presented again revokes its whole family, unless it arrives within ten seconds of the rotation, which covers parallel tabs. Sessions end after 8 hours idle or 7 days in total, and sign-out revokes everything on the server.

**Result.** A new tab signs in silently, a copied token stops working at the next sign-out, and replaying a stolen refresh token ends the session for both parties.

## 7. Native Excel charts the library cannot write

**Problem.** The reference workbook carries 29 charts (3-D pies, waterfalls, line comparisons, percentage-stacked columns), and the export had to carry the same charts.

**Why it was hard.** ExcelJS, the library that writes the workbook, cannot create charts, and pictures of charts would not be editable in Excel.

**Approach.** Write the workbook with ExcelJS in memory, then open the package with JSZip and add the chart parts directly: DrawingML chart XML, drawings and relationships, anchored next to the tables they belong to. Each chart type follows the reference's construction. The waterfall, for example, is built the way the reference builds it, from up and down bars and a scatter series whose error bars draw the connectors.

**Result.** The exported workbook opens in Excel with real, editable charts that match the page.

## 8. Proving the permissions of every endpoint

**Problem.** With 111 endpoints and five kinds of caller, a single wrong permission is easy to introduce and hard to notice.

**Why it was hard.** Permission rules depend on the role and on ownership ("the owner of that field"), and documentation drifts from the code.

**Approach.** One data table lists every endpoint with the expected status for an anonymous caller, the owner, a non-owner, an administrator and a viewer. The test suite executes every row against the real application with a fresh fixture, and a test fails if any registered route is missing from the table. The published permission matrix is generated from the same data.

**Result.** The documentation is the test, and a new endpoint cannot be added without deciding who may call it. It is part of the 1,711 tests that run on every push.

---

[Back to the overview](../README.md) · [Architecture](architecture.md) · [Product tour](product-tour.md)
