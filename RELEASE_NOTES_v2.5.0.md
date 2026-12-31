## VaultStatement Pro v2.5.0 — Net-of-MDR Merchant Batch Payout Isolation & 1-to-1 Same-Day Wire/ACH Reversal Contra Clearing

- **Release Date:** 2026-12-31
- **Binary:** `VaultStatement.exe` (Windows 64-bit Pure Rust Native `x86-64`, `3.27 MB` / `3,430,948 B`)
- **In-Browser Engine:** `https://app.vaultstatement.workers.dev` (Armored Rust `wasm32` WebAssembly — runs 100% locally in macOS, Windows & Linux browsers with zero `.exe` required)
- **SHA-256:** `C29CCBAEEA7913155835F6D4C9B51640DED1B6A003C9AF5A36253016A14E14F8`
- **MD5:** `A99C9C6BDDCBCE62514529982B50A9DD`

### What's New in v2.5.0
- **Net-of-MDR Merchant Batch Payout Isolation (`IRS 1099-K / UK HMRC MTD Gross vs. Fee Reconciliation`):**
  - Automatically identifies net-of-MDR merchant processor batch settlements (**Stripe, Square, PayPal Merchant, Shopify Settlements, Adyen, Clover, SumUp, Zettle, Toast, Lemon Squeezy**) into a dedicated **`Merchant Payout (Net MDR)`** category with **`💳 MDR Payouts`** quick-filter chips, `[NET-MDR]` `.QBO`/`.OFX` `<MEMO>` tags, `[NET MDR PAYOUT]` Excel audit tags, and a dedicated gross-sales vs. processor-fee audit line — while strictly excluding P2P customer transfers (`Transfer from...`, `Sent you...`).
- **1-to-1 Same-Day Wire / ACH Reversal Contra Pairing (`0` False Bill Matches):**
  - Pairs `1-to-1` same-day failed outgoing wires/ACH transfers and their matching bank return/reversal credits (`RP1..RPN`) using a two-stage solver (Pass 1 explicit reference token with counterparty ID conflict guard + Pass 2 strict bank-transfer-error return phrasing so commercial vendor refunds never blind-pair with valid outgoing wires).
  - Automatically excludes paired failed+returned wires from **Tab 3 UBL / Peppol / CSV AP Bill Payment Matching**, ensuring a bounced outgoing wire never falsely marks an unpaid vendor bill as settled.
- **Safe Rollback (`Zero Key Loss`):** `v2.4.0` remains available via in-app `Update / Rollback` while preserving your hardware-bound `VSGL2.*` license.
