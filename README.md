<div align="center">

<img src="docs/images/app-logo.png" alt="小帆船 Little Sailboat" width="112" height="112" />

# 小帆船 · Little Sailboat
### 面向 Claude 与 Claude Code 的客户端运行环境治理与安全护航控制台
### Client-Side Environment Governance & Security Harbor for Claude & Claude Code

为桌面端、安全浏览器与命令行终端提供可核验、默认阻断（Fail-Closed）的隔离运行环境。  
Providing a verifiable, fail-closed execution boundary across Claude Desktop, sandboxed web sessions, and Claude Code CLI.

[![macOS](https://img.shields.io/badge/macOS-v2.0.5-007AFF?style=flat-square&logo=apple)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Windows](https://img.shields.io/badge/Windows-v2.0.5-0078D6?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Architecture](https://img.shields.io/badge/Architecture-Swift_6_%26_Rust-FA7343?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan)
[![Release](https://img.shields.io/badge/Release-v2.0.5-brightgreen?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)

[🇨🇳 简体中文](#-简体中文) · [🇺🇸 English](#-english) · [使用指南](docs/使用指南.md) · [注意事项与隐私说明](docs/注意事项与隐私说明.md) · [问题反馈](https://github.com/zhongyuanl/xiaofanchuan/issues)

</div>

---

## 🇨🇳 简体中文

### 一、 问题背景与风险模型

在日常使用 Claude 桌面端、网页端及 Claude Code 命令行工具时，账号触发异常封控往往并非单一原因所致，而是操作系统底层网络与环境特征在无感状态下发生偏离：

1. 断线回落风险（Silent Fallback）：当代理节点抖动或外部客户端意外退出时，操作系统通常会静默切回本地宽带，使请求直接暴露真实公网地址。
2. 命令行子进程旁路泄漏：Claude Code 在执行任务时会派生 git、curl、npx、uvx 及各类扩展工具（MCP）子进程，部分工具不读取常规系统代理设置，容易绕过代理直连目标服务器。
3. 环境特征不一致：出口网络位于海外，但本地系统时区、域名解析（DNS）或浏览器底层通信协议（WebRTC）仍反映本地物理位置，形成前后矛盾的访问记录。
4. 多账号与会话混用：日常浏览与开发会话共用同一浏览器缓存，或短时间内跨地区频繁切换节点，容易被风控系统识别为异常登录或跨区瞬移。

小帆船（Little Sailboat）通过「本地物理水闸 + 双底座网络接管 + 独立三端隔离 + 后台哨兵」四层机制，将上述隐患收拢到单一受控的桌面控制台中进行统一治理。

---

### 二、 核心架构与关键机制（v2.0.5 双端对齐）

1. 默认阻断型本地水闸（127.0.0.1:17897，Fail-Closed）
- 原理说明：小帆船在本地建立一道强制检查关卡。只有当代理连通、出口地址合规、时区与防泄漏检查全部通过后，水闸才会放行请求。
- 断线零漏流：无论内置代理切换节点，还是外置代理意外断开（支持毫秒级快速探活与断线即时闭闸），水闸都会在第一时间切断受控通道，宁可暂时断网也绝不回落到本地直连。

2. 系统代理与虚拟网卡双底座接管（System Proxy + TUN）
- 同时启用系统级代理与内核级虚拟网卡（TUN），确保不仅桌面应用和浏览器受控，命令行终端、子进程与系统域名解析也统一经过加密隧道，并拦截易泄漏真实地址的 UDP/QUIC 与 WebRTC 流量。
- 支持「智能分流」与「全量出海」两种模式：智能分流下国内常用网站与校园/内网地址走本地解析与直连访问；全量出海下全部流量统一走加密隧道。

3. 内置专核与外部客户端双引擎兼容
- 内置 Mihomo 代理核心：支持订阅源导入、单节点与多节点并发测速、自动优选与 78 个以上国家或地区的节点自动识别。
- 外部代理无缝协同：兼容用户已有的外部代理软件，提供系统代理状态检测与一键修复能力，并在外部客户端断开时及时闭闸提醒。

4. 三端独立沙盒与后台安全哨兵
- 统一管理 Claude 官方桌面端、内置独立安全浏览器与 Claude Code 命令行终端。安全浏览器使用完全独立的配置文件与缓存目录，与日常浏览器彻底隔离。
- 全天候安全哨兵（Sentinel）：即使主程序关闭退出，后台轻量哨兵仍持续值守，拦截未经护航直接打开受控客户端的行为，避免因误操作造成裸连。

5. 多账号隔离、切号自动切节点与 24 小时防瞬移保护
- 每个账号拥有独立的数据目录与环境快照；切换账号时可自动切换至目标账号对应地区的代理节点并同步环境状态。
- 只有真正发起 Claude 会话才计入位置变更记录，配合出口策略分级控制与 24 小时防瞬移校验，避免测速或日常切节点触发误判。

6. 共享核心与双端一致体验（macOS & Windows v2.0.5）
- 核心额度仲裁与防崩溃规则由共享纯核（sailboat-core）统一保障；macOS 版采用原生 Swift 6 构建，Windows 版采用 Rust 与 WebView2 构建并提供标准安装向导及日常免提权弹窗（0-UAC）体验。
- 隐私透明：不采集账号、邮箱、订阅、节点名称、对话内容或原始 IP；隐私政策页提供可随时关闭的匿名使用统计开关，关闭后立即停止上报。

---

### 三、 界面概览

<div align="center">

#### 通行控制中心
集中展示当前出口位置、安全水闸状态与三端一键启动入口，支持 3D 点阵地球仪交互查看出境路径。

![通行控制中心](docs/images/passage.png?v=2.0.5)

<br/>

#### 代理环境与订阅管理
支持内置代理与外部客户端切换、订阅源管理、节点延迟测试及直连规则配置。

![代理环境](docs/images/environment-proxy.png?v=2.0.5)

<br/>

#### 环境配置与设置中心
统一管理多账号档案、出口锁定策略、系统时区校准、后台哨兵及环境还原工具。

![设置中心](docs/images/settings.png?v=2.0.5)

</div>

> 📌 注：界面截图中展示的订阅名称、节点标签及网络出口均为用于演示的示例数据。

---

### 四、 获取与安装（v2.0.5）

| 平台 | 版本 | 安装包 | 运行环境要求 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| macOS | v2.0.5 | [Little-Sailboat-v2.0.5-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-macOS.dmg) · [小帆船-v2.0.5-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/%E5%B0%8F%E5%B8%86%E8%88%B9-v2.0.5-macOS.dmg) · [ZIP 压缩包](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/%E5%B0%8F%E5%B8%86%E8%88%B9-v2.0.5-macOS.zip) | Apple Silicon (M 系列芯片)，macOS 13.0 及更高版本 | 原生 Swift 6 架构，带引导式 DMG 安装界面 |
| Windows | v2.0.5 | [Little-Sailboat-v2.0.5-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-Windows-Setup.exe) · [小帆船-v2.0.5-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/%E5%B0%8F%E5%B8%86%E8%88%B9-v2.0.5-Windows-Setup.exe) | Windows 10 / 11 64 位操作系统 | 标准安装向导，内置 WebView2 运行支持与轻服务免提权 |

说明：
- macOS 首次打开如遇系统提示未公证，请前往「系统设置 → 隐私与安全性」点击「仍要打开」。
- 所有发布包均可通过发布页的 [SHA256SUMS.txt](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/SHA256SUMS.txt) 核对文件哈希值，确保下载完整且未被篡改。

---

### 五、 基本使用流程

```mermaid
flowchart LR
    Step1["1. 接入网络<br/>(导入订阅源或连接外部客户端)"]
    Step2["2. 环境核验<br/>(校验出口归属、时区与水闸状态)"]
    Step3["3. 安全启动<br/>(由控制台启动桌面端 / 安全浏览器 / 终端)"]

    Step1 --> Step2 --> Step3
```

1. 接入网络：在「环境 → 代理环境」导入订阅源，或选择已有的外部代理软件并确认端口。
2. 环境核验：在首页确认代理连通、出口地区合规且无异常警告。
3. 安全启动：点击「开启安全护航」后，通过首页按钮启动 Claude 桌面端、独立安全浏览器或 Claude Code 终端。

---

## 🇺🇸 English

### 1. Background & Threat Model

Unexpected account restrictions when using Claude Desktop, web sessions, or Claude Code CLI frequently stem from silent shifts in host networking and environmental signals:

1. Silent Fallback on Disconnect: When a proxy tunnel drops or an external client closes, operating systems commonly revert to the default physical interface, exposing the user's real IP address.
2. CLI Subprocess Bypass: Tools invoked by Claude Code (such as git, curl, npx, uvx, and MCP servers) may ignore standard HTTP proxy environment variables and connect directly at the kernel level.
3. Contradictory Environment Signals: Overseas exit IPs paired with mismatched system timezones, local ISP DNS queries, or WebRTC broadcasts create detectable inconsistencies.
4. Cross-Session Contamination: Sharing daily browser cookies or switching distant exit regions rapidly triggers automated anomaly checks.

Little Sailboat consolidates fail-closed gatekeeping, dual-substrate traffic governance, isolated tri-terminal launching, and background sentinel protection into a unified client console.

---

### 2. Core Architecture & v2.0.5 Capabilities

1. Fail-Closed Local Gatekeeper (127.0.0.1:17897)
- Managed clients route through a local verification gateway that blocks outbound traffic by default until proxy liveness, exit region compliance, and timezone checks pass.
- Fast disconnect protection: Both builtin node switches and external proxy disconnects immediately close the gate, preventing unproxied fallback.

2. Dual-Substrate Interception (System Proxy + TUN)
- Combines OS system proxy configuration with a kernel-level TUN virtual adapter so desktop apps, browsers, CLI subprocesses, DNS queries, and UDP/QUIC traffic remain governed.
- Offers Smart Split (direct access for domestic and internal/campus networks) and Full Global routing modes.

3. Builtin Core & External Client Compatibility
- Embedded Mihomo core with subscription parsing, concurrent latency benchmarking, residential preference scoring, and 78+ region classification.
- External proxy compatibility with fast health probing, interface repair, and live disconnect detection.

4. Tri-Terminal Sandboxing & Background Sentinel
- Unified launch management for Claude Desktop, an isolated embedded browser, and Claude Code CLI.
- A lightweight background Sentinel guards against accidental direct launches even after the main console exits.

5. Multi-Account Isolation & Anti-Teleportation
- Per-account isolated directories and environment snapshots; switching accounts automatically selects a matching regional proxy node when enabled.
- 24-hour anti-teleportation guard tracks active Claude sessions rather than idle node checks.

6. Dual-Platform Parity & Privacy Governance
- Core arbitration logic is unified via a shared Rust core (sailboat-core). macOS runs natively on Swift 6; Windows runs on Rust + WebView2 with a standard installer and zero-UAC helper service.
- Privacy-first telemetry: Never collects accounts, prompts, subscriptions, or raw IP addresses, and provides an immediate opt-out toggle in the Privacy Policy dialog.

---

### 3. Downloads & Integrity Verification (v2.0.5)

| Platform | Version | Packages | Requirements | Notes |
| :--- | :--- | :--- | :--- | :--- |
| macOS | v2.0.5 | [Little-Sailboat-v2.0.5-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-macOS.dmg) · [ZIP Archive](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/%E5%B0%8F%E5%B8%86%E8%88%B9-v2.0.5-macOS.zip) | Apple Silicon (M Series), macOS 13.0+ | Native Swift 6 build with styled DMG installer |
| Windows | v2.0.5 | [Little-Sailboat-v2.0.5-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-Windows-Setup.exe) | Windows 10 / 11 64-bit | Standard NSIS setup with WebView2 and helper service |

Integrity checksums are published in [SHA256SUMS.txt](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/SHA256SUMS.txt).

---

## 🛡️ 合规说明与设计准则 · Compliance & Philosophy

- 纯净辅助定位：小帆船属于纯粹的客户端网络环境治理与启动调度工具。本项目不提供、不内置、亦不销售任何网络节点、代理服务或第三方商业账号。使用人员应自行准备合规网络环境。
- 非侵入式受控：本地断流水闸仅对受控端口及由小帆船拉起的进程实施流控，杜绝意外旁路直连，不包含非法的系统核心修改行为。
- 配置资产安全：对所有配置文件变更实施快照保护机制，保障开发者的个性化配置与凭据安全。详见 [注意事项与隐私说明](docs/注意事项与隐私说明.md)。

---

## 🤝 致谢与引用说明 · Acknowledgments

本项目在工程实现中参考并集成了以下开源项目：
- [Mihomo](https://github.com/MetaCubeX/mihomo)：代理内核与网络协议栈实现。
- [CCBaga](https://github.com/liseami/CCBaga)：区域字典与地理代码匹配逻辑。
- [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)：跨平台桌面客户端服务模式与工程实践参考。

完整许可范围详见 [LICENSE](LICENSE.md)，依赖项来源与版权声明详见 [参考项目与许可](docs/参考项目与许可.md) 以及 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
