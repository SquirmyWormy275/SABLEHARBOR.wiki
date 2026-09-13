[Wiki home](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) · [Reading room](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Reading) · [Topic](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Reading--finance) · [Repository source](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/finance/README.md)

**Reading edition:** Full source text from the published repository snapshot. Original status, dates, historical limits and later supersession still apply.

# Sable Harbor finance platform

The [business-driven enterprise successor](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--enterprise--business--README) now adds current Foundry, Atlas, Advisory, Willow and Cradle economics, integrates the preserved industrial model and exports all seven units. Its [design](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/finance/BUSINESS_DRIVEN_SUCCESSOR_2026-09-09.md) and [release index](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--releases--BUSINESS_FINANCE_RELEASES) define its 2027–2031 replacement boundary.

The current selected industrial successor is the [Pale Sun / Red Wash / ARU / BS&T case](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/industrial/README.md), with its [finance bridge](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/659a56747fe76522d18645ff115888c13fa8d2b0/docs/finance/INDUSTRIAL_FINANCE_BRIDGE_v1.0.md). The platform described below remains the reproducible enterprise v0.1 snapshot; industrial legal names and current operating assumptions are controlled by that successor.

The platform is a Python/SQLAlchemy financial-data foundation with SQLite local execution and
PostgreSQL migrations/CI. It currently implements deterministic identities, explicit canon/model
states, balanced immutable journals, reversals, period close, trial balance, causal transaction
slices, synthetic 2023–2026 monthly scenario/calibration generation, earlier calibration anchors,
scenarios, named SQL queries, six workbook outputs with an explicit valuation limitation, scoped
business-unit evidence packages, and an allowlisted public-demo release generator. Generated values
are not observed company history or audited records. The current Alembic target is `0015`; final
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

Read `KNOWN_LIMITATIONS.md` before interpreting any output. Quantitative values and proposed legal
implementation details are not locked canon. The relationship shapes Sable Harbor → controlled ARU
→ wholly owned BS&T and Sable Harbor → dedicated Red Wash operator are locked and are not optional
entity scenarios.

## Current Willow / Klein model

The [Willow/Klein finance and corporate model](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--finance--WILLOW_KLEIN_FINANCE_AND_CORPORATE_MODEL_2026-09-06) uses the owner-selected historical name under the [September 7 decision](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/records--docs--canon--KLEIN_NAME_AND_IDENTITY_2026-09-07). Klein is a closed historical program, not a new current reporting segment. All prior finance source-lock files and release inputs remain unchanged.
