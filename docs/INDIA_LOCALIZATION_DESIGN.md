# India Localization Design

Design for turning the Liberu foundation into an Indian accounting ERP
(master requirements §1A.4, §3, §11, §12, §14, §28). This is a **design**, not
an implementation. Nothing here has been coded yet.

> **Statutory caution.** No tax rate, threshold, due date, return schema or
> legal interpretation in this document is final. Every item marked **[CA]** must
> be checked by an Indian Chartered Accountant, and every item marked **[SRC]**
> must be confirmed against the current official source (CBIC / GST Council
> notifications, GSTN, Income Tax Department, EPFO, ESIC, state PT/LWF Acts)
> with the notification number and effective date recorded in the rule table.
> Research work orders for this are in `ERP_CUSTOMIZATION_ROADMAP.md` §6.

## 1. Design principles

1. **Rules are data, not code.** Rates, slabs, thresholds, section codes, due
   dates and schema versions live in effective-dated tables
   (`effective_from`, `effective_to`, `source_reference`, `reviewed_by`,
   `reviewed_at`). Code reads the rule valid on the document date.
2. **Money is exact.** Store amounts as `decimal(18,2)` (paise) and quantities as
   `decimal(18,4)`; compute with `bcmath` or a money library, never `float`.
   This also fixes audit risk R5.
3. **One ledger of record.** Indian modules post through one posting service
   (see roadmap §2). GST, TDS and payroll never write ledger rows directly.
4. **Fail closed on tenancy.** Every Indian table has `team_id` (company) and,
   where relevant, `branch_id`; queries without a tenant context return nothing
   (fixes audit risk R4 for Indian data).
5. **No filing, no payments by the system.** The ERP prepares and validates
   return data and exports files. Uploading to government portals, paying
   challans, and generating IRN/e-way bills through a GSP are separate,
   explicitly authorised steps (spec §1, §11).

## 2. Indian module set (proposed names)

Checked against existing module names: none of these exist yet.

| Package | Owns |
|---|---|
| `india-localisation` | States/UT master, PIN codes, company statutory profile (GSTIN, PAN, TAN, CIN, Udyam), FY settings, ₹ and Indian number formatting, amount-in-words, hi/gu translations, default Indian chart of accounts |
| `india-gst` | HSN/SAC master, GST rate tables, tax determination engine, GST ledgers, ITC eligibility, RCM, composition, credit/debit note tax handling |
| `india-compliance-reports` | GSTR-1/1A, GSTR-3B, GSTR-2B reconciliation, GSTR-9 data, HSN summary, registers, export files |
| `india-tax` | TDS/TCS sections and rates, PAN-based rules, lower-deduction certificates, challans, 26Q/27EQ data, due-date calendar |
| `india-payroll` | Salary components, PF, ESI, PT, LWF, gratuity, bonus, salary TDS, payslips, Form 16 data |
| `barcode-inventory` | Barcodes, labels, packaging units, scan workflows (Phase 3) |

Each is a `liberu-module` package with domain code free of Filament, plus
`-filament` adapters, following `docs/MODULE_DEVELOPMENT.md`.

## 3. Company statutory profile

| Field | Format check (structural only) | Notes |
|---|---|---|
| GSTIN | 15 characters: 2-digit state code + 10-character PAN + entity number + `Z` (default) + check character; validate the check character | One company can hold several GSTINs (one per state registration). Store GSTIN per **registration**, linked to branches. **[SRC]** for check-character algorithm |
| PAN | 5 letters, 4 digits, 1 letter | 4th character indicates holder type **[SRC]** |
| TAN | 4 letters, 5 digits, 1 letter | Needed only when deducting TDS/TCS |
| CIN / LLPIN | CIN 21 characters | Optional by entity type |
| Udyam | `UDYAM-XX-00-0000000` style | Optional; MSME payment-term reminders **[CA]** |
| Registration type | Regular / Composition / Unregistered / SEZ unit / SEZ developer / Casual / Non-resident | Drives tax determination |

