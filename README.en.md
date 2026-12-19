<div align="center">

<img src="docs/images/app-logo.png" alt="Little Sailboat" width="112" height="112" />

# Little Sailboat · 小帆船
### Isolated Security Harbor for Claude & Claude Code

Fail-closed by default: protect every Claude account.

[![macOS](https://img.shields.io/badge/macOS-v2.0.8-007AFF?style=flat-square&logo=apple)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.8)
[![Windows](https://img.shields.io/badge/Windows-v2.0.8-0078D6?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.8)
[![Release](https://img.shields.io/badge/Release-v2.0.8-brightgreen?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.8)

[简体中文](README.md) · [English](README.en.md) · [User Guide](docs/USER_GUIDE.en.md) · [Precautions & Privacy](docs/PRECAUTIONS.en.md) · [Issues](https://github.com/zhongyuanl/xiaofanchuan/issues)

</div>

---

## 1. Why Do Accounts Still Get Banned Even with a Proxy?

Almost every developer using Claude and Claude Code dreads seeing the same message: `Your account has been disabled`.

Mid-way through coding, or right after renewing Pro or Max, an account can be suspended without warning. There is rarely a clear reason, appeals mostly go nowhere, and months of history, paid subscriptions, and daily workflows vanish overnight.

Many users wonder: "My proxy was on the whole time. How did this still happen?"

Usually it is not because you forgot to turn on a proxy. It is because ordinary proxies cannot stop split-second leaks:
- A half-second node drop or switch lets the OS silently fall back to local broadband;
- Your browser routes through the proxy, while Claude Code CLI and its child processes (`git`, `curl`, scripts) bypass it;
- Your exit node is overseas, yet system timezone, DNS, or WebRTC exposes your real location;
- Clicking an auth link in chat or email opens it directly in your everyday browser unprotected;
- Multiple accounts share the same browser cache and exit IP, letting one flag affect the rest.

Until now, protecting an account usually meant choosing between two heavy workarounds:
- Cloud VPS / Remote Development: Anchors outbound traffic overseas with physical separation, but adds recurring server costs, remote latency during coding, and constant friction with local files and clipboards.
- Local Virtual Machines (VMware / Parallels): Runs locally with full OS isolation, but consumes heavy RAM, disk space, and battery, forcing you to boot and maintain a second OS every time you work.

Little Sailboat is built to solve this trade-off: no remote servers to rent, and no heavy VMs to boot. Right on your everyday macOS or Windows machine, it locks down every network path, environment signal, and account boundary that triggers risk controls, keeping native local speed without the constant anxiety.

---

## 2. How Little Sailboat Protects You End to End

### 2.1 One-Click Setup & Full Checkup
- Captures a snapshot of your original network settings on first launch, then configures and verifies both your system environment (timezone alignment, IPv6 and location isolation, CLI readiness) and browser environment (isolated sandbox, WebRTC/QUIC leak protection, extension setup) in one click.

### 2.2 Ready Out of the Box & Smart Routing
- Includes a built-in proxy core so you can import a subscription and start right away, with concurrent speed tests, 78+ country/region identification, and residential-node prioritization that avoids timeouts and high-risk datacenter routes.
- Also works alongside existing third-party proxy clients, monitoring connection status with one-click repair and locking the gate immediately if the external client drops.

### 2.3 Dual-Layer Fail-Closed Protection
- Local Physical Gatekeeper: Every Claude request must pass `127.0.0.1:17897` (verifying proxy liveness, compliant exit region, and timezone match) before proceeding. With 400ms health probes, any disconnect or node switch immediately closes the gate so traffic never falls back to local broadband.
- System Proxy + Virtual Adapter (TUN): Captures desktop apps, browsers, CLI child processes (`git`, `curl`, scripts), and DNS queries inside the encrypted tunnel while blocking UDP/QUIC and WebRTC leaks, with Smart Split (direct access for domestic and internal networks) and Full Global modes.

### 2.4 Isolated Tri-Terminal & Link Interception
- Manages Claude Desktop, an isolated sandbox browser, and Claude Code CLI terminals from one console, keeping session data strictly separated from everyday browser caches.
- Takes over `claude://` protocol links and login auth URLs (including clipboard detection) so accidental clicks in chat, email, or regular web pages open safely inside the isolated environment.

### 2.5 Account Isolation & Quota Guard
- Gives each account its own data directory, environment snapshot, and exit-locking policy (Same-City recommended, plus Fixed Single IP and Same-Country options). Switching accounts syncs the matching regional node and environment automatically, backed by multi-account IP overlap alerts and 24-hour anti-teleportation protection that only logs active Claude sessions.
- Combines browser extension and CLI usage tracking with anomaly filtering so you can monitor remaining quota per account in real time: a gentle reminder below 20%, and an automatic per-account pause at your safety threshold (default 10%, customizable) so long sessions never drain a cycle unexpectedly.

### 2.6 Background Sentinel & Clean Restore
- Even after you close the main window, the lightweight background Sentinel stays on guard to prevent accidental unprotected launches.
- Disabling protection or exiting automatically restores your network from snapshot so daily browsing stays unaffected, and Settings includes a four-layer one-click restore tool (system timezone & network, proxy & TUN, browser environment, CLI & protocol handlers) to return cleanly to your initial state anytime.

### 2.7 Safe iPhone Subscription Escort
- Offers dual paths (**Subscribe Safely via Apple iPhone** and **Subscribe Directly on Claude Web**): upgrade through Apple App Store gift cards without submitting a bank card directly to Claude, following the one-Apple-ID-per-Claude-account isolation rule.
- Guided 3-step escort workflow: **1. 3-Item Pre-Check** (clean Apple ID, manual city timezone & region alignment, official gift card) → **2. Leak-Proof Export** (generates an offline Clash Mi / Karing / Shadowrocket config that strips direct bypass rules and blocks IPv6 & QUIC UDP 443 leaks across all protocols including AnyTLS and multiline YAML subscriptions, with 3-minute privacy-veiled QR sharing or local YAML save) → **3. Exit IP Verification & 6-Step Accordion** (airplane mode + Wi-Fi only, verify identical exit IP before redeeming and subscribing).
- Built-in 4-tab handbook covering overseas Apple ID registration, 72-hour review precautions, Apple official refund workflow, and common hidden pitfalls.

---

## 3. Interface Overview

<div align="center">

### Passage Dashboard
Displays real-time exit status, fail-closed gatekeeper controls, 3D route visualization, and unified launch controls across all three target environments.

![Passage Dashboard](docs/images/passage.png?v=2.0.5-hd)

<br/>

### Proxy Environment & Subscription Management
Manages subscription sources, node inventories, latency benchmarks, and direct-routing rules.

![Proxy Environment](docs/images/environment-proxy.png?v=2.0.5-hd)

<br/>

### Environment & System Settings
Coordinates multi-account profiles, exit locking strategies, timezone alignment, background sentinel, and one-click restoration utilities.

![Settings Center](docs/images/settings.png?v=2.0.5-hd)

<br/>

### Safe iPhone Subscription Escort
Dual-entry subscription flow (Apple iPhone App Store gift card escort & Claude Web billing) plus offline leak-proof Clash Mi / Karing / Shadowrocket export.

![Safe Subscription Entry](docs/images/subscription-entry.png?v=2.0.8-hd)

<br/>

![Leak-Proof iPhone Profile Export](docs/images/subscription-ios-export.png?v=2.0.8-hd)

</div>

> 📌 Note: Subscription names, node labels, and network exits shown in the screenshots are example data for demonstration purposes.

---

## 4. Downloads & Integrity Verification (v2.0.8)

| Platform | Version | Packages | Minimum Requirements | Notes |
| :--- | :--- | :--- | :--- | :--- |
| macOS | v2.0.8 | [Little-Sailboat-v2.0.8-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.8/Little-Sailboat-v2.0.8-macOS.dmg) | Apple Silicon (M Series), macOS 13.0 or later | Built-in English / Chinese switch |
| Windows | v2.0.8 | [Little-Sailboat-v2.0.8-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.8/Little-Sailboat-v2.0.8-Windows-Setup.exe) | Windows 10 / 11 64-bit | Standard setup wizard, built-in English / Chinese switch |

macOS Installation: Mount the DMG image and drag Little Sailboat into Applications. Because this release uses ad-hoc signing, if Gatekeeper prompts on first launch, open System Settings → Privacy & Security and select Open Anyway. Package checksums can be verified via [SHA256SUMS.txt](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.8/SHA256SUMS.txt).

---

## 5. Three-Step Setup

```mermaid
flowchart LR
    Step1["1. Import & One-Click Checkup<br/>(Configure proxy, system & browser)"]
    Step2["2. Verify & Enable Guard<br/>(Confirm reachability, region & gatekeeper)"]
    Step3["3. Launch All Three<br/>(Desktop / Sandbox Browser / Claude Code CLI)"]

    Step1 --> Step2 --> Step3
```

1. Import & One-Click Checkup: Under Environment → Proxy, import a subscription (or connect an external client), then run Setup & Checkup to prepare your system and browser in one click.
2. Verify & Enable Guard: Confirm proxy reachability, exit compliance, and no warnings on the dashboard, then enable Security Guard.
3. Launch All Three: Launch Claude Desktop, the isolated browser, or Claude Code CLI directly from the dashboard.

---

## 6. Compliance & Design Guidelines

- Neutral Client Tooling: Little Sailboat is strictly a client-side network environment and launch management tool. It does not provide, host, or sell network proxies, subscriptions, or third-party accounts.
- Non-Invasive Enforcement: Flow control applies only to designated local ports and managed child processes, preventing accidental direct bypass without modifying core system files.
- Snapshot Protection: Every configuration change is backed by a snapshot to protect your personal setup and credentials. See [Precautions & Privacy](docs/PRECAUTIONS.en.md).

---

## 7. Acknowledgments

Little Sailboat references or integrates the following open-source projects:
- [Mihomo](https://github.com/MetaCubeX/mihomo): Proxy core and networking protocol stack.
- [CCBaga](https://github.com/liseami/CCBaga): Regional dictionaries and geolocation matching logic.
- [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev): Cross-platform desktop service patterns and engineering practices.

Full licensing terms are detailed in [LICENSE](LICENSE.md), [References & Licenses](docs/REFERENCES.en.md), and [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
