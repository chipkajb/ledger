# Trump Account + Per-Child Entry Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add Trump Account asset and per-child 529/Trump rows on the snapshot form.
**Architecture:** Additive SQLite columns; JSON sub-field breakdowns; reuse `MultiAccountRows`.
**Tech Stack:** Next.js, Drizzle, better-sqlite3.
**Spec:** `docs/superpowers/specs/2026-12-27-trump-account-per-child-design.md`

## Global Constraints
- Field key `trumpAccount`, column `trump_account`, label "Trump Account".
- No new dependencies.

## Review Focus
- Old DB without new columns boots and reads trumpAccount = 0.
- Snapshot without `plan529AccountsJson` prefills one 529 row with existing total.
- POST on an existing date updates, does not duplicate; totals include trumpAccount.
- PATCH from history inline edit includes trumpAccount in totals.
- CSV import without a Trump column yields 0.

---

### Task 1: Data layer
**Files:** `src/lib/db/schema.ts`, `src/lib/db/index.ts`, `src/lib/db/migrate.ts`, `scripts/seed.ts`, `scripts/seed-runner.js`, `src/app/api/net-worth/snapshots/route.ts`
- [ ] Add 3 columns to schema + additive ALTERs + CREATE TABLE statements.
- [ ] `computeTotals` adds `trumpAccount`; POST upserts by `snapshotDate`.
- [ ] Verify: `pnpm exec tsc --noEmit`; curl POST twice same date → one row, totals correct.

### Task 2: Snapshot form
**Files:** `src/app/app/net-worth/snapshot/page.tsx`
- [ ] `CalcState` gains `plan529Accounts`, `trumpAccounts: AccountRow[]`; generic row update/add/remove helpers keyed by list name.
- [ ] Render both with `MultiAccountRows`; include in totals and POST body (+ JSON).

### Task 3: History, export/import, data page, analysis
**Files:** history page, export/import routes, `src/app/app/data/page.tsx`, `public/templates/net-worth-template.csv`, `scripts/finance_analysis.py`
- [ ] Add `trumpAccount` everywhere the other asset keys are listed.
- [ ] Verify: `pnpm build` passes; UI check in dev server.
