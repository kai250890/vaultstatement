## VaultStatement Pro v2.1.1 — Low-RAM Office PC Optimization & Hardening

- **Release Date:** 2026-12-04
- **Binary:** `VaultStatement.exe` (Windows 64-bit Pure Rust Native `x86-64`, `3.0 MB` / `3,098,148 B`)
- **SHA-256:** `8D46A5C41AE709C24B0B79D1F716D097DA3989B8C98CBE6A6D831E57560048EA`
- **MD5:** `01922EE2E52F6593A249CA0E79BD4F2F`

### What's New in v2.1.1
- **Chunked 200-Page Streaming Parser + Zero-Copy Rust Export Cache:** Eliminates peak JS serialization spikes on massive corporate statements (`1,000–3,000` pages / `25,000–75,000` rows), cutting peak RAM by up to **384 MB** and speeding up large exports by **17–26%** on `4GB / 8GB` office PCs.
- **Two-Phase Low-RAM PDF Redaction Pipeline:** Releases `pdf.js` memory before loading `pdf-lib` on large sparse-PII statements so `4GB RAM` PCs burn `1,000`-page PDFs smoothly.
- **Lean Browser Shell & Expanded Fallback:** Trimmed unused Edge background features and expanded `--app=` window fallback to Chrome (User/System), Brave, and default Windows browsers when Edge is uninstalled.
- **Zero-Stale-Cache Web Reload:** Replaced legacy cache-first Service Worker with automatic cache cleanup so normal `F5` always loads the latest Web Sandbox without `Ctrl+Shift+R`.
- **Full `.rdata` String Hardening:** Encrypted remaining format/prefix/bank strings inside the stripped `x86-64` native binary.
- **Rollback Preserved:** `v2.1.0` remains available via in-app `Update / Rollback` (`Zero Key Loss`).
