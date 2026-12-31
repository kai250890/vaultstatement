# VaultStatement Pro (`v2.5.0`) — 100% Offline Rust WebAssembly + Native x64 PDF Bank Statement Converter, Net MDR Payout & Reversal Auditor, UBL/CSV Invoice Reconciler & Zero-Trace Redactor

<p align="center">
  <a href="https://app.vaultstatement.workers.dev">
    <img src="./assets/og-intl.png" alt="VaultStatement Pro v2.5.0 — Offline PDF Bank Statement to QuickBooks, Xero & Excel" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://app.vaultstatement.workers.dev"><strong>🌎 Launch Full Offline Browser App (Free &lt;= 30 Rows + 2 Pro Exports)</strong></a> •
  <a href="https://app.vaultstatement.workers.dev/VaultStatement.exe"><strong>⬇ Download VaultStatement.exe (3.27 MB)</strong></a> •
  <a href="https://github.com/kai250890/vaultstatement/releases/latest"><strong>📦 Official Releases & SHA-256</strong></a>
</p>

---

## Why VaultStatement Pro?

Accountants, CPAs, bookkeepers, and business owners regularly receive multi-line PDF bank statements when historical bank feeds expire — yet uploading raw client bank statements to cloud AI converters creates severe **privacy, GDPR, SOC 2, and client-confidentiality risks**.

**VaultStatement Pro (`v2.5.0`)** runs **100% locally right in your browser on macOS, Windows, and Linux via Armored Rust WebAssembly** AND ships as a **pure native x86-64 Windows desktop executable** (`3.27 MB` standalone `.exe` — zero `.NET` / zero runtime dependencies) that converts and audits bank statements **100% offline** (`0 bytes` uploaded to any server).

### Key Capabilities (`v2.5.0`)
- **Net-of-MDR Merchant Batch Payout Isolation & 1-to-1 Same-Day Wire/ACH Reversal Pairing (`New in v2.5.0`):** Isolates net-of-MDR processor batch deposits (`Stripe`, `Square`, `PayPal`, `Shopify`, `Adyen`, `Clover`, `Toast`) for gross sales vs. fee reconciliation (`IRS 1099-K` / `UK HMRC MTD`), and pairs `1-to-1` same-day failed outgoing wires + bank returns (`[REV-PAIR RP1]`) while excluding reversed transfers from AP bill matching.
- **Multi-PDF Overlap Fingerprint Deduplicator & Combined Fee-Reversal Dual Alert:** Automatically flags overlapping duplicate rows when merging overlapping statement periods via `Date + Bank Ref + Running Balance` (auto-normalizing reverse-chronological & out-of-order files, `0` false positives on same-day identical deposits, `0` silent deletions, 1-click clean + Undo to lock all 4 period figures), and adds dual `Fee + Reversal` alerts while preserving strict `1-to-1` PDF row parity.
- **Automatic Dual-Slot Pairing (`1 Key = 1 Desktop .exe + 1 Web Browser`):** Paste your `VSGL2.*` key into both the Windows `.exe` and your Web Browser to bind `[1 Desktop .exe + 1 Web Browser]` per seat at zero extra cost (plus up to `3` automatic browser transfers with instant old-browser revocation, and a monitor-plug stable 3-layer Web ID).
- **In-Browser Offline Rust WebAssembly + Generous Free Tier:** Drop real PDFs directly in your browser (macOS/Windows/Linux) or run the standalone Windows `.exe`. Statements with **`<= 30` rows export Excel & CSV 100% Free Forever**, plus **2 Free Full Pro Exports** (including `.QBO`, `.OFX` & `>30`-row statements).
- **EN 16931 / UBL 2.1 / Peppol / CII XML & Multilingual CSV Invoice-to-Bank Reconciler (`Tab 3`):** Two-pass exact-reference cross-matching for AP vendor bills, Credit Notes, and AR sales invoices (`.xml`, `.csv`, `.zip` — ready for **Germany E-Rechnung `EN 16931` 2027**, **UK HMRC MTD**, and **US CPA** audits) generating a 3-sheet `_Invoice_Bank_Reconciliation.xlsx` workbook.
- **1-Cent (`$0.01`) Balance Audit & Live Quick-Filter Watch Bar:** Pinpoints even a `$0.01` running-balance rounding slip with red row highlights, exact delta badges (`⚠ Off +$0.01`), a 1-click Discrepancy Trap demo, and 1-click quick-filter chips for **Discrepancies**, **Bank Fees**, **Interest**, **Refunds/Chargebacks**, and **Extracted IDs**.
- **Regex Order / Invoice / Payout ID Extractor (`Column D` for `VLOOKUP` & `XLOOKUP`):** Precision presets (`#INV-...`, `PO-...`, Stripe/PayPal Payouts, Shopify/Square Orders, ACH/Wire Trace) that auto-filter matching rows on selection without PII-masking collisions on long Invoice IDs, plus saved default configuration right on the landing screen.
- **Pure Native x86-64 Engine:** Compiled directly to stripped 64-bit machine code for instant startup, rock-solid integrity, and **22–28% faster** multi-thousand-row parsing and Excel generation.
- **Direct Global Accounting Feeds:**
  - **Intuit QuickBooks Web Connect (`.QBO`):** Strict `OFX 1.02 USASCII/1252` specification with deterministic `FITID <= 32` transaction deduplication.
  - **Xero, Sage, FreeAgent, Odoo & Wave (`.OFX`):** Clean `OFX 2.2 UTF-8 XML` feeds with embedded `SHA-256` audit trail hashes supporting **UK HMRC Making Tax Digital (MTD)**, **EU GoBD**, and **Japan NTA e-Bunsho**.
  - **Reconciled Excel (`.xlsx`) & Formula-Safe CSV (`.csv`):** Multi-sheet workbooks across **11 currencies** (`USD, EUR, GBP, AUD, CAD, SGD, CHF, JPY, KRW...`).
