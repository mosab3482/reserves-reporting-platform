# Reporting capabilities

The platform has nine report types. Three are written by the field owners; the others are calculated from approved data, with a few typed paragraphs where the final report needs them. Every calculated report shows only approved figures to the reviewer, and the figures of a closed year can no longer change.

| # | Report | Prepared by | Review | Output |
|---|---|---|---|---|
| 1 | [Field summary](#1-field-summary) | Field owner | First approval | Screen; Excel from the reviewer account |
| 2 | [Summary Changes](#2-summary-changes) | Field owner | With the field summary | Screen; feeds reports 3, 6 and 7 |
| 3 | [Field Report](#3-field-report) | Field owner | Submitted, no approval | Screen, print to PDF |
| 4 | [Cluster Summary](#4-cluster-summary) | Calculated | From the counted reports | Screen; Excel and PDF from the reviewer account |
| 5 | [Summary of ARPR](#5-summary-of-arpr-the-final-report) | Calculated, a few typed paragraphs | Approved data only | Screen, Excel; PDF from the reviewer account |
| 6 | [Change Report](#6-change-report) | Calculated | Approved data only | Screen; Excel with native charts and PDF from the reviewer account |
| 7 | [Change Detail](#7-change-detail) | Calculated | Approved data only | Screen; Excel and PDF from the reviewer account |
| 8 | [Exploration reconciliation](#8-exploration-reconciliation) | Administrator | Outside field approval | Screen |
| 9 | [Presentation](#9-presentation-the-annual-review-deck) | Calculated, editable texts | Approved data only | Full-screen mode, PDF |

---

## 1. Field summary

- **Purpose:** the volumes, production and resources of one field for one year.
- **Information:** oil reserves (1P, 2P, 3P; developed producing, developed non-producing, undeveloped; production of the year and cumulative), oil contingent resources (1C, 2C, 3C), associated gas, non-associated gas and condensate, one row per reservoir.
- **Preparation:** the owner starts from last year's approved values and changes what moved. Volumes in place are typed per reservoir, totals once per field, and sharing factors split the totals.
- **Validation and review:** every value must be a number of zero or more, sharing factors must add up to 1, and the report cannot be submitted until its Summary Changes balance. The administrator approves, rejects or sets it pending.
- **Output:** the report itself, and every consolidated report. The reviewer can export each approved report to Excel.
- **Why it matters:** it is the single source of every figure in the annual review.

<p align="center"><a href="images/presentation/owner/field-summary-oil.png"><img src="images/presentation/owner/field-summary-oil.png" alt="Field summary tab of a producing field with the Oil Reserves and Oil Contingent Resources tables per reservoir" width="100%"></a><br><sub>Field summary tab: typed values in white, calculated values shaded, sharing factors per reservoir.</sub></p>

## 2. Summary Changes

- **Purpose:** to explain how each 2P figure moved since the previous year.
- **Information:** for crude oil, condensate, associated gas and non-associated gas: the previous year's figure, production, revision, reclassification, new inclusion, the current figure, the change and a remark.
- **Preparation:** the previous and current figures and production are calculated; the engineer types the three reasons and the remark.
- **Validation and review:** a row must balance, at the precision the page shows, or the report cannot be submitted. The check runs in the browser and again on the server.
- **Output:** feeds the Field Report reconciliation, the Change Report and the Change Detail.
- **Why it matters:** every movement of reserves is explained by the engineer responsible for the field, once.

<p align="center"><a href="images/presentation/owner/summary-changes.png"><img src="images/presentation/owner/summary-changes.png" alt="Summary Changes tab comparing this year's figures with the previous year, split into production, revision, reclassification and new inclusion" width="100%"></a><br><sub>Summary Changes: every movement against the previous year is split into production and typed reasons.</sub></p>

## 3. Field Report

- **Purpose:** the written report of a cluster, or of a field without a cluster.
- **Information:** 1 Field Overview, 2 Field Description, 3 Field Summary, 4 Field Reconciliation; typed narrative, up to five pictures, calculated sentences and tables (with cubic-metre conversions) and the reconciliation from the fields' Summary Changes.
- **Preparation:** the owner writes the narrative and uploads the pictures; the rest is built from the approved figures.
- **Validation and review:** submitted without approval; it stays editable until the year is archived, and the archive requires every Field Report to be submitted.
- **Output:** screen and print to PDF.
- **Why it matters:** every cluster is described in the same structure, and its figures always match the approved data.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/owner/field-report.png"><img src="images/thumbs/owner/field-report.png" alt="Field Report of a cluster with typed background text and sentences whose figures are calculated"></a><br><sub>Field Report: typed narrative next to sentences whose figures are calculated from the approved data.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/field-report-tables.png"><img src="images/thumbs/owner/field-report-tables.png" alt="Oil reserves table of a cluster with totals and metric conversion"></a><br><sub>Field Report, section 3: one table per product, with totals and metric conversion.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/exports/pdf-field-report-p1.png"><img src="images/thumbs/exports/pdf-field-report-p1.png" alt="First page of a Field Report printed to PDF"></a><br><sub>A Field Report printed to PDF, page 1.</sub></td>
</tr>
</table>

## 4. Cluster Summary

- **Purpose:** the resources of one cluster in the 2P category on one sheet.
- **Information:** PIIP, EUR, contingent resources, RF, production of the year and cumulative, developed, undeveloped and total reserves, for oil, condensate, associated gas and non-associated gas.
- **Preparation:** calculated with the same functions as the final report; while a year is open it counts approved and submitted reports for internal users and approved reports only for the reviewer, and it lists which fields are included.
- **Output:** screen; the reviewer can export it to Excel or print it.
- **Why it matters:** a quick, consistent answer to a question about one cluster.

<p align="center"><a href="images/presentation/reports/cluster-summary.png"><img src="images/presentation/reports/cluster-summary.png" alt="Cluster Summary sheet headed 2B Operating Company, with PIIP, recovery, RF, production and reserves per product" width="100%"></a><br><sub>Cluster Summary of one cluster in the 2P category, in the layout used at 2B OPCO.</sub></p>

## 5. Summary of ARPR: the final report

- **Purpose:** the numbered tables of the annual review of petroleum resources.
- **Information:** 33 tables in the demonstration year: resources by block, total PIIP, recoverable resources, reserves, contingent resources by sub-class and gas (tables 1 to 9); producing fields (10 to 18); tested discovered fields (19 to 24); untested discovered fields (25 and 26); prospects and leads (27 to 33, one pair per block).
- **Preparation:** calculated from approved reports for all blocks or a selection. The administrator can edit four paragraphs and type a few values the reports cannot derive, such as consumption in operations and the maturation plans; typed values recalculate the tables live through a preview before they are saved.
- **Validation and review:** live while the year is open, final with Final Approve.
- **Output:** screen and one Excel workbook with every table; the reviewer can also print it.
- **Why it matters:** these tables used to be rebuilt by hand in a workbook every year.

<p align="center"><a href="images/annotated/reports/summary-of-arpr.png"><img src="images/annotated/reports/summary-of-arpr.png" alt="Summary of ARPR page with year and block selection, Excel export, editable introduction and Table 1, with numbered markers" width="100%"></a><br><sub>Summary of ARPR: the numbered tables of the final report, calculated from approved reports only.</sub></p>

1. **Year and blocks.** The whole report can be produced for all blocks or for a selection.
2. **Excel export.** Writes every table of the page to one workbook.
3. **Coverage.** Only approved reports count. The page states how many are included.
4. **Editable paragraphs.** The administrator can keep the standard text or write a new one.
5. **Calculated tables.** Table 1 shows reserves, contingent and prospective resources for each block.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/reports/final-report-tables-5-8.png"><img src="images/thumbs/reports/final-report-tables-5-8.png" alt="Tables 5 to 8: oil reserve summaries and contingent resources by sub-class"></a><br><sub>Tables 5 to 8 of the final report.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reports/final-report-tables-10-11.png"><img src="images/thumbs/reports/final-report-tables-10-11.png" alt="Tables 10 and 11: oil reserves of producing fields by cluster, block and total"></a><br><sub>Producing fields by cluster, block subtotal and grand total.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reports/final-report-table-18.png"><img src="images/thumbs/reports/final-report-table-18.png" alt="Table 18: maturation plan with typed plans and calculated contingent resources"></a><br><sub>A typed maturation plan next to the calculated contingent resources.</sub></td>
</tr>
</table>

The final report opens with a **Definition** page: the PRMS definitions and classification figures, kept as editable rich text by the administrator and readable by the reviewer.

<p align="center"><a href="images/presentation/reports/definition.png"><img src="images/presentation/reports/definition.png" alt="Definition page with the PRMS resources classification text" width="100%"></a><br><sub>Definition: the PRMS definitions that introduce the final report, editable by the administrator.</sub></p>

## 6. Change Report

- **Purpose:** to show, by block, how a quantity moved between two reporting dates.
- **Information:** STOIIP, EUR, developed reserves, undeveloped reserves or contingent resources; a waterfall chart from the opening to the closing value through production, revision, reclassification and new inclusion, and the same movement by block.
- **Preparation:** calculated; the reasons are added up from the approved Summary Changes of the fields.
- **Validation and review:** a note states how much of a change has no reason yet. The application does not collect reasons for STOIIP or for the contingent oil of tested and untested fields, so those two views show the total change without the full split.
- **Output:** screen; the reviewer's Excel export carries the waterfall charts as native Excel charts.
- **Why it matters:** it answers the first question of every review meeting: why did the reserves change?

<p align="center"><a href="images/annotated/reports/change-report.png"><img src="images/annotated/reports/change-report.png" alt="Waterfall chart of 2P developed reserves from 218.66 to 230.20 MMSTB with production and reasons, and the same movement by block, with numbered markers" width="100%"></a><br><sub>Change Report: developed reserves from one year to the next, by reason and by block.</sub></p>

1. **Opening balance.** 2P developed reserves on 1 January 2025.
2. **Production.** The year's production reduces developed reserves.
3. **Reasons for change.** Summed from the reasons typed in the field reports.
4. **Closing balance.** Equals the approved 2026 figure.
5. **Movement by block.** Every column adds up to the total row.

<p align="center"><a href="images/presentation/exports/excel-change-report.png"><img src="images/presentation/exports/excel-change-report.png" alt="Excel export of developed reserves changes with a native Excel waterfall chart" width="100%"></a><br><sub>Excel export with a native Excel chart.</sub></p>

## 7. Change Detail

- **Purpose:** the same movements for each cluster or field.
- **Information:** one quantity at a time, opening value, the three reasons, closing value, total change and the engineers' remarks, with a subtotal per block.
- **Output:** screen; Excel and print from the reviewer account.
- **Why it matters:** it names the cluster behind each movement.

<p align="center"><a href="images/annotated/reports/change-detail.png"><img src="images/annotated/reports/change-detail.png" alt="Change Detail listing EUR movements by cluster with remarks, with numbered markers" width="100%"></a><br><sub>Change Detail: the same movement for each cluster, with the engineer's remark.</sub></p>

1. **Two dates.** Compares any two reporting years.
2. **Quantity.** STOIIP, EUR, developed, undeveloped or contingent resources.
3. **Blocks.** All blocks or a single one.
4. **Movement by cluster.** Opening, reasons and closing, with a subtotal for each block.
5. **Remarks.** Carried from the engineer's own Summary Changes tab.

## 8. Exploration reconciliation

- **Purpose:** to reconcile the risked prospective resources (P50) of each block with the previous year.
- **Information:** opening and closing risked resources from the prospects and leads, and five movements: revision, reclassification, dry hole, new discoveries and de-booking, with a waterfall chart.
- **Preparation:** the administrator types the movements per block while the year is open; the totals show how much of the change is still unexplained.
- **Output:** screen, administrator only.
- **Why it matters:** the exploration portfolio is explained with the same discipline as the discovered resources.

<p align="center"><a href="images/annotated/reports/exploration.png"><img src="images/annotated/reports/exploration.png" alt="Risked prospective resources reconciliation table and waterfall chart, with numbered markers" width="100%"></a><br><sub>Exploration: reconciliation of risked prospective resources by block.</sub></p>

1. **Reconciliation table.** The administrator types the movements of risked prospective resources.
2. **Check against the register.** Total change and closing value come from the prospects and leads.
3. **Waterfall chart.** Drawn from the same table.

## 9. Presentation: the annual review deck

- **Purpose:** the slide deck for the annual review meeting.
- **Information:** 61 slides in the demonstration year: the previous year's resolution, PRMS definitions, the inventory of fields and prospects, resources summaries, comparisons and changes for oil and gas, CO2, prospective resources, key performance indicators (RRR, ORRR, RMI, RDI, RF, RLI, ORLI, DLI) and the conclusion.
- **Preparation:** every figure, chart and indicator is calculated. The administrator edits texts such as the month, the footer and the plans for undeveloped reserves, and uploads the signed resolution of the previous year. A table too long for one slide continues on further slides.
- **Output:** full-screen presentation mode, and print to PDF with one slide per page.
- **Why it matters:** the meeting uses exactly the figures of the report. The project includes a checker that compares every slide with the database; in the demonstration year it ran 5,713 checks with no failure.

<p align="center"><a href="images/annotated/reports/presentation-page.png"><img src="images/annotated/reports/presentation-page.png" alt="Presentation page showing the first generated slide with the 2B OPCO logo, with year and block selection and Present and Print buttons, with numbered markers" width="100%"></a><br><sub>Presentation: the annual review deck, rebuilt from the approved figures.</sub></p>

1. **Year and blocks.** The deck is rebuilt for the chosen year and blocks.
2. **61 slides in this example.** The comparison year is selected automatically.
3. **Present or print.** Full-screen mode, or one slide per page as PDF.
4. **Ready-made slides.** Company logo, title, footer and figures are already in place.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-01.png"><img src="images/thumbs/reports/deck-slide-01.png" alt="Generated slide 01: Title slide"></a><br><sub>Generated slide 01: Title slide.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-17.png"><img src="images/thumbs/reports/deck-slide-17.png" alt="Generated slide 17: Resources summary"></a><br><sub>Generated slide 17: Resources summary.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-24.png"><img src="images/thumbs/reports/deck-slide-24.png" alt="Generated slide 24: EUR comparison with the previous year"></a><br><sub>Generated slide 24: EUR comparison with the previous year.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-27.png"><img src="images/thumbs/reports/deck-slide-27.png" alt="Generated slide 27: Developed reserves changes"></a><br><sub>Generated slide 27: Developed reserves changes.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-31.png"><img src="images/thumbs/reports/deck-slide-31.png" alt="Generated slide 31: Plan to mature the undeveloped reserves"></a><br><sub>Generated slide 31: Plan to mature the undeveloped reserves.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-43.png"><img src="images/thumbs/reports/deck-slide-43.png" alt="Generated slide 43: Gas in place comparison"></a><br><sub>Generated slide 43: Gas in place comparison.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-47.png"><img src="images/thumbs/reports/deck-slide-47.png" alt="Generated slide 47: Hydrocarbon gas and CO2"></a><br><sub>Generated slide 47: Hydrocarbon gas and CO2.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-55.png"><img src="images/thumbs/reports/deck-slide-55.png" alt="Generated slide 55: Performance indicators RMI and RDI"></a><br><sub>Generated slide 55: Performance indicators RMI and RDI.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-56.png"><img src="images/thumbs/reports/deck-slide-56.png" alt="Generated slide 56: Performance indicators RF, DLI, RLI and ORLI"></a><br><sub>Generated slide 56: Performance indicators RF, DLI, RLI and ORLI.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-57.png"><img src="images/thumbs/reports/deck-slide-57.png" alt="Generated slide 57: Performance indicators RRR and ORRR"></a><br><sub>Generated slide 57: Performance indicators RRR and ORRR.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reports/deck-slide-60.png"><img src="images/thumbs/reports/deck-slide-60.png" alt="Generated slide 60: Conclusion"></a><br><sub>Generated slide 60: Conclusion.</sub></td>
</tr>
</table>

<sub>Slides generated by the application, with the logo and flag of the 2B OPCO deployment, exactly as in its meeting deck. The figures are fictional demonstration data.</sub>

---

[Back to the overview](../README.md) · [Product tour](product-tour.md) · [Workflow](workflow.md) · [Gallery](gallery.md)
