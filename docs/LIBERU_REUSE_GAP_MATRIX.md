# Liberu Reuse / Gap Matrix

Every section of the Indian ERP master requirements mapped to what exists in
the Liberu fork at commit `0590913` (see `LIBERU_FOUNDATION_AUDIT.md`).

**Decision key** (spec §1A.2 step 7)

| Code | Meaning |
|---|---|
| **REUSE** | Reuse as-is after tests pass |
| **MODIFY** | Reuse after modification |
| **NEW-IN** | Build a new Indian-specific module |
| **NOT** | Not suitable / disable for India |

**Test status** is "Not run" for every row: the app was not installed in this
audit (PHP 8.5 required, see audit §5). "Has tests" means test files exist, not
that they pass.

| Spec § | Requirement | Existing implementation (source paths) | Has tests | Gap | Decision |
|---|---|---|---|---|---|
| 1A | Foundation | Whole repository | Host: 453 test files; per package: mostly 1 coverage test | Unverified install; two parallel ledgers | MODIFY |
| 2 | Business types, per-company module enablement | Module enablement is app-wide via `module.json` + env (`config/modules.php`) | Architecture tests | No per-company business-type switch | NEW-IN (`india-localisation` company profile) |
| 3 | Multi-company, switching | Jetstream teams = tenant; `accounting-erp/src/Models/Company.php`; `accounting-multi-entity` (thin) | Yes (team, tenancy tests) | Company ≠ team semantics need deciding | MODIFY |
| 3 | GSTIN, PAN, TAN, CIN, Udyam | None (zero grep hits) | — | All missing, with validation | NEW-IN |
| 3 | Financial year April–March, open/close periods | `teams.books_locked_before`; `accounting-periods` (open/soft/hard close, thin); `accounting-year-end` (thin) | `JournalEntryPeriodCloseTest` | No FY entity; numbering uses calendar year | MODIFY |
| 3 | Opening balances, CSV/Excel import | `accounting-opening-balances` (thin); `AccountCsvService`; `import-export` module | Yes | Indian templates, validation | MODIFY |
| 3 | Branches, multiple GST registrations, godowns | `accounting-branch-and-location-accounting` (5 files, 82 lines) | 1 coverage test | No GST registration per branch, no godowns | NEW-IN + MODIFY |
| 3 | Backup / restore / export | `config/backup.php` (spatie backup), `BackupScheduleTest` | Yes | Per-company restore not present | MODIFY |
| 4 | Dashboard from real transactions | `accounting-dashboards`, `accounting-business-insights`, `accounting-kpi-and-goals` (thin); `FinancialStatementService` | Coverage tests | Indian date ranges (FY), ₹ format, inventory/HR tiles | MODIFY |
| 5 | Double-entry engine, CoA | ERP `JournalEntry`, `JournalEntryLine`, `Account`; capability `accounting-general-ledger`, `accounting-chart-of-accounts` | `DoubleEntryAccountingTest`, `DoubleEntryValidatorTest`, `JournalEntryTest` | Two ledgers; float sums in capability GL; running balance column | MODIFY (pick one ledger) |
| 5 | Indian voucher types (Sales, Purchase, Receipt, Payment, Contra, Journal, DN, CN, Stock Journal, Payroll Journal…) | `entry_type` string; GL `JournalType` enum (general, accrual, allocation, correction, prepayment) | Some | No Contra/Receipt/Payment voucher model; no voucher series config | NEW-IN (voucher layer over ledger) |
| 5 | Draft → submitted → approved → posted → cancelled | `Approvable`, `approval_status`, `is_posted`; `accounting-journal-approvals` | `tests/Feature/Approval/*` | No "cancelled" state; reversal mutates original | MODIFY |
| 5 | Reversal with full audit history | `PostingReversalService`, `JournalEntry::reverse()` = un-post | `tests/Feature/PostingReversal/*` | Must create reversing entry instead | MODIFY (high priority) |
| 5 | Duplicate-submission protection, idempotency | `lockForUpdate` + `journal_entry_id` check in posting services | `tests/Feature/InvoicePosting/*` | Request-level idempotency keys | MODIFY |
| 5 | Bill-wise references and allocations | AR/AP open items (`accounting-accounts-receivable/-payable`, `ApplyReceipt`, `ApplyPayment`) | Coverage tests | Bill-wise (Tally-style) allocation on receipts/payments | MODIFY |
| 6 | GST tax invoice, retail invoice, proforma, quotations, sales orders, delivery challans | `Invoice`, `Estimate`, `SalesOrder`, `SalesReceipt`; `accounting-estimates-and-quotes`, `accounting-sales-orders`, `accounting-sales-invoicing` | Yes | GST invoice fields (GSTIN, place of supply, HSN, tax split), delivery challan, Indian PDF layouts | MODIFY + NEW-IN |
| 6 | Price lists (retail/wholesale/dealer), split payments, PDF, WhatsApp | dompdf available; `accounting-customer-payments` | Some | Price lists, split payments, WhatsApp | NEW-IN |
| 7 | Purchases, PO, GRN, debit notes, landed cost | `Bill`, `PurchaseOrder`, `PurchaseRequest`, `VendorCredit`; `accounting-goods-and-service-receipts`, `accounting-three-way-matching`, `accounting-supplier-bills` | Yes | Input GST eligibility, ITC tracking, landed cost allocation to stock | MODIFY |
| 8 | Product catalogue with HSN/SAC, MRP, multiple prices, UOM | `InventoryItem`; `accounting-product-and-service-items` (7 files, 125 lines) | Some | HSN/SAC, MRP, alternate units, categories/brands | NEW-IN + MODIFY |
| 8 | Inventory ops, godown transfers, batch/serial/expiry | `InventoryTransaction`, `InventoryCostLayer`, `InventoryMovementService` | `InventoryMovementTest`, `InventoryValuationTest` | No warehouses, batches, serials, expiry, physical verification | NEW-IN |
| 8 | FIFO / weighted average valuation | `InventoryValuationService` (FIFO, LIFO, average) | Yes | Disable LIFO for India (CA review) | MODIFY |
| 9 | Barcode management, labels, scanning | None | — | Entire §9 | NEW-IN (`barcode-inventory`) |
| 10 | Customers / suppliers with GSTIN, PAN, ledgers, ageing | `Customer`, `Supplier`, `Vendor`; `AgingReportService` | Yes | GSTIN/PAN, state code, Indian address/PIN | MODIFY |
| 11 | GST engine (CGST/SGST/IGST/UTGST, cess, RCM, composition, ITC, place of supply, SEZ, export) | `TaxRate` (name, rate, compound); `accounting-tax-core`; `accounting-sales-tax-and-gst` (one generic table) | `TaxRateCalculationTest`, coverage tests | Everything Indian | NEW-IN (`india-gst`) |
| 11 | GSTR-1/1A/2B/3B/9, HSN summary, registers | `accounting-tax-returns` (thin), HMRC VAT return (UK) | Coverage | All Indian returns and exports | NEW-IN (`india-compliance-reports`) |
| 11 | E-invoicing (IRN/QR), e-way bill | `accounting-e-invoicing` (generic document store) | Coverage | IRP/NIC schema, IRN, signed QR, e-way bill | NEW-IN (later, needs GSP/ASP decision) |
| 12 | TDS/TCS, PT, LWF, PF, ESI, challans, due-date calendar | `accounting-withholding-tax` (generic rules/certificates, thin) | Coverage | All Indian rules | NEW-IN (`india-tax`) |
| 13 | Employee and HR (attendance, leave, shifts) | `Employee`, `TimeEntry`; `accounting-time-tracking` | Some | Attendance, leave, holidays, documents | NEW-IN (`india-payroll` / HR) |
| 14 | Payroll with PF/ESI/PT/TDS, payslips, Form 16 | `Payroll`, `PayslipService`; `PayrollTaxService` is **UK PAYE/NI** | `PayrollTaxServiceTest`, `PayslipServiceTest` | UK logic must be replaced | NOT (UK calc) + NEW-IN |
| 15 | Bank/cash, cheques, reconciliation, statement import, UPI/NEFT/RTGS/IMPS | `BankConnection`, `BankStatement`, `ReconciliationService`, `accounting-bank-*` | `BankStatementReconciliationTest` etc. | Cheque register, Indian payment modes, Indian bank CSV formats; Plaid/Revolut/Wise not relevant in India | MODIFY |
| 16 | Expenses with GST input and TDS applicability | `Expense`, `accounting-employee-expenses`, `accounting-reimbursements` | Yes | GST/TDS flags | MODIFY |
| 17 | Trial balance, BS, P&L, trading account, day book, cash/bank book, registers | `FinancialStatementService`, `GeneralLedgerService`, `accounting-financial-statements` | `tests/Feature/Services/*` | Schedule III format, trading account, day book, cash/bank book | MODIFY |
| 18 | Service business (SAC, contracts, hourly billing) | `Project`, `TimeEntry`, `accounting-project-billing`, `accounting-projects-and-jobs` | Yes | SAC codes | MODIFY |
| 19 | Retail POS | None | — | Entire §19 | NEW-IN |
| 20 | Wholesale/distribution (routes, transporters, LR/GR) | None | — | Entire §20 | NEW-IN (Phase 4) |
| 21 | Fixed assets, depreciation (book vs tax) | `Asset`, `DepreciationCalculation`, `accounting-fixed-assets`, `accounting-depreciation` | `AssetDepreciationTest` | Companies Act Schedule II rates and Income-tax block of assets (CA review) | MODIFY |
| 22 | CRM | Not in this repo (separate Liberu CRM project) | — | Leads, follow-ups, tickets | NEW-IN (Phase 6) |
| 23 | Roles, permissions, 2FA, audit log | Spatie team roles, Shield, `two-factor-authentication`, `audit`, `AuditLog` | `TeamScopedPermissionTest`, `TwoFactorEnrollmentTest`, `ActivityLoggingTest` | Indian role set (Cashier, Auditor…), post/cancel/export permissions | MODIFY |
| 23 | Company/branch isolation at query level | Filament tenancy; ERP models without global scope | `AdminPanelTenancyTest`, `TaxRateTeamScopingTest`, `ProviderImportTenantIsolationTest` | Global scope, fail-closed | MODIFY (high priority) |
| 24 | Notifications (payment, low stock, GST due dates) | `notifications` module, `PaymentReminderNotification`, `SendPaymentReminders` | Yes | GST/TDS due-date reminders, SMS/WhatsApp | MODIFY |
| 25 | Documents, PDF, import/export | `Document`, `DocumentVersion`, dompdf, `import-export` | Yes | Indian layouts | MODIFY |
| 26 | Optional AI assistant (advisory only) | `accounting-copilot`, `accounting-anomaly-detection`, `accounting-coding-suggestions` (thin) | Coverage | Keep advisory-only | MODIFY (Phase 6) |
| 27 | Atomic, idempotent posting, reconciliation to sources | Partial (R1–R6 in audit) | Partial | See audit §4 | MODIFY |
| 28 | Hindi, Gujarati, ₹ and Indian number format | Locales en/es/fr/de (`config/app.php`) | `LocaleMiddlewareRegistrationTest` | hi, gu, `en_IN` lakh/crore formatting | NEW-IN (`india-localisation`) |
| 29 | Test suites listed in spec | Many coverage tests | Not run | Behaviour tests for India | NEW-IN |
| 30 | Delivery docs | Several architecture docs in `docs/` | — | All user manuals | NEW |
| — | UK HMRC VAT/CT/PAYE, VAT module, GBP billing | `Hmrc*Service`, `Hmrc*` models, `HmrcVatReturnResource`, `accounting-vat`, `config/hmrc.php`, `config/premium.php` | Yes | Not applicable to India | NOT (disable) |
| — | Plaid, Revolut, Wise, QuickBooks/Xero/Sage migrations | `accounting-plaid`, `-revolut`, `-wise`, `*-migration` | Yes | Not core for India (Tally import would be more useful) | NOT for Phase 1 (disable) |

