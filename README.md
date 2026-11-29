<div align="center">

<img src="docs/images/app-logo.png" alt="小帆船 Little Sailboat" width="112" height="112" />

# 小帆船 · Little Sailboat
### 专为 Claude 与 Claude Code 打造的独立安全工作区
### Isolated Security Harbor for Claude & Claude Code

代理一断就自动停流，不让真实网络在后台悄悄露底。  
Fail-closed network isolation and environment governance across macOS and Windows.

[![macOS](https://img.shields.io/badge/macOS-v2.0.5-007AFF?style=flat-square&logo=apple)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Windows](https://img.shields.io/badge/Windows-v2.0.5-0078D6?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Release](https://img.shields.io/badge/Release-v2.0.5-brightgreen?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)

[🇨🇳 简体中文](#-简体中文) · [🇺🇸 English](#-english) · [使用指南](docs/使用指南.md) · [注意事项与隐私说明](docs/注意事项与隐私说明.md) · [问题反馈](https://github.com/zhongyuanl/xiaofanchuan/issues)

</div>

---

## 🇨🇳 简体中文

### 一、 为什么需要专门的运行环境治理？

随着 Claude 桌面端、网页版与 Claude Code 命令行成为日常高频开发工具，越来越多个人开发者与团队遇到“明明挂着代理，账号还是突然受限”的问题。这通常源于电脑底层在后台悄悄露了底：代理抖动时系统自动切回本地宽带、命令行派生的小工具（如 git、curl、脚本与扩展）绕过常规代理、系统时区或域名解析暴露本地位置，以及多账号与日常网页缓存混用。

为了避免这些问题，行业里目前常见有两种解决思路，但各自都有明显局限：

1. 线上方案（租用海外云服务器 / VPS 远程开发）
- 优点：出口网络天然固定在海外，与本地电脑物理隔开。
- 局限：需要持续承担服务器租赁与运维成本；日常写代码、看网页受制于远程网络延迟；本地项目文件、剪贴板与工具链来回切换繁琐。

2. 线下方案（在本地运行完整虚拟机，如 VMware / Parallels）
- 优点：本地运行且系统隔离彻底，不依赖远程主机。
- 局限：长期占用大量内存、硬盘与电量；每次使用都要额外启动一整套操作系统，响应慢、配置重复，本地工程与日常软件切换不便。

小帆船的定位，是在这两者之外提供第三种选择：不租远程服务器，也不开沉重的虚拟机，直接在您日常使用的 macOS 或 Windows 本机上，用轻量的「事前一键配置 + 本地断流水闸 + 虚拟网卡接管 + 三端独立隔离 + 退出善后还原」把容易泄漏网络与环境特征的通道统一管起来，既保留本地原生开发与办公的流畅体验，又让每一次会话从头到尾干净、受控。

---

### 二、 小帆船是怎么保护你的？

1. 事前一键配置与全项体检：电脑和浏览器一次配齐
- 不用自己去系统设置里翻来翻去。首次使用时会先记录您电脑原本的网络和环境快照，并在「配置与体检」中一键完成电脑环境（系统时区校准、IPv6 与定位权限隔离、命令行与协议就绪）和浏览器环境（独立沙盒、禁用 WebRTC/QUIC 防泄漏、扩展就绪）配置，并分项检查确认。

2. 开箱即用与智能选路：自带代理核心，也兼容已有客户端
- 自带代理核心，不用额外安装第三方代理软件，导入订阅就能直接用。支持全量并发测速与住宅节点优选，自动避开超时和高风险机房线路，并识别 78 个以上国家或地区的节点归属。
- 如果您已有习惯使用的第三方代理客户端，小帆船也能直接配合检测状态并支持一键修复，外部软件一旦断开会立即闭闸提醒。

3. 本地物理水闸 + 系统代理与虚拟网卡：双层兜底，宁可断网绝不露底
- 选好线路后，所有 Claude 入口都必须先经过本地物理水闸（127.0.0.1:17897）把关：只有代理连通、出口地区合规、时区一致才会放行；一旦外部代理断开或正在切节点（支持 400 毫秒级快速探活），水闸会立刻锁死通道，绝不让请求偷偷滑回本地宽带。
- 仅靠普通系统代理管不住命令行派生的小工具（如 git、curl、脚本与扩展）。小帆船同时启用系统代理与系统级虚拟网卡（TUN），把桌面应用、浏览器、命令行子进程和域名解析一并收进加密通道，拦截 UDP/QUIC 与 WebRTC 泄漏，并提供「智能分流」（国内网页与校园/内网直连）与「全量出海」两档按需切换。

4. 三端独立启动 + 安全链接接管：不串号，也不怕误点
- 统一管理 Claude 官方桌面端、内置独立安全浏览器与 Claude Code 命令行终端。安全浏览器拥有完全独立的沙盒目录，与日常网页缓存互不串号。
- 全面接管 `claude://` 系统协议与登录授权链接（含剪贴板智能嗅探）：平时在微信、邮件或普通网页里误点到 Claude 相关链接时，会自动拦截并引导到安全环境里打开，避免直接用普通浏览器裸连。

5. 多账号隔离、出口锁定策略与两段式额度守卫
- 每个账号都有独立的数据目录与环境快照，并可按账号设置出口锁定策略（提供「锁定同城节点」推荐档、「固定单个 IP」和「锁定同国节点」等模式）。切换账号时自动切换到对应地区的节点并同步环境，叠加多账号 IP 重合提醒与 24 小时防瞬移保护，只有真正开启 Claude 会话时才记录位置变化，避免被误判为跨国瞬移。
- 打通浏览器扩展与命令行（CLI）双渠道用量采集并过滤异常跳变，软件内可直接查看各账号的剩余额度。余量低于 20% 时提前发出温和提醒，低于安全阈值（默认 10%，可按账号调整）时自动按账号落闸暂停，防止专注写代码或长对话时不知不觉耗尽周期额度。

6. 退出不留隐患：后台哨兵驻守 + 一键四层环境还原
- 就算关掉小帆船主窗口，后台安全哨兵（Sentinel）依然在岗，防止在未开启护航时误点普通入口导致裸连。
- 善后干净省心：关闭护航或退出软件时，自动按快照恢复系统代理与网络，不影响日常上网；设置里还内置了一键环境还原工具（覆盖电脑时区与网络设置、代理与虚拟网卡、浏览器环境、命令行与协议接管四层），随时可以干净退回初始状态。

---

### 界面概览

<div align="center">

#### 通行控制中心
集中展示当前出口位置、安全水闸状态与三端一键启动入口，支持 3D 点阵地球仪交互查看出境路径。

![通行控制中心](docs/images/passage.png?v=2.0.5-hd)

<br/>

#### 代理环境与订阅管理
支持内置代理与外部客户端切换、订阅源管理、节点延迟测试及直连规则配置。

![代理环境](docs/images/environment-proxy.png?v=2.0.5-hd)

<br/>

#### 环境配置与设置中心
统一管理多账号档案、出口锁定策略、系统时区校准、后台哨兵及环境还原工具。

![设置中心](docs/images/settings.png?v=2.0.5-hd)

</div>

> 📌 注：界面截图中展示的订阅名称、节点标签及网络出口均为用于演示的示例数据。

---

### 下载与安装（v2.0.5）

| 平台 | 版本 | 安装包 | 运行环境要求 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| macOS | v2.0.5 | [Little-Sailboat-v2.0.5-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-macOS.dmg) | Apple Silicon (M 系列芯片)，macOS 13.0 及更高版本 | 内置简体中文 / English 自由切换 |
| Windows | v2.0.5 | [Little-Sailboat-v2.0.5-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-Windows-Setup.exe) | Windows 10 / 11 64 位操作系统 | 标准安装向导，内置简体中文 / English 自由切换 |

说明：
- macOS 首次打开如遇系统提示未公证，请前往「系统设置 → 隐私与安全性」点击「仍要打开」。
- 所有安装包均可对照发布页的 [SHA256SUMS.txt](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/SHA256SUMS.txt) 核验文件指纹，确认完整无篡改。

---

### 三步上手

```mermaid
flowchart LR
    Step1["1. 接入网络并一键配置<br/>(导入订阅源 + 一键环境体检)"]
    Step2["2. 自动核验放行<br/>(检查出口归属、时区与水闸状态)"]
    Step3["3. 安全启动使用<br/>(从首页启动桌面端 / 安全浏览器 / 终端)"]

    Step1 --> Step2 --> Step3
```

1. 接入网络并一键配置：在「环境 → 代理环境」导入订阅源（或连接外部客户端），并在「配置与体检」中一键备好电脑与浏览器环境。
2. 自动核验放行：在首页确认代理连通、出口地区合规且无异常提醒。
3. 安全启动使用：开启安全护航后，直接从首页启动 Claude 桌面端、独立安全浏览器或 Claude Code 终端。

---

## 🇺🇸 English

### 1. Why Dedicated Environment Governance Matters

As Claude Desktop, web sessions, and Claude Code CLI become everyday development tools, more individual developers and teams run into sudden account restrictions even while a proxy appears turned on. These incidents usually happen silently beneath the surface: the OS falling back to local broadband during brief proxy hiccups, CLI subprocesses (`git`, `curl`, scripts, extensions) bypassing HTTP proxy variables, timezone or DNS signals revealing your real location, and multiple accounts sharing browser cookies.

Two conventional workarounds are commonly used today, each with clear trade-offs:

1. Cloud VPS / Remote Development
- Pros: Keeps outbound traffic anchored overseas and physically separated from the local computer.
- Cons: Incurs ongoing server rental and maintenance costs; adds remote latency while coding and browsing; makes local project files, clipboards, and toolchains cumbersome to work with.

2. Local Virtual Machines (VMware / Parallels)
- Pros: Runs locally with full OS-level isolation without relying on remote hosts.
- Cons: Consumes heavy RAM, disk space, and battery; requires booting and maintaining an entire second operating system every time you work.

Little Sailboat offers a lightweight third option directly on your everyday macOS or Windows computer: without renting remote servers or booting heavy VMs, it combines one-click pre-launch setup, a fail-closed local gatekeeper, virtual adapter capture, tri-terminal isolation, and clean exit restoration so every session remains controlled from start to finish at native local speed.

---

### 2. How Little Sailboat Protects Your Session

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

### Downloads & Checksums (v2.0.5)

| Platform | Version | Packages | Requirements | Notes |
| :--- | :--- | :--- | :--- | :--- |
| macOS | v2.0.5 | [Little-Sailboat-v2.0.5-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-macOS.dmg) | Apple Silicon (M Series), macOS 13.0+ | Built-in English / Chinese switch |
| Windows | v2.0.5 | [Little-Sailboat-v2.0.5-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-Windows-Setup.exe) | Windows 10 / 11 64-bit | Standard setup wizard, built-in English / Chinese switch |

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
