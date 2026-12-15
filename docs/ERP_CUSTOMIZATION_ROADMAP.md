# ERP Customization Roadmap

How the Indian ERP is built on top of the Liberu fork: package ownership,
migrations, phases, rollback and release (master requirements §1A.5, §1A.6,
§31). Read with `LIBERU_FOUNDATION_AUDIT.md` and `INDIA_LOCALIZATION_DESIGN.md`.

## 1. Phase 0: prove the foundation runs (before any feature code)

The audit could not install or test the app (PHP 8.5 needed). Phase 0 closes that.

1. **Turn off publishing workflows in the fork** (one small PR): disable or
   delete `sync-packages.yml`, `publish-packagist.yml`, `release.yml`,
   `deploy-production.yml`, and the push step of `docker.yml`. They target
   Liberu's own accounts. Keep `tests.yml` and `install.yml`.
2. **Enable GitHub Actions on the fork** (owner action in the fork's Actions tab),
   so `tests.yml` runs on PHP 8.5 for every pull request. This gives a real,
   shared test result.
3. **Local install on the developer laptop** (PHP 8.5, Composer 2, Node LTS;
   Windows users via WSL2 as the README says), following
   `LIBERU_FOUNDATION_AUDIT.md` §5. Record: install output, `vendor/bin/pest`
   summary (passed / failed / skipped), and whether `/admin` loads after
   `php artisan migrate --seed` on a **throwaway SQLite** database.
4. Update `LIBERU_FOUNDATION_AUDIT.md` §5 with the real results.
5. Patch the RoadRunner advisory (`spiral/roadrunner-http`) or confirm Octane is
   not used.

Exit criteria: CI green (or each failure listed and explained), app boots locally,
baseline tag `baseline-liberu-0590913` created.

## 2. The ledger decision (blocks Phase 1)

Two ledgers exist (audit §2.1). Recommendation: **build Indian vouchers on the
ERP layer (`accounting-erp`)**, because it is the one with real invoices, bills,
payments, posting services, approvals, inventory and 36 Filament screens. The
capability `accounting-general-ledger` is small and not connected to those
documents.

Fix these in the ERP ledger first, as Phase 1 prerequisites:

| Fix | Audit ref | Approach |
|---|---|---|
| Reversal creates a new reversing entry; original stays posted; both linked | R2 | New `reversal_of_id` column, new reversal action; keep old un-post only for drafts |
| Tax lines posted to tax ledgers | R1 | Posting service accepts tax lines from `india-gst` |
| Fail-closed tenant scope on ERP models | R4 | Global scope + tests that cross-company reads return nothing |
| Balances derived from lines (or reconciled nightly to lines) | R3 | Report query from lines; reconciliation check |
| Exact money maths | R5 | bcmath in posting/tax paths |
| Concurrency-safe, FY-based voucher series | R6 | Sequence table with row lock |

Get the owner's approval on this decision before Phase 1 code (spec §1A.1:
document blockers and obtain approval).

## 3. Package ownership and where code goes

- `modules/` and `themes/` are Composer output. **Do not edit them in place.**
  A change there is lost on the next `composer update`.
- **New Indian packages** (`india-localisation`, `india-gst`,
  `india-compliance-reports`, `india-tax`, `india-payroll`, `barcode-inventory`)
  start as Composer **path repositories** inside the fork, for example
  `packages/india-gst`, with `"type": "liberu-module"`, their own `module.json`,
  `composer.json`, tests and `LICENSE.md`. This is the simplest set-up for one
  developer; they can move to separate GitHub repositories later.
- **Fixes to Liberu packages** (the ERP ledger fixes in §2): first choice is a
  pull request to the Liberu package repository. While waiting, extend rather
  than patch: bind replacement services from an Indian package through the
  Laravel container. Only if that is impossible, fork the package repository and
  point `composer.json` at the fork. Record each case in this file.
- Indian domain packages must not depend on Filament; screens go in
  `india-*-filament` packages (architecture tests enforce this).

## 4. Migration rules

- Additive migrations only in Phases 1–5 (new tables, new nullable columns).
  No renaming or dropping Liberu columns or polymorphic identifiers.
- Every migration has a working `down()`; tested with `migrate` then
  `migrate:rollback` in CI on SQLite and on the chosen production database.
- Seed data (states, HSN, GST rates, TDS sections) ships as versioned data files
  with source references, loaded by idempotent seeders.
- Never run migrations against real company data without a backup taken the same
  day (`config/backup.php`).

## 5. Phases

| Phase | Scope (spec §31) | Depends on | Exit tests |
|---|---|---|---|
| 0 | Prove foundation runs; disable publishing workflows | — | CI result recorded |
| 1 | Company profile (GSTIN/PAN…), FY, Indian CoA, voucher types and series, ledger fixes (§2), sales/purchase/receipt/payment/expense vouchers, core reports (TB, P&L, BS, day book, cash/bank book), ₹ formatting | Ledger decision | Every voucher balances; reversal keeps history; cross-company isolation; FY numbering under concurrency |
| 2 | `india-gst` engine and ledgers, GST invoice layout, registers, GSTR-1/3B data, 2B reconciliation; `india-tax` TDS/TCS | Phase 1; CA review of CA-1…CA-8 | GST split tests per scenario table reviewed by CA |
| 3 | Products with HSN/MRP/units, godowns, batches/serials, barcode and labels | Phase 1–2 | Spec §9.7 test list |
| 4 | POS, price lists, schemes, dispatch, transporters | Phase 3 | POS posts stock, tax and ledger exactly once |
| 5 | HR and `india-payroll` | Phase 1; CA-9 | Payroll calculations per state fixtures |
| 6 | CRM, fixed assets India rules, budgets, AI assistant (advisory only) | Earlier phases | |
| 7 | Security review, reconciliation checks, performance, backups, deployment | All | Spec §29 full list |

