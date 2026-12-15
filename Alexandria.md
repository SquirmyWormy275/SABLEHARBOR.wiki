# Alexandria institutional environment

<img src="https://raw.githubusercontent.com/SquirmyWormy275/SABLEHARBOR/89096cd400b1d7dfd7308a3a0ed79e64c7f889f4/assets/brand/logos/j2__primary-horizontal.png" alt="J2 approved identity" width="240">

[Wiki home](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) · [Departments](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Departments) · [All files](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Files)

Alexandria connects company records with the questions, investigations and decisions that used them. It keeps earlier versions available so a reader can follow both what changed and what was known at the time. Pinakes is the catalog and portal; Daedalus helps people examine the material. People remain responsible for the judgments and decisions they record.

<a id="reading-guide"></a>
<a id="what-remains-unknown"></a>

<details>
<summary>On this page</summary>

- [Records and institutional memory](#records-and-institutional-memory)
- [Documents](#documents)
- [Organization](#organization)
- [Related reading](#related-reading)
- [In-depth reading](#in-depth-reading)

</details>

## Records and institutional memory

The accepted portal, authorization and recovery implementations have specific documented scopes. The [runtime receipt](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/89096cd400b1d7dfd7308a3a0ed79e64c7f889f4/docs/internal/company-closeout/daedalus-rehearsal-2026-09-29/ACCEPTED_RUNTIME_RECEIPT.md) describes the model rehearsal and the remaining work for broader use and external deployment.

<a id="read-and-use-the-records"></a>

## Documents

- [Alexandria source library](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Alexandria-Foundation) — Start with the charter and navigate all foundation doctrines.
- [Charter](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Alexandria-Charter-Temporal-Integrity-Provenance-and-Lineage) — Temporal integrity, provenance and desktop-first access.
- [Pinakes portal doctrine](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Pinakes-Portal-and-Human-UX) — Human navigation and portal responsibilities.
- [Temporal integrity](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Alexandria-Temporal-Integrity) — Separate event, record, access and institutional knowledge dates.
- [Institutional catalog query guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Alexandria-Institutional-Catalog-Query-Guide) — Use the existing generated database without treating it as new canon.
- [Institutional SQLite index](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/89096cd400b1d7dfd7308a3a0ed79e64c7f889f4/docs/internal/institutional_catalog.sqlite3) — Download the queryable institutional document index.
- [Current runtime design](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Runtime-Estate-Implementation) — Later accepted hosting and runtime implementation records.
- [Controlled charter PDF](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/89096cd400b1d7dfd7308a3a0ed79e64c7f889f4/docs/j2/publications/SH-J2-ALX-001_v1.0.1.pdf) — Reader edition.

<a id="organization-and-identity"></a>

## Organization

[Organization chart and roster](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Alexandria-Systems-and-Publications) · [Complete chart book](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/89096cd400b1d7dfd7308a3a0ed79e64c7f889f4/docs/organization/assets/current/Sable-Harbor-Organization-Charts.pdf).

[![Alexandria institutional environment — shared organization chart, first page](https://raw.githubusercontent.com/SquirmyWormy275/SABLEHARBOR/89096cd400b1d7dfd7308a3a0ed79e64c7f889f4/docs/organization/assets/current/corporate-alexandria.png)](https://raw.githubusercontent.com/SquirmyWormy275/SABLEHARBOR/89096cd400b1d7dfd7308a3a0ed79e64c7f889f4/docs/organization/assets/current/corporate-alexandria.png)

## Related reading

- [Contact](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Contact)
- [Judgment](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Judgment)
- [Enterprise Technology Services](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Enterprise-Technology-Services)
- [Enterprise security capability](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Security)

<details>
<summary>About this article</summary>

**Canon state:** LOCKED DIRECTION institutional environment; runtime design has separate accepted scope.
**Reviewed:** October 7, 2026. Supporting documents retain their own dates and status.

</details>

## In-depth reading

<!-- supporting-records:start -->
<details>
<summary>Supporting records and decision history</summary>

[Records and decisions](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Records-and-Decisions)

Original source text follows. Read each record's date and any later replacement alongside it.

### Source: ALEXANDRIA CHARTER: TEMPORAL INTEGRITY, PROVENANCE, AND LINEAGE

[Full reading edition](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Alexandria-Charter-Temporal-Integrity-Provenance-and-Lineage) · [Repository source](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/89096cd400b1d7dfd7308a3a0ed79e64c7f889f4/docs/j2/alexandria/ALEXANDRIA_CHARTER.md)

**Document ID:** `SH-J2-ALX-001` | **Version:** 1.0.1 | **Revised:** September 6, 2026 | **State:** LOCKED DIRECTION
**Owner:** Orientation | **Related:** temporal integrity, provenance, connection, search | **Cross-reference:** `TEMPORAL_INTEGRITY.md`; `PROVENANCE_AND_LINEAGE.md`; `INSTITUTIONAL_MEMORY_AND_CONNECTION.md`

**Revision authority:** The [September 6 canon closeout addendum](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/89096cd400b1d7dfd7308a3a0ed79e64c7f889f4/docs/canon/DECISION_REGISTER_ADDENDUM_2026-09-06_CLOSEOUT.md) locks desktop usability with planned future AR and VR integration. It supersedes uncertainty about whether those future interfaces are intended, not the open details of their implementation or the historical scope of earlier approvals.

Alexandria **preserves** what Sable Harbor believed, when, why, and what changed; **connects** questions, evidence, judgments, decisions, outcomes, finance, business lines, JAG, and learning; and **orients** users to what is current, disputed, unresolved, historical, or superseded. Machine suggestions never silently become facts.

### Time

Records distinguish where applicable: event time; recorded time; institutional-access time; understood time; and institutional-change time. Queries must separately support “What did Sable Harbor actually know on date X?” and “What information existed or could reasonably have been known on date X?” Later knowledge may explain an earlier state, never silently backfill it. Current/active, superseded, disputed, historical, and unresolved states remain human-legible without status-code excess.

### Provenance

“Source that” traverses Canon, EIB, Judgment, decision, Semaphore, or Daedalus synthesis toward evidence where access permits. Lineage represents supporting, contrary, missing, contested, and considered/rejected evidence. A dead-end chain remains useful history. Source-supported statements and AI inference are visibly distinct.

### Access and retention boundary

Information access follows `../INFORMATION_ACCESS_DOCTRINE.md`. Raw Collection is most heavily gated. Restrictions may preserve visible questions/existence notices without disclosure. Exact entitlement roles, technology stack, and retention/deletion implementation remain OPEN; no “never delete” promise overrides later law or privacy duties.

### Desktop usability and planned AR/VR integration

Alexandria must remain fully usable through an ordinary desktop interface. Future augmented-reality (AR) and virtual-reality (VR) integration is planned, and the architecture must support those future interfaces. Headsets and spatial hardware are never prerequisites for ordinary use; AR/VR is not a v0.1 dependency.

These are interfaces to the same institutional environment, not new institutions or sources of authority. They must preserve the same access, disclosure, provenance, temporal-integrity, and human-authorship boundaries as the desktop experience. Visual prominence cannot create truth, consensus, or authority, and spatial presentation cannot expose restricted relationships.

Specific devices, vendors, interface implementations, and delivery dates remain OPEN. This planned direction makes no claim that AR or VR capability already exists. See [visualization and branching history](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Alexandria-Visualization-and-Branching-History).

</details>
<!-- supporting-records:end -->
