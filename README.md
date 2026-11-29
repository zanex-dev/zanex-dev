<p align="center">
  <img src="assets/profile-banner_v2.svg" width="100%" alt="琢玹 (zanex / zanex-dev) — 金声玉振，君子之器 · Forging Zero-Trust Microkernels &amp; Security Guardrails for AI Agents" />
</p>

<h1 align="center">琢玹 (<code>zanex</code> / <code>zanex-dev</code>)</h1>

<p align="center">
  <strong>金声玉振，君子之器 · Forging Zero-Trust Microkernels &amp; Security Guardrails for AI Agents</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Core%20Deps-0%20(Python%203.15%2B%20Stdlib)-3776AB" alt="0 Third-Party Core Deps (Python 3.15+ Stdlib)" />
  <img src="https://img.shields.io/badge/L0%20Prompt%20KV%20Cache-100%25%20Locked-d97706" alt="100% Locked L0 Prompt KV Cache" />
  <img src="https://img.shields.io/badge/Zero--Trust-127.0.0.1%20%2F%203s%20Audit-059669" alt="127.0.0.1 / Physical Zero-Trust" />
  <img src="https://img.shields.io/badge/Microkernels-6%20Public%20Repos-be123c" alt="6 Public Microkernels" />
  <img src="https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-e11d48" alt="License: PolyForm Noncommercial 1.0.0" />
</p>

---

## 三大工程铁律 · Three Engineering Iron Laws

> 拒绝“千行套壳 + 百个传递依赖 + 暗箱云同步”。面向高强度真实使用场景，所有基础设施均按**微内核正交拼装**与**可秒级审计**标准锻造。
>
> *No bloated wrappers, no dependency jungles, no opaque telemetry. Every primitive here is forged as an orthogonal, inspectable microkernel built for real daily agent workloads.*

1. **`0 Third-Party Core Deps (Python 3.15+ Stdlib)` — 零第三方核心依赖**
   - 核心内核仅依赖 Python 3.15+ 标准库与本地单文件 SQLite WAL；无常驻重型向量库、无隐式后台下载、无供应链漂移。
   - *Pure Python 3.15+ stdlib & single-file SQLite WAL at the core — zero external daemons, zero supply-chain drift.*
2. **`100% Locked L0 Prompt KV Cache (Anti-MemoryTax)` — 锁死前缀缓存，消灭记忆税**
   - 严控系统前缀不可变性，避免记忆注入、状态刷新或工具编排反复击穿 Prompt KV Cache，同时提供 7 位小数精度配额与余温观测。
   - *Strict L0 prefix immutability so memory, intent routing, and tooling never thrash your KV cache or burn silent MemoryTax.*
3. **`127.0.0.1 / Physical Zero-Trust (3-Second Source Audit)` — 本地环回与物理级零信任**
   - 默认 `stdio` / `127.0.0.1` 隔离、物理 `PreToolUse` 媒体拦截护盾与不可信云端 AES-256-GCM 端到端加密；白帽地基代码精炼直观，3 秒可读透边界。
   - *Loopback/stdio by default, physical `PreToolUse` media firewalls, and end-to-end AES-256-GCM over untrusted cloud GPUs — clean enough for a 3-second source audit.*

---

## 公开微内核矩阵 · Public Microkernel Matrix

