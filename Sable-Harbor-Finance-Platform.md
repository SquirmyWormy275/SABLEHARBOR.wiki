[Wiki home](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) · [Reading room](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Reading) · [Topic](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Finance-and-accounting-Reading-Room) · [Repository source](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/docs/finance/README.md)

Full text from the published repository snapshot. The document retains its original date and status.

# Sable Harbor finance platform

Follow the money from a business question to the workbook and the records behind it. You can use the accounting exercises without running the financial platform.

<details>
<summary>On this page</summary>

- [Start with a question](#start-with-a-question)
- [Reproduce the original v0.1 platform](#reproduce-the-original-v01-platform)
- [Current Willow / Klein model](#current-willow--klein-model)
- [Historical closeout source stages](#historical-closeout-source-stages)

</details>

## Start with a question

| Work | Open first |
|---|---|
| Trace an invoice or investigate a balance | [Finance exercises](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Accounting-Finance-and-Audit-Practice) and the [invoice exercise](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Follow-One-Foundry-Field-Invoice-Into-the-Ledger). |
| Inspect supporting accounting records | [Accounting evidence packages](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Finance-Evidence-Scope-and-Source-Access), with reconciliations and CSV/SQLite extracts. |
| Compare the seven businesses | The [business finance model](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Business-Driven-Enterprise-Finance-Successor) and [release guide](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Business-Driven-Finance-Releases). Its 2027–2031 figures are conditional forecasts. |
| Work through an industrial acquisition | The [Pale Sun, Red Wash, ARU and BS&T case](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/industrial/README.md) and [finance bridge](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/docs/finance/INDUSTRIAL_FINANCE_BRIDGE_v1.0.md). |

Keep each exercise's period, scenario and source edition together. The [business model design](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/docs/finance/BUSINESS_DRIVEN_SUCCESSOR_2026-09-09.md) explains which later assumptions replace the earlier platform forecast and which historical records remain unchanged.

The [undated September financial build readiness report](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/docs/finance/history/build-readiness-undated-2026-09/README.md)
is a historical planning predecessor. Its workforce, revenue and capital
ranges were scenarios reviewed before PR #9 merged, not observed company
results or current canon.

The [September 3 diagnostic reconstruction branch](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/docs/finance/history/corporate-reconstruction-remote-2026-09-03/README.md) preserves two unaccepted source stages and their conditional model outputs at exact bytes. It does not establish a company census or supersede the current finance sources.

## Reproduce the original v0.1 platform

The instructions below describe the original, reproducible enterprise v0.1 edition—not the whole company's current financial or legal position.

The platform is a Python/SQLAlchemy financial-data foundation with SQLite local execution and
PostgreSQL migrations/CI. It implements deterministic identities, explicit record and model
states, balanced immutable journals, reversals, period close, trial balance, causal transaction
slices, synthetic 2023–2026 monthly scenario/calibration generation, earlier calibration anchors,
scenarios, named SQL queries, six workbook outputs with an explicit valuation limitation, scoped
business-unit evidence packages, and an allowlisted public-demo release generator. Generated values
are not observed company history or audited records. The v0.1 acceptance target is `0015`; final
SQLite/PostgreSQL and artifact acceptance passed for v0.1 and is recorded in
`PLATFORM_ACCEPTANCE_v0.1.md`.

```bash
make bootstrap
SHFIN_DATABASE_URL=sqlite:///var/standard.db uv run alembic upgrade head
SHFIN_DATABASE_URL=sqlite:///var/standard.db uv run shfin generate --profile standard --scenario base
RUN_ID=$(SHFIN_DATABASE_URL=sqlite:///var/standard.db uv run shfin run-id standard --scenario base --seed 20260831)
SHFIN_DATABASE_URL=sqlite:///var/standard.db uv run shfin validate --generation-run-id "$RUN_ID"
SHFIN_DATABASE_URL=sqlite:///var/standard.db uv run shfin workbooks --generation-run-id "$RUN_ID"
SHFIN_DATABASE_URL=sqlite:///var/standard.db uv run shfin package-release --generation-run-id "$RUN_ID"
```

Read [the v0.1 limitations](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Known-Limitations) before interpreting this edition. Its generated values and proposed implementation details do not replace later company decisions. For the current industrial legal structure, use the [industrial case](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/industrial/README.md) and its linked legal records rather than treating this earlier snapshot as a current ownership chart.

## Current Willow / Klein model

The [Willow/Klein finance and corporate model](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Willow-and-Klein-Finance-and-Corporate-Model) uses the owner-selected historical name under the [September 7 decision](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Klein-Name-and-Historical-Identity). Klein is a closed historical program, not a new current reporting segment. All prior finance source-lock files and release inputs remain unchanged.

## Historical closeout source stages

The [September 14–22 local worktree history](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/docs/finance/evidence/company-closeout/history/local-worktree-2026-09-14-22/README.md) and its [release index](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/docs/releases/FINANCE_CLOSEOUT_HISTORY_RELEASES.md) preserve exact predecessor tax, treasury and closeout implementation bytes. They carry their own commit/availability dates and do not revise the current [company closeout source](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/4a313f3086d5c9dbfb28cb04633a72ca606ae3df/docs/finance/evidence/company-closeout/README.md) or any source-locked finance release.
