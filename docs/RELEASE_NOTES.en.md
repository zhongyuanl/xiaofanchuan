# Little Sailboat v2.0.6

### Anti-Ban Quality & Routing Hardening
- Unified residential IP quality checks and datacenter/backbone ASN blocking across macOS and Windows (preserving real consumer ISPs), while keeping the `<= 50%` risk threshold (`0–25%` green / `26–50%` yellow).
- Expanded Smart Split proxy rules for telemetry and verification domains/CIDRs with trailing-dot host normalization, and blocked `cloudflare.com` from direct bypass allowlists.

### Account Isolation, Onboarding & Fixes
- Added atomic snapshot isolation and rollback for Claude Desktop local caches (`IndexedDB`, `Service Worker`, `Cache`) during account switches, and ensured macOS cleanup exits active Desktop and CLI processes first.
- Added the "New Account Starter Guide" prompt on first launch for new accounts (with optional opt-out persistence), plus User Guide coverage for VSCode extension protection and third-party switcher conflicts.
- Fixed macOS CLI launch guard status-code probing (`--noproxy '*'` direct to gatekeeper reading HTTP `200`) to eliminate false "not enabled" alerts when protection is active.

---

### Release Assets & SHA-256 Checksums (2026-12-02)

| File | Platform | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| `Little-Sailboat-v2.0.6-macOS.dmg` | macOS (Apple Silicon) | 210,465,143 B | `aa86975c2a22f7035c3781310f5a3a36e803ef98337d58b90189fd19ddb66ff5` |
| `Little-Sailboat-v2.0.6-Windows-Setup.exe` | Windows 10/11 (x64) | 187,684,476 B | `10e9553291965479e19c617b63ca350e25bfa60be2129b1e64af81e54983de02` |

See `SHA256SUMS.txt` in the release assets for full verification hashes.
