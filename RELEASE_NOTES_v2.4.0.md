## VaultStatement Pro v2.4.0 — Multi-PDF Overlap Fingerprint Deduplicator, Combined Fee-Reversal Dual Alert & 2027 E-Rechnung / Tax Compliance

- **Release Date:** 2026-12-25
- **Binary:** `VaultStatement.exe` (Windows 64-bit Pure Rust Native `x86-64`, `3.23 MB` / `3,389,988 B`)
- **In-Browser Engine:** `https://app.vaultstatement.workers.dev` (Armored Rust `wasm32` WebAssembly — runs 100% locally in macOS, Windows & Linux browsers with zero `.exe` required)
- **SHA-256:** `BE2522C9B6BDE52E68F49476941FF77C5889812F7CD80762D36FDD0FF4839679`
- **MD5:** `D229431D4370B4A9DE07E0441F21BE16`

### What's New in v2.4.0
- **Multi-PDF Overlap Fingerprint Deduplicator (`0` False Positives, `0` Silent Deletion):**
  - When batch-merging overlapping statement periods (e.g. `Nov 01–30` + `Nov 01–Dec 15`), automatically fingerprints each row by **`Date + Bank Reference + Amount + Running Balance`** (and multiset cardinality when balances are omitted), reliably distinguishing genuine same-day duplicate deposits or recurring monthly reference numbers from repeated overlap rows.
  - Automatically normalizes reverse-chronological (newest-first) and out-of-order statement selections into chronological order, keeps 100% of rows intact with **`⚠ Prior Overlap`** flags and `[OVERLAP DUPLICATE]` annotations in `.xlsx`, `.csv`, `.QBO`, and `.OFX`, and provides a 1-click **`🧹 Remove Flagged Duplicates`** button + **`↩ Undo`** to lock the 4 period figures (`Opening - Debit + Credit = Closing`).
- **Combined Bank Fee + Reversal Dual Alert (`1 PDF Row = 1 Export Row`):**
  - Preserves strict `1-to-1` row parity with the original bank PDF while flagging single-line fee refunds/reversals (`⚠ Fee + Reversal` / `[FEE+REVERSAL]`) across UI quick-filters, Excel/CSV audit columns, and `.QBO`/`.OFX` `<MEMO>` fields without misclassifying commercial customer refunds.
- **2027 International E-Invoice & Accounting Compliance + Two-Pass Bill Matching:**
  - Updated for **Germany E-Rechnung `EN 16931` (`01/01/2027` mandatory B2B issuing `> €800,000`**, `XRechnung` / `ZUGFeRD 2.0.1+` / `Peppol BIS 3.0`), **UK HMRC MTD 2026–2027**, and **US CPA 1099** audit trails.
  - Upgraded Tab 3 Invoice-to-Bank matching to a **2-pass exact-reference priority solver** so payments citing an explicit invoice number are never consumed by an earlier same-amount bill from the same vendor.
- **Security & Engine Hardening:**
  - Checked 32-bit `wasm32` ZIP offset bounds, browser-slot odd parity enforcement on Web `.wasm`, `CachedStatement` `pdf_sha256` binding, `auditStatus` spreadsheet formula neutralization, and `O(N)` ReDoS custom-regex protection.
- **Safe Rollback (`Zero Key Loss`):** `v2.3.1` remains available via in-app `Update / Rollback` while preserving your hardware-bound `VSGL2.*` license.
