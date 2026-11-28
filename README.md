<p align="center">
  <img src="assets/profile-banner.svg" width="100%" alt="琢玹 (zanex / zanex-dev) — 金声玉振，君子之器 · Forging Zero-Trust Microkernels &amp; Security Guardrails for AI Agents" />
</p>

<h1 align="center">琢玹 (<code>zanex</code> / <code>zanex-dev</code>)</h1>

<p align="center">
  <strong>金声玉振，君子之器 · Forging Zero-Trust Microkernels &amp; Security Guardrails for AI Agents</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Core%20Deps-0%20(Python%203.10%2B%20Stdlib)-3776AB" alt="0 Third-Party Core Deps (Python 3.10+ Stdlib)" />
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

1. **`0 Third-Party Core Deps (Python 3.10+ Stdlib)` — 零第三方核心依赖**
   - 核心内核仅依赖 Python 3.10+ 标准库与本地单文件 SQLite WAL；无常驻重型向量库、无隐式后台下载、无供应链漂移。
   - *Pure Python 3.10+ stdlib & single-file SQLite WAL at the core — zero external daemons, zero supply-chain drift.*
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
| [`zanex-dev/reiji-maigo`](https://github.com/zanex-dev/reiji-maigo) | **零时迷子** | `v0.2.1` | 零依赖双层工作记忆、双时态状态机、三蜂蒸馏与 MCP 微内核<br/>*Zero-dependency two-tier working memory, bitemporal state machine, headless three-bee distillation &amp; MCP microkernel* | PolyForm NC 1.0 |
| [`zanex-dev/rasen-fuukin`](https://github.com/zanex-dev/rasen-fuukin) | **螺旋风琴** | `v0.5.1` | 前瞻意图滚筒、封绝只读沙箱、VoI 破封门控与耳语蓄水池微内核<br/>*Prospective-intent cylinder, Fuzetsu read-only sandbox, VoI unseal gate &amp; whisper reservoir microkernel* | PolyForm NC 1.0 |
| [`zanex-dev/shinobu`](https://github.com/zanex-dev/shinobu) | **忍野忍** | `v1.2.0` | 零依赖 AI 伴侣微内核运行时（本地桌面 + 7×24 云边协同 + 4 锁 Telegram）<br/>*Zero-dependency AI companion microkernel runtime (local desktop + 7×24 cloud-edge sync + 4-lock Telegram)* | PolyForm NC 1.0 |
| [`zanex-dev/acerola-orion`](https://github.com/zanex-dev/acerola-orion) | **雅赛劳拉莉昂** | `v2.4.5` | Antigravity 7 位小数配额星盘、250s 缓存余温雷达、隐私账本与时光保险箱<br/>*7-decimal quota astrolabe, 250s KV cache warmth radar, privacy ledger &amp; immutable version vault* | PolyForm NC 1.0 |
| [`zanex-dev/agent-blindfold`](https://github.com/zanex-dev/agent-blindfold) | **刃下心** | `v1.2.0` | Coding Agent 本地媒体隐私与防封号 `PreToolUse` 物理防火墙<br/>*Physical `PreToolUse` firewall for Coding Agent local media privacy &amp; anti-ban isolation* | PolyForm NC 1.0 |
| [`zanex-dev/kiss-shot`](https://github.com/zanex-dev/kiss-shot) | **铁血** | `v1.3.0` | 不可信云 GPU 端到端 AES-256-GCM 加密推理桥与瞬时密文信箱<br/>*End-to-end AES-256-GCM encrypted inference bridge &amp; ephemeral ciphertext dropbox over untrusted cloud GPUs* | PolyForm NC 1.0 |

---

## 正交架构图谱 · Orthogonal Stack

```text
┌────────────────────────────────────────────────────────────────────────────┐
│  Companion & Runtime Layer                                                 │
│    shinobu (v1.2.0) ── Local Desktop · 7x24 Cloud-Edge · 4-Lock Telegram   │
├────────────────────────────────────────────────────────────────────────────┤
│  Cognitive & Prospective Microkernels (100% Locked L0 KV Cache)            │
│    reiji-maigo (v0.2.1)  ── Two-Tier Bitemporal Memory · Three-Bee Swarm   │
│    rasen-fuukin (v0.5.1) ── Prospective Intent · Fuzetsu · VoI Whisper     │
├────────────────────────────────────────────────────────────────────────────┤
│  Observability, Privacy & Zero-Trust Guardrails                            │
│    acerola-orion (v2.4.5)   ── 7-Decimal Quota · 250s Cache Radar · Vault  │
│    agent-blindfold (v1.2.0) ── PreToolUse Local Media & Anti-Ban Firewall  │
│    kiss-shot (v1.3.0)       ── Untrusted Cloud GPU AES-256-GCM Bridge      │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 同路人 · Fellow Builders

如果你同样反感臃肿的 AI 套壳框架、在意每一毫秒 KV Cache 命中率与每一寸本地隐私边界，专注底层确定性机制而非营销概念，欢迎通过各仓库的 **Issues** 与 **Pull Requests** 直接以代码和架构切磋。

对于深度共建、技术交流或企业/商业场景授权（`PolyForm Noncommercial 1.0.0` 之外的商业许可），也欢迎在对应仓库提 Issue 留言或通过 GitHub 联系洽谈。

*If you dislike bloated wrapper frameworks and care deeply about deterministic microkernels, KV-cache discipline, and verifiable local security guardrails, feel free to connect via Issues / PRs across the repos — whether for architecture critiques, collaboration, or commercial licensing inquiries.*
