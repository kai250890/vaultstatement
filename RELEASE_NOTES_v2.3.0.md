## VaultStatement Pro v2.3.0 — In-Browser Offline Rust WebAssembly, UBL/Peppol XML & CSV Invoice Reconciler, and Free Forever <= 30-Row Tier

- **Release Date:** 2026-12-13
- **Binary:** `VaultStatement.exe` (Windows 64-bit Pure Rust Native `x86-64`, `3.2 MB` / `3,324,452 B`)
- **In-Browser Engine:** `https://app.vaultstatement.workers.dev` (Armored Rust `wasm32` WebAssembly — runs 100% locally in macOS, Windows & Linux browsers with zero `.exe` required)
- **SHA-256:** `47621D5643F0446F1C29E4EFBE724A3B1049A9F564B78F36A2D14790D39864A5`
- **MD5:** `E5036B4FC1E960B7793B8D488EACD8BA`

### What's New in v2.3.0
- **Full 100% Offline In-Browser Rust WebAssembly Engine (`macOS / Windows / Linux`):** Parse real client PDF bank statements, export QuickBooks `.QBO`, Xero/Sage `.OFX`, Excel `.xlsx`, CSV, and burn zero-trace redacted PDFs directly in your browser without downloading any installer (`0 bytes` of statement data ever leave your machine, verified via Subresource Integrity SHA-256).
- **Tab 3 — UBL 2.1 / Peppol / UN-CEFACT CII XML & Multilingual CSV Invoice-to-Bank Reconciler:** Drop individual `.xml` / `.csv` files or `.zip` archives (supporting US/UK/EU comma & semicolon CSVs, month-name dates, Credit Notes `381`, and European diacritic vendor names) to cross-match AP bills & AR sales invoices against your loaded PDF bank statement and export a 3-sheet `_Invoice_Bank_Reconciliation.xlsx` audit workbook.
- **Generous Free & Trial Tier:**
  - **Free Forever (`<= 30` Rows):** Statements with up to `30` transactions export full Reconciled Excel (`.xlsx`) and CSV **100% free forever** with zero row truncation and zero trial credits consumed.
  - **2 Free Full Pro Exports:** Every user also receives **2 complimentary Full Pro exports** (including `.QBO`, `.OFX`, `>30`-row statements, and 3-sheet Invoice Reconciliation workbooks) before upgrading (`$9/mo`, `$29/yr`, or `$69/yr` 3-PC Firm Pass).
- **Multi-Layout Opening Balance & Reverse-Chronological Precision:** Universal geometric column boundary detection for horizontal summary bars (`Opening Balance` alongside `Available Balance` / `Current Balance`) and mirror-symmetric reverse-chronological `$0.01` balance auditing.
- **Safe Rollback (`Zero Key Loss`):** `v2.2.1` remains available via in-app `Update / Rollback` while preserving your hardware-bound `VSGL2.*` license.
