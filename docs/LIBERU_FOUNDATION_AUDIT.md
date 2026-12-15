# Liberu Foundation Audit

Read-only audit of the Liberu Accounting ERP fork, done before any Indian ERP
feature work (master requirements §1A.2, §1A.6, §32).

| Item | Value |
|---|---|
| Audited repository | `p05-coder/project-accounting-erp-laravel-filament` (fork) |
| Upstream | `liberusoftware/project-accounting-erp-laravel-filament` |
| Branch | `main` |
| Commit | `0590913215c7a6df19639cef8bb987c25538b407` (2026-12-14, "chore: record published package releases") |
| Fork vs upstream | Identical: upstream `main` pointed at the same commit on 2026-12-15 |
| Audit date | 2026-12-15 |
| Method | Source reading, grep, manifest/lock parsing, `composer validate`, `composer audit`. The application was **not** installed or booted (see §5). |

Nothing in `app/`, `modules/`, `themes/`, `config/`, `database/` or `tests/`
was changed by this audit. Only files under `docs/` were added.

---

## 1. Actual stack (from `composer.json` / `composer.lock` / `package.json`)

| Component | Declared | Locked / found |
|---|---|---|
| PHP | `^8.5` | lock `platform: php ^8.5`, `platform-overrides: php 8.5` (PHP 8.5 is mandatory) |
| Laravel | `^13` | `laravel/framework` **v13.46.0** |
| Filament | `^5` | `filament/filament` **v5.12.6** |
| Livewire | `^4` | `livewire/livewire` **v4.4.12** |
| Jetstream / Fortify | | `laravel/jetstream` v5.5.3 (teams, profiles), Fortify v1 |
| Roles & permissions | | `spatie/laravel-permission` **8.6.1** (team-scoped), Filament Shield |
| Tests | | `pestphp/pest` v5.4.0, `phpunit/phpunit` 13.4.7 |
| Composer packages | 510 `require`, 16 `require-dev` | 693 runtime + 60 dev packages in the lock |
| Node / front end | no `engines` pin; README says "latest stable" | Vite ^8.3.5, Tailwind ^4.3.3, laravel-vite-plugin ^3.2, Preline ^5 |
| Database | "any Laravel-supported SQL database" | `.env.example` defaults to **SQLite**; tests use SQLite in-memory (`phpunit.xml`). MySQL/PostgreSQL configurable in `config/database.php`. |
| Runtime extras | | Octane + RoadRunner, Horizon (Redis), Reverb (installed, not wired), Telescope, Pulse |

Stale documentation to note: `CLAUDE.md` says "40 modules / 4 themes" and that
spatie/laravel-permission v8 is blocked. The checkout actually has **469 module
directories, 5 themes**, and permission **8.6.1** is locked. `CLAUDE.md` was
inherited from the Liberu boilerplate and should not be trusted on counts.

## 2. Architecture

- **Composition host.** `app/` is tiny. `app/Models/User.php`, which `CLAUDE.md`
  lists, is not there (the ERP `User` model is in `modules/accounting-erp/src/Models/`).
  `app/` holds panel providers (`AdminPanelProvider`, `AppPanelProvider`,
  `CustomerPanelProvider`, `VendorPanelProvider`), `Filament/ModulePlugins.php`,
  `Support/ThemeColors.php`, a handler, kernel and route provider.
- **Everything else is a Composer package** of type `liberu-module` installed into
  tracked `modules/<name>` (or `liberu-theme` into `themes/<name>`).
  `composer.lock` pins each release. The repository's rule: do not edit
  `modules/*` in the host; change the package repository, release it, then
  `composer update` (`CLAUDE.md`, "Where a package is edited").
- **Enablement** comes from each package's `module.json` (`default_enabled`),
  resolved by `ModuleManagerServiceProvider` / `ModuleRegistry`. `config/modules.php`
  only holds `MODULES_ENABLED` / `MODULES_DISABLED` env overrides. Of 469
  modules, all but 3 (`analytics-google`, `analytics-meta`,
  `localization-mymemory`) are enabled by default.
- **Presentation split.** Each capability `X` has `X` (domain), `X-api`,
  `X-filament` and `X-livewire` packages. Domain packages must not depend on
  Filament (architecture tests).
- **Panels.** `/admin` is tenant-scoped to `Team`; `/app` is not tenant-scoped.
  Customer and vendor portal panels also exist.
- **Tenancy.** Jetstream teams are the tenant. Spatie roles carry `team_id`.

### 2.1 Two accounting layers exist side by side

This is the most important architectural fact for planning.

