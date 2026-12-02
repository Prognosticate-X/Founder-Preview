<div align="center">

<img src="assets/founder-icon.png" alt="Founder App Icon" width="128" />

# FOUNDER

**Native macOS AI Personal Operating System & Cognitive Workbench**  
**原生 macOS AI 个人操作系统与认知工作台**

[![Version](https://img.shields.io/badge/Version-0.2%20Beta-0A84FF?style=flat-square)](#)
[![Platform](https://img.shields.io/badge/Platform-macOS%2015%2B%20%7C%20Apple%20Silicon-1C1C1E?style=flat-square)](#)
[![Stack](https://img.shields.io/badge/Built%20with-SwiftUI%20%C2%B7%20Metal%20%C2%B7%20MLX%20%C2%B7%20TypeScript-34C759?style=flat-square)](#)
[![Author](https://img.shields.io/badge/Developer-Prognosticate%20X-AF52DE?style=flat-square)](https://github.com/Prognosticate-X)

[English](#-english) · [简体中文](#-简体中文)

</div>

---

> ### ✨ Vision & Early Access
>
> My goal is to build a **Founder's Assistant** — empowering anyone to create something of their own, whether that is a highly effective life or an extraordinary piece of work.
>
> This is currently a **preview repository**. If you would like to join the **early beta**, please reach out via the email on my [GitHub profile](https://github.com/Prognosticate-X). I will stay in touch with every tester to gather the most authentic hands-on feedback and continuously refine Founder.

> ### ✨ 愿景与提前内测
>
> 我的目标是打造一个**创始人助理**，所有人都可以借此创造出自己的东西——无论是高效的人生，还是令人惊叹的作品。
>
> 这里目前是**预览仓库**。如果你想要**提前内测**，请通过我 [GitHub 主页](https://github.com/Prognosticate-X)上的邮箱联系我，我会与每一个人保持联系，获取最真实的使用体验，进一步优化 Founder。

---

<a id="-english"></a>

## 🌐 English

### What is Founder?

**Founder** is a native macOS **AI Personal Operating System and Cognitive Workbench** crafted with **SwiftUI**, **Metal**, **MLX**, and an embedded **TypeScript Agent Runtime**.

Rather than being another stateless chat wrapper, Founder unifies **long-term cognitive memory**, **interactive 3D holographic knowledge visualization**, **multi-agent orchestration**, **hybrid Local (MLX) + Cloud multi-modal model routing**, **calendar & project telemetry**, **personal Wealth OS**, and **native macOS surfaces** (including a Dynamic Notch Island) into a single, local-first personal operating environment.

> **Note:** This repository (`Founder-Preview`) is the public preview and visual documentation showcase for **Founder v0.2 Beta**.

---

### 1. Kernel Boot & Local-First Architecture

At launch, the **Founder Kernel** initializes all native and embedded subsystems in parallel with full observability:

- **Cognitive Storage Layer**: SQLite WAL + FTS5 full-text search, Vector V2 HNSW semantic index, `ActiveMemoryEngine`, `StandingIntentEngine`, `KnowledgeGraphStore`, and real-time Obsidian Markdown projection.
- **Metal Rendering Pipeline**: Dedicated `MTLCommandQueue` driving the 3D Memory-Node Avatar and Holographic Knowledge Graph with GPU contention coordination during local MLX inference.
- **Agent Runtime Bridge**: Embedded JSON-RPC 2.0 stdio transport powering autonomous sub-agents, built-in tools, Skills, MCP servers, external ACP workers, and proactive scheduling.

<p align="center">
  <img src="assets/screenshots/01-kernel-boot-splash.png" alt="Founder Kernel Boot Splash" width="100%" />
  <br />
  <em>Founder Kernel startup initialization overlay showing real-time subsystem self-checks across Metal GPU, 3D Knowledge Graph, Vector V2, MCP/ACP, and MLX.</em>
</p>

---

### 2. Holographic 3D Knowledge Graph & Cognitive Memory

Founder treats your notes, conversations, skills, projects, and external folders as a living, queryable cognitive graph rendered directly on Apple Silicon via **Metal**.

- **Circular Topology Projection**: Visualizes live relationships converging around the `FOUNDER KERNEL` across `Obsidian`, `Native Memory`, `External`, `Skills`, `Projects`, and `Agents & MCP` with real-time node counts.
- **Chronological Timeline Matrix**: Maps `AGENTS & SKILLS` alongside `FILES · BY LAST CHANGE` across customizable date windows (`All`, `7D`, `30D`, `90D`, `Custom`) and granularities (`Auto`, `Day`, `Week`, `Month`).
- **Interactive Inspector & Navigation**: Search concepts instantly, fly smoothly to any node (`Fly To`), pin key anchors (`Pin`), and inspect full content, salience (`SAL`), inference tags, and confidence scores (`CONFIDENCE`).

<p align="center">
  <img src="assets/screenshots/02-holographic-projection-circle.png" alt="Holographic Projection Circle Layout" width="100%" />
  <br />
  <em>Holographic Projection — Circular topology layout showing live clusters across Obsidian notes, native memory, skills, projects, and MCP/agents.</em>
</p>

<p align="center">
  <img src="assets/screenshots/03-holographic-projection-timeline.png" alt="Holographic Projection Timeline Layout" width="100%" />
  <br />
  <em>Holographic Projection — Timeline layout organizing agents, skills, and recently modified files chronologically.</em>
</p>

<p align="center">
  <img src="assets/screenshots/04-holographic-projection-inspector.png" alt="Holographic Projection Inspector" width="100%" />
  <br />
  <em>Interactive Holographic Workspace with node search drawer, right-hand inspector (Fly To / Pin / Confidence), and dual-row layout & time dock.</em>
</p>

---

### 3. Seamless Conversational Workbench

The primary workspace combines a distraction-free conversational canvas with instant access to every subsystem:

- **Explicit Capability & Permission Pills**: Real-time top-bar indicators (`NET`, `READ`, `WRITE`, `SHELL`) keep agent permissions transparent at all times.
- **Unified Navigation & Metal Avatar**: Jump seamlessly between `Vault Index`, `Conversations`, `Calendar`, `Git Telemetry`, `Wealth`, `Skills`, and `MCP`, anchored by a live particle-sphere avatar reflecting vault state.
- **High-Capacity Smart Composer**: Supports up to **1.0M context metering**, selectable agent personas (`Default` or custom sub-agent modules), and adaptive execution modes (**Ask**, **Smart**, **Full Auto**).

<p align="center">
  <img src="assets/screenshots/05-conversations-workbench.png" alt="Conversations Workbench" width="100%" />
  <br />
  <em>Conversations Workbench featuring live permission badges (NET / READ / WRITE / SHELL), unified module sidebar, 1.0M context gauge, and Smart mode composer.</em>
</p>

---

### 4. Calendar & Project Orchestration

Founder integrates directly with **Apple Calendar** and **Reminders** via `EventKit` while adding an AI-aware task and project swimlane workflow:

- **Multi-View Planning**: Switch effortlessly between **Month**, **Week**, and **Board** views.
- **Unified Agenda**: Combines `Tasks`, `Reminders`, and `Events` alongside financial milestones (such as `Bills on Wealth OS`) and a daily agenda breakdown.

<p align="center">
  <img src="assets/screenshots/06-calendar-month-view.png" alt="Calendar Month View" width="100%" />
  <br />
  <em>Calendar module (Month view) unifying Tasks, Reminders, Events, Wealth OS bill reminders, and selected-day agenda items.</em>
</p>

---

### 5. Wealth OS — Personal Financial Telemetry

Built natively into Founder, **Wealth OS** turns personal finance into an actionable, AI-assisted cockpit (`Assets`, `Ledger`, `Plans`, `Insights`, `AI Memory`):

- **Quantum Net Worth Trajectory**: Interactive multi-range (`1W` – `MAX`) net worth curve with historical actuals, dashed future projections, and Peak / Trough / Average telemetry.
- **Free-to-Spend & Survival Runway**: Real-time liquidity breakdown against a configurable survival target line (e.g., 6.0 months).
- **AI Financial Health & Prescriptions**: Composite health score with automated risk diagnosis (runway, debt ratio, fixed-cost burden) and What-If scenario simulation.
- **Balance Sheet Breakdown**: Dedicated cards for liquid savings, investments, credit lines, fixed debt, and receivables.

<p align="center">
  <img src="assets/screenshots/07-wealth-assets-dashboard.png" alt="Founder Wealth Dashboard" width="100%" />
  <br />
  <em>Founder - Wealth (Assets tab) displaying Quantum Net Worth Trajectory, Free-to-Spend analysis, Survival Runway, AI financial health prescriptions, and balance-sheet cards.</em>
</p>

---

### 6. Unified Settings Hub & Multi-Modal Model Router

**Founder Settings** merges system preferences, model orchestration, knowledge paths, and live agent telemetry into one orbital hub with full **English / 简体中文 / 日本語** localization:

- **Orbital Hub Overview**: Six live summary cards (`Settings`, `Models`, `Knowledge & Paths`, `Subagents`, `Trace`, `Memory`) connected dynamically to the Metal 3D particle core.
- **Multi-Modal Local + Cloud Model Center**: Independent **Local** and **Cloud** configuration across **6 modalities** — **LLM**, **Embedding**, **TTS**, **ASR**, **VAD**, and **KWS** — plus **Advanced** prompt, compression, and watchdog controls.
- **Multi-LLM Routing & Independent Local Embedding**: When multiple LLMs are enabled, Founder displays a live routing pipeline (Local Pre-Planner → Cloud Escalation or Cloud Primary → Local Fallback), while Local MLX Embedding runs independently of the Local Chat LLM toggle.
- **Voice Model Freedom**: TTS, ASR, VAD, and KWS each support zero-config **System Built-in** engines (Apple AVSpeech / Speech Framework) or **Custom Local Models** (Kokoro, CosyVoice, MLX Whisper, Silero VAD, OpenWakeWord, etc.) as well as Cloud APIs.

<p align="center">
  <img src="assets/screenshots/08-settings-hub-overview.png" alt="Founder Settings Hub" width="100%" />
  <br />
  <em>Founder Settings Hub Overview pairing the orbital particle-core visual with live summary cards for Settings, Models, Knowledge & Paths, Subagents, Trace, and Memory.</em>
</p>

<p align="center">
  <img src="assets/screenshots/09-settings-models-cloud-provider.png" alt="Founder Settings Models Panel" width="100%" />
  <br />
  <em>Models Center (LLM / Cloud) featuring 6 modality tabs, Local/Cloud segmented switcher, API key pool & env var resolution, and primary routing controls.</em>
</p>

<p align="center">
  <img src="assets/screenshots/10-settings-about-founder.png" alt="Founder Settings About" width="100%" />
  <br />
  <em>Settings · About subpage (Founder v0.2 Beta, Developer: Prognosticate X) with complete English, Chinese, and Japanese localization.</em>
</p>

---

### 7. Architecture & Core Capabilities Matrix

| Layer | Technologies & Modules |
| :--- | :--- |
| **Native UI & Graphics** | Swift 6, SwiftUI, Metal (`MTLCommandQueue`), DSH 3-Tier Design System, Dynamic Notch Island |
| **On-Device AI** | Apple Silicon MLX (Local Chat LLM & independent Local Embedding), Apple Speech / AVSpeech, Custom ONNX / MLModelC voice pipelines |
| **Cloud & Multi-LLM** | Multi-provider Cloud APIs (DeepSeek, OpenAI, Anthropic, Gemini, custom OpenAI-compatible), API Key Pool, Multi-LLM Routing Pipeline |
| **Cognitive Memory** | SQLite WAL + FTS5, Vector V2 HNSW, ActiveMemoryEngine, Dialectic User Profile, Sleep Consolidation, Obsidian Vault & External Folder Mounting |
| **Agent Runtime** | Embedded TypeScript/Node/Bun loop, JSON-RPC 2.0 stdio, Sub-Agent Ledger, Skills Catalog, MCP Protocol Center, External ACP Workers |
| **Personal OS Modules** | Conversations, 3D Holographic Vault Index, Calendar & Project Board (`EventKit`), Git Telemetry, Wealth OS |
| **Localization** | Full live-switching support for **English**, **简体中文**, and **日本語** |

---
---

<a id="-简体中文"></a>

## 🇨🇳 简体中文

### 什么是 Founder？

**Founder** 是一款基于 **SwiftUI**、**Metal**、**MLX** 与嵌入式 **TypeScript Agent Runtime** 打造的原生 macOS **AI 个人操作系统与认知工作台**。

它不是普通的无状态对话套壳，而是将**长期认知记忆**、**Metal 3D 全息知识图谱**、**多智能体协同编排**、**本地 MLX + 云端多模态模型路由**、**日历与项目看板**、**个人财富系统（Wealth OS）**以及 **macOS 原生灵动岛（Notch Island）**融为一体，为你构建本地优先、全天候在线的个人智能操作环境。

> **说明**：本仓库（`Founder-Preview`）为 **Founder v0.2 Beta** 的公开预览与图文介绍仓库。

---

### 1. 内核冷启动与本地优先架构

启动时，**Founder Kernel** 会并行完成原生与嵌入式核心子系统的自检与初始化：

- **认知存储层**：SQLite WAL + FTS5 全文检索、Vector V2 HNSW 语义向量索引、`ActiveMemoryEngine`、`StandingIntentEngine`、`KnowledgeGraphStore` 及 Obsidian Markdown 实时双向投影。
- **Metal GPU 渲染管线**：独立 `MTLCommandQueue` 驱动 3D 记忆节点头像与全息知识图谱，并在本地 MLX 推理时自动执行 GPU 渲染帧率协同调度。
- **Agent 运行时桥接**：基于 JSON-RPC 2.0 stdio 协议的嵌入式智能体循环，统一调度子代理、内置工具、Skills、MCP 服务器、外部 ACP 进程与主动式定时任务。

<p align="center">
  <img src="assets/screenshots/01-kernel-boot-splash.png" alt="Founder Kernel 启动自检界面" width="100%" />
  <br />
  <em>Founder Kernel 启动初始化界面：实时展示 Metal GPU 管线、3D 知识图谱、向量索引 V2、MCP/ACP 与本地 MLX 运行时的自检加载过程。</em>
</p>

---

### 2. 全息 3D 知识图谱与长期认知记忆

Founder 将你的 Obsidian 笔记、对话沉淀的长期记忆、技能、项目与外部挂载文件夹统一映射为可交互的 3D 全息知识图谱，由 Apple Silicon 上的 **Metal** 原生加速渲染：

- **环形拓扑视图（Circle）**：以 `FOUNDER KERNEL` 为视觉核心，直观呈现 `Obsidian`、`Native Memory`、`External`、`Skills`、`Projects` 与 `Agents & MCP` 的节点数量与拓扑关联。
- **时间线矩阵视图（Timeline）**：按最近修改时间将 `AGENTS & SKILLS` 与 `FILES · BY LAST CHANGE` 以时序矩阵排列，支持多时间范围（`All` / `7D` / `30D` / `90D` / `Custom`）与粒度切换（`Auto` / `Day` / `Week` / `Month`）。
- **交互式检视与定位**：内置左侧节点搜索抽屉与右侧详情检视器，支持一键飞跃定位（`Fly To`）、锚点固定（`Pin`），并展示节点内容、显著度（`SAL`）、推理标签与置信度（`CONFIDENCE`）。

<p align="center">
  <img src="assets/screenshots/02-holographic-projection-circle.png" alt="全息知识图谱环形视图" width="100%" />
  <br />
  <em>全息知识图谱「环形视图」：以 Founder Kernel 为中心实时呈现 Obsidian 笔记、原生记忆、外部知识、技能、项目及 MCP/Agent 的拓扑连接。</em>
</p>

<p align="center">
  <img src="assets/screenshots/03-holographic-projection-timeline.png" alt="全息知识图谱时间线视图" width="100%" />
  <br />
  <em>全息知识图谱「时间线视图」：按修改时间轴呈现文件节点与 Agent/技能节点的演化矩阵。</em>
</p>

<p align="center">
  <img src="assets/screenshots/04-holographic-projection-inspector.png" alt="全息知识图谱交互式检视器" width="100%" />
  <br />
  <em>全息知识图谱交互工作台：集成左侧搜索列表、右侧节点详情检视器（Fly To / Pin / 置信度）及底部时间与视图控制栏。</em>
</p>

---

### 3. 无缝三栏对话工作台

主工作台以极简暗色美学打造专注的交互体验，同时保持对系统能力的完全掌控：

- **显式权限状态指示**：顶部栏常驻 `NET`、`READ`、`WRITE`、`SHELL` 能力权限标识，AI 每一步操作边界清晰可见。
- **统一模块导航与粒子头像**：左侧集成 `Vault Index`、`Conversations`、`Calendar`、`Git Telemetry`、`Wealth`、`Skills`、`MCP` 七大核心入口与历史会话列表，顶部 3D 粒子球实时映射知识库状态。
- **百万级上下文智能输入栏**：支持高达 **1.0M 上下文计量**、Agent 角色/子模块切换，以及 **Ask** / **Smart** / **Full Auto** 自适应执行模式。

<p align="center">
  <img src="assets/screenshots/05-conversations-workbench.png" alt="对话工作台" width="100%" />
  <br />
  <em>对话工作台（Conversations）：顶部权限胶囊（NET / READ / WRITE / SHELL）、左侧模块导航与 1.0M 上下文 Smart 模式输入框。</em>
</p>

---

### 4. 日历与项目任务编排

通过原生 `EventKit` 深度同步 **Apple 日历**与**提醒事项**，并融入面向 AI 协作的任务与项目视图：

- **多视图自由切换**：支持 **月视图（Month）**、**周视图（Week）** 与 **项目泳道看板（Board）**。
- **跨模块事件融合**：在同一时间网格中整合 `Tasks`、`Reminders`、`Events` 及来自 Wealth OS 的账单提醒，底部联动展示选中日期的详细日程。

<p align="center">
  <img src="assets/screenshots/06-calendar-month-view.png" alt="日历月视图" width="100%" />
  <br />
  <em>日历模块（月视图）：整合任务、提醒、日程事件、Wealth OS 账单节点与底部当日议程清单。</em>
</p>

---

### 5. Wealth OS — 个人财务遥测与 AI 顾问

内置于 Founder 的 **Wealth OS**（`Assets` / `Ledger` / `Plans` / `Insights` / `AI Memory`），将个人财务管理升级为可视化、可推演的智能驾驶舱：

- **量子净值轨迹图（Quantum Net Worth Trajectory）**：支持 `1W` 至 `MAX` 多周期切换，同屏呈现历史实际净值曲线、虚线未来趋势推演与峰值/谷值/均值统计。
- **自由支配额度与生存跑道**：实时拆解可自由支配现金流，并对照目标安全线（如 6.0 个月）评估生存跑道。
- **AI 财务健康评分与处方**：综合现金流防御力、负债与固定支出生成健康分与风险预警，并支持 `What-if` 情景推演。
- **五维资产负债总览**：覆盖流动储蓄、投资资产、信用额度、固定负债与应收款项。

<p align="center">
  <img src="assets/screenshots/07-wealth-assets-dashboard.png" alt="Founder 财富管理界面" width="100%" />
  <br />
  <em>Founder - Wealth（资产总览）：量子净值轨迹、自由支配额度、生存跑道、AI 财务健康处方及五类资产负债卡片。</em>
</p>

---

### 6. 统一设置中心与多模态模型路由

**Founder Settings** 将系统偏好、模型中心、知识库与路径管理以及 Agent 观测能力融为一体，并全面支持 **简体中文 / English / 日本語** 实时无缝切换：

- **轨道视觉枢纽**：左侧为 3D 粒子轨道核心，右侧以六张实时状态卡片汇总 `Settings`、`Models`、`Knowledge & Paths`、`Subagents`、`Trace` 与 `Memory`，选中模块时自动绘制发光连接线并滑出独立配置面板。
- **六大模态 Local + Cloud 模型中心**：全面覆盖 **LLM**、**Embedding**、**TTS**、**ASR**、**VAD**、**KWS** 六类能力，每种均清晰拆分为 **Local** 与 **Cloud** 配置，并辅以 **Advanced**（提示词、上下文压缩与超时看门狗）。
- **多 LLM 路由链路与本地嵌入解耦**：同时启用多个 LLM 时自动展示请求路由流向图（支持本地前置规划 → 复杂任务升级云端，或云端主模型 → 本地兜底）；本地 MLX Embedding 完全独立于本地对话 LLM 开关运行。
- **开放的本地语音模型生态**：TTS、ASR、VAD、KWS 均支持零配置的**系统内置引擎**（Apple AVSpeech / Speech Framework）与**自定义本地模型**（Kokoro、CosyVoice、MLX Whisper、Silero VAD、OpenWakeWord 等），亦可随时切换云端 API。

<p align="center">
  <img src="assets/screenshots/08-settings-hub-overview.png" alt="Founder Settings 主枢纽" width="100%" />
  <br />
  <em>Founder Settings 主枢纽：左侧轨道粒子核心与右侧六张实时统计卡片，一屏总览系统设置、模型、知识库路径、子代理、追踪与记忆状态。</em>
</p>

<p align="center">
  <img src="assets/screenshots/09-settings-models-cloud-provider.png" alt="Founder Settings 模型配置面板" width="100%" />
  <br />
  <em>模型配置中心（LLM / Cloud）：顶部六大模态标签、Local/Cloud 切换、多提供方与 API Key 密钥池管理及主路由控制。</em>
</p>

<p align="center">
  <img src="assets/screenshots/10-settings-about-founder.png" alt="Founder Settings 关于页面" width="100%" />
  <br />
  <em>设置 · 关于页面（Founder v0.2 Beta，开发者：Prognosticate X），完整支持中/英/日三语切换。</em>
</p>

---

### 7. 核心技术架构一览

| 架构层级 | 核心技术与模块 |
| :--- | :--- |
| **原生界面与图形** | Swift 6、SwiftUI、Metal（`MTLCommandQueue`）、DSH 三层设计 Token 体系、macOS 灵动岛（Notch Island） |
| **端侧本地 AI** | Apple Silicon MLX（本地对话 LLM 与独立本地 Embedding）、Apple Speech / AVSpeech、自定义 ONNX / MLModelC 语音管线 |
| **云端与多模型路由** | 多服务商云端 API（DeepSeek、OpenAI、Anthropic、Gemini 及自定义兼容端点）、API 密钥池、多 LLM 路由链路 |
| **长期认知记忆** | SQLite WAL + FTS5、Vector V2 HNSW、ActiveMemoryEngine、辩证用户画像、睡眠期记忆整合、Obsidian 库与外部文件夹挂载 |
| **智能体运行时** | 嵌入式 TypeScript/Node/Bun 循环、JSON-RPC 2.0 stdio、子代理台账、Skills 商店、MCP 协议中心、外部 ACP Worker |
| **个人 OS 模块** | 对话工作台、3D 全息知识库、日历与项目看板（`EventKit`）、Git 遥测、Wealth OS 个人财富系统 |
| **多语言国际化** | 原生支持 **简体中文**、**English**、**日本語** 实时热切换 |

---

<div align="center">

**Founder v0.2 Beta** · Crafted by **Prognosticate X**

</div>
