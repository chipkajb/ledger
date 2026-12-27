# Trump Account + Per-Child 529/Trump Entry — Design

## Intent
Track a new asset category, **Trump Account**, and let each child's Trump account and 529 plan be entered individually on the snapshot form so Ledger sums them instead of the user.

## Goals
- New asset `trumpAccount` counted in total assets everywhere (server totals, form, history chart/table/inline edit, CSV export/import, data page labels, analysis script).
- Historical snapshots read $0 for Trump Account (column default 0).
- 529 and Trump Account become multi-row inputs (label + amount per child), persisted as JSON for prefill, like 401k/Investments.
- Saving the form on a date that already has a snapshot updates that snapshot (lets the user add values to the latest snapshot).

## Non-goals
- No first-class "child" entity; rows are free-text labels.
- No per-child breakdown in history/charts — only totals.

## Approaches
1. **JSON sub-field columns + reuse `MultiAccountRows` (picked).** Matches existing 401k/Investments pattern; minimal code.
2. Separate `children` table + per-child balance table. Normalized but far more code for no current benefit.
3. Fixed per-child columns. Breaks when a child is added.

## Decisions
- Columns: `trump_account REAL NOT NULL DEFAULT 0`, `plan_529_accounts_json TEXT`, `trump_accounts_json TEXT`; added via additive migration in `src/lib/db/index.ts`.
- First-time prefill: 529 seeds one row with the existing total; Trump seeds one empty row.
- POST upserts by `snapshotDate` (updates first existing row for that date).
- CSV column name: `Trump Account` (import matches "trump").
