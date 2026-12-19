# Little Sailboat User Guide

**[简体中文](使用指南.md) | [English](USER_GUIDE.en.md)**

This guide applies to Little Sailboat v2.0.8 (macOS and Windows).

## 1. Download and Installation

- **macOS** (Apple Silicon M series, macOS 13.0 or later): Download `Little-Sailboat-v2.0.8-macOS.dmg`, open it, and drag Little Sailboat into Applications. If macOS Gatekeeper prompts on first launch, open System Settings → Privacy & Security and click Open Anyway.
- **Windows** (Windows 10 / 11 64-bit): Download `Little-Sailboat-v2.0.8-Windows-Setup.exe` and complete the setup wizard (includes a lightweight helper service so everyday proxy switches do not repeatedly ask for administrator elevation).
- Built-in English and Chinese switching is available anytime under Settings.

## 2. Three-Step Quick Start

### Step 1: Connect Your Network and Choose a Routing Mode
Open Environment → Proxy Environment on the left sidebar:
- **Built-in Proxy (Recommended)**: Add or import your subscription directly. The app automatically identifies country/region attributes and supports concurrent speed testing with residential-node prioritization.
- **External Proxy**: If you prefer an existing third-party proxy client, switch to External Proxy and enter its listening port. If system proxy settings are not active yet, click One-Click Repair.
- **Routing Mode**: Smart Split is recommended for daily work (direct access for domestic sites and corporate/campus intranets); switch to Full Global when complete traffic isolation is needed.

### Step 2: One-Click Setup & Checkup
Click Setup & Checkup in the upper-right corner of the Environment view, run one-click configuration to prepare your system environment (timezone alignment, IPv6 and location isolation, CLI readiness) and browser environment (isolated sandbox and leak protection), and verify all 4 checks pass.

### Step 3: Enable Security Guard and Launch Claude
Switch back to Guard on the left sidebar, confirm your exit country/region looks compliant without warnings, turn on Security Guard, and launch **Claude Desktop**, **Safe Browser**, or **Claude Code CLI** directly from the launch cards.

## 3. Everyday Features

- **Safe iPhone Subscription Escort**: Open **Subscribe** on the left sidebar to launch the 3-step Apple App Store gift-card escort wizard, export an offline leak-proof Clash Mi / Karing / Shadowrocket config (supporting `AnyTLS` and multiline YAML subscriptions), verify matching exit IP under Wi-Fi + Airplane Mode, and consult the built-in 4-tab Apple ID registration and refund guide.
- **Multi-Account & Exit Locking Policies**: Add multiple accounts under Settings → Accounts and configure each account's exit policy (Same-City recommended, Fixed Single IP, or Same-Country). Switching accounts automatically selects the matching regional node and syncs the environment.
- **Two-Stage Quota Guard**: Once connected via the web extension or CLI, the bottom-left account badge shows your live remaining quota, reminds you below 20%, and pauses the account automatically below your threshold (default 10%, adjustable) to prevent accidental overruns.
- **Background Sentinel & Link Interception**: Even after closing the main window, the background Sentinel continues blocking unproxied direct launches and redirects accidental Claude auth clicks from regular browsers or chat apps into Safe Browser.
- **Custom Direct Rules**: If specific domestic sites or internal networks fail to open under Smart Split, paste the URL directly under Environment → Proxy Environment → Direct Rules.
- **VSCode / IDE Extension Protection**: When Little Sailboat's Built-in Proxy (System Proxy + TUN) and Security Guard are active, traffic from the official Claude Code extension in VSCode (`anthropic.claude-code`) is routed through the same protected channel and covered by the kill-switch gatekeeper.
- **`cc-switch` Configuration Conflict Notice**: If you also use `cc-switch` or similar tools to switch third-party or domestic models, do not share the same `~/.claude/settings.json` file with official Claude accounts protected by Little Sailboat (Little Sailboat automatically strips non-official `ANTHROPIC_BASE_URL` entries on launch and during Post-Ban Remediation to prevent accidental relay routing).

## 4. Stopping, Restoring, and Uninstalling

- **Pause or Exit**: Turning off Security Guard or quitting the app automatically restores your prior system proxy and network snapshot so everyday browsing continues unaffected.
- **Four-Layer One-Click Restore**: Before reinstalling or retiring the app, run One-Click Restore in Settings to cleanly reset system timezone and network, proxy, browser, and CLI settings back to their initial state.
- **Uninstall**: On macOS, move Little Sailboat from Applications to Trash; on Windows, run the standard uninstaller from Installed Apps / Control Panel.

## 5. FAQ

- **macOS says the developer cannot be verified?** This build is locally signed. Open System Settings → Privacy & Security and click Open Anyway instead of disabling system security protections.
- **Why did web pages or the CLI stop connecting during a node switch?** That is the local fail-closed gatekeeper protecting your session. Access resumes automatically once the proxy stabilizes on a compliant exit region.
- **Visiting Claude in a regular browser shows an interception prompt?** Background Sentinel is preventing an unprotected direct connection. Continue through Little Sailboat or the prompt into Safe Browser.
- **Where can I get updates or report issues?** Download installers on the [Releases](https://github.com/zhongyuanl/xiaofanchuan/releases) page or submit feedback on [Issues](https://github.com/zhongyuanl/xiaofanchuan/issues).
