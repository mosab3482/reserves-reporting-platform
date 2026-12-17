# End-to-end workflow

This page follows one reporting year through the application, from a field with no report to an archived year. Every step below was carried out in the running application with fictional demonstration data, and the screenshots were taken along the way.

```mermaid
sequenceDiagram
    autonumber
    actor O as Field owner
    participant S as Reserves Reporting Platform
    actor A as Administrator
    actor R as Government reviewer
    A->>S: Open the reporting year
    O->>S: Start the report (last year's values filled in)
    O->>S: Complete reservoir properties, enter this year's figures
    O->>S: Explain every change (must balance), submit
    S-->>A: Report waits in First approval
    A->>S: Approve, reject or set pending
    S-->>O: Email notice when rejected or set pending
    S-->>R: Approved report becomes visible, read-only
    S->>S: Final report, change analysis and deck recalculated
    O->>S: Write and submit the Field Report of the cluster
    A->>S: Final Approve with the approval documents
    A->>S: Archive the year, then open the next one
```

---

## Part 1: the engineer completes a report

**Step 1. A field with no report yet.** Home offers *Start report* for the field.

<p align="center"><a href="images/presentation/owner/step-start-report.png"><img src="images/presentation/owner/step-start-report.png" alt="Home with a field whose report has not been started and a Start report button" width="100%"></a><br><sub>A field with no report yet offers Start report.</sub></p>

**Step 2. The report opens with last year's approved values.** 35 values are filled in light blue. A notice says that the field's reservoir properties are incomplete, because the gas figures depend on them.

<p align="center"><a href="images/presentation/owner/new-report-prefilled.png"><img src="images/presentation/owner/new-report-prefilled.png" alt="A new report whose cells are filled in light blue from the previous year's approved report, with a notice about missing reservoir properties" width="100%"></a><br><sub>A new report starts from last year's approved values (light blue) and warns about missing reservoir properties.</sub></p>

**Step 3. Missing properties are entered** on the Properties page: here the solution gas ratio of three reservoirs.

<p align="center"><a href="images/presentation/owner/step-enter-properties.png"><img src="images/presentation/owner/step-enter-properties.png" alt="Properties page with three solution gas ratios being entered" width="100%"></a><br><sub>Missing reservoir properties are entered first.</sub></p>

**Step 4. This year's figures are typed.** Edited cells turn white; totals and derived gas volumes follow.

<p align="center"><a href="images/presentation/owner/step-enter-figures.png"><img src="images/presentation/owner/step-enter-figures.png" alt="The new report with this year's figures typed; edited cells have turned white" width="100%"></a><br><sub>This year's figures typed; edited cells turn white.</sub></p>

**Step 5. Every change is explained, and the application checks the explanation.** For this example one revision was deliberately typed 1.00 BSCF too high. The row turns red, and the submission is refused with the name of the row to correct.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/owner/changes-unbalanced.png"><img src="images/thumbs/owner/changes-unbalanced.png" alt="A change row in red because the typed reasons do not add up to the difference"></a><br><sub>A row whose reasons do not add up turns red.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/submit-refused.png"><img src="images/thumbs/owner/submit-refused.png" alt="Dialog saying nothing was submitted because one row does not add up"></a><br><sub>Submitting is refused and the first row to correct is named.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/changes-balanced.png"><img src="images/thumbs/owner/changes-balanced.png" alt="The same row in green after correction"></a><br><sub>After the correction every row balances and the report can be submitted.</sub></td>
</tr>
</table>

**Step 6. Submit.** Once every row balances, the report goes to the administrator.

<p align="center"><a href="images/presentation/owner/step-submit-confirm.png"><img src="images/presentation/owner/step-submit-confirm.png" alt="Dialog confirming that the report will be submitted for review" width="100%"></a><br><sub>Submitting sends the report to the administrator.</sub></p>

## Part 2: the administrator reviews

**Step 7. The review panel** shows who submitted the report and when, with the possible decisions and the timeline.

<p align="center"><a href="images/presentation/admin/review-panel.png"><img src="images/presentation/admin/review-panel.png" alt="First approval queue with the review panel of a submitted report" width="100%"></a><br><sub>First approval: the review panel with approve, reject, set pending and the timeline.</sub></p>