Validation is structural only; no live lookup of GSTIN/PAN is planned until an
authorised API is chosen.

## 4. Masters

- **States and Union Territories** with their **GST state codes** and a flag for
  UTs without a legislature (UTGST applies there instead of SGST). Load from a
  reviewed, versioned data file, not typed from memory. **[SRC]**
- **HSN/SAC master**: code, description, default GST rate, cess, effective dates.
  The number of HSN digits required on invoices depends on turnover. **[SRC][CA]**
- **GST rate table**: rate components (CGST, SGST/UTGST, IGST), cess type
  (percentage / specific / both), effective dates. Rates changed in recent rate
  rationalisation rounds, so effective-dating is essential. **[SRC]**
- **Units of quantity (UQC)** used in GST returns, mapped to the product's units. **[SRC]**

## 5. GST determination engine (`india-gst`)

Input per document line:

```text
supplier_registration (GSTIN state, registration type)
recipient (GSTIN or unregistered, state, SEZ flag, country)
place_of_supply (state code or "outside India")
supply_type (goods / services), HSN/SAC, document date
flags: reverse_charge, export with/without payment, deemed export, exempt/nil/non-GST
price mode: tax-inclusive / tax-exclusive
```

Output per line: taxable value, CGST, SGST or UTGST, IGST, cess, tax treatment
code, RCM flag, ITC eligibility (for purchases).

Core rule (structural): supplier state = place of supply → CGST + SGST
(or CGST + UTGST); different, or SEZ / export → IGST. Determining the place of
supply itself has many special cases (services, bill-to-ship-to, online
services, imports). **[CA]**

Other behaviour:
- **Composition dealers** issue a bill of supply, charge no GST, and cannot claim
  ITC. **[CA]**
- **Reverse charge**: liability on the recipient; separate RCM payable ledger and
  register. **[CA]**
- **ITC**: eligible / ineligible / blocked (blocked-credit list **[SRC][CA]**),
  reversals, matching against GSTR-2B.
- **Rounding**: per-line tax rounding vs invoice-level, and a "Round Off" ledger.
  **[CA]**
- **Credit/debit notes** must reference the original invoice and carry its tax
  treatment; time limits for issuing them. **[CA]**

### GST ledgers (posted by the engine, created per GST registration)

Output CGST / SGST / UTGST / IGST / Cess payable; Input CGST / SGST / UTGST /
IGST / Cess; RCM payable; ITC ineligible (expense); GST round-off; and
electronic cash/credit ledger mirrors for payment tracking.

## 6. Documents and numbering

- **Financial year** April–March by default, per company; periods monthly.
- **Voucher series** per company, GST registration, financial year and voucher
  type (e.g. `INV/25-26/0001`). Numbering must be gap-free and concurrency-safe
  (row lock or sequence table), replacing `JournalEntry::generateEntryNumber()`
  for Indian vouchers (audit risk R6). GST invoice numbers have a maximum length
  and must be unique within a financial year. **[SRC]**
- **Tax invoice fields** (GSTIN of both parties, place of supply, HSN/SAC, tax
  split, amount in words, signature line) and when a bill of supply, delivery
  challan or receipt voucher is required instead. **[SRC][CA]**
- **E-invoicing (IRN + signed QR)** and **e-way bill** apply above turnover /
  value thresholds that change over time. Design: generate the official JSON
  schema (versioned), store IRN/ack/QR when returned; integration through an
  authorised GSP/IRP route is a later, separate decision. **[SRC][CA]**

## 7. Returns and reports (`india-compliance-reports`)

Prepare and validate, never auto-file:
GSTR-1 (and GSTR-1A where applicable), GSTR-3B summary, GSTR-2B import and ITC
reconciliation, GSTR-9 annual data, HSN summary, B2B/B2C/export summaries,
sales/purchase registers, input/output tax registers, RCM register, credit/debit
note registers. Export in the GSTN offline-tool JSON format (version stored per
export) plus Excel/CSV/PDF. **[SRC]** for every schema version.

## 8. TDS / TCS (`india-tax`)