| Layer | Packages | What it is |
|---|---|---|
| **ERP product layer** | `accounting-erp` (238 PHP files, ~19.9k lines, 139 migration files, 10 test files ~7.5k lines), `accounting-erp-filament` (36 Filament resources), `accounting-erp-http` | The real, integrated application: accounts, journal entries, invoices, bills, payments, credit memos, purchase orders, inventory items, payroll, bank feeds, HMRC, approvals, documents. Posting services live here. |
| **Capability layer** | ~115 `accounting-*` domain packages, each with `-api`, `-filament`, `-livewire` | Provider-neutral "capability" packages. Most are **thin**: typically 4–33 source files, 65–970 lines, **one migration and one coverage test**. Examples: `accounting-general-ledger` (21 files, 555 lines), `accounting-sales-tax-and-gst` (9 files, 177 lines, one generic table), `accounting-e-invoicing` (14 files, 317 lines). |

Both layers have their own ledger:
- ERP: `journal_entries` / `journal_entry_lines`, `accounts.balance` running column,
  `is_posted` flag (`modules/accounting-erp/src/Models/JournalEntry.php`).
- Capability: `accounting-general-ledger` journals with a `JournalStatus` enum,
  `Book` and `legal_entity_id` (`modules/accounting-general-ledger/src/Actions/*.php`).

`README.md` itself says "The ERP product schema remains separate from the newer
provider-neutral accounting capability schemas." The Indian ERP must pick **one**
ledger of record. See `ERP_CUSTOMIZATION_ROADMAP.md` §2.

## 3. Feature inventory (what is really there)

Per-module source/test counts were generated from the checkout; the full table
is in `LIBERU_REUSE_GAP_MATRIX.md` (Appendix A).

### Implemented with real logic (ERP layer)
- Chart of accounts with account numbers, types and `normal_balance`; 18-account
  generic default chart (`TenantProvisioningService::CHART`).
- Journal entries with balance check (`bccomp` to 2 decimals), posting inside a
  DB transaction, period lock via `teams.books_locked_before`.
- Invoice posting (`InvoicePostingService`) and payment posting
  (`PaymentPostingService`): idempotent (`lockForUpdate`, `journal_entry_id`
  check), transactional.
- Approvals: `Approvable` concern, `ApprovalRule` / `ApprovalStep` /
  `ApprovalRequest`, escalation job.
- Inventory valuation: FIFO, LIFO, weighted average (`InventoryValuationService`),
  cost layers, bill of materials.
- Banking: bank connections (Plaid, Revolut, Wise), statement import,
  reconciliation rules, FX revaluation, exchange rates.
- Revenue recognition schedules, subscriptions, recurring transactions, budgets,
  forecasts, consolidation.
- UK statutory: HMRC MTD VAT, Corporation Tax, RTI PAYE, UK PAYE/NI/student-loan
  payroll calculator (`PayrollTaxService`, `config/payroll.php`, `config/hmrc.php`).
- Platform: audit/activity log module, documents with versions, 2FA (enforced for
  privileged users by default, `config/accounting.php`), passkeys, OAuth, API v1,
  search, settings, themes, notifications, backups.

### Present only as thin capability shells
Sales tax/GST, withholding tax, e-invoicing, regional packs, tax returns, periods,
branches, payroll journals/liabilities/payments, inventory accounting, product
and service items, opening balances, multi-entity. Each holds a small model and
create/activate/close actions with a coverage test, not a working workflow.

### Not present at all (grep for GSTIN, HSN, CGST, SGST, IGST, UTGST, INR, India, TDS, e-way bill, Udyam returned **zero** hits)
Any Indian logic; barcode; POS; warehouses/godowns; batch/serial/expiry;
unit-of-measure conversion; Hindi/Gujarati locales; Indian number format.

## 4. Data integrity and security observations

