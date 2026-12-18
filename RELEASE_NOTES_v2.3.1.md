## VaultStatement Pro v2.3.1 — Automatic Dual-Slot Pairing (`1 Desktop .exe + 1 Web Browser` per Seat), Browser Reset Protection & Monitor-Safe Web ID

- **Release Date:** 2026-12-18
- **Binary:** `VaultStatement.exe` (Windows 64-bit Pure Rust Native `x86-64`, `3.2 MB` / `3,329,060 B`)
- **In-Browser Engine:** `https://app.vaultstatement.workers.dev` (Armored Rust `wasm32` WebAssembly — runs 100% locally in macOS, Windows & Linux browsers with zero `.exe` required)
- **SHA-256:** `67DB409DD5059A8FF49BB77C2A209A22137F49907B536E06CABB93AA6CE2C7F0`
- **MD5:** `7948B62209656206982264ABDEF18BA4`

### What's New in v2.3.1
- **Symmetric Dual-Slot Auto-Pairing (`1 Key = 1 Desktop .exe + 1 Web Browser`):**
  - Whether you purchase `VSGL2.*` inside the Windows `.exe` (`EVEN` motherboard hardware ID) or in the Web Browser app (`ODD` browser sandbox ID), simply paste the same key string into the other side (online for ~3 seconds on first pair) to bind **`[1 Desktop .exe + 1 Web Browser]`** on your seat at your exact original expiry date — **never pay twice**, then run **100% offline**.
- **Automatic Browser Reset Protection (`Up to 3 Free Transfers/Seat` + Instant Old-Browser Revocation):**
  - If clearing browser data or switching browsers changes your Web ID, paste your saved `VSGL2.*` key to automatically rebind to the new browser (`3` transfers per seat; the replaced browser automatically revokes when online, while the Windows `.exe` motherboard slot stays permanently locked to your first PC).
- **Monitor-Plug & Travel-Stable 3-Layer Web Device ID:**
  - Removed screen dimensions and timezone from Web Browser ID generation so docking/undocking external monitors or traveling across timezones never shifts your Web ID, backed by 3-layer browser persistence (`localStorage` + `400-day Cookie` + `IndexedDB`).
- **Transparent Customer License Disclosure & 1-Click Key Copy:**
  - Added clear labels distinguishing **Hardware Motherboard ID (`.EXE` — Permanent)** vs **Web Browser Sandbox ID**, an explicit Dual-Mode transparency card inside the Upgrade modal, and a 1-click **`Copy Active License Key`** button.
- **Safe Rollback (`Zero Key Loss`):** `v2.3.0` remains available via in-app `Update / Rollback` while preserving your hardware-bound `VSGL2.*` license.