Each phase is a series of small pull requests into the fork's `main`, each with
tests, and ends with a phase report (done, tests run, failures, limits, pending).

## 6. Dividing the work: Claude leads, other tools assist

Claude cannot open or drive Antigravity, Gemini, Arena or Freebuff. The owner
carries **work orders** between them. The **GitHub fork is the shared workspace**:
every result comes back as a pull request, a file under `docs/research/`, or a
pasted test log, so Claude can review it.

### How a work order flows

1. Claude writes the work order (goal, inputs, exact output wanted, where to save it).
2. The owner pastes it into the named tool.
3. The tool's output goes back into the repository (PR or `docs/research/<topic>.md`)
   or is pasted to Claude.
4. Claude reviews, accepts or asks for changes, and updates the plan.

### Who does what

| Tool | Best at | Not for |
|---|---|---|
| **Claude** (lead) | Architecture, the plan, writing and reviewing code via pull requests, test design, accounting logic, keeping docs current | Running anything on the owner's laptop |
| **Antigravity** (Google's agentic IDE, on the laptop) | Installing and running the app locally, running tests, building and clicking through screens, showing what a page looks like, fixing local setup errors | Deciding architecture or statutory rules |
| **Gemini** | Researching current official GST, TDS, PF, ESI, PT rules with notification numbers, dates and source links; second opinion on a design | Writing final code without review |
| **Arena** | Asking the same hard question to several AI models side by side, to spot disagreement on statutory interpretation | Coding (it is a comparison site, not a coding tool) |
| **Freebuff** | *Placeholder: role to be decided once the owner says what it is used for* | — |

Final say on statutory questions belongs to a Chartered Accountant, not to any AI tool.

### Phase 0 / Phase 1 work orders

**WO-1 · Antigravity · Local install and test run (Phase 0)**
> On my laptop, set up PHP 8.5, Composer 2 and Node LTS (use WSL2 on Windows).
> Clone `p05-coder/project-accounting-erp-laravel-filament`, then run the steps in
> `docs/LIBERU_FOUNDATION_AUDIT.md` §5 on a throwaway SQLite database. Do not
> change any file under `app/`, `modules/` or `themes/`. Save the full output of
> `composer install`, `npm run build` and `vendor/bin/pest` (the summary lines with
> passed/failed counts, plus every failure message) to
> `docs/research/phase0-local-run.md`, and add three screenshots: login page,
> `/admin` dashboard, and the Chart of Accounts screen.

**WO-2 · Antigravity · Screen tour (Phase 0)**
> With the app running and seeded, open every item in the `/admin` menu. For each
> screen write one line: name, what it shows, whether it loads or errors. Save as
> `docs/research/phase0-screen-tour.md`.

**WO-3 · Gemini · GST rule tables (Phase 1 prep)**
> From official sources only (CBIC, GST Council, GSTN), list for India as of today:
> the GST state and UT codes; which UTs use UTGST; current GST rate slabs and cess
> types with the notification number and effective date of each; the rules for
> tax invoice numbering (length, uniqueness per financial year); current
> e-invoicing and e-way bill thresholds. Give a source link and date for every row
> and mark anything uncertain. Output a Markdown table for
> `docs/research/gst-rules.md`.

**WO-4 · Gemini · TDS/TCS and payroll statutory tables (Phase 1 prep)**
> From official sources (Income Tax Department, EPFO, ESIC, state PT/LWF
> notifications), list the TDS/TCS sections a small Indian trading or service
> business commonly needs, PF and ESI rates and wage ceilings, and PT and LWF rules for
> Gujarat (and any other state the first users are in), each with source link, notification number and
> effective date. Note whether the new Income-tax Act and the labour codes change
> section numbers or wage definitions. Output for `docs/research/tds-payroll-rules.md`.

**WO-5 · Arena · Cross-check place of supply**
> Ask: "Under Indian GST, for each of these 10 cases, is the tax CGST+SGST or IGST,
> and why?" (Claude supplies the 10 cases). Compare at least three models' answers
> and copy the table of agreements and disagreements into
> `docs/research/place-of-supply-crosscheck.md`. Disagreements go to the CA.

**WO-6 · Claude · Phase 0 workflow PR and ledger decision PR** (no owner action
beyond review): disable the publishing workflows; write the ledger decision
record `docs/adr/0002-indian-ledger-of-record.md`.

**WO-7 · Freebuff** — to be written once its role is known.

## 7. Rollback and release plan

- **Branches:** one branch per pull request; `main` only receives reviewed,
  CI-green merges.
- **Tags:** `baseline-liberu-0590913` before any change; then
  `india-phase-<n>-<yyyymmdd>` at the end of each phase.
- **Rollback of code:** revert the merge commit or redeploy the previous tag.
- **Rollback of schema:** `php artisan migrate:rollback --step=<n>` (all
  migrations reversible, §4); restore the same-day backup if data changed.
- **Feature switches:** Indian modules can be turned off with `MODULES_DISABLED`;
  risky features also behind the `feature-flags` module.
- **Upstream updates:** pull Liberu releases on a separate branch with
  `composer update`, run the full suite, and merge only when green.
- **Release:** a tagged release is deployed only after phase exit tests pass and,
  for statutory phases, the CA review items for that phase are signed off.