---

## Appendix A: domain module size (source files / lines / migrations / test files)

Generated from the checkout. `-api`, `-filament`, `-livewire` adapters omitted.
Sizes help separate real implementations from thin shells.

| Module | Version | Src files | Src lines | Migrations | Test files |
|---|---|---|---|---|---|
| `accounting-account-reconciliations` | 1.0.1 | 10 | 209 | 1 | 1 |
| `accounting-accountant-workspace` | 1.0.2 | 5 | 83 | 1 | 1 |
| `accounting-accounts-payable` | 1.1.0 | 26 | 601 | 1 | 1 |
| `accounting-accounts-receivable` | 1.1.0 | 29 | 690 | 1 | 1 |
| `accounting-anomaly-detection` | 1.0.2 | 6 | 105 | 1 | 1 |
| `accounting-asset-events` | 1.0.2 | 4 | 76 | 1 | 1 |
| `accounting-audit-support` | 1.0.2 | 6 | 104 | 1 | 1 |
| `accounting-automation-pack` | 1.0.2 | 4 | 65 | 1 | 1 |
| `accounting-bank-accounts` | 1.1.0 | 11 | 220 | 1 | 1 |
| `accounting-bank-feeds` | 1.1.0 | 18 | 397 | 1 | 1 |
| `accounting-bank-reconciliation` | 1.1.0 | 14 | 286 | 1 | 1 |
| `accounting-bank-rules` | 1.1.0 | 9 | 207 | 1 | 1 |
| `accounting-bill-payments` | 1.1.0 | 13 | 288 | 1 | 1 |
| `accounting-branch-and-location-accounting` | 1.1.0 | 5 | 82 | 1 | 1 |
| `accounting-budgets` | 1.0.2 | 11 | 231 | 1 | 1 |
| `accounting-business-insights` | 1.0.2 | 4 | 84 | 1 | 1 |
| `accounting-carbon-accounting` | 1.0.2 | 4 | 68 | 1 | 1 |
| `accounting-cash-coding` | 1.0.1 | 7 | 151 | 1 | 1 |
| `accounting-cash-collection-assistant` | 1.2.0 | 9 | 161 | 1 | 1 |
| `accounting-cash-flow-forecasting` | 1.1.1 | 8 | 163 | 1 | 1 |
| `accounting-cash-position` | 1.1.1 | 6 | 112 | 1 | 1 |
| `accounting-chart-of-accounts` | 1.0.1 | 10 | 278 | 1 | 1 |
| `accounting-client-collaboration` | 1.1.1 | 8 | 187 | 1 | 1 |
| `accounting-close-management` | 1.1.1 | 11 | 207 | 1 | 1 |
| `accounting-coding-suggestions` | 1.1.1 | 9 | 167 | 1 | 1 |
| `accounting-collections` | 1.1.1 | 9 | 192 | 1 | 1 |
| `accounting-consolidation` | 1.1.1 | 10 | 191 | 1 | 1 |
| `accounting-construction-tax` | 1.1.1 | 10 | 190 | 1 | 1 |
| `accounting-contractor-compliance` | 1.1.1 | 10 | 182 | 1 | 1 |
| `accounting-contractor-reporting` | 1.0.1 | 9 | 158 | 1 | 1 |
| `accounting-copilot` | 1.0.2 | 5 | 89 | 1 | 1 |
| `accounting-core` | 1.2.0 | 22 | 494 | 2 | 5 |
| `accounting-corporate-cards` | 1.0.1 | 11 | 222 | 1 | 1 |
| `accounting-credit-notes-and-adjustments` | 1.0.1 | 9 | 177 | 1 | 1 |
| `accounting-custom-report-builder` | 1.0.1 | 10 | 187 | 1 | 1 |
| `accounting-customer-payments` | 1.0.1 | 11 | 219 | 1 | 1 |
| `accounting-customer-portal` | 1.0.1 | 9 | 178 | 1 | 1 |
| `accounting-dashboards` | 1.0.1 | 9 | 172 | 1 | 1 |
| `accounting-debt-and-loans` | 1.0.1 | 12 | 255 | 1 | 1 |
| `accounting-deposits-and-clearing` | 1.0.1 | 10 | 205 | 1 | 1 |
| `accounting-depreciation` | 1.0.1 | 12 | 227 | 1 | 1 |
| `accounting-dimensions-and-tracking` | 1.0.1 | 11 | 265 | 1 | 1 |
| `accounting-document-capture` | 1.0.1 | 12 | 263 | 1 | 1 |
| `accounting-e-invoicing` | 1.0.1 | 14 | 317 | 1 | 1 |
| `accounting-employee-expenses` | 1.0.1 | 15 | 337 | 1 | 1 |
| `accounting-erp` | 1.4.0 | 238 | 19873 | 136 | 10 |
| `accounting-erp-http` | 1.1.0 | 5 | 276 | 0 | 1 |
| `accounting-estimates-and-quotes` | 1.0.1 | 15 | 360 | 1 | 1 |
| `accounting-financial-master-data` | 1.0.1 | 18 | 430 | 1 | 1 |
| `accounting-financial-statements` | 1.0.1 | 4 | 238 | 0 | 1 |
| `accounting-fixed-assets` | 1.0.1 | 33 | 974 | 1 | 1 |
| `accounting-forecasts` | 1.0.2 | 20 | 506 | 2 | 1 |
| `accounting-general-ledger` | 1.0.3 | 21 | 555 | 2 | 1 |
| `accounting-goods-and-service-receipts` | 1.0.2 | 18 | 452 | 1 | 1 |
| `accounting-intercompany` | 1.0.2 | 21 | 491 | 1 | 1 |
| `accounting-inventory-accounting` | 1.0.2 | 21 | 513 | 1 | 1 |
| `accounting-job-estimates` | 1.0.2 | 18 | 487 | 1 | 1 |
| `accounting-journal-approvals` | 1.0.2 | 15 | 351 | 1 | 1 |
| `accounting-kpi-and-goals` | 1.0.2 | 15 | 367 | 1 | 1 |
| `accounting-leases` | 1.0.2 | 15 | 389 | 1 | 1 |
| `accounting-management-reporting` | 1.0.2 | 17 | 401 | 1 | 1 |
| `accounting-matching-intelligence` | 1.0.2 | 15 | 333 | 1 | 1 |
| `accounting-migration-framework` | 1.0.2 | 17 | 497 | 1 | 1 |
| `accounting-mileage` | 1.0.2 | 19 | 468 | 1 | 1 |
| `accounting-multi-currency` | 1.0.2 | 16 | 354 | 1 | 1 |
| `accounting-multi-entity` | 1.0.2 | 19 | 416 | 1 | 1 |
| `accounting-opening-balances` | 1.0.2 | 16 | 416 | 1 | 1 |
| `accounting-operational-reports` | 1.0.2 | 13 | 297 | 1 | 1 |
| `accounting-payment-reconciliation` | 1.0.2 | 22 | 555 | 1 | 1 |
| `accounting-payroll-integration` | 1.0.2 | 8 | 175 | 1 | 1 |
| `accounting-payroll-journals` | 1.0.2 | 8 | 171 | 1 | 1 |
| `accounting-payroll-liabilities` | 1.0.2 | 7 | 144 | 1 | 1 |
| `accounting-payroll-payments` | 1.0.2 | 7 | 160 | 1 | 1 |
| `accounting-periods` | 1.0.1 | 10 | 243 | 1 | 1 |
| `accounting-plaid` | 1.1.0 | 4 | 923 | 0 | 2 |
| `accounting-policies` | 1.0.1 | 7 | 168 | 1 | 1 |
| `accounting-product-and-service-items` | 1.0.2 | 7 | 125 | 1 | 1 |
| `accounting-project-billing` | 1.0.2 | 8 | 189 | 1 | 1 |
| `accounting-project-costing` | 1.0.2 | 6 | 135 | 1 | 1 |
| `accounting-project-profitability` | 1.0.2 | 7 | 186 | 1 | 1 |
| `accounting-projects-and-jobs` | 1.1.0 | 7 | 156 | 1 | 1 |
| `accounting-purchase-orders` | 1.0.2 | 11 | 265 | 1 | 1 |
| `accounting-purchase-requisitions` | 1.0.2 | 8 | 181 | 1 | 1 |
| `accounting-quickbooks-online-migration` | 1.0.2 | 10 | 195 | 1 | 1 |
| `accounting-receipt-management` | 1.0.2 | 11 | 237 | 1 | 1 |
| `accounting-recurring-transactions` | 1.1.0 | 10 | 218 | 1 | 1 |
| `accounting-regional-packs` | 1.0.2 | 9 | 192 | 1 | 1 |
| `accounting-reimbursements` | 1.0.2 | 12 | 264 | 1 | 1 |
| `accounting-revenue-recognition` | 1.1.0 | 15 | 359 | 1 | 1 |
| `accounting-review` | 1.0.1 | 8 | 138 | 1 | 1 |
| `accounting-revolut` | 1.1.0 | 4 | 916 | 0 | 2 |
| `accounting-sage-accounting-migration` | 1.0.1 | 10 | 201 | 1 | 1 |
| `accounting-sales-invoicing` | 1.0.1 | 16 | 413 | 1 | 1 |
| `accounting-sales-orders` | 1.0.1 | 13 | 321 | 2 | 1 |
| `accounting-sales-tax-and-gst` | 1.0.1 | 9 | 177 | 1 | 1 |
| `accounting-spreadsheet-migration` | 1.0.1 | 9 | 176 | 1 | 1 |
| `accounting-supplier-bills` | 1.0.1 | 23 | 665 | 1 | 1 |
| `accounting-supplier-portal` | 1.0.1 | 13 | 274 | 1 | 1 |
| `accounting-tax-core` | 1.0.1 | 17 | 371 | 1 | 1 |
| `accounting-tax-returns` | 1.0.1 | 8 | 154 | 1 | 1 |
| `accounting-three-way-matching` | 1.0.1 | 18 | 455 | 1 | 1 |
| `accounting-time-tracking` | 1.0.1 | 12 | 209 | 1 | 1 |
| `accounting-transfers` | 1.0.1 | 8 | 153 | 1 | 1 |
| `accounting-vat` | 1.0.1 | 15 | 297 | 1 | 1 |
| `accounting-wise` | 1.1.0 | 4 | 773 | 0 | 2 |
| `accounting-withholding-tax` | 1.0.1 | 13 | 233 | 1 | 1 |
| `accounting-workforce-costing` | 1.0.1 | 11 | 215 | 1 | 1 |
| `accounting-workpapers` | 1.0.1 | 17 | 349 | 1 | 1 |
| `accounting-xero-migration` | 1.0.1 | 8 | 141 | 1 | 1 |
| `accounting-year-end` | 1.0.1 | 15 | 297 | 2 | 1 |
| `activity-comments` | 1.5.1 | 3 | 39 | 2 | 4 |
| `analytics-core` | 1.9.3 | 5 | 100 | 1 | 3 |
| `analytics-google` | 1.6.1 | 4 | 66 | 0 | 4 |
| `analytics-meta` | 1.5.1 | 4 | 69 | 0 | 4 |
| `api-access` | 1.6.5 | 6 | 454 | 3 | 5 |
| `application` | 2.1.1 | 10 | 188 | 0 | 5 |
| `audit` | 1.12.1 | 6 | 179 | 2 | 2 |
| `currency-context` | 1.7.1 | 14 | 389 | 1 | 9 |
| `developer-experience` | 1.5.0 | 3 | 77 | 0 | 3 |
| `feature-flags` | 1.5.0 | 2 | 43 | 1 | 4 |
| `files-media` | 1.5.11 | 6 | 76 | 1 | 1 |
| `identity-core` | 1.9.1 | 9 | 224 | 1 | 2 |
| `identity-socialstream` | 1.11.0 | 15 | 629 | 2 | 6 |
| `import-export` | 1.5.4 | 4 | 68 | 1 | 1 |
| `integrations` | 1.15.0 | 29 | 2143 | 18 | 11 |
| `jetstream-bridge` | 1.5.1 | 7 | 358 | 0 | 2 |
| `liberu-business-workflow-reconciliation` | 1.8.0 | 12 | 283 | 2 | 3 |
| `liberu-executive-insights` | 1.8.0 | 11 | 266 | 2 | 3 |
| `liberu-platform-orchestration` | 1.7.0 | 15 | 388 | 2 | 3 |
| `localization-core` | 1.6.1 | 6 | 155 | 0 | 7 |
| `localization-mymemory` | 1.6.0 | 2 | 139 | 0 | 4 |
| `notifications` | 1.5.2 | 3 | 55 | 2 | 1 |
| `observability` | 1.5.1 | 9 | 230 | 2 | 4 |
| `organizations-teams` | 1.15.0 | 53 | 2711 | 15 | 9 |
| `profiles` | 1.6.3 | 3 | 42 | 3 | 1 |
| `roles-permissions` | 1.10.0 | 13 | 577 | 5 | 4 |
| `scheduler-queues` | 1.7.1 | 4 | 54 | 0 | 2 |
| `search` | 1.9.1 | 8 | 332 | 1 | 6 |
| `sessions-devices` | 1.6.0 | 2 | 70 | 1 | 2 |
| `settings` | 1.6.1 | 4 | 108 | 2 | 7 |
| `tenancy` | 1.3.1 | 10 | 242 | 0 | 3 |
| `theme-support` | 1.10.0 | 10 | 864 | 0 | 8 |
| `two-factor-authentication` | 1.5.0 | 5 | 109 | 2 | 2 |
| `users-roles` | 1.1.1 | 7 | 217 | 1 | 3 |
| `webhooks` | 1.6.0 | 11 | 303 | 1 | 2 |
