# Product tour

The modules of the platform, in the order a reporting year uses them. Each section says who uses the module, what problem it solves, what the user does and what happens next. The consolidated reports have [their own page](reports.md).

All screens show fictional demonstration data: three blocks (S1, S2, S3), six clusters, 18 fields and five reporting years.

**Contents:** [1 Home](#1-home-the-field-owners-starting-point) · [2 Field report entry](#2-field-report-entry) · [3 Last year's values](#3-starting-from-last-years-approved-values) · [4 Summary Changes](#4-summary-changes-and-its-balance-check) · [5 Properties](#5-reservoir-properties) · [6 Field Report](#6-field-report) · [7 Prospects and leads](#7-prospects-and-leads) · [8 Structure](#8-structure-and-ownership) · [9 Users](#9-users-and-access) · [10 Overview](#10-overview-dashboard) · [11 First approval](#11-first-approval) · [12 Year close](#12-closing-the-year) · [13 Reviewer](#13-government-reviewer) · [14 Phone layout](#14-phone-layout)

---

## 1. Home: the field owner's starting point

**Used by:** field owners. **Problem it solves:** an engineer responsible for several fields needs to see at once which reports are missing, waiting or sent back.

Home lists the fields assigned to the signed-in owner with their category, the status of this year's report and one action button that always offers the next step: *Start report*, *Continue editing*, *Fix and resend* or *Open*. Filters count the fields by status, and a notice appears when a report has been sent back.

<p align="center"><a href="images/annotated/owner/owner-home.png"><img src="images/annotated/owner/owner-home.png" alt="Field owner's Home page listing six fields with their category, report status and next action, with numbered markers" width="100%"></a><br><sub>Home: each owner sees their own fields, the status of each report and the one action that comes next.</sub></p>

1. **Attention notice.** Tells the owner when a report has been sent back.
2. **Status and category filters.** Counts by status: not started, draft, submitted, approved, rejected, pending.
3. **Field category.** UTDF, TDF, UDF or PF. An owner can move a field to its next category.
4. **Report status.** Shows where each field stands in the review.
5. **One action per field.** The button always offers the next step, such as Fix and resend.

**Value:** nothing is forgotten, and a rejected report is visible the moment the owner signs in.

## 2. Field report entry

**Used by:** field owners, and the administrator on an owner's behalf. **Problem it solves:** one field has several reservoirs and up to five products, each with low, best and high estimates. Typing everything per reservoir is slow and error-prone, but the reviewers still need the per-reservoir detail.

The report has one table per product: oil reserves (producing fields only), oil contingent resources, associated gas, non-associated gas and condensate. The tables shown depend on the field's category. The engineer types volumes in place per reservoir and field totals for production and reserves. Sharing factors split each total across the reservoirs, and every column of factors must add up to 1. Recovery factors, EUR, totals and the derived gas and condensate volumes are calculated as the engineer types.

<p align="center"><a href="images/annotated/owner/field-summary-oil.png"><img src="images/annotated/owner/field-summary-oil.png" alt="Field summary tab of a producing field with the Oil Reserves and Oil Contingent Resources tables per reservoir, with numbered markers" width="100%"></a><br><sub>Field summary tab: typed values in white, calculated values shaded, sharing factors per reservoir.</sub></p>

1. **Two tabs, one report.** Field summary holds the volumes. Summary Changes explains them.
2. **Exact value bar.** Shows the selected cell with every digit that was typed.
3. **Sharing factors (SF).** Split field totals across reservoirs. Each column adds up to 1.
4. **Calculated cells.** RF and EUR are shaded and follow the entries.
5. **Field totals.** Production and reserves are typed once, as field totals.

Associated gas needs no typing of its own: it follows from the oil volumes and each reservoir's solution gas ratio. Condensate follows from non-associated gas and the condensate-gas ratio.

<p align="center"><a href="images/presentation/owner/field-summary-gas.png"><img src="images/presentation/owner/field-summary-gas.png" alt="Associated gas, non-associated gas and condensate tables derived from the oil entries" width="100%"></a><br><sub>Gas and condensate tables follow from the oil volumes, the solution gas ratio and the condensate-gas ratio.</sub></p>

**Also:** a block copied from Excel can be pasted from the selected cell; every typed number is kept with all its digits; a table can also be entered bottom-up, typing developed and undeveloped reserves per reservoir instead of a total and factors. **Value:** the engineer types each figure once, and the reviewer still sees every reservoir.

## 3. Starting from last year's approved values

**Problem it solves:** most figures change little from one year to the next, so typing a whole report again wastes time and invites typing errors.

A report that does not exist yet opens with the values of the field's approved report of the previous year, shown in light blue. A value turns white once it is changed, so the engineer can see at a glance what was updated. If reservoir properties that the gas figures depend on are missing, a notice links straight to the Properties page.

<p align="center"><a href="images/annotated/owner/new-report-prefilled.png"><img src="images/annotated/owner/new-report-prefilled.png" alt="A new report whose cells are filled in light blue from the previous year's approved report, with a notice about missing reservoir properties, with numbered markers" width="100%"></a><br><sub>A new report starts from last year's approved values (light blue) and warns about missing reservoir properties.</sub></p>

1. **Missing properties.** A notice links to the Properties page when RSI or CGR are absent.
2. **Filled in from last year.** 35 values come from the approved 2025 report of the same field.
3. **Light blue means unchanged.** A cell turns white as soon as the engineer types this year's figure.
4. **Work still to do.** The tab counts the change rows that need an explanation.

**Value:** the engineer only changes what moved, and nothing that was simply carried over can be mistaken for a new figure.

## 4. Summary Changes and its balance check

**Used by:** field owners. **Problem it solves:** a reviewer, and later the government, will ask *why* the reserves of a field changed. That explanation used to live in emails and spreadsheet comments, if anywhere.

The second tab of every report compares each 2P figure with the previous year's approved report. Production is taken from the report itself, and the engineer types the other reasons: revision, reclassification and new inclusion, with a short remark. A row turns green when production plus the typed reasons equals the difference between the two years, and red when it does not.

<p align="center"><a href="images/annotated/owner/summary-changes.png"><img src="images/annotated/owner/summary-changes.png" alt="Summary Changes tab comparing this year's figures with the previous year, split into production, revision, reclassification and new inclusion, with numbered markers" width="100%"></a><br><sub>Summary Changes: every movement against the previous year is split into production and typed reasons.</sub></p>

1. **Automatic comparison.** This year's figures against the approved report of the previous year.
2. **Production.** Taken from the report and shown as a reduction.
3. **Typed reasons.** Revision, Reclassify and New Inclusion. Green means that the row balances.
4. **Current year and total change.** Calculated from the Field summary tab.
5. **Remark.** A short explanation that carries through to later reports.

A report with a red row cannot be submitted. The same rule runs on the page and again on the server:

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/owner/changes-unbalanced.png"><img src="images/thumbs/owner/changes-unbalanced.png" alt="A change row in red because the typed reasons do not add up to the difference"></a><br><sub>A row whose reasons do not add up turns red.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/submit-refused.png"><img src="images/thumbs/owner/submit-refused.png" alt="Dialog saying nothing was submitted because one row does not add up"></a><br><sub>Submitting is refused and the first row to correct is named.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/changes-balanced.png"><img src="images/thumbs/owner/changes-balanced.png" alt="The same row in green after correction"></a><br><sub>After the correction every row balances and the report can be submitted.</sub></td>
</tr>
</table>

**What happens next:** the reasons flow into the Field Report and are added up, field by field, into the Change Report and Change Detail. **Value:** every movement of reserves is explained once, by the engineer who knows the field, and it is explained the same way everywhere.

## 5. Reservoir properties

**Used by:** field owners. **Problem it solves:** solution gas ratios, condensate-gas ratios, oil gravity and CO2 content are needed by several reports, and copying them into each report is a source of inconsistency.

Properties are entered once per reservoir and year: permeability, current oil rate, viscosity, oil gravity, pour point, RSI, CGR and the CO2 percentage of associated and non-associated gas. The field's value is a volume-weighted roll-up of its reservoirs. The field list marks fields with nothing or only part entered.

<p align="center"><a href="images/annotated/owner/properties.png"><img src="images/annotated/owner/properties.png" alt="Properties page with reservoir and oil properties per reservoir and the volume-weighted field value, with numbered markers" width="100%"></a><br><sub>Properties: reservoir and fluid properties per reservoir; the field value is a volume-weighted roll-up.</sub></p>

1. **Choose a field.** The list marks fields with missing or partly entered data.
2. **Reservoir and oil properties.** RSI, permeability, oil rate, viscosity, oil gravity and pour point.
3. **Weighted field value.** The field's oil gravity is the volume-weighted average of its reservoirs.
4. **CGR.** Feeds the condensate figures.

**What happens next:** RSI and CGR drive the gas and condensate figures of the report, oil gravity classifies the oil, and the CO2 percentages produce the CO2 tables of the final report. If an owner changes a property under a report that is already approved, the application asks for confirmation and sends the report back for review. **Value:** one value per reservoir, used consistently in every report.

## 6. Field Report

**Used by:** field owners. **Problem it solves:** each cluster needs a written report with a fixed structure: background, description, summary tables and reconciliation. Writing it by hand meant copying figures into prose.

The Field Report is produced for each cluster, or for a field that belongs to no cluster. The engineer types the narrative (background, changes, location, structure, wells, facility) and uploads up to five pictures. Sentences such as *"the 2P STOIIP, EUR, CR and average RF stand at …"* are filled in by the application from the approved figures, and the summary tables and the reconciliation are built automatically.

<p align="center"><a href="images/annotated/owner/field-report.png"><img src="images/annotated/owner/field-report.png" alt="Field Report of a cluster with typed background text and sentences whose figures are calculated, with numbered markers" width="100%"></a><br><sub>Field Report: typed narrative next to sentences whose figures are calculated from the approved data.</sub></p>

1. **Cluster or field, and year.** One report per cluster, or per field without a cluster.
2. **Submission record.** Who submitted the report, and when.
3. **Typed narrative.** Background, changes, location, structure, wells and facility.
4. **Calculated sentences.** The figures in the text are calculated from the approved data.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/owner/field-report-figures.png"><img src="images/thumbs/owner/field-report-figures.png" alt="Production history and contingent resources charts uploaded to the Field Report"></a><br><sub>Field Report, section 1.5: up to five uploaded pictures.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/field-report-tables.png"><img src="images/thumbs/owner/field-report-tables.png" alt="Oil reserves table of a cluster with totals and metric conversion"></a><br><sub>Field Report, section 3: one table per product, with totals and metric conversion.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/field-report-reconciliation.png"><img src="images/thumbs/owner/field-report-reconciliation.png" alt="Changes in crude oil resources with revision, reclassification, new inclusion and remarks"></a><br><sub>Field Report, section 4: the reconciliation, built from the fields' Summary Changes.</sub></td>
</tr>
</table>

**What happens next:** the Field Report is submitted without an approval step and can be printed to PDF. A year can only be archived when every Field Report has been submitted. **Value:** the document is always consistent with the approved numbers, and every cluster is reported in the same form.

## 7. Prospects and leads

**Used by:** the administrator, and owners for their own items. **Problem it solves:** undiscovered resources are reported by block with their own logic of risked volumes, and items move from year to year.

The register lists prospects and leads per block with their volumes in place (low, expected, high), recovery factor and probability of success. Prospective resources and risked resources are calculated, with totals for prospects, leads and each block. Items are carried forward into the next year. A successful prospect can be promoted to a new field.

<p align="center"><a href="images/annotated/admin/prospects.png"><img src="images/annotated/admin/prospects.png" alt="Prospects register of one block with volumes in place, prospective and risked resources, with numbered markers" width="100%"></a><br><sub>Prospects and leads by block, with prospective and risked resources calculated from PIIP, RF and PoS.</sub></p>

1. **Add a prospect or lead.** Registers a new item in the open year.
2. **Filters.** Year, block, owner, type and name.
3. **Volumes in place.** Low, expected and high estimates with the recovery factor (RF).
4. **Calculated resources.** Prospective and risked resources follow from PIIP, RF and PoS.
5. **Block totals.** Prospects and leads are totalled separately, then together.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/admin/add-prospect.png"><img src="images/thumbs/admin/add-prospect.png" alt="Add prospect form with live calculation of prospective and risked resources"></a><br><sub>The form calculates prospective and risked resources while the values are typed.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/promote-prospect.png"><img src="images/thumbs/owner/promote-prospect.png" alt="Dialog promoting a prospect to a field of a chosen category"></a><br><sub>A prospect can be promoted to a field.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/owner/change-category.png"><img src="images/thumbs/owner/change-category.png" alt="Dialog changing a field's category from UTDF to TDF"></a><br><sub>A field moves forward through its categories.</sub></td>
</tr>
</table>

**Value:** the exploration portfolio is maintained in the same system as the discovered resources, and its year-on-year change is reconciled in the [Exploration view](reports.md#8-exploration-reconciliation).

## 8. Structure and ownership

**Used by:** the administrator. **Problem it solves:** blocks, clusters, fields and reservoirs change over time, and reports of closed years must not change when the structure does.

The structure is maintained in one tree. A cluster groups several fields of a block under one name and carries the contingent sub-class used by the reports. Each field has its reservoirs, one responsible owner at a time and a history drawn from the audit log. A field moves forward through its categories (UTDF, TDF, UDF, PF) but never back.

<p align="center"><a href="images/annotated/admin/structure.png"><img src="images/annotated/admin/structure.png" alt="Structure page with the tree of blocks, clusters and fields and the details of a field, with numbered markers" width="100%"></a><br><sub>Structure: blocks, clusters and fields in one tree, with the contingent sub-class used by the reports.</sub></p>

1. **Search and filter.** Finds a block, cluster, field or owner.
2. **Add to the structure.** Create a block, cluster or field.
3. **Block, cluster, field.** The tree shows the category and the number of owners of each field.
4. **Field record.** Details, reservoirs, assignments and history.
5. **Placement and sub-class.** Block, cluster and the contingent sub-class used in the reports.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/admin/structure-reservoirs.png"><img src="images/thumbs/admin/structure-reservoirs.png" alt="Reservoirs of a field with their type lock"></a><br><sub>Reservoirs of a field; the lock shows a type fixed by an approved year.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/admin/structure-assignments.png"><img src="images/thumbs/admin/structure-assignments.png" alt="Owner assignment of a field"></a><br><sub>One active owner per field, with the history of assignments.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/admin/structure-history.png"><img src="images/thumbs/admin/structure-history.png" alt="History of a field from the audit log"></a><br><sub>History of a field, read from the append-only audit log.</sub></td>
</tr>
</table>

**Value:** responsibility for every field is clear, and closed years keep the names and grouping they had when they were approved.

## 9. Users and access

**Used by:** the administrator. **Problem it solves:** accounts must be created without the administrator ever knowing a user's password, and people who leave must lose access without losing their history.

The Users page shows each account with its role, status, fields and professional profile (position, qualification, experience). New users choose their own password through a six-digit code sent by email. An account with history can only be deactivated, never deleted, and deactivation takes effect on the very next request.

<p align="center"><a href="images/annotated/admin/users.png"><img src="images/annotated/admin/users.png" alt="Users page with roles, status, fields owned and professional profile, with numbered markers" width="100%"></a><br><sub>Users: roles, status, fields owned and profile; accounts with history are deactivated, never deleted.</sub></p>

1. **Add user.** Name, username, email and role. No password is typed.
2. **Search and filters.** By role, status and block.
3. **Role and status.** User, Admin or Viewer; active or inactive.
4. **Fields owned.** Each field has one responsible owner at a time.
5. **Professional profile.** Position, qualification and years of experience.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/admin/add-user.png"><img src="images/thumbs/admin/add-user.png" alt="Add user form without a password field"></a><br><sub>New users set their own password through an emailed code.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/access/sign-in.png"><img src="images/thumbs/access/sign-in.png" alt="Sign-in page"></a><br><sub>Sign-in.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/access/forgot-password.png"><img src="images/thumbs/access/forgot-password.png" alt="Forgot password page asking for an email address"></a><br><sub>Password set or reset with a six-digit emailed code.</sub></td>
</tr>
</table>

## 10. Overview dashboard

**Used by:** the administrator. **Problem it solves:** with 18 or more fields in different states, the administrator needs to know whether the year can be closed and where to act first.

<p align="center"><a href="images/annotated/admin/admin-overview.png"><img src="images/annotated/admin/admin-overview.png" alt="Administrator Overview with key figures, report progress by block and attention lists, with numbered markers" width="100%"></a><br><sub>Overview: what still blocks the year, key figures, progress by block, and the reports waiting longest.</sub></p>

1. **Navigation by task.** Every area in one menu. A badge counts the reports waiting for review.
2. **What still blocks the year.** States how many fields prevent Final Approve and links to the list.
3. **Key figures.** Blocks, clusters, fields by category, users, prospects and leads.
4. **Reports progress.** Share of approved reports, in total and for each block.
5. **Attention lists.** Reports waiting, rejected or pending, with their age in days.

The same page later in the year, with every report approved:

<p align="center"><a href="images/presentation/admin/admin-overview-complete.png"><img src="images/presentation/admin/admin-overview-complete.png" alt="Overview when all 18 reports are approved" width="100%"></a><br><sub>The same Overview once every report is approved.</sub></p>

## 11. First approval

**Used by:** the administrator. **Problem it solves:** every field report needs an explicit decision, recorded with who took it and when.

The review queue groups reports by status and can be filtered by block, cluster, field, category and owner. A side panel shows the report's details and its timeline, with the actions *Approve*, *Reject* and *Set pending*. The owner is notified by email when a report is rejected or set pending. Several reports can be approved together; this happens in one transaction, so either all of them are approved or none.

<p align="center"><a href="images/annotated/admin/review-panel.png"><img src="images/annotated/admin/review-panel.png" alt="First approval queue with the review panel of a submitted report, with numbered markers" width="100%"></a><br><sub>First approval: the review panel with approve, reject, set pending and the timeline.</sub></p>

1. **Review queue.** Reports grouped by status, with filters by block, cluster, field and owner.
2. **Who and when.** Category, owner, submission, last edit and review.
3. **Approve.** The report counts in the consolidated tables at once.
4. **Reject or set pending.** The owner is notified by email and sees it on Home.
5. **Timeline.** Every review event and administrator edit of the report.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/admin/admin-reads-report.png"><img src="images/thumbs/admin/admin-reads-report.png" alt="Administrator reading a submitted report with approve and reject buttons on top"></a><br><sub>The administrator reads the complete report before deciding.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/admin/reject-dialog.png"><img src="images/thumbs/admin/reject-dialog.png" alt="Confirmation dialog to send a report back to its owner"></a><br><sub>Sending a report back to its owner.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/admin/bulk-approval.png"><img src="images/thumbs/admin/bulk-approval.png" alt="Several reports selected for approval at once"></a><br><sub>Several reports approved in one transaction.</sub></td>
</tr>
</table>

**What happens next:** an approved report counts immediately in the consolidated reports and becomes visible to the government reviewer.

## 12. Closing the year

**Used by:** the administrator. **Problem it solves:** once the government has approved the figures, the year must become a permanent record that nobody can change.

A year is closed in two steps, each with its own gate:

1. **Final Approve** needs an approved report for every active field. The administrator confirms that a backup was taken, attaches the approval documents (or states that there are none) and types the year. The field reports are then locked and the names of fields, clusters and blocks are frozen on every report.
2. **Archive** needs a submitted Field Report for every cluster and unclustered field. It locks the Field Reports, and only then can the next year be opened.

<p align="center"><a href="images/annotated/close/final-approval-ready.png"><img src="images/annotated/close/final-approval-ready.png" alt="Final approval page with both conditions met and the Final Approve and Archive steps, with numbered markers" width="100%"></a><br><sub>Final approval: two gates and two irreversible steps.</sub></p>

1. **Gate 1: every field approved.** 18 of 18 reports approved and no field without a sub-class.
2. **Step 1: Final Approve.** Locks the field reports of the year permanently.
3. **Gate 2: Field Reports submitted.** 12 of 12 clusters and fields have submitted their Field Report.
4. **Step 2: Archive.** Available only after Final Approve. It allows the next year to be opened.
5. **All periods.** Every closed year stays available through its archive.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/close/final-approve-dialog.png"><img src="images/thumbs/close/final-approve-dialog.png" alt="Final Approve dialog listing its consequences, a backup confirmation, two attached documents and the typed year"></a><br><sub>Final Approve asks for a backup confirmation, the approval documents and the typed year.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/close/archive-dialog.png"><img src="images/thumbs/close/archive-dialog.png" alt="Archive dialog for the second step of closing the year"></a><br><sub>Archive: the second step, which locks the Field Reports.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/close/open-next-year.png"><img src="images/thumbs/close/open-next-year.png" alt="Final approval page offering to open the next period"></a><br><sub>Only an archived year allows the next one to be opened.</sub></td>
</tr>
</table>

<p align="center"><a href="images/annotated/close/archive-page.png"><img src="images/annotated/close/archive-page.png" alt="Archive page of 2026 with the approval record, documents and reports, with numbered markers" width="100%"></a><br><sub>The archive: who approved and archived the year, its documents and every report.</sub></p>

1. **Permanent record.** Who gave Final Approve, who archived the year, and when.
2. **Approval documents.** Letters and resolutions are stored with the year and can be downloaded.
3. **Every report of the year.** Searchable and read-only, with the names frozen at Final Approve.

**Value:** an approved year cannot drift. The lock is enforced by the database itself, not only by the pages.

## 13. Government reviewer

**Used by:** reviewers outside the company. **Problem it solves:** the government reviewed the figures from Excel and PDF files sent by email, which were outdated as soon as anything changed.

The reviewer has a read-only account that opens the same report pages as the administrator, without any edit control. In an open year it shows only reports that already have First approval, with a banner saying how complete the year is, and every Excel or PDF taken from such a year is marked PRELIMINARY. People's names never appear, and the reviewer is never told whether a missing report is a draft or was rejected.

<p align="center"><a href="images/annotated/reviewer/reviewer-home.png"><img src="images/annotated/reviewer/reviewer-home.png" alt="Read-only reviewer home with the status of the year and links to every report, with numbered markers" width="100%"></a><br><sub>The reviewer's home: year status and every report, read-only.</sub></p>

1. **Reports only.** The menu holds the reports and no administration pages.
2. **Any year.** All archived years and the current one.
3. **How complete the year is.** Approved reports, Field Reports submitted, and the fields still open.
4. **Entry to every report.** Each card opens one report of the chosen year.

<table>
<tr>
<td width="33%" valign="top"><a href="images/presentation/reviewer/reviewer-field-reports.png"><img src="images/thumbs/reviewer/reviewer-field-reports.png" alt="Reviewer's list of approved field reports with View report and Excel buttons"></a><br><sub>Approved field reports only, each with an Excel export.</sub></td>
<td width="33%" valign="top"><a href="images/presentation/reviewer/reviewer-report.png"><img src="images/thumbs/reviewer/reviewer-report.png" alt="A field report opened read-only by the reviewer"></a><br><sub>A field report opened read-only.</sub></td>
</tr>
</table>

**Value:** the reviewer always sees the current approved figures, and sharing them no longer means sending working files.

## 14. Phone layout

Every page adapts to a phone-size screen: the menu becomes a drawer, wide tables scroll inside their own box with the label columns frozen, and the review panel takes the full width.

<table>
<tr>
<td width="20%" valign="top"><a href="images/presentation/mobile/phone-owner-home.png"><img src="images/thumbs/mobile/phone-owner-home.png" alt="Home on a phone-size screen"></a><br><sub>Home on a phone.</sub></td>
<td width="20%" valign="top"><a href="images/presentation/mobile/phone-menu.png"><img src="images/thumbs/mobile/phone-menu.png" alt="Menu on a phone-size screen"></a><br><sub>Menu on a phone.</sub></td>
<td width="20%" valign="top"><a href="images/presentation/mobile/phone-report-entry.png"><img src="images/thumbs/mobile/phone-report-entry.png" alt="Report entry on a phone-size screen"></a><br><sub>Report entry on a phone.</sub></td>
<td width="20%" valign="top"><a href="images/presentation/mobile/phone-review-panel.png"><img src="images/thumbs/mobile/phone-review-panel.png" alt="Review panel on a phone-size screen"></a><br><sub>Review panel on a phone.</sub></td>
<td width="20%" valign="top"><a href="images/presentation/mobile/phone-overview.png"><img src="images/thumbs/mobile/phone-overview.png" alt="Overview on a phone-size screen"></a><br><sub>Overview on a phone.</sub></td>
</tr>
</table>

---

[Back to the overview](../README.md) · [Reports](reports.md) · [Workflow](workflow.md) · [Gallery](gallery.md)
