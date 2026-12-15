# Third-Party License Audit

Licence position of the Liberu fork at commit `0590913` (master requirements
§1A, §1A.6). Generated from `LICENSE.md`, `composer.lock`, `package-lock.json`,
module/theme `composer.json` files and a scan of theme assets. This is an
engineering inventory, **not legal advice**; get a lawyer's view before
commercial redistribution.

## 1. Liberu notice (must be preserved)

`LICENSE.md` is the MIT License, `Copyright (c) 2026 Liberu Software`.
MIT allows commercial use, modification and redistribution **provided the
copyright and permission notice is included** in all copies or substantial
portions. Keep `LICENSE.md` and each package's notice; add our own copyright
line for new Indian packages rather than replacing Liberu's.

## 2. Composer dependencies (from `composer.lock`)

| Licence | Runtime packages | Dev packages |
|---|---|---|
| MIT | 664 | 35 |
| BSD-3-Clause | 17 | 25 |
| BSD-3-Clause / GPL-2.0-only / GPL-3.0-only (choice) | 3 | — |
| Apache-2.0 | 3 | — |
| BSD-2-Clause | 2 | — |
| MIT / Apache-2.0 (choice) | 1 | — |
| LGPL-2.1 / LGPL-2.1-or-later / LGPL-3.0-or-later | 3 | — |
| **Total** | **693** | **60** |

### Items needing attention

| Package | Version | Licence | Note |
|---|---|---|---|
| `dompdf/dompdf` | v3.1.6 | LGPL-2.1 | PDF invoices. LGPL is fine to use as an unmodified library; if modified, the modified library source must be offered. Keep it as a separate Composer dependency. |
| `dompdf/php-font-lib` | 1.0.2 | LGPL-2.1-or-later | Same as above |
| `dompdf/php-svg-lib` | 1.0.2 | LGPL-3.0-or-later | Same as above |
| `nette/utils`, `nette/schema`, `nette/php-generator` | 4.1.6 / 1.4.0 / 4.2.4 | BSD-3-Clause **or** GPL-2.0 **or** GPL-3.0 | Use under BSD-3-Clause (the licensee chooses). |
| `vonage/client-core`, `vonage/jwt` | 4.15.0 / 0.6.0 | Apache-2.0 | Keep NOTICE files if present. |
| `phpoption/phpoption` | 1.10.0 | Apache-2.0 | As above |
| `chillerlan/php-qrcode` | 5.0.5 | MIT or Apache-2.0 | Useful later for GST e-invoice QR codes |
| `vonage/nexmo-bridge` | — | — | **Abandoned** (security, not licence) |

No package in the lock declares a copyleft-only licence (GPL/AGPL without a
permissive option).

## 3. npm dependencies (from `package-lock.json`)

| Licence | Count |
|---|---|
| MIT | 94 |
| MPL-2.0 | 12 (`lightningcss` and its platform binaries; build-time, dev only) |
| ISC | 5 |
| 0BSD | 2 |
| Apache-2.0 | 2 |
| BSD-3-Clause | 1 |
| BlueOak-1.0.0 | 1 |
| "MIT and Preline UI Fair Use License" | 1 (`preline` 5.1.0, runtime) |

**Action:** read the Preline UI Fair Use License before commercial use. It is not
a standard open-source licence and may restrict reuse of Preline's paid/pro
components or templates. If unsuitable, remove `preline` (it is the only runtime
npm dependency).

MPL-2.0 (`lightningcss`) is used only to build CSS and is not shipped in the app.

## 4. Liberu modules and themes

| Check | Result |
|---|---|
| `composer.json` licence field | `MIT` in all 469 module `composer.json` files |
| Licence file present in the package folder | **50 of 469 module folders have one; 419 do not.** `themes/accounting-erp` also has none. |

The packages declare MIT and the root `LICENSE.md` covers the repository, but a
package redistributed on its own should carry its own `LICENSE.md`. For new
Indian packages, always include `LICENSE.md`.

## 5. Fonts, icons and other assets

- Themes use a CSS variable `--font-sans`; no web-font files or Google/Bunny font
  imports were found in the theme CSS scanned. Confirm the actual font stack once
  the app is built.
- Filament ships its own icons (Heroicons, MIT). Confirm after `npm run build`
  that no other icon set is bundled.
- No images, logos or data files with separate licences were reviewed in this
  pass. **Pending:** a full asset scan after a successful build (`public/build`).

## 6. Data sources (future)

Government data used in Indian modules (state codes, HSN/SAC lists, rate
notifications, return schemas) must record its source and date. Government
publications are generally free to use, but third-party HSN databases or GST
APIs (GSP/ASP) come with their own commercial terms; review them before adoption.

## 7. How to refresh this audit

```bash
composer licenses --format=json > storage/app/composer-licenses.json   # needs vendor/ installed
npx license-checker --summary                                           # needs node_modules
```

Re-run at the end of every phase and whenever `composer.lock` or
`package-lock.json` changes.
