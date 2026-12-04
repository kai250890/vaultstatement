# VaultStatement Pro v2.1.0 — Pure Native x64 Engine

- **Release Date:** 2026-12-04
- **Binary:** `VaultStatement.exe` (Windows 64-bit standalone native binary, `3.0 MB` / `3,073,060 B`)
- **SHA-256:** `8FDC40D20E7A6DC23D24A49A52EA06C0BBA58EB654D6307F7781AAC420EED93C`
- **MD5:** `C602C5A187177852BE8FF9DD8174D678`

## What's New in v2.1.0
- **Pure Native x86-64 Architecture:** Rebuilt the entire PDF parsing, `i128` cent-exact running-balance audit, Excel (`.xlsx`), CSV, QuickBooks (`.QBO`), Xero/Sage (`.OFX 2.2`), and ECDSA P-256 license engine into a single stripped native 64-bit binary (zero `.NET` runtime dependency, zero core logic in browser scripts).
- **22–28% Faster Large-Statement Throughput:** Parses & reconciles 1,000 pages / 25,000 rows in `3.60s` and exports 25,000 rows to `.xlsx` in `0.67s`.
- **Seamless Zero-Key-Loss Upgrade:** Preserves your existing hardware-bound `VSGL2.*` license automatically on first launch.
- **Retired Legacy Builds:** Legacy `v2.0.0`, `v2.0.1`, and `v2.0.2` binary assets have been retired from public shelves (changelogs retained only).
