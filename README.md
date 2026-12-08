# VaultStatement Pro (`v2.2.1`) — 100% Offline Pure Native x64 PDF Bank Statement Converter, Regex ID Extractor & Zero-Trace Redactor

<p align="center">
  <a href="https://app.vaultstatement.workers.dev">
    <img src="./assets/og-intl.png" alt="VaultStatement Pro v2.2.1 — Offline PDF Bank Statement to QuickBooks, Xero & Excel" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://app.vaultstatement.workers.dev"><strong>🌎 Launch Live 15-Row Browser Sandbox</strong></a> •
  <a href="https://app.vaultstatement.workers.dev/VaultStatement.exe"><strong>⬇ Download VaultStatement.exe (3.0 MB)</strong></a> •
  <a href="https://github.com/kai250890/vaultstatement/releases/latest"><strong>📦 Official Releases & SHA-256</strong></a>
</p>

---

## Why VaultStatement Pro?

Accountants, CPAs, bookkeepers, and business owners regularly receive multi-line PDF bank statements when historical bank feeds expire — yet uploading raw client bank statements to cloud AI converters creates severe **privacy, GDPR, SOC 2, and client-confidentiality risks**.

**VaultStatement Pro (`v2.2.1`)** is a **pure native x86-64 compiled, zero-cloud desktop utility** (`3.0 MB` standalone Windows 64-bit executable — zero `.NET` / zero runtime dependencies + interactive in-browser sandbox) that converts and audits bank statements **100% locally on your machine** (`0 bytes` uploaded to any server).

### Key Capabilities (`v2.2.1`)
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

## Official Download & Cryptographic Checksum (`v2.2.1`)

> **Note:** This repository is the official **public binary distribution, checksum verification, and issue tracker** for VaultStatement Pro. VaultStatement Pro is proprietary commercial software (includes an unlimited-time 15-row / 1-page free sandbox mode; unlimited Pro plans start at `$9/mo` or `$29/yr`).

| Binary | Platform | Size | `MD5` | `SHA-256` |
| :--- | :--- | :--- | :--- | :--- |
| [`VaultStatement.exe`](https://app.vaultstatement.workers.dev/VaultStatement.exe) | Windows 10/11 (64-bit, Portable Native) | `3.0 MB` (`3,129,380 B`) | `7E8DD3B86B2C698001394A02C82398C3` | `1322CF073437D0AE0F8770BBC641F410F6A91C322021259C7AA2B9A5EFFA018D` |

Verify locally in Windows PowerShell:
```powershell
Get-FileHash .\VaultStatement.exe -Algorithm SHA256
Get-FileHash .\VaultStatement.exe -Algorithm MD5
```

### Windows SmartScreen Note (First Launch)
Because `VaultStatement.exe` is a compact (`3.0 MB`) standalone 64-bit native desktop binary with zero third-party installer bloatware:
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
