<div align="center">

<img src="docs/images/app-logo.png" alt="Little Sailboat" width="112" height="112" />

# Little Sailboat · 小帆船
### Isolated Security Harbor for Claude & Claude Code

Fail-closed network isolation and environment governance across macOS and Windows.

[![macOS](https://img.shields.io/badge/macOS-v2.0.5-007AFF?style=flat-square&logo=apple)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Windows](https://img.shields.io/badge/Windows-v2.0.5-0078D6?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Release](https://img.shields.io/badge/Release-v2.0.5-brightgreen?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)

[简体中文](README.md) · [English](README.en.md) · [User Guide](docs/USER_GUIDE.en.md) · [Precautions & Privacy](docs/PRECAUTIONS.en.md) · [Issues](https://github.com/zhongyuanl/xiaofanchuan/issues)

</div>

---

## 1. Why Dedicated Environment Governance Matters

As Claude Desktop, web sessions, and Claude Code CLI become everyday development tools, more individual developers and teams encounter sudden account restrictions even while a proxy appears turned on. These incidents usually happen silently beneath the surface: the operating system falling back to local broadband during brief proxy hiccups, CLI subprocesses (`git`, `curl`, scripts, extensions) bypassing standard HTTP proxy settings, timezone or DNS signals revealing your real location, and multiple accounts sharing browser caches.

Two conventional workarounds are commonly used today, each with clear trade-offs:

1. Cloud VPS / Remote Development
- Pros: Keeps outbound traffic anchored overseas and physically separated from your local computer.
- Cons: Incurs ongoing server rental and maintenance costs; adds remote latency during coding and browsing; makes local project files, clipboards, and toolchains cumbersome to work with.

2. Local Virtual Machines (VMware / Parallels)
- Pros: Runs locally with full OS-level isolation without relying on remote hosts.
- Cons: Consumes heavy RAM, disk space, and battery; requires booting and maintaining an entire second operating system every time you work.

Little Sailboat offers a lightweight third option directly on your everyday macOS or Windows computer: without renting remote servers or booting heavy VMs, it combines one-click pre-launch setup, a fail-closed local gatekeeper, virtual adapter capture, tri-terminal isolation, and clean exit restoration so every session stays controlled from start to finish at native local speed.

---

## 2. How Little Sailboat Protects Your Session

1. One-Click Pre-Launch Setup & Full Checkup
- Captures a snapshot of your original network settings on first launch, then configures and verifies both your system environment (timezone alignment, IPv6 and location isolation, CLI/protocol readiness) and browser environment (isolated sandbox, WebRTC/QUIC leak protection, extension readiness) in one click.

2. Ready Out of the Box & Smart Routing
- Built-in Proxy Core: No extra third-party proxy client required—import a subscription to start right away, with concurrent speed checks, 78+ country/region identification, and residential-node scoring that avoids timeouts and high-risk datacenter routes.
- External Client Compatibility: Works alongside existing third-party proxy clients with automated status checks, one-click repair, and immediate gate closure if the external client disconnects.

3. Local Physical Gatekeeper + System Proxy & Virtual Adapter (TUN)
- Every managed Claude entry passes through the local checkpoint (`127.0.0.1:17897`), which stays locked until proxy liveness, exit region compliance, and timezone checks all pass. Fast 400ms health probing locks the gate immediately on disconnects or node switches so traffic never falls back to local broadband.
- Combines OS system proxy settings with a system-level TUN adapter to keep desktop apps, browsers, CLI subprocesses (`git`, `curl`, scripts), and DNS queries inside the encrypted tunnel while blocking UDP/QUIC and WebRTC leaks, with Smart Split (direct access for domestic and internal/campus networks) and Full Global modes.

4. Isolated Tri-Terminal & Link Interception
- Manages Claude Desktop, an isolated sandbox browser, and Claude Code CLI terminals from one console, keeping session caches strictly separate from everyday browsing.
- Intercepts `claude://` protocol links and login auth URLs (including clipboard detection) so accidental clicks in chat apps, emails, or regular pages open inside the isolated environment rather than an unprotected browser.

5. Multi-Account Isolation, Exit Locking & Two-Stage Quota Guard
- Gives each account an isolated data directory, environment snapshot, and configurable exit policy (Same-City recommended, Fixed Single IP, or Same-Country). Switching accounts selects the matching regional node automatically, backed by multi-account IP overlap alerts and 24-hour anti-teleportation checks triggered only when actual Claude sessions begin.
- Consolidates browser extension and CLI rate-limit telemetry with jump filtering to show live remaining quota per account, delivering a gentle reminder below 20% and automatically pausing the account at your safety threshold (default 10%, adjustable).

6. Background Sentinel & Clean Four-Layer Restore
- A lightweight background Sentinel stays active even after you close the main console, blocking accidental unprotected launches.
- Stopping protection or exiting restores your prior network snapshot automatically so everyday browsing remains unaffected, while Settings also offers a four-layer one-click restore utility (system timezone & network, proxy & TUN, browser environment, CLI & protocol handlers).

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

</div>

> 📌 Note: Subscription names, node labels, and network exits shown in the screenshots are example data for demonstration purposes.

---

## 4. Downloads & Integrity Verification (v2.0.5)

| Platform | Version | Packages | Minimum Requirements | Notes |
| :--- | :--- | :--- | :--- | :--- |
| macOS | v2.0.5 | [Little-Sailboat-v2.0.5-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-macOS.dmg) | Apple Silicon (M Series), macOS 13.0 or later | Built-in English / Chinese language switch |
| Windows | v2.0.5 | [Little-Sailboat-v2.0.5-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-Windows-Setup.exe) | Windows 10 / 11 64-bit | Standard setup wizard, built-in English / Chinese switch |

macOS Installation: Mount the DMG image and drag Little Sailboat into Applications. Because this release uses ad-hoc signing, if Gatekeeper prompts on first launch, open System Settings → Privacy & Security and select Open Anyway. Package checksums can be verified via [SHA256SUMS.txt](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/SHA256SUMS.txt).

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
