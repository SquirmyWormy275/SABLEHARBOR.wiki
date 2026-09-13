[Wiki home](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) · [Reading room](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Reading) · [Topic](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Reading--reader) · [Repository source](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/reader/USE_CASES.md)

**Reading edition:** Full source text from the published repository snapshot. Original status, dates, historical limits and later supersession still apply.

# Using the Sable Harbor universe

**Reviewed:** September 11, 2026 · **Role:** reader guide; does not create company facts or professional conclusions.

Choose a bounded question, a business, and a period before collecting evidence. Keep one release's records together. A 2027 conditional forecast cannot stand in for a 2026 transaction record. The exercises below suggest work for the reader; they do not publish assessment answer keys.

<details>
<summary>On this page</summary>

- [Pick a first task](#pick-a-first-task)
- [Accounting and financial audit practice](#accounting-and-financial-audit-practice)
- [Financial postmortems and capital allocation](#financial-postmortems-and-capital-allocation)
- [Controls and assurance](#controls-and-assurance)
- [Management, organization, and professional practice](#management-organization-and-professional-practice)
- [Transaction due diligence and legal-record review](#transaction-due-diligence-and-legal-record-review)
- [Operations, logistics, and resource planning](#operations-logistics-and-resource-planning)
- [Security, resilience, and vendor review](#security-resilience-and-vendor-review)
- [Facilities and workplace planning](#facilities-and-workplace-planning)
- [Research, commercial, and data-analysis exercises](#research-commercial-and-data-analysis-exercises)
- [Downloads and tools](#downloads-and-tools)
- [Where the reading routes live](#where-the-reading-routes-live)

</details>

## Pick a first task

For a step-by-step start, use the [three practical exercises](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--reader--exercises--README): acquisition accounting, an invoice-to-ledger trace, or contract obligations. These routes use existing accepted records and identify the exact evidence to open.

These entry points are files you can open now. Where a task needs a release download or local build, that requirement is explicit.

| Task | Open first | Working evidence | Produce |
|---|---|---|---|
| Explain a cash shortfall | [Operating review XLSX](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/enterprise/operations/publications/operating-review-v1.0.0.xlsx), **Cash obligations** | [Finance exercise 3](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--finance--READER_EXERCISES#3-investigate-a-cash-shortfall) identifies the release tables | Arrears reconciliation and a short decision memo |
| Trace an invoice | [Accepted invoice evidence packet](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/finance/evidence/SH-FIN-HUMAN-001/README.md), then [Finance exercise 1](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--finance--READER_EXERCISES#1-follow-a-customer-invoice-through-collection-and-credit-loss) | Foundry Field invoice, credit and journal extracts in the named release | Dated movement schedule with source IDs |
| Review a control exception | [CCF procedures](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--PROCEDURES) | Locally built native example package; see the controls route below | Test worksheet preserving the original failure and retest history |
| Prepare an assurance evidence request | [Approved reference preparation](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--assurance--README#approved-reference-assessment-preparation) | Proposed workpapers and unexecuted plans; source originals required for the build | Scoped request list and review queue, with no assurance conclusion |
| Understand accountability | [Business and department directory](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) | Linked current charts, charters and decision records | A source-linked account of who decides, operates and reviews |
| Review a facility programme | [Independent plan index](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--geospatial--maps--facilities--ARTIFACT_INDEX) | [Population bridge](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--geospatial--facilities--population--BRIDGE), site and floor plans | Annotated plan and capacity review |

On a narrow screen, scroll tables sideways to see every column.

## Accounting and financial audit practice

Start with the [finance exercise guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--finance--READER_EXERCISES), [industrial finance](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/industrial/finance/README.md), and [accounting policies](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--finance--ACCOUNTING_POLICIES). Select one entity and period; trace a supported transaction from its source register to the journal and reporting output. Reconcile a selected balance and record unexplained differences or missing support.

Produce a reconciliation workbook and a short evidence memo. Use the native released workbooks and scoped SQLite/CSV exports when supplied. A summary journal is not automatically an invoice, bank confirmation, or payroll record. The finance guide identifies which exercises have that depth and which need further development.

## Financial postmortems and capital allocation

Read the [industrial participant guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--industrial--CASE_GUIDE), [planning package](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/industrial/planning/README.md), and [business operations](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--operations--README). Compare an operating scenario's throughput, costs, capital needs, requested cash, and funding constraints. Explain why an apparently profitable plan may remain unfunded or infeasible.

Produce a decision memo supported by a scenario comparison. Distinguish a retrospective analysis of a synthetic reconstruction from a postmortem of conditional future scenarios. Do not describe forecast outcomes as observed company history.

## Controls and assurance

Choose one of three distinct routes. The approved reference scope and the executed synthetic examples answer different questions.

| Route | Start and access | What you inspect | What it supports |
|---|---|---|---|
| Native control exercises | [Preparation README](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--README) and [procedures](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--PROCEDURES); build locally | Finance-close, identity-lifecycle and recovery examples, including FAIL/NOT_RUN cases and independent re-performance | Practice testing a bounded population and following an exception |
| Assessment mechanics | [Workbench instructions](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--assurance--README#run-the-delivered-examples); run `demo` locally | Eight fictional requirements, evidence reuse, missing support and a failed restore case | Learn the assessment interface and why separate requirements need separate conclusions |
| Approved reference preparation | [Reference instructions](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--assurance--README#approved-reference-assessment-preparation) and [source inventory](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--assurance--reference_data--README); build locally with the required source originals | Corporate/Reno/Boise SOC 2 Security/Availability/Confidentiality and HIPAA scenario, proposed implementation workpapers and unexecuted tests; optional C5 extension | Prepare evidence requests, scope review and mapping work; no completed assurance result |

For the native exercise, the documented build produces `exercises.json`, `COVERAGE.md` and `registry.sqlite3` in your chosen output folder. The assessment `demo` produces `workbench.xlsx` and `explorer.html`; the reference bundle puts those files under `assessment/` and adds `WORKPAPERS.json`, implementation/test-plan CSVs and readiness notes. Open the workbook in Excel or another spreadsheet application, or open the explorer in a browser. The explorer runs locally without a server. These outputs are generated by the linked commands; this guide does not imply they are a prebuilt public download.

Produce a scoped test worksheet and findings memo for an exercise, or an evidence-request list for reference preparation. Name the objective, population, procedure, original result and review history. The reference scope approval does not approve individual mappings or perform tests. Neither route supplies a SOC report or an enterprise-wide operating-effectiveness conclusion. Passing package validation checks the synthetic data and build, not the enterprise's controls.

## Management, organization, and professional practice

Use the [business directory](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home#businesses), [current charts](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--organization--README), and [Advisory manual](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/advisory/SABLE_HARBOR_ADVISORY_FIRM_MANUAL_2026-09-09.md). Select a documented project or matter, identify the responsible roles and decision authority, and compare the recorded work with the applicable policy. Follow the operations package for synthetic project, staffing, customer, and forecast histories.

Produce a short case analysis: the decision, available evidence, constraints, alternatives supported by the records, and remaining questions. Keep Advisory matter work separate from Atlas product responsibilities. Organizational display records are not an employee census.

## Transaction due diligence and legal-record review

Begin with the [Red Wash transaction file](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--industrial--transaction--01_RW_TRANSACTION_FILE), [ARU purchase record](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--industrial--transaction--04_ARU_APPROVAL_AND_PURCHASE_AGREEMENT), and [data-room scope](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--finance--TRANSACTION_DATA_ROOM_INDEX). Follow consideration, approval, asset/liability treatment, operating dependencies, and closing conditions into the financial records.

Produce a source-linked diligence request list and a transaction-to-books bridge. Distinguish a synthetic agreement from real legal execution. A data-room category list is not evidence that every listed document exists; tax and external filing limits remain explicit.

## Operations, logistics, and resource planning

Open [industrial operations](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--industrial--operations--README), [mine records](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--red_wash--README), and the [planning case](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/industrial/planning/README.md). Examine a selected throughput, inventory, logistics, or capacity question. Connect operating units and periods to the corresponding costs and revenues.

Produce an operating reconciliation or capacity assessment, naming assumptions and missing engineering detail. Do not infer installed track, plant, custody rights, or permitted capacity from a conceptual map. Retain the accepted prohibition on a Red Wash mine rail spur.

## Security, resilience, and vendor review

Read the [runtime estate](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--runtime--README), [services register](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--services--README), and [CCF recovery example](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--PROCEDURES). Follow one dependency from a selected provider or service through the design and supporting evidence. Review the disclosed recovery example and what it does and does not demonstrate.

Produce a dependency assessment, recovery evidence review, or vendor-question list. Selected vendors, synthetic contracts, planned equipment, and executed deployments are distinct states. These are tabletop and evidence-review resources, not a live cyber range.

## Facilities and workplace planning

Use the [facility atlas](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--geospatial--facilities--README), [planning workbench](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/geospatial/facilities/workbench/README.md), and [spatial review](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--geospatial--facilities--spatial--README). Select a site, inspect its status, then follow building and floor links. Compare the area, population, attendance, and seat assumptions. In GitHub, the [individual artifact index](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--geospatial--maps--facilities--ARTIFACT_INDEX) links straight to saved SVG, PNG and PDF plans. For a visit-oriented illustration, use the locked V08 [PNG](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/geospatial/facilities/visitor/v08/artifacts/visitor-map-v08.png) or [PDF](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/geospatial/facilities/visitor/v08/artifacts/visitor-map-v08.pdf); it is not to scale.

Produce a planning review with annotated plans. Proposed geometry and modelled seats do not establish property ownership, code compliance, construction, or actual attendance. Each saved plan remains available independently of the interactive viewer.

## Research, commercial, and data-analysis exercises

Use the [Willow](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--business-lines--WILLOW), [Cradle](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--business-lines--PROJECT_CRADLE), [Foundry Field](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--business-lines--FOUNDRY_FIELD), and [Atlas Meridian](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--business-lines--ATLAS_MERIDIAN) dossiers to find relevant projects, recovery streams, contracts, and commercial assumptions. The [operations guides](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--operations--README) explain which detailed synthetic histories exist.

Possible bounded tasks include contract-to-revenue review, customer retention analysis, research gate review, recovery-lot reconciliation, and forecast comparison. Choose a task only after confirming the required fields in its released dataset. Use the [database guide](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/db/README.md) for SQL work; it is optional for document and spreadsheet readers.

## Downloads and tools

| Package | Human-facing entry | Scope |
|---|---|---|
| Industrial planning case | [Release, workbook and participant ZIP](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/releases/INDUSTRIAL_CASE_RELEASES.md) | Mine/logistics/transaction records and conditional enterprise planning; offline browser and database included. |
| Business finance | [Release index](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--releases--BUSINESS_FINANCE_RELEASES) | Business-driven conditional forecast and seven scoped unit exports. |
| Business operations | [Release index](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/releases/BUSINESS_OPERATIONS_RELEASES.md) | More detailed operating histories, control exercises, and reviewed workbook. |
| Facility atlas | [Release index](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/releases/FACILITY_ATLAS_RELEASES.md) | Independent maps and plans, source status and navigation. |
| Spatial review | [Release index](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/releases/FACILITY_SPATIAL_RELEASES.md) | Sections, elevations, roofs, schedules and offline viewer. |
| Native CCF and assessment workbench | [Local build instructions](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--README#run), [assessment examples](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--assurance--README#run-the-delivered-examples) and [reference preparation](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--ccf--assurance--README#approved-reference-assessment-preparation) | No prebuilt download claimed. Generated JSON/SQLite examples and XLSX/HTML assessment views; reference builds require source originals. |

Open Markdown in GitHub, PDFs in a PDF reader, and downloaded XLSX workbooks in a spreadsheet application. For HTML, extract the complete package before following its opening instructions. SQLite is optional for querying large tables; the [document library](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library) provides ordinary file links.

## Where the reading routes live

The README, this guide and [wiki pages](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) are ordinary Markdown in this repository. The [library](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Library) links the underlying files without relocating them. A separate GitHub Wiki or hosted application is not needed for these reading routes.

The facility atlas and packaged case browsers open from a downloaded checkout or extracted release. Keep their directory structure so links continue to work. CCF assessment explorers are local workbench outputs; they are not a public evidence portal. The [source and format guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--reader--SOURCES_AND_FORMATS) explains document authority, publication pairings and the distinction between a library entry and transaction evidence.

A classroom or professional exercise should specify its own question and deliverable. The public archive does not expose private scoring material. Repository visibility does not override the repository's rights notice.
