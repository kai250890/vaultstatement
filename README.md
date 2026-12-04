# VaultStatement Pro (`v2.0.2`) — 100% Offline PDF Bank Statement Converter & Zero-Trace Redactor

<p align="center">
  <a href="https://app.vaultstatement.workers.dev">
    <img src="./assets/og-intl.png" alt="VaultStatement Pro v2.0.2 — Offline PDF Bank Statement to QuickBooks, Xero & Excel" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://app.vaultstatement.workers.dev"><strong>🌎 Launch Live 15-Row Browser Sandbox</strong></a> •
  <a href="https://app.vaultstatement.workers.dev/VaultStatement.exe"><strong>⬇ Download VaultStatement.exe (895.5 KB)</strong></a> •
  <a href="https://github.com/kai250890/vaultstatement/releases/latest"><strong>📦 Official Releases & SHA-256</strong></a>
</p>

---

## Why VaultStatement Pro?

Accountants, CPAs, bookkeepers, and business owners regularly receive multi-line PDF bank statements when historical bank feeds expire — yet uploading raw client bank statements to cloud AI converters creates severe **privacy, GDPR, SOC 2, and client-confidentiality risks**.

**VaultStatement Pro** is a **zero-cloud, air-gapped desktop utility** (`895.5 KB` standalone Windows 64-bit executable + live in-browser WebAssembly/Canvas sandbox) that converts and audits bank statements **100% locally on your machine** (`0 bytes` uploaded to any server).

### Key Capabilities (`v2.0.2`)
- **Direct Global Accounting Feeds:**
  - **Intuit QuickBooks Web Connect (`.QBO`):** Strict `OFX 1.02 USASCII/1252` specification with deterministic `FITID <= 32` transaction deduplication.
  - **Xero, Sage, FreeAgent, Odoo & Wave (`.OFX`):** Clean `OFX 2.2 UTF-8 XML` feeds with embedded `SHA-256` audit trail hashes supporting **UK HMRC Making Tax Digital (MTD)**, **EU GoBD**, and **Japan NTA e-Bunsho**.
  - **Reconciled Excel (`.xlsx`) & Formula-Safe CSV (`.csv`):** Multi-sheet workbooks across **11 currencies** (`USD, EUR, GBP, AUD, CAD, SGD, CHF, JPY, KRW...`).
- **Extreme Scale (`1,000+ Pages / 30,000+ Rows`):**
  - Parses and reconciles a **1,000-page / 25,000-row** corporate statement in **under 5 seconds**.
  - Batch-merges 12 monthly PDFs into one continuous annual ledger (`30,000+` transactions).
- **100% Mathematical Running-Balance Audit:**
  - Verifies `Opening Balance - Debit + Credit = Closing Balance` on every row using exact **`BigInt` cent arithmetic** (zero floating-point drift) and flags any tampered or misread statement immediately.
- **Forensic Zero-Trace PDF Redactor:**
  - Auto-detects Account/Card Numbers, SSN/EIN/Tax IDs, Emails & Phone Numbers, or lets you draw custom redaction boxes — then **rasterizes & burns** redacted pages into flat pixels so **zero hidden selectable text streams remain underneath**.

---

## Official Download & Cryptographic Checksum (`v2.0.2`)

> **Note:** This repository is the official **public binary distribution, checksum verification, and issue tracker** for VaultStatement Pro. VaultStatement Pro is proprietary commercial software (includes an unlimited-time 15-row / 1-page free sandbox mode; unlimited Pro plans start at `$9/mo` or `$29/yr`).

| Binary | Platform | Size | `MD5` | `SHA-256` |
| :--- | :--- | :--- | :--- | :--- |
| [`VaultStatement.exe`](https://app.vaultstatement.workers.dev/VaultStatement.exe) | Windows 10/11 (64-bit, Portable) | `895.5 KB` (`917,028 B`) | `B5E6F944F06F8FCB9C721B6B527C14E5` | `596F2294DD688E7F24F3C4D5F74E08CBAEDDC18E1E546DBB866F9E535A5F55F5` |

Verify locally in Windows PowerShell:
```powershell
Get-FileHash .\VaultStatement.exe -Algorithm SHA256
Get-FileHash .\VaultStatement.exe -Algorithm MD5
```

### Windows SmartScreen Note (First Launch)
Because `VaultStatement.exe` is an ultra-compact (`895 KB`) standalone 64-bit native desktop binary with zero third-party installer bloatware:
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