> 全部公开仓库采用 [`PolyForm Noncommercial 1.0.0`](https://polyformproject.org/licenses/noncommercial/1.0.0/) 协议发布（个人学习、研究与非商业用途免费开放；商业使用请另行联系授权）。

| 仓库 · Repository | 代号 · Codename | 版本 | 核心定位 · Role &amp; Architecture | 协议 |
| :--- | :--- | :---: | :--- | :---: |
| [`zanex-dev/reiji-maigo`](https://github.com/zanex-dev/reiji-maigo) | **零时迷子** | `v0.3.0` | 零依赖双层工作记忆、双时态状态机、三蜂蒸馏与 MCP 微内核<br/>*Zero-dependency two-tier working memory, bitemporal state machine, headless three-bee distillation &amp; MCP microkernel* | PolyForm NC 1.0 |
| [`zanex-dev/rasen-fuukin`](https://github.com/zanex-dev/rasen-fuukin) | **螺旋风琴** | `v0.6.0` | 前瞻意图滚筒、封绝只读沙箱、VoI 破封门控与耳语蓄水池微内核<br/>*Prospective-intent cylinder, Fuzetsu read-only sandbox, VoI unseal gate &amp; whisper reservoir microkernel* | PolyForm NC 1.0 |
| [`zanex-dev/shinobu`](https://github.com/zanex-dev/shinobu) | **忍野忍** | `v1.3.0` | 零依赖 AI 伴侣微内核运行时（本地桌面 + 7×24 云边协同 + 4 锁 Telegram）<br/>*Zero-dependency AI companion microkernel runtime (local desktop + 7×24 cloud-edge sync + 4-lock Telegram)* | PolyForm NC 1.0 |
| [`zanex-dev/acerola-orion`](https://github.com/zanex-dev/acerola-orion) | **雅赛劳拉莉昂** | `v2.4.5` | Antigravity 7 位小数配额星盘、250s 缓存余温雷达、隐私账本与时光保险箱<br/>*7-decimal quota astrolabe, 250s KV cache warmth radar, privacy ledger &amp; immutable version vault* | PolyForm NC 1.0 |
| [`zanex-dev/agent-blindfold`](https://github.com/zanex-dev/agent-blindfold) | **刃下心** | `v1.2.0` | Coding Agent 本地媒体隐私与防封号 `PreToolUse` 物理防火墙<br/>*Physical `PreToolUse` firewall for Coding Agent local media privacy &amp; anti-ban isolation* | PolyForm NC 1.0 |
| [`zanex-dev/kiss-shot`](https://github.com/zanex-dev/kiss-shot) | **铁血** | `v1.3.0` | 不可信云 GPU 端到端 AES-256-GCM 加密推理桥与瞬时密文信箱<br/>*End-to-end AES-256-GCM encrypted inference bridge &amp; ephemeral ciphertext dropbox over untrusted cloud GPUs* | PolyForm NC 1.0 |

---

## 微内核生态协同 · Ecosystem Synergy

<p align="center">
  <img src="assets/ecosystem-synergy_v2.svg" width="100%" alt="zanex-dev 6-Microkernel Ecosystem Synergy Architecture" />
</p>

6 个微内核之间保持 **0 相互硬依赖**——既可以全栈合体构成 7×24 零信任智能体闭环，也可以按需单拎任意 1 个核直接插入你现有的开发工作流（Claude Code / Gemini CLI / Codex / 任意 MCP 宿主）。

*All 6 microkernels have **zero hard cross-dependencies** — interlock the full stack for a 7×24 zero-trust agent loop, or drop any single kernel standalone into your existing coding agent.*

### 四维咬合机制 · Four-Zone Interlock

- **① 顶层运行时宿主（Host Runtime）**：[`shinobu`](https://github.com/zanex-dev/shinobu)（`v1.3.0`）提供桌面 + 7×24 云边 + 四重锁 Telegram 的零依赖宿主底座；同时其余 5 核通过标准 MCP / Hook / CLI 协议对外暴露，完全兼容任意主流编码智能体。
- **② 黄金前缀脊柱 × 时空认知双翼（100% Locked L0 KV Spine）**：左翼 [`reiji-maigo`](https://github.com/zanex-dev/reiji-maigo)（`v0.3.0`，向后双时态记忆 + 三蜂蒸馏）与右翼 [`rasen-fuukin`](https://github.com/zanex-dev/rasen-fuukin)（`v0.6.0`，向前 TriggerPin + 封绝只读预演 + VoI 耳语门控）仅在需要时经尾部/工具回执按需注入，守住 L0 系统提示词前缀 **100% 锁定、零击穿**。
- **③ 旁路观测与版本冷库（Sidecar Telemetry & Vault）**：[`acerola-orion`](https://github.com/zanex-dev/acerola-orion)（`v2.4.5`）零侵入旁路运行，实时追踪 250s KV 余温雷达、7 位精度配额与 200K 上下文水位，并在迭代验收后将历史版本经 SHA-256 校验外迁封存至外部不可删冷库。
- **④ 向内 / 向外零信任双防线（Dual Zero-Trust Perimeter）**：向内由 [`agent-blindfold`](https://github.com/zanex-dev/agent-blindfold)（`v1.2.0`）借 `PreToolUse` 钩子物理挡住本机隐私媒体与越界路径；向外由 [`kiss-shot`](https://github.com/zanex-dev/kiss-shot)（`v1.3.0`）通过端到端 `AES-256-GCM` 密文信箱，将三蜂蒸馏与重推理算力安全卸载至不可信云 GPU。

### 三条即插即用黄金流 · 3 Plug-and-Play Golden Flows

| 场景流 · Flow | 组合微内核 · Stack | 解决的核心痛点 · What It Delivers |
| :--- | :--- | :--- |
| **① 极简隐私起步**<br/>*Solo Privacy Shield* | `agent-blindfold` | 单核即插，30 秒为现有编码智能体加上本机媒体物理隔离、定时授权与防封护盾。<br/>*Drop-in `PreToolUse` firewall with timed TTL grants and fail-closed media isolation.* |
| **② 长会话认知与省钱闭环**<br/>*Cache-Locked Cognition* | `reiji-maigo` + `rasen-fuukin` + `acerola-orion` | 跨会话记忆召回 + 低噪耳语触发 + 250s KV 余温与 200K 水位看护，长程开发稳住缓存命中率。<br/>*Bitemporal recall, VoI whisper nudges, and live cache/quota/waterline telemetry without prefix busting.* |
| **③ 全栈 7×24 云边零信任合体**<br/>*Full-Stack 7×24 Zero-Trust* | 全部 6 核（`shinobu` + 双翼 + `acerola-orion` + 双防线） | 移动端安全遥控、双翼管过去与未来、向内护本机隐私、向外加密卸载三蜂蒸馏/重推理至云 GPU、旁路监控与冷库封版。<br/>*End-to-end 7×24 companion loop: guarded locally, encrypted over untrusted cloud GPUs, and fully audited.* |

---

## 同路人 · Fellow Builders

如果你同样反感臃肿的 AI 套壳框架、在意每一毫秒 KV Cache 命中率与每一寸本地隐私边界，专注底层确定性机制而非营销概念，欢迎通过各仓库的 **Issues** 与 **Pull Requests** 直接以代码和架构切磋。

对于深度共建、技术交流或企业/商业场景授权（`PolyForm Noncommercial 1.0.0` 之外的商业许可），也欢迎在对应仓库提 Issue 留言或通过 GitHub 联系洽谈。

*If you dislike bloated wrapper frameworks and care deeply about deterministic microkernels, KV-cache discipline, and verifiable local security guardrails, feel free to connect via Issues / PRs across the repos — whether for architecture critiques, collaboration, or commercial licensing inquiries.*
