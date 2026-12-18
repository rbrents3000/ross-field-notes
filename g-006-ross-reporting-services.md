---
num: "006"
title: "Ross Reporting Services"
subtitle: "RRS is not a report writer inside Ross. It is a handoff: a Ross program asks the questions, writes the answers into a web address, and SQL Server Reporting Services does the rest."
tag: "ROSS"
audience: "developer"
date: "2026-12-17"
system: "Ross ERP 8.0"
reading_time: "9 min"
excerpt: "How Ross Reporting Services (RRS) works end to end: a menu option runs a small Ross launcher, the launcher writes the user's selections into a report-server URL, and SSRS renders an RDL whose datasets are stored procedures in the FIN or MAN database. Seven newer RDLs take the other road: they print checks, invoices, POs and other documents in place of Crystal Forms, and get their rows from Ross itself."
stats:
  - k: "Reports"
    v: "37"
    note: "menu options RRS_R_001–034"
  - k: "Report files"
    v: "79"
    note: "RDLs per language, 3 languages"
  - k: "Data from"
    v: "SQL"
    note: "stored procedures in FIN and MAN"
  - k: "Documents"
    v: "7"
    note: "Crystal Forms replaced in 8.0"
related:
  - "g-002-crystal-web-services"
  - "q-010-crystal-web-services"
  - "g-001-ross-web-services"
key_refs:
  - "RRS_R_0xx"
  - "rrs_s_l_control"
  - "RRS_SERVICE_URL"
  - "RRS_INSTALL_PATH"
  - "REPORT_PRINT_CONTROLS"
  - "SYS_EXT_RRS_TEMPLATE"
  - "LB_S_L_RRS_URL_MAKER"
reviewed: "2026-12-17"
verified: "Verified against the RRS package and Ross 8.0 source"
---

> This is the plain-Markdown copy of a Field Guide. The formatted version, with the
> handoff diagram and light/dark reading view, lives at
> `fieldnotes.ryanbrents.com/g/g-006-ross-reporting-services`.

Most people meet RRS as a menu option that opens a nicely formatted report in a new tab.
What happens in between is simpler than it looks: **Ross never builds the report.** A small
Ross program asks the questions, turns the answers into a web address, and hands that address
to SQL Server Reporting Services (SSRS). From there it is an ordinary SSRS report reading
ordinary stored procedures.

- **Ross asks.** Each RRS menu option runs a launcher program with a normal Ross selection
  screen and normal Ross security.
- **The URL carries everything.** Every selection travels as a query parameter. Nothing is
  saved to a table between the click and the report.
- **SSRS renders.** The report's datasets are stored procedures in the FIN or MAN database,
  and the selections arrive as their parameters.

## Two roads into the same report server

RRS covers two different jobs that happen to share a report server.

| | Analytic reports | Document forms |
|---|---|---|
| What | Trial Balance, Aged Debt, Inventory Value and 34 more | Checks, 1099s, POs, SO acknowledgments, BOLs, packing lists, invoices |
| Started from | An `RRS_R_0xx` menu option | A print run, when the document's print control is set to RRS |
| Rows come from | Stored procedures in FIN or MAN | Ross itself, through a Connect retrieve service |
| Arrived in | 7.0 (more added through 7.1 SP2) | 8.0 |

## One report, start to finish

```steps
1 | Pick the report
where: menu option `RRS_R_022` (Trial Balance)
do: The facility runs the launcher `rrs_gl_trial_balance`.
2 | Answer the questions
where: the launcher's selection screen
do: Year, period, balance type, currency, account elements, language.
sys: Division, warehouse and factory security is applied here, the same as any Ross screen.
3 | Collect the answers
do: Each choice becomes a name/value row in an in-memory parameter table.
sys: `RRS_S_L_CONTROL LOAD_PARAMETER_INTO_VT`; the table never reaches the database.
4 | Write the address
do: `GET_URL_STRING` turns the rows into one report-server URL.
5 | Open it
do: Ross opens the URL in a tab. In 8.0 that is a web desktop tab served by the report viewer.
6 | Run the procedures
do: SSRS maps each report parameter onto a stored-procedure parameter and draws the page.
sys: `RRS_GL_TRIALBALANCE` in the FIN database, plus a few shared lookup functions.
```

## The address is the contract

Everything SSRS needs is in the URL, which makes it the first thing to read when a report
misbehaves:

```text
<RRS_SERVICE_URL>?/<RRS_INSTALL_PATH>/<environment>/<language>/GL_TrialBalance
  &rs:Command=Render
  &rc:Parameters=False
  &CompanyCode=…&Year=…&Period=…&…
```

| Piece | Comes from | Notes |
|---|---|---|
| `RRS_SERVICE_URL` | Ross system parameter | 7.x pointed straight at SSRS. 8.0 sets `%webdesktop/reportviewer/`. |
| `RRS_INSTALL_PATH` | Ross system parameter | The top report-server folder, `Aptean Reports` by default. Written by the deployment tool. |
| environment / language | The user's session | One folder per Ross environment, then one per language (en-US, es-ES, zh-CN). |
| RDL name | The launcher | Some launchers pick between layouts: base or transaction currency, summary or detail, one per costing method. |
| `rc:Parameters=False` | Fixed | Hides the SSRS parameter bar; Ross has already asked the questions. |

> **in plain terms** — if a report says "item not found", the path in the URL does not match
> a folder on the report server. Check the install path, the environment name and the
> language folder before anything else.

