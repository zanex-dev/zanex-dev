<h1 align="center">琢玹 (<code>zanex-dev</code>)</h1>

<p align="center">
  <strong>金声玉振，君子之器</strong> · <em>为 AI Agent 锻造零依赖微内核、KV 缓存纪律与物理级零信任护栏。</em>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong> · 中国 · 深圳
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Core%20Deps-0%20(Python%203.15%2B%20Stdlib)-3776AB?style=flat" alt="零第三方核心依赖（Python 3.15+ 标准库）" />
  <img src="https://img.shields.io/badge/L0%20KV%20Cache-100%25%20Locked-d97706?style=flat" alt="L0 Prompt KV 缓存 100% 锁定" />
  <img src="https://img.shields.io/badge/Zero--Trust-127.0.0.1%20%2F%203s%20Audit-059669?style=flat" alt="本地环回与 3 秒源码审计" />
  <img src="https://img.shields.io/badge/Public%20Stack-1%20Assembly%20%C2%B7%207%20Kernels%20%C2%B7%201%20Grammar-be123c?style=flat" alt="1 总成 · 7 微内核 · 1 工程文法" />
</p>

---

## 工程立场

拒绝千行套壳、百个传递依赖与暗箱云同步。面向高强度真实日常开发，这里的所有基础设施只围绕三条硬约束锻造：

1. **零核心依赖** — 内核层仅依赖 Python 3.15+ 标准库与本地单文件 SQLite WAL（必要处配零依赖 Node.js stdio 桥接）；无常驻重型向量库，无隐式后台下载与供应链漂移。
2. **L0 前缀缓存 100% 锁定** — 记忆召回、前瞻低语与工具回执严格按需尾部追加，守住系统前缀不可变性，彻底消灭长会话中的隐性“记忆税”。
3. **本地环回与物理级零信任** — 默认 `127.0.0.1` / `stdio` 单写者隔离、向内 `fail-closed` 媒体防火墙、向外不可信云 GPU 端到端 `AES-256-GCM` 加密；源码克制直观，3 秒可读透安全边界。

---

## 生态总览

```text
[1. 四核合体总成]
 └── mystes (shinobu-suite) ── 单写者守护进程 · 外挂前端插槽 · 联合协议 JP-1..JP-10
      │  显式装配（0 跨核硬导入 · 无第五中控数据库）
      ▼
[2. 7 个正交零依赖微内核]
 ├── 宿主与桥接 │ shinobu（运行时宿主）     · jizaihou（JRP/1.1 与四级执行瀑布流）
 ├── 认知双翼   │ reiji-maigo（向后记忆）   · rasen-fuukin（向前意图与耳语门控）
 ├── 旁路观测   │ acerola-orion（250s KV 余温 · 7 位配额 · 不可变版本冷库）
 └── 零信任双边 │ agent-blindfold（向内护盾）· kiss-shot（向外端到端加密云推理）

[3. 工程文法与协作工作流]
 └── grammatica (MIT) ── AGY × Codex 三档路由 · EOQ 200K 水位守卫 · Context GC
```

---

## 分层项目索引

### 1. 四核合体总成（`1 仓`）

