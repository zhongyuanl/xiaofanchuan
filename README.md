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

### 为什么平时挂着代理，Claude 账号还是会莫名受限？

绝大多数异常并不是因为“代理没开”，而是系统在后台悄悄出了纰漏：

1. 代理一抖动，系统自己切回本地宽带：节点短暂断开或外置软件退出时，系统会自动走回普通网络，真实地址瞬间暴露。
2. 命令行里的小工具不按代理走：用 Claude Code 写代码时，它会频繁调用 git、curl、脚本和各类扩展工具，其中不少工具不会读取常规代理设置，直接从本地网络发请求。
3. 出口在海外，电脑特征却露了馅：虽然网络出口显示在海外，但电脑时区、域名查询和浏览器的底层通信还在向外报告本地位置，前后信息对不上。
4. 多账号和日常网页混在一起：平时刷网页和登录工作账号共用同一个浏览器缓存，或者短时间在相隔太远的地区之间来回切换，很容易触发风控。

小帆船把「断线硬阻断水闸、全局虚拟网卡接管、独立三端启动、后台哨兵」整合在一个桌面控制台里，让每一次连接都可控、可查、不露底。

---

### 小帆船是怎么保护你的？

1. 宁可断网，绝不露底：本地物理水闸（127.0.0.1:17897）
- 原理很简单：所有由小帆船启动的入口都必须经过这道本地关卡。只有当代理连通、出口地区合规、时区检查全部通过时，水闸才会放行。
- 一旦外部代理断开或正在切换节点（支持 400 毫秒级快速探活），水闸会立刻关闭通道，绝不让请求偷偷滑回本地宽带。

2. 系统代理 + 虚拟网卡双层兜底
- 仅靠普通系统代理管不住命令行和子进程。小帆船同时启用系统代理与系统级虚拟网卡（TUN），把桌面应用、浏览器、终端命令以及域名解析一并收进加密通道，并拦截容易泄漏真实位置的 UDP/QUIC 与 WebRTC 流量。
- 提供「智能分流」与「全量出海」两档：日常推荐智能分流，国内网页与校园/内网地址直接走本地宽带；需要彻底隔离时可一键切到全量出海。

3. 自带代理内核，也兼容你常用的外部软件
- 内置代理核心：直接导入订阅就能用，支持单节点与批量测速、自动优选，以及 78 个以上国家或地区的自动识别。
- 兼容外部代理：如果您习惯使用其他代理客户端，小帆船可以直接配合工作，检测系统代理状态并支持一键修复，外部软件断开时也会立即闭闸提醒。

4. 三端独立启动 + 关掉软件也有哨兵看着
- 统一管理 Claude 官方桌面端、内置独立安全浏览器与 Claude Code 命令行终端。其中安全浏览器拥有完全独立的沙盒目录，和您的日常浏览器互不串号。
- 后台安全哨兵（Sentinel）：就算小帆船主窗口已经关闭，后台哨兵依然在岗，防止误点普通入口导致裸连。

5. 多账号隔离、切号自动切节点与 24 小时防瞬移
- 每个账号都有独立的数据目录与环境快照；切换账号时，会自动切换到对应地区的代理节点并同步环境。
- 只有真正开启 Claude 会话时才会记录位置变化，配合 24 小时防瞬移保护与退出策略分级，不会因为测速或日常切节点被误判为“跨国瞬移”。

