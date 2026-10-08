# Blackridge — separate case universe

Blackridge is a separate case, not a Sable Harbor subsidiary. Its 2015 mine/enterprise records, accounting assumptions and scenario period stay separate from Sable Harbor's company history and books. The [boundary record](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Historical-Programs-and-External-Counterparties) controls that separation.

| Reader task | Open |
|---|---|
| Inspect the existing human-facing workbook | [Blackridge master tracker XLSX](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/75a40fffc130616cea1fc768e978c2d22c65dbf8/blackridge/data/public/workbooks/BLACKRIDGE_MASTER_TRACKER_v0.1.0.xlsx) |
| Review workbook rendering evidence | [Saved workbook preview PDF](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/75a40fffc130616cea1fc768e978c2d22c65dbf8/blackridge/reports/workbook_previews/BLACKRIDGE_WORKBOOK_RENDER_PREVIEWS.pdf), [workbook QA report](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Workbook-Qa-Report) |
| Understand accounting and model scope | [Accounting policies](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Blackridge-Provisional-Accounting-Policies), [financial model guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Blackridge-Financial-Model-Guide) |
| Query the small committed starting database | [m00 SQLite](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/75a40fffc130616cea1fc768e978c2d22c65dbf8/blackridge/data/public/databases/blackridge_m00_v0.1.0.sqlite3) |
| Build the larger 2015 data population | [Blackridge build instructions](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Blackridge-Enterprise-Data-Foundation-V0.1.0) |
| Understand dated evidence access | [Snapshot guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Blackridge-Case-Snapshot-Guide) |

Download the workbook to open it in a spreadsheet application. The full-profile database named in the [data manifest](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/75a40fffc130616cea1fc768e978c2d22c65dbf8/blackridge/data/public/manifests/DATA_MANIFEST.json) is not the committed m00 database. Use the documented generation/export commands for the full profile; do not treat a manifest path as a delivered download or replace it with the smaller database while claiming the same population.

The workbook is a generated interface and the case database is its own structured source. A workbook row or preview is not an independently obtained mine record. Keep profile, seed, period and dataset version with any analysis. This page introduces no new distribution release and no new financial assumptions.

[Subject directory](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/History-and-Relationships) · [Business directory](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Businesses) · [Department directory](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Departments) · [Wiki home](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home)

<details>
<summary>On this page</summary>

- [Reading guide](#reading-guide)
- [What remains unknown](#what-remains-unknown)
- [Related reading](#related-reading)
- [In-depth reading](#in-depth-reading)

</details>

## Reading guide

Read Blackridge as its own 2015 mine and enterprise case. Keep the workbook, database profile and dated access model together so that an analysis uses one consistent population and scenario.


## What remains unknown

Blackridge is not a Sable Harbor subsidiary. The committed m00 database is not the full-profile population, and generated previews are not independent mine evidence. See the [open questions register](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Open-Questions) for the evidence needed to resolve tracked gaps.

## Related reading

- [Company history and The Crossing](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Company-History-and-the-Crossing)
- [Finance](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Finance)
- [Internal Audit](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Internal-Audit)
- [Founders, early colleagues and later people](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Founders-Early-Colleagues-and-Later-People)

## In-depth reading

<!-- supporting-records:start -->
<details>
<summary>Supporting records and decision history</summary>

[Records and decisions](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Records-and-Decisions)

Original source text follows. Read each record's date and any later replacement alongside it.

### Source: Blackridge Financial Model Guide

[Full reading edition](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Blackridge-Financial-Model-Guide) · [Repository source](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/75a40fffc130616cea1fc768e978c2d22c65dbf8/blackridge/docs/accounting/BLACKRIDGE_FINANCIAL_MODEL_GUIDE.md)

Monthly revenue and operating costs arise from deterministic activity drivers and post as balanced
double-entry journals. Four statement surfaces are populated for all twelve months. Phase 4's
year-end impairment is calculated as the positive difference between a $312.40 million carrying
amount and $260.35 million recoverable amount, producing $52.05 million and its balanced journal.

</details>
<!-- supporting-records:end -->