将四个核心微内核显式装配为开箱即用的总成容器，不引入跨核硬导入，也不另造第五中控数据库。同时支持 **Mode A**（独立 stdio MCP 配置）与 **Mode B**（单进程 `127.0.0.1` + `pid.lock` 无头守护进程与外挂前端插槽），遵循权威联合协议 [`JOINT_PROTOCOL_ZH.md`](https://github.com/zanex-dev/mystes/blob/main/JOINT_PROTOCOL_ZH.md)（`JP-1..JP-10`）。

| 仓库 | 代号 | 版本 | 核心定位 | 协议 |
| :--- | :--- | :---: | :--- | :---: |
| [`zanex-dev/mystes`](https://github.com/zanex-dev/mystes) | **Mystes / 密斯提斯**（`shinobu-suite`） | `v0.1.0` | 四核合体总成（`shinobu` × `reiji-maigo` × `rasen-fuukin` × `jizaihou`）、无头单写者守护进程、外挂前端插槽与 `JP-1..JP-10` | PolyForm NC 1.0<br/>*（协议/模板：MIT）* |

### 2. 正交微内核（`7 仓`）

7 个微内核之间保持 **0 相互硬依赖**——既可通过 `mystes` 合体运行，也可单拎任意 1 个核直接插入 Claude Code、Gemini CLI、Codex 或任意 MCP 宿主。

| 所属层 | 仓库 | 代号 | 版本 | 核心定位 | 协议 |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **宿主** | [`zanex-dev/shinobu`](https://github.com/zanex-dev/shinobu) | **忍野忍** · Shinobu | `v1.6.0` | AI 伴侣微内核运行时——冻结 L0 前缀、本地桌面 + 7×24 云边协同、四重锁 Telegram、HTTP/SSE 与外挂前端插槽 | PolyForm NC 1.0<br/>*（协议/内联 Manifest：MIT）* |
| **桥接** | [`zanex-dev/jizaihou`](https://github.com/zanex-dev/jizaihou) | **自在法** · Jizaihou | `v0.10.0` | 通用软件神经桥接层——`JRP/1.1` 原位干涉协议、四级执行瀑布流、15 面板 Web 工作台、`mcp-desktop` 与 0-Token 信号微内核 | PolyForm NC 1.0<br/>*（协议/JRP：MIT）* |
| **记忆** | [`zanex-dev/reiji-maigo`](https://github.com/zanex-dev/reiji-maigo) | **零时迷子** · Reiji-Maigo | `v0.4.0` | 双层工作记忆、双时态状态机、三通道混合召回、无头三蜂蒸馏与防记忆税账本 | PolyForm NC 1.0<br/>*（协议：MIT）* |
| **意图** | [`zanex-dev/rasen-fuukin`](https://github.com/zanex-dev/rasen-fuukin) | **螺旋风琴** · Rasen-Fuukin | `v0.7.0` | 前瞻意图滚筒、封绝只读预演沙箱、VoI 破封门控与锁前缀耳语蓄水池 | PolyForm NC 1.0<br/>*（协议：MIT）* |
| **观测** | [`zanex-dev/acerola-orion`](https://github.com/zanex-dev/acerola-orion) | **雅赛劳拉莉昂** · Acerola-Orion | `v2.5.0` | 零侵入 7 位小数配额星盘、250s KV 余温雷达、200K 水位看护、Win32 孤儿进程守卫与 SHA-256 版本冷库 | PolyForm NC 1.0<br/>*（协议：MIT）* |
| **向内** | [`zanex-dev/agent-blindfold`](https://github.com/zanex-dev/agent-blindfold) | **刃下心** · Heart-Under-Blade | `v1.2.0` | Coding Agent 本地媒体隐私与防封号 `PreToolUse` 物理防火墙（默认 `fail-closed` + 限时 TTL 授权） | PolyForm NC 1.0 |
| **向外** | [`zanex-dev/kiss-shot`](https://github.com/zanex-dev/kiss-shot) | **铁血** · Kiss-Shot | `v1.3.0` | 不可信云 GPU 端到端 `AES-256-GCM` 加密推理桥与瞬时密文信箱，安全卸载三蜂蒸馏与重推理 | PolyForm NC 1.0 |

### 3. 工程文法与协作工作流（`1 仓`）

沉淀自日常多 Agent 工程实践的无强绑定方法论与按需拆装配件。

| 仓库 | 代号 | 核心内容与交付物 | 协议 |
| :--- | :--- | :--- | :---: |
| [`zanex-dev/grammatica`](https://github.com/zanex-dev/grammatica) | **Grammatica / 格拉玛提卡** | **方法论文档**（AGY × Codex 三档路由、Context GC、EOQ 200K 换窗）· **零依赖插件**（`code_outline.py`、Node.js stdio `codex-mcp-bridge`、`workspace-finder`）· **默认 `opt-in` / `fail-open` 参考配件**（`eoq_context_guard`、`BRIEF.md` 物理围栏调度器、`session-recall`、`kv-keepalive`） | MIT |

---

## 按需切入

- **30 秒给现有编码智能体加上本地隐私护盾**：直接装 [`agent-blindfold`](https://github.com/zanex-dev/agent-blindfold)。
- **想要持久记忆与主动提醒，但绝不击穿 KV 缓存**：组合 [`reiji-maigo`](https://github.com/zanex-dev/reiji-maigo) + [`rasen-fuukin`](https://github.com/zanex-dev/rasen-fuukin) + [`acerola-orion`](https://github.com/zanex-dev/acerola-orion)。
- **需要 7×24 全栈合体或多智能体工程协作流**：四核守护进程从 [`mystes`](https://github.com/zanex-dev/mystes) 起步，Antigravity × Codex 协作文法见 [`grammatica`](https://github.com/zanex-dev/grammatica)。

---

## 协议与交流

- **7 个微内核与 `mystes` 默认范围**：除明确 MIT 白名单与自带声明的第三方材料外，全仓其余文件采用 [`PolyForm Noncommercial 1.0.0`](https://polyformproject.org/licenses/noncommercial/1.0.0/) 非商业源码可见许可；超出 Permitted Purpose 的使用须事先取得 [`zanex-dev`](https://github.com/zanex-dev) 书面授权。
- **链接项目的 MIT 白名单**：公开协议规范（`*PROTOCOL*.md`、`jizaihou/docs/JRP_SPEC.md`）、Mystes 的 `configs/*.json` 与 `frontend/manifest.json`、Shinobu 在 `FRONTEND_PROTOCOL*.md` / `FRONTEND_GUIDE*.md` 中的内联极简前端 `manifest.json` 模板，以及仅限 Jizaihou 三个独立客户端模板的生成输出（`node_preload` / `blender_addon` / `godot_autoload`）采用纯 [MIT](https://spdx.org/licenses/MIT.html)。Copyright (c) 2026 zanex-dev；复制或再分发本协议规范、模板及其实质部分时须保留版权与许可声明。`adapter_emitter.py`、依赖内核的 `python_embed` 与其余运行实现继续适用 PolyForm NC。
- **`grammatica`**：`MIT`。
- **本个人主页仓**：`All rights reserved.`；链接项目各自遵循其仓库许可。

欢迎在对应仓库通过 **Issues** 交流架构、反馈问题，或洽谈 `PolyForm Noncommercial 1.0.0` 之外的商业授权。PolyForm 非商业许可仓库在未事先签署允许 `zanex-dev` 进行商业双许可的书面贡献者授权协议前，暂不合并外部代码 PR，也不直接采纳通过 Issue、Discussion 或其他渠道提交的外部可版权代码/文档补丁（无书面协议时仅可基于事实性问题反馈独立实现）；`grammatica` 按标准 MIT 流程接受 PR。
