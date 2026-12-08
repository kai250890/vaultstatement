## VaultStatement Pro v2.2.1 — $0.01 Balance Audit, Quick-Filter Watch Bar & Precision Regex VLOOKUP

- **Release Date:** 2026-12-08
- **Binary:** `VaultStatement.exe` (Windows 64-bit Pure Rust Native `x86-64`, `3.0 MB` / `3,129,380 B`)
- **SHA-256:** `1322CF073437D0AE0F8770BBC641F410F6A91C322021259C7AA2B9A5EFFA018D`
- **MD5:** `7E8DD3B86B2C698001394A02C82398C3`

### What's New in v2.2.1
- **1-Cent (`$0.01`) Running-Balance Discrepancy Audit & 1-Click Discrepancy Trap:** Tightens running-balance reconciliation to catch even a `$0.01` rounding or fee/refund slip, highlights mismatched rows in crimson with exact formatted delta badges (`⚠ Off +$0.01`), and adds a 1-click **Discrepancy Trap (`$0.01`)** demo right on the landing screen.
- **Interactive Reconcile & Quick-Filter Watch Bar:** 1-click chips right above the ledger table isolate **Discrepancies**, **Bank Fees**, **Interest**, **Refunds / Chargebacks**, **Extracted IDs**, and **Unmatched rows** with live totals.
- **Precision Regex Presets, Live Auto-Filter & PII Guard (`Column D` for `VLOOKUP` / `XLOOKUP`):** Eliminates cross-preset false matches (e.g. `Batch #42` vs Invoice/Order #, `PO-...` vs Payout IDs), extracts all bank reference codes under `ACH / Wire / Check Ref`, automatically filters the table to matched rows when selecting a specific preset (and resets cleanly to all rows on `Auto` / `Off`), and prevents 12–16 digit `#INV-...` IDs from being masked as card numbers in Description.
- **Landing Default Configuration Card (`slot_prefs.dat`):** Configure and persist your default Regex preset and PII masking toggles before dropping any PDF so reopening the app runs immediately with your workflow.
- **Safe Rollback (`Zero Key Loss`):** `v2.1.1` remains available via in-app `Update / Rollback` while preserving your hardware-bound `VSGL2.*` license.
