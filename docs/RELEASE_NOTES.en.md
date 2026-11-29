# Little Sailboat v2.0.5 Release Notes

Version `v2.0.5` aligns macOS and Windows onto a unified release baseline with shared core arbitration, hardened fail-closed networking, and standardized packaging.

## Summary of Changes

1. Cross-Platform Shared Core & Windows Upgrade
- Introduced `sailboat-core` to share quota arbitration and fault-isolation logic across macOS and Windows.
- Upgraded Windows to a modular Rust + WebView2 architecture with a standard NSIS setup installer, zero-UAC helper service, 78+ region matching, cross-subscription switching, and internal/campus split-DNS support.

2. Fail-Closed Gatekeeper & Fast External Probe (400ms)
- Standardized strict pre-open gatekeeper checks (`127.0.0.1:17897`) and immediate gate closure upon external proxy disconnects or node changes.
- Synchronized `find-process-mode: strict` and `IN-TYPE,TUN` process bypass rules across both platforms.

3. Account-Aware Switching & Privacy Control
- Account switches automatically route to matching regional nodes and preserve per-account environment snapshots.
- Verified background Sentinel protection and immediate opt-out for anonymous usage statistics across both platforms.

## Checksums (SHA-256)

- `Little-Sailboat-v2.0.5-macOS.dmg` / `小帆船-v2.0.5-macOS.dmg`: `7478579362af2d4734bbe0a660f515315a4446437019b67f44b0d0de3d07b7ef` (210,405,761 B)
- `小帆船-v2.0.5-macOS.zip`: `6c49e7d46e9194e456973f1ca8b84ab9ea370de74b0f2b4f27f1a0999d1b6815` (196,045,202 B)
- `Little-Sailboat-v2.0.5-Windows-Setup.exe` / `小帆船-v2.0.5-Windows-Setup.exe`: `6b12b14b1ee9c8e6cb17354d04a03a771362fb508772602c72e3331c098ee0e7` (186,484,091 B)