6. macOS 与 Windows 双端同步（v2.0.5）
- 核心裁决规则由共享纯核（sailboat-core）统一保障。macOS 版采用原生 Swift 6 构建；Windows 版升级为标准安装向导，内置轻量辅助服务，日常切换开关无需频繁弹出管理员授权提示（0-UAC）。
- 隐私透明：不采集账号、邮箱、订阅、节点名称、对话内容或原始 IP；隐私政策页提供随时可关的匿名使用统计开关，关闭后立即停止上报。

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
| macOS | v2.0.5 | [Little-Sailboat-v2.0.5-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-macOS.dmg) · [小帆船-v2.0.5-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/%E5%B0%8F%E5%B8%86%E8%88%B9-v2.0.5-macOS.dmg) · [ZIP 压缩包](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/%E5%B0%8F%E5%B8%86%E8%88%B9-v2.0.5-macOS.zip) | Apple Silicon (M 系列芯片)，macOS 13.0 及更高版本 | 原生 Swift 6 架构，带引导式 DMG 安装界面 |
| Windows | v2.0.5 | [Little-Sailboat-v2.0.5-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/Little-Sailboat-v2.0.5-Windows-Setup.exe) · [小帆船-v2.0.5-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.5/%E5%B0%8F%E5%B8%86%E8%88%B9-v2.0.5-Windows-Setup.exe) | Windows 10 / 11 64 位操作系统 | 标准安装向导，内置 WebView2 运行支持与轻服务免提权 |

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

### Why Do Claude Accounts Still Get Flagged Even When a Proxy Is On?

Most unexpected restrictions happen not because the proxy is off, but because small gaps open quietly underneath:

1. Silent Fallback on Disconnect: When a proxy node drops or an external client closes, the OS tends to fall back to the default local network, exposing your real IP.
2. CLI Subprocesses Bypassing Settings: Tools invoked by Claude Code (such as git, curl, npx, uvx, and MCP servers) often ignore standard proxy environment variables and connect directly.
3. Mismatched Environment Signals: An overseas exit IP paired with a local system timezone, local ISP DNS queries, or WebRTC broadcasts creates conflicting signals.
4. Shared Browsers & Rapid Region Jumps: Sharing cookies with daily browsing or switching across distant regions too quickly triggers automated anomaly checks.

Little Sailboat brings fail-closed gatekeeping, dual-layer traffic capture, isolated launching, and a background sentinel into one unified desktop console.

---

### How Little Sailboat Protects Your Session

1. Fail-Closed Local Gatekeeper (127.0.0.1:17897)
- Every managed client passes through a local checkpoint that stays closed by default until proxy liveness, exit region compliance, and timezone checks pass.
- Fast Disconnect Protection: Both builtin node switches and external proxy disconnects (probed at 400ms intervals) close the gate immediately so traffic never falls back to local broadband.

2. System Proxy + Virtual Interface (TUN)
- Combines OS system proxy settings with a kernel-level TUN adapter so desktop apps, browsers, CLI subprocesses, DNS queries, and UDP/QUIC traffic stay inside the encrypted tunnel.
- Offers Smart Split (direct access for domestic and internal/campus networks) and Full Global routing modes.

3. Builtin Core & External Client Compatibility
- Embedded Mihomo core with subscription import, concurrent latency benchmarks, residential scoring, and 78+ region classification.
- External proxy compatibility with fast health probing, system proxy repair, and instant disconnect locking.

4. Isolated Tri-Terminal Launcher & Background Sentinel
- Manages Claude Desktop, an isolated embedded browser, and Claude Code CLI from one place.
- A lightweight background Sentinel guards against accidental direct launches even after the main console exits.

5. Multi-Account Isolation & 24-Hour Anti-Teleportation
- Keeps per-account directories and environment snapshots; switching accounts automatically selects a matching regional node when enabled.
- Tracks active Claude sessions rather than idle node checks to prevent false cross-border flags.

6. Unified macOS & Windows Experience (v2.0.5)
- Core arbitration is shared via `sailboat-core`. macOS is built natively with Swift 6; Windows uses Rust + WebView2 with a standard NSIS setup wizard and zero-UAC helper service.
- Privacy-First Telemetry: Collects no accounts, prompts, subscriptions, or raw IP addresses, and includes an immediate opt-out toggle in the Privacy Policy dialog.

---

### Downloads & Checksums (v2.0.5)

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