- Section table: section code, nature of payment, rate for PAN holders,
  rate without PAN, threshold (per transaction / aggregate per FY), effective
  dates. Section numbering changes when a new Income-tax Act takes effect, so
  section codes must be effective-dated too. **[SRC][CA]**
- Deduction on credit or payment, whichever is earlier (per section) **[CA]**;
  lower/nil deduction certificates with validity and limits.
- TDS payable ledgers per section; challan records; data for quarterly returns
  (26Q, 24Q for salary, 27EQ for TCS). **[SRC]**
- GST TDS/TCS (for government deductors and e-commerce operators) is separate
  from income-tax TDS. **[CA]**

## 9. Payroll (`india-payroll`)

Replace the UK `PayrollTaxService` for Indian companies. All of the following are
configurable by effective date and (where relevant) by state:

- **PF** (employee and employer shares, EPS split, wage ceiling, voluntary PF). **[SRC][CA]**
- **ESI** (contribution rates, wage eligibility ceiling, contribution periods). **[SRC][CA]**
- **Professional Tax**: state-wise slabs, monthly vs annual, some states none. **[SRC]**
- **Labour Welfare Fund**: state-wise amounts and frequency. **[SRC]**
- **Gratuity, bonus** (eligibility and computation bases). **[CA]**
- **Salary TDS** under old/new regime choice per employee, with declarations. **[SRC][CA]**
- **Wage definitions**: check whether the labour codes now in force change how
  "wages" are computed for PF, ESI, gratuity and bonus. **[SRC][CA]**

Outputs: payslips, payroll register, payroll journal through the ledger service,
bank transfer statement, PF/ESI/PT return data, Form 16 data.

## 10. Currency, number and language

- Currency INR (₹), 2 decimals, Indian digit grouping `12,34,56,789.00` via PHP
  `intl` `NumberFormatter('en_IN', …)`; amount in words in lakh/crore for invoices.
- Dates default `DD-MM-YYYY`, timezone `Asia/Kolkata` per company (the app default
  `UTC` in `config/app.php` stays for storage).
- Add locales `hi` and `gu` to `config('app.supported_locales')` with translation
  files; English remains the source language.
- Indian chart of accounts template (groups similar to Schedule III: capital,
  reserves, loans, current liabilities, duties & taxes, fixed assets, current
  assets, sales, purchases, direct/indirect expenses and incomes). **[CA]**

## 11. Things to switch off for Indian companies

Through `MODULES_DISABLED` and config, not by deleting code:
`accounting-vat` and HMRC flows (`config/hmrc.php`, `Hmrc*` services/resources),
UK payroll calculation, `accounting-construction-tax`, Plaid/Revolut/Wise
connectors, QuickBooks/Xero/Sage migrations (until wanted), GBP premium billing.
Also block the **LIFO** valuation option (not permitted under AS 2 / Ind AS 2). **[CA]**

## 12. CA review register

| # | Topic | Why it needs review |
|---|---|---|
| CA-1 | Place-of-supply rules for services and special cases | Determines CGST+SGST vs IGST |
| CA-2 | GST rounding and round-off posting | Return and ledger matching |
| CA-3 | Invoice / bill of supply / challan contents and numbering | Rule compliance |
| CA-4 | ITC eligibility and blocked credits | Wrong ITC = interest and penalty |
| CA-5 | RCM categories | Liability on recipient |
| CA-6 | Composition scheme limits and behaviour | |
| CA-7 | E-invoice and e-way bill applicability thresholds | Change over time |
| CA-8 | TDS/TCS sections, thresholds, rates and timing | Change with Finance Acts / new Income-tax Act |
| CA-9 | PF, ESI, PT, LWF, gratuity, bonus rules and wage definitions | State and code changes |
| CA-10 | Inventory valuation (no LIFO), Indian chart of accounts, Schedule III presentation | Accounting standards |
| CA-11 | Depreciation: Companies Act vs Income-tax rates | Book vs tax |
| CA-12 | MSME payment-term rules | Disallowance risk |
