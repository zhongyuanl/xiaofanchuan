<div align="center">

<img src="docs/images/app-logo.png" alt="Little Sailboat" width="112" height="112" />

# Little Sailboat (小帆船)
### Client-Side Execution Environment Governance & Security Console for Claude & Claude Code

Unified fail-closed security orchestration across macOS (Swift 6) and Windows (Rust + WebView2).

[![macOS](https://img.shields.io/badge/macOS-v2.0.5-007AFF?style=flat-square&logo=apple)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Windows](https://img.shields.io/badge/Windows-v2.0.5-0078D6?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Architecture](https://img.shields.io/badge/Architecture-Swift_6_%7C_Rust-FA7343?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan)
[![Release](https://img.shields.io/badge/Release-v2.0.5-brightgreen?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)

[简体中文](README.md) · [English](README.en.md) · [User Guide](docs/USER_GUIDE.en.md) · [Precautions & Privacy](docs/PRECAUTIONS.en.md) · [Issues](https://github.com/zhongyuanl/xiaofanchuan/issues)

</div>

---

## 1. Background & Threat Model

During active usage of Claude Desktop, web clients, and Claude Code (CLI), client networking and host environment signals face several recurring risks:

- Silent Fallback on Disconnect: When an upstream proxy drops or an external client exits, host operating systems tend to silently revert to the default physical network interface, exposing the real public IP address.
- CLI Subprocess Bypass: Child processes spawned by Claude Code—such as git, curl, npx, uvx, and Model Context Protocol (MCP) binaries—often ignore HTTP proxy environment variables and dispatch traffic directly via kernel paths.
- Contradictory Environment Signatures: An overseas exit IP paired with a mismatched host timezone, local ISP DNS queries, or WebRTC broadcasts creates detectable inconsistencies.
- Session Cross-Contamination & Exit Drift: Sharing daily browser cookies with AI sessions or rapidly switching distant geopolitical exit regions triggers automated anomaly flags.

Little Sailboat consolidates fail-closed gatekeeping, dual-substrate traffic governance, isolated process launching, and background sentinel protection into a unified client console.

---

## 2. Core Architecture & v2.0.5 Capabilities

### 2.1 Fail-Closed Local Gatekeeper (127.0.0.1:17897)
- Managed clients route through a local verification gateway that blocks traffic by default until proxy liveness, exit IP compliance, and timezone checks pass.
- Fast Disconnect Protection: Both builtin node switches and external proxy disconnects (probed at high frequency) immediately close the gate to eliminate unproxied fallback.

### 2.2 Dual-Substrate Network Interception (System Proxy + TUN)
- Simultaneously engages OS system proxy endpoints and a kernel-level TUN virtual adapter so desktop apps, browsers, CLI subprocesses, DNS queries, and UDP/QUIC traffic remain governed.
- Supports Smart Split (direct routing for domestic services and internal/campus networks) and Full Global routing modes.

### 2.3 Dual-Engine Orchestration & Regional Matching
- Builtin Mihomo Core: Supports subscription import, concurrent latency benchmarking, residential preference scoring, and 78+ country/region node classification.
- External Client Compatibility: Integrates with third-party proxy clients, detects active physical adapters, repairs proxy parameters, and enforces fast gate lock on external disconnects.

### 2.4 Sandboxed Tri-Terminal Launching & Background Sentinel
- Manages Claude Desktop, a dedicated isolated browser profile, and Claude Code CLI terminals from one console.
- A lightweight background Sentinel continues guarding against accidental direct launches even after the main application exits.

### 2.5 Multi-Account Isolation & Anti-Teleportation
- Maintains isolated profile directories and per-account environment snapshots; switching accounts automatically switches to a matching regional proxy node when enabled.
- 24-hour anti-teleportation checks correlate active Claude sessions rather than idle node tests, with configurable exit-strategy boundaries.

### 2.6 Cross-Platform Parity & Privacy Governance
- Core quota arbitration and safety rules are unified in a shared Rust core (sailboat-core). macOS is built natively with Swift 6 / SwiftUI; Windows is built with Rust / WebView2, a standard NSIS installer, and a zero-UAC helper service.
- Privacy-First Telemetry: Collects no accounts, prompts, subscriptions, or raw IP addresses, and includes an immediate opt-out toggle in the Privacy Policy dialog.

---

## 3. Interface Overview

<div align="center">

### Passage Dashboard
Displays real-time exit status, fail-closed gatekeeper controls, 3D route visualization, and unified launch controls across all three target environments.

![Passage Dashboard](docs/images/passage.png?v=2.0.5)

<br/>

### Proxy Environment & Subscription Management
Manages subscription sources, node inventories, latency benchmarks, and direct-routing rules.

![Proxy Environment](docs/images/environment-proxy.png?v=2.0.5)

<br/>

### Environment & System Settings
Coordinates multi-account profiles, exit locking strategies, timezone alignment, background sentinel, and one-click restoration utilities.

![Settings Center](docs/images/settings.png?v=2.0.5)

</div>

> 📌 Note: Subscription names, node labels, and network exits shown in the screenshots are example data for demonstration purposes.

---

## 4. Distribution & Integrity Verification (v2.0.5)

| Platform | Version | Packages | Minimum Requirements | Notes |
| :--- | :--- | :--- | :--- | :--- |
| macOS | v2.0.5 | [Little-Sailboat-v2.0.5-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-macOS.dmg) · [ZIP Archive](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/%E5%B0%8F%E5%B8%86%E8%88%B9-v2.0.5-macOS.zip) | Apple Silicon (M Series), macOS 13.0 or later | Native Swift 6 build with styled DMG installer |
| Windows | v2.0.5 | [Little-Sailboat-v2.0.5-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-Windows-Setup.exe) | Windows 10 / 11 64-bit | Standard NSIS setup with WebView2 and helper service |

macOS Installation: Mount the DMG image and drag Little Sailboat into Applications. Because this release uses ad-hoc signing, if Gatekeeper prompts on first launch, open System Settings → Privacy & Security and click Open Anyway. Package checksums can be verified via [SHA256SUMS.txt](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/SHA256SUMS.txt).

---

## 5. Standard Operational Workflow

```mermaid
flowchart LR
    Step1["1. Connect Ingress<br/>(Import subscription or select external proxy)"]
    Step2["2. Automated Verification<br/>(Gatekeeper, timezone, and exit compliance)"]
    Step3["3. Managed Execution<br/>(Launch Desktop / Sandbox Browser / CLI)"]

    Step1 --> Step2 --> Step3
```

1. Connect Ingress: Under Environment → Proxy, import a subscription or configure an external proxy port.
2. Automated Verification: Confirm proxy reachability, exit compliance, and timezone alignment.
3. Managed Execution: Enable Security Guard and launch Claude Desktop, the isolated browser, or Claude Code CLI from the console.

---

## 6. Regulatory Stance & Design Guidelines

- Neutral Client Tooling: Little Sailboat is strictly a client-side environment governance and launch orchestration console. It does not provide, host, or sell network proxies, subscriptions, or third-party accounts.
- Non-Invasive Enforcement: Flow control applies strictly to designated local ports and managed child processes without deploying unauthorized kernel modifications.
- Asset Protection: Configuration changes are protected with snapshots. Refer to [Precautions & Privacy](docs/PRECAUTIONS.en.md).

---

## 7. Citations & Attribution

Little Sailboat references and incorporates open-source engineering solutions:
- [Mihomo](https://github.com/MetaCubeX/mihomo): Proxy core and networking protocol implementation.
- [CCBaga](https://github.com/liseami/CCBaga): Regional dictionaries and geopolitical matching logic.
- [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev): Cross-platform desktop service patterns.

Full licensing terms are detailed in [LICENSE](LICENSE.md), [References & Licenses](docs/REFERENCES.en.md), and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
