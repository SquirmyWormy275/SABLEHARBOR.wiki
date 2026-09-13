[Wiki home](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Home) · [Reading room](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Reading) · [Topic](https://github.com/SquirmyWormy275/SABLEHARBOR/wiki/Blackridge-case-Reading-Room) · [Repository source](https://github.com/SquirmyWormy275/SABLEHARBOR/blob/db1c3b8d76d9c169c703d7af643d8dcc44ad4519/blackridge/docs/case/BLACKRIDGE_CASE_SNAPSHOT_GUIDE.md)

**Reading edition:** Full source text from the published repository snapshot. Original status, dates, historical limits and later supersession still apply.

# Blackridge Case Snapshot Guide

Run `python -m blackridge snapshot --cutoff YYYY-MM-DD`. Seven mandated cutoffs have been generated.
Rows are copied only when `available_at` is on or before the cutoff; journals and statements are
limited by fiscal period. The December snapshot alone contains year-end Phase 4 valuation results.

