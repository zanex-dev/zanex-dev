<h1 align="center">琢玹 (<code>zanex-dev</code>)</h1>

<p align="center">
  <strong>金声玉振，君子之器</strong> · <em>Forging zero-dependency microkernels, KV-cache discipline, and physical zero-trust guardrails for AI agents.</em>
</p>

<p align="center">
  <strong>English</strong> · <a href="README_ZH.md">简体中文</a> · Shenzhen, China
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Core%20Deps-0%20(Python%203.15%2B%20Stdlib)-3776AB?style=flat" alt="0 Core Dependencies (Python 3.15+ Stdlib)" />
  <img src="https://img.shields.io/badge/L0%20KV%20Cache-100%25%20Locked-d97706?style=flat" alt="100% Locked L0 KV Cache" />
  <img src="https://img.shields.io/badge/Zero--Trust-127.0.0.1%20%2F%203s%20Audit-059669?style=flat" alt="127.0.0.1 / 3-Second Source Audit" />
  <img src="https://img.shields.io/badge/Public%20Stack-1%20Assembly%20%C2%B7%207%20Kernels%20%C2%B7%201%20Grammar-be123c?style=flat" alt="1 Assembly · 7 Kernels · 1 Grammar" />
</p>

---

## Engineering Stance

No wrapper bloat, no dependency jungles, no opaque cloud sync. Everything here is built for high-intensity daily agent workloads around three invariants:

1. **Zero Core Dependencies** — Pure Python 3.15+ stdlib and single-file SQLite WAL at the kernel layer (plus zero-dep Node.js stdio bridging where needed). No vector-DB daemons, no silent background downloads.
2. **100% Locked L0 Prompt KV Cache** — Memory recall, prospective whispers, and tool receipts append strictly at the tail so long sessions never bust your prefix cache or pay hidden *MemoryTax*.
3. **Loopback & Physical Zero-Trust** — Default `127.0.0.1` / `stdio` single-writer isolation, fail-closed `PreToolUse` media firewalls, and end-to-end `AES-256-GCM` over untrusted cloud GPUs — lean enough for a 3-second source audit.

---

## Ecosystem Map