**Step 8. The administrator reads the complete report,** both tabs, before deciding. A report can be sent back to its owner, who sees it on Home and is notified by email.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/admin/admin-reads-report.png"><img src="images/thumbs/admin/admin-reads-report.png" alt="Administrator reading a submitted report with approve and reject buttons on top"></a><br><sub>The administrator reads the complete report before deciding.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/admin/reject-dialog.png"><img src="images/thumbs/admin/reject-dialog.png" alt="Confirmation dialog to send a report back to its owner"></a><br><sub>Sending a report back to its owner.</sub></td>
</tr>
</table>

**Step 9. Several reports can be approved at once.** This is one transaction: all selected reports are approved, or none.

<p align="center"><a href="images/presentation/admin/bulk-approval.png"><img src="images/presentation/admin/bulk-approval.png" alt="Several reports selected for approval at once" width="100%"></a><br><sub>Several reports approved in one transaction.</sub></p>

From this moment each approved report counts in the consolidated reports, such as the [final report tables, the change analysis and the deck](reports.md), and becomes visible to the government reviewer.

## Part 3: documenting the cluster

**Step 10. The Field Report is completed and submitted.** The engineer writes the narrative and uploads pictures; the figures, tables and reconciliation come from the approved data. No approval is needed.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/owner/field-report.png"><img src="images/thumbs/owner/field-report.png" alt="Field Report of a cluster with typed background text and sentences whose figures are calculated"></a><br><sub>Field Report: typed narrative next to sentences whose figures are calculated from the approved data.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/step-field-report-submit.png"><img src="images/thumbs/owner/step-field-report-submit.png" alt="Dialog confirming the submission of a Field Report"></a><br><sub>The Field Report is submitted without an approval step.</sub></td>
</tr>
</table>

## Part 4: closing the year

**Step 11. Both conditions are met.** Every field has an approved report and every Field Report has been submitted, so the Overview shows 18 of 18 approved and the Final approval page enables Final Approve.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/admin/admin-overview-complete.png"><img src="images/thumbs/admin/admin-overview-complete.png" alt="Overview when all 18 reports are approved"></a><br><sub>The same Overview once every report is approved.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/close/final-approval-ready.png"><img src="images/thumbs/close/final-approval-ready.png" alt="Final approval page with both conditions met and the Final Approve and Archive steps"></a><br><sub>Final approval: two gates and two irreversible steps.</sub></td>
</tr>
</table>

**Step 12. Final Approve.** The administrator confirms the backup, attaches the approval letter and the resolution, and types the year. The field reports of the year lock permanently.

<p align="center"><a href="images/presentation/close/final-approve-dialog.png"><img src="images/presentation/close/final-approve-dialog.png" alt="Final Approve dialog listing its consequences, a backup confirmation, two attached documents and the typed year" width="100%"></a><br><sub>Final Approve asks for a backup confirmation, the approval documents and the typed year.</sub></p>

**Step 13. Archive.** The second step locks the Field Reports. Only an archived year allows the next one to be opened.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/close/archive-dialog.png"><img src="images/thumbs/close/archive-dialog.png" alt="Archive dialog for the second step of closing the year"></a><br><sub>Archive: the second step, which locks the Field Reports.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/close/open-next-year.png"><img src="images/thumbs/close/open-next-year.png" alt="Final approval page offering to open the next period"></a><br><sub>Only an archived year allows the next one to be opened.</sub></td>
</tr>
</table>

**Step 14. The archive.** The year remains available as a complete, read-only record: who approved and archived it, its documents and every report, with the names frozen at Final Approve.

<p align="center"><a href="images/presentation/close/archive-page.png"><img src="images/presentation/close/archive-page.png" alt="Archive page of 2026 with the approval record, documents and reports" width="100%"></a><br><sub>The archive: who approved and archived the year, its documents and every report.</sub></p>

---

## What the workflow guarantees

| Rule | Where it is enforced |
|---|---|
| A report cannot be submitted while a change does not balance | Page and server, using the same rule |
| Sharing factors of a column add up to 1 | Page and server |
| Only an administrator can approve, reject or set pending | Server, per request |
| Bulk approval is all or nothing | One database transaction |
| Final Approve needs an approved report for every active field | Server |
| Archive needs a submitted Field Report for every cluster and unclustered field | Server |
| Nobody, not even an administrator, can change an approved year | Service layer and database triggers |
| Only one year can be open at a time | Partial unique index in the database |
| The reviewer sees approved reports only, without names | Server allow-list and response filtering |

---

[Back to the overview](../README.md) · [Product tour](product-tour.md) · [Reports](reports.md) · [Architecture](architecture.md)