| # | Observation | Evidence | Risk |
|---|---|---|---|
| R1 | **Tax is not posted.** Invoice posting debits AR and credits revenue for `total_amount` only; per-line tax to "Sales Tax Payable" is a "later slice". | `modules/accounting-erp/src/Services/InvoicePostingService.php` header comment | High: any GST invoice would post wrong ledgers. |
| R2 | **Un-posting mutates the original entry** instead of creating a reversing entry; the entry flips back to `is_posted=false`. | `JournalEntry::reverse()`, `PostingReversalService` ("mutate-unpost, not an audit-trail reversing entry") | High: conflicts with spec §5/§27 (controlled reversal, audit history). |
| R3 | **Running `accounts.balance` column** updated on post/reverse, alongside line-level sums. Two sources of truth can drift. | `JournalEntry::post()` | Medium |
| R4 | **ERP models have no tenant global scope.** ERP `IsTenantModel` only adds a `team()` relation; isolation relies on Filament's tenant scoping and hand-written `where('team_id')`. The tenancy package's own `IsTenantModel` does add a global scope, but it **fails open** when no tenant context is set. | `modules/accounting-erp/src/Traits/IsTenantModel.php`, `modules/tenancy/src/Concerns/IsTenantModel.php` | High: spec §1A.5 requires isolation at query, service, policy and API layers. |
| R5 | **Float arithmetic for money** in places: capability GL sums debits/credits as `float` with a 0.005 tolerance; `TaxRate.rate` cast to `float`; inventory average cost in floats. Database columns are mostly `decimal` (497 decimal columns, no float/double columns found). | `accounting-general-ledger/src/Actions/CreateJournal.php`, `accounting-erp/src/Models/TaxRate.php`, `InventoryValuationService.php` | Medium: rounding errors in GST and paise. |
| R6 | **Journal numbering** `JE-<calendar year>-nnnnnn` reads the last number without a lock: race under concurrency, and calendar year, not April–March financial year. | `JournalEntry::generateEntryNumber()` | Medium: GST rules require unique, consecutive invoice series per financial year (CA review). |
| R7 | **LIFO is offered.** Indian accounting standards (AS 2 / Ind AS 2) do not permit LIFO. | `InventoryValuationService` | Medium: must be disabled for Indian companies (CA review). |
| R8 | **UK statutory flows enabled by default** (HMRC VAT/CT/PAYE, UK payroll, VAT module, GBP premium billing). | `config/hmrc.php`, `config/payroll.php`, `config/premium.php` (`currency => gbp`), `accounting-vat` | Medium: must be disabled, per spec §1A.4. |
| R9 | **Dependency advisory:** `spiral/roadrunner-http` has a high-severity advisory (GHSA-hfxg-98wf-3h5c, header override). `vonage/nexmo-bridge` is abandoned. | `composer audit --locked` on 2026-12-15 | Medium: only matters if Octane/RoadRunner is used in production. |
| R10 | **Coverage-driven tests.** CI demands 100% line coverage of `app/` and many tests are named `*CoverageTest`. Line coverage does not prove accounting correctness. | `.github/workflows/tests.yml`, `tests/Feature/*CoverageTest.php`, `modules/*/tests/Feature/ModuleCoverageTest.php` | Medium: Indian features need behaviour tests (balancing, GST splits, isolation). |
| R11 | **Fork CI workflows that publish.** `sync-packages.yml`, `publish-packagist.yml`, `docker.yml` (push), `release.yml`, `deploy-production.yml` are written for Liberu's own accounts. They need secrets the fork does not have, so they would fail, but they should be disabled in the fork. | `.github/workflows/` | Low (operational) |
| R12 | **Default timezone UTC, Faker en_US, locales en/es/fr/de.** | `config/app.php` | Low |

## 5. Installation and test results (honest record)

| Step | Command | Result |
|---|---|---|
| Composer metadata | `composer validate --strict` | **Passed** ("./composer.json is valid") |
| Dependency audit | `composer audit --locked --abandoned=report` | **Ran.** 1 high advisory (`spiral/roadrunner-http`), 1 abandoned package (`vonage/nexmo-bridge`). |
| Install PHP deps | `composer install` | **Not run.** The audit sandbox has PHP 8.3.6; the lock requires PHP 8.5. Installing the project's ~750 listed packages also needs the owner's explicit go-ahead. |
| Install JS deps / build | `npm install && npm run build` | **Not run** (same reason). |
| Migrations | `php artisan migrate` | **Not run.** No database of any kind was touched. |
| Tests | `vendor/bin/pest` / `php artisan test` | **Not run.** No test result is claimed. |
| CI evidence | GitHub Actions on the fork | **None.** The fork has 0 workflow runs (Actions are normally off on a new fork). |

**Conclusion:** the claims in `README.md` ("production-ready", working tests) are
**unverified** for this fork. The first verification step is in
`ERP_CUSTOMIZATION_ROADMAP.md` §1 (Phase 0).

How to reproduce on a machine with PHP 8.5 (from `README.md` and
`.github/workflows/tests.yml`):

```bash
composer install --no-interaction --prefer-dist --no-scripts
git restore --source=HEAD --worktree -- modules themes   # CI step: keep tracked package sources
composer dump-autoload --optimize
cp .env.example .env && php artisan key:generate
npm install && npm run build
vendor/bin/pest
```

Required PHP extensions (from CI): mbstring, pdo, pdo_sqlite, bcmath, opcache,
zip, gd, intl, dom, curl.

## 6. Module dependency map (accounting core, simplified)

```text
foundation:  module-manager → tenancy, organizations-teams, roles-permissions,
             users-roles, identity-core, settings, audit, search, observability
                                   │
ERP product: accounting-erp  ──────┴──► accounting-erp-filament, accounting-erp-http
                │ (own ledger, invoices, bills, payments, inventory, payroll, HMRC)
                │
capability:  accounting-core → accounting-chart-of-accounts → accounting-general-ledger
             → accounting-periods, accounting-sales-invoicing, accounting-supplier-bills,
               accounting-tax-core → accounting-sales-tax-and-gst / accounting-vat /
               accounting-withholding-tax, accounting-inventory-accounting, ...
```

The capability graph is declared in each `module.json` (`requires.packages`) and
validated at boot. A full machine-generated graph should be produced once the
app boots (`php artisan module:status`).
