# VaultStatement Pro v2.0.2 (Security Hardening)

- **Release Date:** 2026-12-04
- **Binary:** `VaultStatement.exe` (Windows 64-bit standalone, 894.5 KB)
- **SHA-256:** `596F2294DD688E7F24F3C4D5F74E08CBAEDDC18E1E546DBB866F9E535A5F55F5`
- **MD5:** `8E9D6AB07E8946957D3BC9029DCD6DAF`

## Changes
- Isolated public Web Sandbox (zero core parser/exporter/license code exposed on web edge).
- Hardened standalone Windows executable with anti-reflection guard and zero test-harness flags in release binary.
- Retired legacy `v2.0.0` and `v2.0.1` binaries (changelogs retained only).
