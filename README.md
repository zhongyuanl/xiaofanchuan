<div align="center">

<img src="docs/images/app-logo.png" alt="小帆船 Little Sailboat" width="112" height="112" />

# 小帆船 · Little Sailboat
### 专为 Claude 与 Claude Code 打造的独立安全工作区
### Isolated Security Harbor for Claude & Claude Code

代理一断就自动停流，不让真实网络在后台悄悄露底。  
Fail-closed network isolation and environment governance across macOS and Windows.

[![macOS](https://img.shields.io/badge/macOS-v2.0.5-007AFF?style=flat-square&logo=apple)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Windows](https://img.shields.io/badge/Windows-v2.0.5-0078D6?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.5)
[![Architecture](https://img.shields.io/badge/Architecture-Swift_6_%26_Rust-FA7343?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan)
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

小帆船的定位，是在这两者之外提供第三种选择：不租远程服务器，也不开沉重的虚拟机，直接在您日常使用的 macOS 或 Windows 本机上，用轻量的「本地断流水闸 + 虚拟网卡接管 + 独立三端隔离」把容易泄漏网络与环境特征的通道统一管起来，既保留本地原生开发与办公的流畅体验，又让每一次会话始终保持干净、受控。

---

### 二、 小帆船是怎么保护你的？

1. 宁可断网，绝不露底：本地物理水闸（127.0.0.1:17897）
- 原理很简单：所有由小帆船启动的入口都必须经过这道本地关卡。只有当代理连通、出口地区合规、时区检查全部通过时，水闸才会放行。
- 一旦外部代理断开或正在切换节点（支持 400 毫秒级快速探活），水闸会立刻关闭通道，绝不让请求偷偷滑回本地宽带。

2. 系统代理 + 虚拟网卡双层兜底
- 仅靠普通系统代理管不住命令行和子进程。小帆船同时启用系统代理与系统级虚拟网卡（TUN），把桌面应用、浏览器、终端命令以及域名解析一并收进加密通道，并拦截容易泄漏真实位置的 UDP/QUIC 与 WebRTC 流量。
- 提供「智能分流」与「全量出海」两档：日常推荐智能分流，国内网页与校园/内网地址直接走本地宽带；需要彻底隔离时可一键切到全量出海。

3. 开箱即用，自动避开慢节点与高风险线路
- 自带代理核心，不用再额外安装、配置第三方代理软件，导入订阅就能直接使用。支持全量并发测速与住宅节点优选，自动剔除超时和高风险机房线路，并精准识别 78 个以上国家或地区的节点归属，省去人工逐个试错。
- 兼容外部代理：如果您已有习惯使用的第三方客户端，小帆船也能直接配合，自动检测系统代理状态并支持一键修复，外部软件一旦断开会立即闭闸提醒。

4. 三端独立启动 + 关掉软件也有哨兵看着
- 统一管理 Claude 官方桌面端、内置独立安全浏览器与 Claude Code 命令行终端。其中安全浏览器拥有完全独立的沙盒目录，和您的日常浏览器互不串号。
- 后台安全哨兵（Sentinel）：就算小帆船主窗口已经关闭，后台哨兵依然在岗，防止误点普通入口导致裸连。

5. 多账号隔离、切号自动切节点与 24 小时防瞬移
- 每个账号都有独立的数据目录与环境快照；切换账号时，会自动切换到对应地区的代理节点并同步环境。
- 只有真正开启 Claude 会话时才会记录位置变化，配合 24 小时防瞬移保护与退出策略分级，不会因为测速或日常切节点被误判为“跨国瞬移”。

---

### 界面概览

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
    Step1["1. 接入网络<br/>(导入订阅源或连接外部客户端)"]
    Step2["2. 自动核验<br/>(检查出口归属、时区与水闸状态)"]
    Step3["3. 安全启动<br/>(从首页启动桌面端 / 安全浏览器 / 终端)"]

    Step1 --> Step2 --> Step3
```

1. 接入网络：在「环境 → 代理环境」导入订阅源，或选择已有的外部代理软件。
2. 自动核验：在首页确认代理连通、出口地区合规且无异常提醒。
3. 安全启动：开启安全护航后，直接从首页启动 Claude 桌面端、独立安全浏览器或 Claude Code 终端。

---

## 🇺🇸 English

### 1. Why Dedicated Environment Governance Matters

As Claude Desktop, web sessions, and Claude Code CLI become daily development tools, many developers encounter sudden account restrictions even while a proxy is turned on. The underlying leaks usually happen silently: operating systems falling back to local broadband when a node drops, CLI subprocesses (git, curl, scripts, MCP tools) ignoring HTTP proxy variables, mismatched timezone or DNS signals, and shared browser cookies across accounts.

Two conventional workarounds are commonly used today, each with clear trade-offs:

1. Cloud VPS / Remote Development
- Pros: Keeps outbound traffic anchored overseas and physically separated from the local machine.
- Cons: Requires ongoing server costs and maintenance; introduces remote latency during coding and browsing; makes local file, clipboard, and toolchain workflows cumbersome.

2. Local Virtual Machines (VMware / Parallels)
- Pros: Runs locally with full OS-level isolation.
- Cons: Consumes heavy RAM, disk space, and battery; requires booting and maintaining a separate OS alongside your host tools.

Little Sailboat offers a lightweight native alternative directly on macOS and Windows: without renting remote servers or running heavy VMs, it combines a fail-closed local gatekeeper, virtual adapter capture, and isolated tri-terminal launching to keep network exits and environment signals consistent while preserving native local speed.

---

### 2. How Little Sailboat Protects Your Session

1. Fail-Closed Local Gatekeeper (127.0.0.1:17897)
- Every managed client passes through a local checkpoint that stays closed by default until proxy liveness, exit region compliance, and timezone checks pass.
- Fast Disconnect Protection: Both builtin node switches and external proxy disconnects (probed at 400ms intervals) close the gate immediately so traffic never falls back to local broadband.

2. System Proxy + Virtual Interface (TUN)
- Combines OS system proxy settings with a kernel-level TUN adapter so desktop apps, browsers, CLI subprocesses, DNS queries, and UDP/QUIC traffic stay inside the encrypted tunnel.
- Offers Smart Split (direct access for domestic and internal/campus networks) and Full Global routing modes.

3. Ready Out of the Box & Automatic Node Screening
- Builtin Proxy Core: No separate third-party proxy app required—just import a subscription to get started. Concurrent speed checks and residential-node scoring filter out dead or datacenter-flagged routes across 78+ regions, saving manual trial and error.
- External Client Compatibility: If you already use another proxy client, Little Sailboat works alongside it, automatically checks/repairs system proxy settings, and locks the gate immediately if the external client disconnects.

4. Isolated Tri-Terminal Launcher & Background Sentinel
- Manages Claude Desktop, an isolated embedded browser, and Claude Code CLI from one place.
- A lightweight background Sentinel guards against accidental direct launches even after the main console exits.

5. Multi-Account Isolation & 24-Hour Anti-Teleportation
- Keeps per-account directories and environment snapshots; switching accounts automatically selects a matching regional node when enabled.
- Tracks active Claude sessions rather than idle node checks to prevent false cross-border flags.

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
