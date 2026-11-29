# Little Sailboat v2.0.5

### New Features
- Setup & Checkup Center: Configure and verify system and browser environments in one click, with four-layer restoration back to your initial state.
- Account Exit Locking & Anti-Teleportation: Set per-account exit policies (Same-City recommended, Fixed Single IP, or Same-Country), auto-match nodes on account switches, and prevent short-window cross-border jumps or IP collisions.
- Two-Stage Quota Protection: Consolidates browser and CLI usage tracking with a reminder below 20% and automatic pause protection below your safety threshold (default 10%).
- Background Sentinel: Continues blocking unprotected launches after closing the main window, and redirects accidental regular-browser visits to the isolated browser.

### Improvements & Fixes
- Fast External Proxy Disconnect Lock: Tightened liveness probing to 400ms for immediate gate closure on disconnects or node switches, with broader cleanup compatibility for external clients.
- Tighter Split Routing & Local DNS: Hardened leak-prevention rules in Smart Split while improving local resolution for internal and campus networks.

## Checksums (SHA-256)

| File | Platform | Size | SHA-256 |
| :--- | :--- | :--- | :--- |
| `Little-Sailboat-v2.0.5-macOS.dmg` | macOS (Apple Silicon) | 195,064,736 B | `11fb1c1d0d4a8d03f95f98e5d6a01d50c0c8b3eed975f611d5077f6592878dbd` |
| `Little-Sailboat-v2.0.5-Windows-Setup.exe` | Windows 10/11 (x64) | 187,515,679 B | `5f5c73129bfee9ceaeddbb53282c9fae6e24b685e3b9d6113a7f0dd88dc910c5` |

Full checksum manifest is attached in `SHA256SUMS.txt`.
