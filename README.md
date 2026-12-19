<div align="center">

<img src="docs/images/app-logo.png" alt="小帆船 Little Sailboat" width="112" height="112" />

# 小帆船 · Little Sailboat
### 专为 Claude 与 Claude Code 打造的独立安全工作区
### Isolated Security Harbor for Claude & Claude Code

宁可断网，也绝不裸连，替你守住每一个 Claude 账号。  
Fail-closed by default: protect every Claude account.

[![macOS](https://img.shields.io/badge/macOS-v2.0.8-007AFF?style=flat-square&logo=apple)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.8)
[![Windows](https://img.shields.io/badge/Windows-v2.0.8-0078D6?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.8)
[![Release](https://img.shields.io/badge/Release-v2.0.8-brightgreen?style=flat-square)](https://github.com/zhongyuanl/xiaofanchuan/releases/tag/v2.0.8)

[🇨🇳 简体中文](#-简体中文) · [🇺🇸 English](#-english) · [使用指南](docs/使用指南.md) · [注意事项与隐私说明](docs/注意事项与隐私说明.md) · [问题反馈](https://github.com/zhongyuanl/xiaofanchuan/issues)

</div>

---

## 🇨🇳 简体中文

### 一、 为什么明明挂着代理，还是会被封号？

用过 Claude 和 Claude Code 的开发者，几乎都怕看到同一行提示：`Your account has been disabled`。

代码正写到一半，或者刚充完 Pro / Max，账号突然毫无征兆地被封。没有具体理由，申诉大多石沉大海，养了几个月的账号、订阅费和工作流瞬间中断。

很多人纳闷：“我明明全程开着代理，怎么还是中招了？”

问题往往不在你忘了开代理，而在于普通代理根本管不住那些一闪而过的“暗雷”：
- 代理闪断或切节点的那半秒，系统自动切回本地宽带直连；
- 浏览器走了代理，但 Claude Code 命令行和它拉起的子进程（git、curl、脚本）绕过了代理；
- 节点在海外，电脑的系统时区、DNS 或 WebRTC 却暴露了真实位置；
- 在微信、邮件里手滑点开一条授权链接，直接用日常浏览器裸连登录；
- 多个账号共用同一套缓存和出口 IP，一封连坐。

为了保住账号，大家之前大多被迫在两种重方案里二选一：
- 租海外云服务器 / VPS：出口固定、物理隔离，但每月多一笔租赁和运维成本，写代码要忍受远程延迟，本地项目与剪贴板切换也十分割裂。
- 开本地虚拟机（VMware / Parallels）：本机运行、隔离彻底，但长期吃掉大量内存和电量，每次干活都得启动整套系统，笨重又折腾。

小帆船就是为了解决这个两难而生的：不用租远程服务器，也不用开沉重的虚拟机，直接在你每天用的 macOS / Windows 本机上，把容易触发风控的网络通道、运行环境和账号边界全部管严，既保留本机原生开发的丝滑，又让你不用再提心吊胆。

---

### 二、 小帆船如何全程护航？

1. 一键体检，配齐环境
- 首次启动先备份本机原始网络快照，再通过「配置与体检」一键完成电脑（时区校准、IPv6 与定位隔离、命令行就绪）及浏览器（独立沙盒、禁用 WebRTC/QUIC、扩展就绪）配置，并逐项核验，免去手动翻找系统设置。

2. 智能选路，开箱即用
- 内置代理核心，导入订阅即可使用；支持全量并发测速、78+ 国家/地区归属识别与住宅节点优选，自动避开超时和高风险机房线路。
- 同时兼容已有第三方代理客户端，实时检测状态并支持一键修复，外部断开即刻闭闸提醒。

3. 双层兜底，宁断不漏
- 本地物理水闸：所有 Claude 流量须经 `127.0.0.1:17897` 核验（代理连通、地区合规、时区一致）方可放行；400 毫秒级探活，一旦断线或切节点立即锁死通道，绝不回落本地宽带。
- 系统代理 + 虚拟网卡（TUN）：将桌面端、浏览器、命令行子进程（git、curl、脚本等）及域名解析统一收进加密通道，拦截 UDP/QUIC 与 WebRTC 泄漏，支持「智能分流」（国内与内网直连）和「全量出海」按需切换。

4. 三端独立，链接接管
- 统一管理 Claude 官方桌面端、独立沙盒安全浏览器与 Claude Code 命令行终端，彻底隔离日常缓存，避免串号。
- 接管 `claude://` 协议与登录授权链接（含剪贴板嗅探），在微信、邮件或网页中误点时自动拦截并转入安全环境，杜绝普通浏览器裸连。

5. 账号隔离，额度守卫
- 每个账号拥有独立数据目录与环境快照，支持按账号设置出口策略（推荐「锁定同城节点」，亦可选「固定单 IP」或「锁定同国节点」）；切号时自动同步节点与环境，叠加多号 IP 重合预警及 24 小时防瞬移保护（仅在真实会话时记录位置）。
- 打通浏览器扩展与 CLI 双渠道用量采集并过滤异常跳变，软件内实时查看各账号余量：低于 20% 温和提醒，触及安全阈值（默认 10%，可自定义）自动按账号暂停，避免长对话或写代码时耗尽周期额度。

6. 哨兵驻守，干净还原
- 关闭主窗口后，后台安全哨兵（Sentinel）仍持续值守，防止未开启护航时误点普通入口导致裸连。
- 关闭护航或退出软件时自动按快照恢复网络，不影响日常上网；设置内提供一键四层还原（电脑时区与网络、代理与虚拟网卡、浏览器环境、命令行与协议接管），随时干净退回初始状态。

7. 安全订阅，苹果 iPhone 护航
- 提供「用苹果 iPhone 安全订阅（推荐）」与「在官网直接订阅」双路径：通过 Apple App Store 官方礼品卡内购升级，不向 Claude 提交银行卡号，并守住「1 个海外 Apple ID 只对应 1 个 Claude 账号」的隔离原则。
- 三步向导闭环护航：**1. 买前自检 3 项**（干净苹果 ID、设备地区与手动城市时区、正规礼品卡）→ **2. 一码防漏导出**（为 Clash Mi / Karing / 小火箭离线生成屏蔽直连、IPv6 与 QUIC UDP 443 泄漏的专属规则配置，兼容 AnyTLS 等主流协议与多行缩进订阅，支持 3 分钟防窥扫码与本地保存）→ **3. 同源出口核对与 6 步手风琴指引**（飞行模式只留 Wi-Fi、核对与电脑完全一致的出口 IP 后完成兑换订阅）。
- 内置「海外 Apple ID 注册与风控退款指南」4 标签手册，涵盖手机热点+关代理注册 `icloud.com`、客服解锁、72 小时审核应对、苹果官方退款实操及严禁购买成品号提醒。

---

### 三、 界面概览

<div align="center">

#### 通行控制中心
集中展示当前出口位置（日本 · 东京示例）、安全水闸状态与三端一键启动入口，支持 3D 点阵地球仪交互查看出境路径。

![通行控制中心](docs/images/passage.png?v=2.0.5-hd)

<br/>

#### 代理环境与订阅管理
支持内置代理与外部客户端切换、订阅源管理、节点延迟测试及直连规则配置。

![代理环境](docs/images/environment-proxy.png?v=2.0.5-hd)

<br/>

#### 环境配置与设置中心
统一管理多账号档案、出口锁定策略、系统时区校准、后台哨兵及环境还原工具。

![设置中心](docs/images/settings.png?v=2.0.5-hd)

<br/>

#### 安全订阅与 iPhone 护航入口
提供「用苹果 iPhone 安全订阅」与「在官网直接订阅」双路径，按当前账号与目标地区自动对齐防漏要求。

![安全订阅入口](docs/images/subscription-entry.png?v=2.0.8-hd)

<br/>

#### 防漏线路一码导出（Clash Mi / Karing / 小火箭）
离线生成屏蔽直连、IPv6 与 QUIC 泄漏的专属规则配置，支持防窥扫码与本地配置文件保存，并同步核对电脑出口地区与 IP。

![防漏线路一码导出](docs/images/subscription-ios-export.png?v=2.0.8-hd)

</div>

> 📌 注：界面截图中的订阅名称、节点标签与网络出口均为演示用示例数据。

---

### 四、 下载与安装（v2.0.8）

| 平台 | 版本 | 安装包 | 运行环境 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| macOS | v2.0.8 | [Little-Sailboat-v2.0.8-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.8/Little-Sailboat-v2.0.8-macOS.dmg) | Apple Silicon（M 系列芯片），macOS 13.0 及以上 | 内置简体中文 / English 切换 |
| Windows | v2.0.8 | [Little-Sailboat-v2.0.8-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.8/Little-Sailboat-v2.0.8-Windows-Setup.exe) | Windows 10 / 11 64 位 | 标准安装向导，内置简体中文 / English 切换 |

- macOS 首次打开若提示未公证，请前往「系统设置 → 隐私与安全性」点击「仍要打开」。
- 所有安装包均可通过发布页的 [SHA256SUMS.txt](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.8/SHA256SUMS.txt) 校验文件指纹，确认完整无篡改。

---

### 五、 三步上手

```mermaid
flowchart LR
    Step1["1. 导入订阅并一键体检<br/>(接入网络 + 备好电脑与浏览器环境)"]
    Step2["2. 核验状态，开启护航<br/>(确认代理连通、出口合规)"]
    Step3["3. 一键启动三端<br/>(桌面端 / 安全浏览器 / 命令行终端)"]

    Step1 --> Step2 --> Step3
```

1. 导入订阅并一键体检：在「环境 → 代理环境」导入订阅源（或关联已有客户端），再通过「配置与体检」一键备好电脑与浏览器环境。
2. 核验状态，开启护航：在首页确认代理连通、出口合规且无异常提醒，开启安全护航。
3. 一键启动三端：直接从首页拉起 Claude 桌面端、独立安全浏览器或 Claude Code 终端即可使用。

---

## 🇺🇸 English

### 1. Why Do Accounts Still Get Banned Even with a Proxy?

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

### 2. How Little Sailboat Protects You End to End

1. One-Click Setup & Full Checkup
- Captures a snapshot of your original network settings on first launch, then configures and verifies both your system environment (timezone alignment, IPv6 and location isolation, CLI readiness) and browser environment (isolated sandbox, WebRTC/QUIC leak protection, extension setup) in one click.

2. Ready Out of the Box & Smart Routing
- Includes a built-in proxy core so you can import a subscription and start right away, with concurrent speed tests, 78+ country/region identification, and residential-node prioritization that avoids timeouts and high-risk datacenter routes.
- Also works alongside existing third-party proxy clients, monitoring connection status with one-click repair and locking the gate immediately if the external client drops.

3. Dual-Layer Fail-Closed Protection
- Local Physical Gatekeeper: Every Claude request must pass `127.0.0.1:17897` (verifying proxy liveness, compliant exit region, and timezone match) before proceeding. With 400ms health probes, any disconnect or node switch immediately closes the gate so traffic never falls back to local broadband.
- System Proxy + Virtual Adapter (TUN): Captures desktop apps, browsers, CLI child processes (`git`, `curl`, scripts), and DNS queries inside the encrypted tunnel while blocking UDP/QUIC and WebRTC leaks, with Smart Split (direct access for domestic and internal networks) and Full Global modes.

4. Isolated Tri-Terminal & Link Interception
- Manages Claude Desktop, an isolated sandbox browser, and Claude Code CLI terminals from one console, keeping session data strictly separated from everyday browser caches.
- Takes over `claude://` protocol links and login auth URLs (including clipboard detection) so accidental clicks in chat, email, or regular web pages open safely inside the isolated environment.

5. Account Isolation & Quota Guard
- Gives each account its own data directory, environment snapshot, and exit-locking policy (Same-City recommended, plus Fixed Single IP and Same-Country options). Switching accounts syncs the matching regional node and environment automatically, backed by multi-account IP overlap alerts and 24-hour anti-teleportation protection that only logs active Claude sessions.
- Combines browser extension and CLI usage tracking with anomaly filtering so you can monitor remaining quota per account in real time: a gentle reminder below 20%, and an automatic per-account pause at your safety threshold (default 10%, customizable) so long sessions never drain a cycle unexpectedly.

6. Background Sentinel & Clean Restore
- Even after you close the main window, the lightweight background Sentinel stays on guard to prevent accidental unprotected launches.
- Disabling protection or exiting automatically restores your network from snapshot so daily browsing stays unaffected, and Settings includes a four-layer one-click restore tool (system timezone & network, proxy & TUN, browser environment, CLI & protocol handlers) to return cleanly to your initial state anytime.

7. Safe iPhone Subscription Escort
- Offers dual paths (**Subscribe Safely via Apple iPhone** and **Subscribe Directly on Claude Web**): upgrade through Apple App Store gift cards without submitting a bank card directly to Claude, following the one-Apple-ID-per-Claude-account isolation rule.
- Guided 3-step escort workflow: **1. 3-Item Pre-Check** (clean Apple ID, manual city timezone & region alignment, official gift card) → **2. Leak-Proof Export** (generates an offline Clash Mi / Karing / Shadowrocket config that strips direct bypass rules and blocks IPv6 & QUIC UDP 443 leaks across all protocols including AnyTLS and multiline YAML subscriptions, with 3-minute privacy-veiled QR sharing or local YAML save) → **3. Exit IP Verification & 6-Step Accordion** (airplane mode + Wi-Fi only, verify identical exit IP before redeeming and subscribing).
- Built-in 4-tab handbook covering overseas Apple ID registration, 72-hour review precautions, Apple official refund workflow, and common hidden pitfalls.

---

### 3. Downloads & Integrity Verification (v2.0.8)

| Platform | Version | Packages | Requirements | Notes |
| :--- | :--- | :--- | :--- | :--- |
| macOS | v2.0.8 | [Little-Sailboat-v2.0.8-macOS.dmg](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.8/Little-Sailboat-v2.0.8-macOS.dmg) | Apple Silicon (M Series), macOS 13.0+ | Built-in English / Chinese switch |
| Windows | v2.0.8 | [Little-Sailboat-v2.0.8-Windows-Setup.exe](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.8/Little-Sailboat-v2.0.8-Windows-Setup.exe) | Windows 10 / 11 64-bit | Standard setup wizard, built-in English / Chinese switch |

Integrity checksums are published in [SHA256SUMS.txt](https://github.com/zhongyuanl/xiaofanchuan/releases/download/v2.0.8/SHA256SUMS.txt).

---

## 🛡️ 合规说明与设计准则 · Compliance & Philosophy

- 纯净工具定位：小帆船仅为客户端网络环境管理与启动调度工具，不提供、不内置、不销售任何网络节点、代理服务或第三方账号，请自行准备合规网络环境。
- 非侵入式管控：本地断流水闸仅作用于受控端口及由小帆船拉起的进程，防止意外旁路直连，不修改系统核心文件。
- 配置快照保护：所有环境与配置变更均有快照留档，保障个人配置与凭据安全。详见 [注意事项与隐私说明](docs/注意事项与隐私说明.md)。

---

## 🤝 致谢与引用 · Acknowledgments

本项目在工程实现中参考或集成了以下开源项目：
- [Mihomo](https://github.com/MetaCubeX/mihomo)：代理内核与网络协议栈实现。
- [CCBaga](https://github.com/liseami/CCBaga)：区域字典与地理代码匹配逻辑。
- [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev)：跨平台桌面客户端服务模式与工程实践。

完整许可范围详见 [LICENSE](LICENSE.md)，依赖项来源与版权声明详见 [参考项目与许可](docs/参考项目与许可.md) 以及 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