```text
┌─ 1. Quad-Kernel Assembly ───────────────────────────────────────────────────┐
│  mystes (shinobu-suite) ── Single-writer daemon · Frontend slot · JP-1..10  │
└───────────────────────────────┬─────────────────────────────────────────────┘
                                │ explicit wiring (0 hard cross-imports)
┌─ 2. 7 Orthogonal Microkernels ┴─────────────────────────────────────────────┐
│  Host & Bridge   │ shinobu (runtime)         · jizaihou (JRP/1.1 & 4-tier)  │
│  Cognitive Wings │ reiji-maigo (past/memory) · rasen-fuukin (future/intent) │
│  Telemetry       │ acerola-orion (250s KV warmth · 7-dec quota · vault)     │
│  Zero-Trust Edge │ agent-blindfold (inbound) · kiss-shot (outbound E2EE)    │
└─────────────────────────────────────────────────────────────────────────────┘
┌─ 3. Engineering Grammar & Workflow ─────────────────────────────────────────┐
│  grammatica (MIT) ── AGY × Codex routing · EOQ 200K guard · Context GC      │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Repositories by Layer

### 1. Quad-Kernel Assembly (`1 repo`)

Ready-to-run assembly vessel connecting four core microkernels without hard cross-imports or a fifth coordinator database. Supports both **Mode A** (isolated stdio MCP configs) and **Mode B** (in-process single-writer `127.0.0.1` daemon with `pid.lock` and external frontend slot) under [`JOINT_PROTOCOL.md`](https://github.com/zanex-dev/mystes/blob/main/JOINT_PROTOCOL.md) (`JP-1..JP-10`).

| Repository | Codename | Version | Role | License |
| :--- | :--- | :---: | :--- | :---: |
| [`zanex-dev/mystes`](https://github.com/zanex-dev/mystes) | **Mystes** (`shinobu-suite`) | `v0.1.0` | Quad-kernel assembly (`shinobu` × `reiji-maigo` × `rasen-fuukin` × `jizaihou`), headless single-writer daemon, frontend slot & `JP-1..JP-10` | PolyForm NC 1.0<br/>*(Spec/Templates: MIT)* |

### 2. Orthogonal Microkernels (`7 repos`)

All 7 microkernels carry **zero hard cross-dependencies** — interlock them through `mystes`, or drop any single kernel standalone into Claude Code, Gemini CLI, Codex, or any MCP host.

| Layer | Repository | Codename | Version | Role | License |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **Host** | [`zanex-dev/shinobu`](https://github.com/zanex-dev/shinobu) | **Shinobu** · 忍野忍 | `v1.6.0` | AI companion microkernel runtime — frozen L0 prefix, local desktop, 7×24 cloud-edge sync, 4-lock Telegram, HTTP/SSE & frontend slot | PolyForm NC 1.0<br/>*(Protocols/Inline Manifest: MIT)* |
| **Bridge** | [`zanex-dev/jizaihou`](https://github.com/zanex-dev/jizaihou) | **Jizaihou** · 自在法 | `v0.10.0` | Universal software bridge — `JRP/1.1` reality protocol, 4-tier actuation waterfall, 15-panel Web workbench, `mcp-desktop` & 0-token signal kernel | PolyForm NC 1.0<br/>*(Protocols/JRP: MIT)* |
| **Memory** | [`zanex-dev/reiji-maigo`](https://github.com/zanex-dev/reiji-maigo) | **Reiji-Maigo** · 零时迷子 | `v0.4.0` | Two-tier working memory, bitemporal state machine, 3-channel hybrid recall, headless three-bee distillation & Anti-MemoryTax ledger | PolyForm NC 1.0<br/>*(Protocols: MIT)* |
| **Intent** | [`zanex-dev/rasen-fuukin`](https://github.com/zanex-dev/rasen-fuukin) | **Rasen-Fuukin** · 螺旋风琴 | `v0.7.0` | Prospective-intent cylinder, read-only Fuzetsu rehearsal sandbox, VoI unseal gate & prefix-safe whisper reservoir | PolyForm NC 1.0<br/>*(Protocols: MIT)* |
| **Telemetry** | [`zanex-dev/acerola-orion`](https://github.com/zanex-dev/acerola-orion) | **Acerola-Orion** · 雅赛劳拉莉昂 | `v2.5.0` | Sidecar 7-decimal quota astrolabe, 250s KV warmth radar, 200K context waterline guard, Win32 orphan guard & SHA-256 version vault | PolyForm NC 1.0<br/>*(Protocols: MIT)* |
| **Inbound** | [`zanex-dev/agent-blindfold`](https://github.com/zanex-dev/agent-blindfold) | **Heart-Under-Blade** · 刃下心 | `v1.2.0` | Fail-closed `PreToolUse` physical firewall for local media privacy, timed TTL grants & anti-ban path isolation | PolyForm NC 1.0 |
| **Outbound** | [`zanex-dev/kiss-shot`](https://github.com/zanex-dev/kiss-shot) | **Kiss-Shot** · 铁血 | `v1.3.0` | End-to-end `AES-256-GCM` OpenAI inference bridge & ephemeral ciphertext dropbox for offloading heavy work to untrusted cloud GPUs | PolyForm NC 1.0 |

### 3. Engineering Grammar & Workflow (`1 repo`)

Modular, zero-lock-in methodology and opt-in reference tools distilled from daily multi-agent engineering.

| Repository | Codename | Scope & Deliverables | License |
| :--- | :--- | :--- | :---: |
| [`zanex-dev/grammatica`](https://github.com/zanex-dev/grammatica) | **Grammatica** · 格拉玛提卡 | **Docs** (AGY × Codex 3-tier routing, Context GC, EOQ 200K handoff) · **Zero-dep plugins** (`code_outline.py`, Node.js stdio `codex-mcp-bridge`, `workspace-finder`) · **Opt-in fail-open extras** (`eoq_context_guard`, `BRIEF.md` runner, `session-recall`, `kv-keepalive`) | MIT |

---

## Where to Start

- **Need a 30-second privacy shield for your coding agent?** Start with [`agent-blindfold`](https://github.com/zanex-dev/agent-blindfold).
- **Want persistent memory & proactive triggers without thrashing KV cache?** Combine [`reiji-maigo`](https://github.com/zanex-dev/reiji-maigo) + [`rasen-fuukin`](https://github.com/zanex-dev/rasen-fuukin) + [`acerola-orion`](https://github.com/zanex-dev/acerola-orion).
- **Want the assembled 7×24 stack or multi-agent workflow playbook?** Start with [`mystes`](https://github.com/zanex-dev/mystes) for the quad-kernel daemon, or [`grammatica`](https://github.com/zanex-dev/grammatica) for Antigravity × Codex workflows.

---

## Licensing & Connect

- **Microkernels & `mystes` default scope**: All files outside the explicit MIT whitelist and third-party notices use [`PolyForm Noncommercial 1.0.0`](https://polyformproject.org/licenses/noncommercial/1.0.0/), a Noncommercial Source-Available license; uses outside its Permitted Purpose require prior written authorization from [`zanex-dev`](https://github.com/zanex-dev).
- **MIT whitelist in the linked projects**: Public protocol specifications (`*PROTOCOL*.md`, `jizaihou/docs/JRP_SPEC.md`), Mystes `configs/*.json` and `frontend/manifest.json`, Shinobu's inline minimal frontend `manifest.json` template in `FRONTEND_PROTOCOL*.md` / `FRONTEND_GUIDE*.md`, and only the generated Jizaihou `node_preload` / `blender_addon` / `godot_autoload` standalone clients use [MIT](https://spdx.org/licenses/MIT.html). Copyright (c) 2026 zanex-dev; retain the copyright and permission notice when copying or redistributing these specifications, templates, or substantial portions thereof. Jizaihou `adapter_emitter.py`, runtime-dependent `python_embed`, and all other runtime implementations remain PolyForm NC.
- **`grammatica`**: `MIT`.
- **This profile repository**: `All rights reserved.` Linked projects retain their own repository licenses.

For architecture critiques, collaboration, or commercial licensing inquiries beyond PolyForm Noncommercial, open an Issue on the corresponding repository. For PolyForm Noncommercial repositories, without a prior written contributor license agreement granting `zanex-dev` commercial dual-licensing rights, external code pull requests are not merged and external copyrightable patches or contributions submitted via Issues, Discussions, or other channels are not incorporated (factual feedback may be independently re-implemented); `grammatica` accepts standard MIT pull requests.