- **Extreme Scale (`1,000+ Pages / 30,000+ Rows`):**
  - Parses and reconciles a **1,000-page / 25,000-row** corporate statement in **3.6 seconds** and exports 25,000 rows to `.xlsx` in **0.67 seconds**.
  - Batch-merges 12 monthly PDFs into one continuous annual ledger (`30,000+` transactions).
- **100% Mathematical Running-Balance Audit:**
  - Verifies `Opening Balance - Debit + Credit = Closing Balance` on every row using exact **128-bit integer (`i128`) cent arithmetic** (zero floating-point drift) and flags any tampered or misread statement immediately.
- **Forensic Zero-Trace PDF Redactor:**
  - Auto-detects Account/Card Numbers, SSN/EIN/Tax IDs, Emails & Phone Numbers, or lets you draw custom redaction boxes — then **rasterizes & burns** redacted pages into flat pixels so **zero hidden selectable text streams remain underneath**.

---

## Official Download & Cryptographic Checksum (`v2.5.0`)

> **Note:** This repository is the official **public binary distribution, checksum verification, and issue tracker** for VaultStatement Pro. VaultStatement Pro is proprietary commercial software (free forever for statements `<= 30` rows + `2` complimentary Full Pro exports; unlimited Pro plans start at `$9/mo`, `$29/yr`, or `$69/yr` for 3 PCs — each seat includes `[1 Desktop .exe + 1 Web Browser]`).

| Binary | Platform | Size | `MD5` | `SHA-256` |
| :--- | :--- | :--- | :--- | :--- |
| [`VaultStatement.exe`](https://app.vaultstatement.workers.dev/VaultStatement.exe) | Windows 10/11 (64-bit, Portable Native) | `3.27 MB` (`3,430,948 B`) | `A99C9C6BDDCBCE62514529982B50A9DD` | `C29CCBAEEA7913155835F6D4C9B51640DED1B6A003C9AF5A36253016A14E14F8` |

Verify locally in Windows PowerShell:
```powershell
Get-FileHash .\VaultStatement.exe -Algorithm SHA256
Get-FileHash .\VaultStatement.exe -Algorithm MD5
```

### Windows SmartScreen Note (First Launch)
Because `VaultStatement.exe` is a compact (`3.2 MB`) standalone 64-bit native desktop binary with zero third-party installer bloatware:
1. In Microsoft Edge Downloads, if prompted *"VaultStatement.exe isn't commonly downloaded"*, click **`•••` (More actions) ➔ Keep ➔ Show more ➔ Keep anyway**.
2. On first launch, if Windows Defender SmartScreen appears, click **More info ➔ Run anyway** after verifying the `SHA-256` hash above.

---

## Specialized Accounting Guides
- [Offline PDF Bank Statement to QuickBooks (`.QBO`) Converter](https://app.vaultstatement.workers.dev/pdf-to-qbo-converter-offline)
- [Convert PDF Bank Statements to Xero, Sage & Odoo (`.OFX` v2.2)](https://app.vaultstatement.workers.dev/pdf-bank-statement-to-xero-ofx)
- [Forensic Zero-Trace Bank Statement PDF Redactor](https://app.vaultstatement.workers.dev/redact-bank-statement-pdf)

## Support & Feature Requests
- **GitHub Issues:** Open an issue in this repository to request support for a new bank statement layout (attach only synthetic or pixel-redacted sample PDFs).
- **24/7 Support:** `vaultstatement.help@gmail.com` • Telegram [`@vault_statement_support_bot`](https://t.me/vault_statement_support_bot)