## Where the rows come from

Every dataset in an analytic RRS report is a stored procedure, named after its report:
`RRS_GL_TRIALBALANCE`, `RRS_AR_AGEDDEBTBYCUSTOMER`, `RRS_IC_INVENTORYVALUESTD`. About 144
procedures and 18 shared functions ship for SQL Server, with matching packages for Oracle.

- **FIN or MAN.** Finance, sales, purchasing and inventory reports run in FIN. MRP, production
  and maintenance reports run in MAN, which reads products, warehouses, vendors and 13 more
  FIN tables through synonyms the installer creates.
- **Who is asking.** SSRS passes the signed-in user, and the procedures match it (minus any
  domain) to `SYS_COMPANY_SECURITY`.
- **Security.** When company security is on, GL account security limits the GL reports and
  transaction-type security limits the aged credit and aged debt reports.

## The other road: documents

In 8.0, seven Crystal Forms documents gained SSRS versions. A print control row with
`SYS_REPORT_PROCESS_TYPE = 3` and an RDL in `SYS_EXT_RRS_TEMPLATE` sends the document down
the RRS road:

```cards
0 | Native | Ross renders the document itself. The default.
1 | Crystal | A Crystal web app renders a .rpt template. See the Crystal Web Services guide.
2 | DC | The warehouse label route.
3 | RRS | The report viewer renders an RDL, fed by a Ross retrieve service.
```

The print program builds the same kind of URL a launcher does, then `LB_S_L_RRS_URL_MAKER`
adds the print settings: the Connect application, the document-list and post-update
programs, queue, copies, user, PDF and SharePoint flags, and the environment. The RDL's
datasets do not read SQL; they call the document's Connect retrieve service (for example
`RS_RETRIEVE_PRINT_PO`) through a Ross data extension installed on the report server, and
the service's header, line, tax and comment tables are joined into one dataset. When the run
finishes, the post-update program flags the documents as printed (for bills of lading, it
updates the shipping note instead).

| Document | Report number | RDL |
|---|---|---|
| AP checks and stubs | `AP_R_002/1` | `AP_CheckStub` |
| 1099 forms | `AP_R_070/2` | `AP_Ten99_Print` |
| Purchase orders | `POP_R_003/1`, `POP_R_056/1` | `PO_PrintPO` |
| Sales order acknowledgments | `SOP_R_013/1` | `SOP_SO_Print` |
| Bills of lading | `SOP_R_060/1` | `SOP_BOL_Print` |
| Packing lists | `SOP_R_061/1` | `SOP_Pack_Print` |
| Sales invoices | `SYS_R_061/2` | `SOP_Invoice_Print` |

> **caution** — the 8.0 conversion only switches rows that were already on Crystal Forms.
> A document that printed natively stays native until someone changes its process type.

## What lives where

```checklist
[ ] Ross programs {developer} — the `rrs` module: 37 launchers, the shared `rrs_s_l_control` library, the menu entries and the patch.
where: Ross application server
[ ] Report files {developer} — 79 RDLs per language under one folder per environment.
where: SSRS report server
[ ] Stored procedures {developer} — FIN and MAN procedures and functions, plus the MAN synonyms.
where: FIN and MAN databases
[ ] Data sources {required} — `RRS_FIN`, `RRS_MAN` and `RRS_FAT` in each environment's Data Sources folder.
where: SSRS report server
[ ] Extensions {required} — the Ross and Oracle data extensions and the IAF sign-in extension.
where: the report server's bin folder and configuration
```

Each layer patches on its own: DML is merged and recompiled, an RDL is uploaded over the old
one, and a procedure is re-run against the database. The deployment tool overwrites every RRS
procedure when it runs, so keep customized procedures under their own names.

## When it breaks

| Symptom | First place to look |
|---|---|
| "Item not found" | The URL's folder path: install path, environment, language |
| A sign-in prompt | Whether the report server is on IAF or Windows sign-in |
| "Cannot create a connection to data source" | The stored credentials on `RRS_FIN`, `RRS_MAN` or `RRS_FAT` |
| Trial Balance opens Account Detail | A fresh install of the RRS patch swaps `RRS_R_022` and `RRS_R_026`; run the patch again |
| Works for one user, empty for another | Company security, and whether the report server user matches the Ross user |
| A document form prints blank | The `RRS_FAT` connection and its Ross user's access to the retrieve service |

> **rule of thumb** — serve the IAF web desktop over HTTPS, and give `RRS_FAT` its own Ross
> user with only the access the document forms need. The sign-in extension checks the user's
> web desktop ticket on every report, and every document form runs as that one user.

## Where this comes from

- The RRS 2.0 installation package: the launcher DML, the menu entries, the RDLs, the SQL
  Server and Oracle procedures, and the deployment tool.
- Ross ERP 8.0 source: `rrs_s_l_control`, the launchers, `LB_S_L_RRS_URL_MAKER`, the print
  programs, and the 8.0 patch and conversion that set `RRS_SERVICE_URL`, add process type 3 and
  move the seven documents.
- The RRS installation guide and user guide.

The report viewer that 8.0 routes reports through is part of the web desktop, not the RRS
package, so what it does beyond passing the request to SSRS is not covered here. Every table,
program and procedure named above is standard Ross ERP; the report-by-report detail is on
`dd.rossdata.dev/rrs`.
