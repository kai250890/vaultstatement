## VaultStatement Pro v2.2.0 — Regex Order/Invoice Extractor (VLOOKUP) & Reconciliation Audit Watch

- **Release Date:** 2026-12-08
- **Binary:** `VaultStatement.exe` (Windows 64-bit Pure Rust Native `x86-64`, `3.0 MB` / `3,118,628 B`)
- **SHA-256:** `B8DF8032B12157F8129EF01B5454A0FE827D49D25E5BB6839A3DB9BA1E40978D`
- **MD5:** `597FAB8349E06D1F0CCEFF3F29A07F16`

### What's New in v2.2.0
- **1-Click & Custom Regex Order / Invoice / Payout ID Extractor (Column D for VLOOKUP & XLOOKUP):** Automatically extracts Invoice numbers (`#INV-...`, `PO-...`), Stripe/PayPal Payout IDs (`ST-...`, `PY-...`), Shopify/Square Order codes, ACH/Wire Trace IDs, or any custom linear-time Regex capture group directly into **Column D (`Extracted ID`)** of Excel (`.xlsx`) and CSV exports — positioned to the left of Description and Amount columns so classic Excel `VLOOKUP` and `XLOOKUP` work out of the box.
- **Persistent Local Configuration (`slot_prefs.dat`):** Your chosen Regex preset or custom pattern is automatically saved to `%LOCALAPPDATA%\VaultStatement\` across restarts and forensic workspace wipes so reopening the app applies your extraction rule immediately.
- **Reconciliation Sensitive Items Watch (`Audit Summary`):** Automatically isolates and totals **Bank & Wire Service Fees**, **Interest & Yield Credits**, and **Refunds / Chargebacks / Adjustments** to speed up cent-exact reconciliation.
- **Low-RAM Office PC Streaming Preserved:** Retains 200-page chunked streaming + zero-copy Rust export cache (`1,000–3,000` pages / `75,000` rows smoothly on `4GB+ RAM` Windows PCs).
- **Safe Rollback (`Zero Key Loss`):** `v2.1.1` remains available via in-app `Update / Rollback` while preserving your hardware-bound `VSGL2.*` license.
