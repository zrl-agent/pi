# Pi 项目全模块全景介绍

本文档梳理了 `pi` Monorepo 仓库（`study` 分支）中**全部模块**的职责定位、核心源码结构与模块间协作关系，涵盖 `packages/` 下的 **12 个核心包**、`apps/` 下的 **3 个跨端应用**，以及仓库级工程支撑目录，作为逐模块精读源码前的全景参考手册。

---

## 一、整体架构分层

Pi 采用 **TypeScript Monorepo**（辅以少量 Rust 守护进程、Swift macOS 客户端和 C# Windows 客户端）架构，整体自底向上可分为 **5 个层次**：

```mermaid
graph TD
    subgraph L5["5. 跨端工作台应用层 (apps/)"]
        ROAM["apps/roam<br/>Web/服务端工作台与插件生态"]
        RMAC["apps/roam-mac<br/>macOS 原生客户端 (Swift)"]
        RWIN["apps/roam-windows<br/>Windows 原生客户端 (C#/.NET)"]
        RMAC --> ROAM
        RWIN --> ROAM
    end

    subgraph L4["4. 终端产品与交互层"]
        CA["packages/coding-agent<br/>交互式编程助手 CLI & SDK"]
        TUI["packages/tui<br/>差分渲染终端 UI 库"]
        CA --> TUI
    end

    subgraph L3["3. 运行时编排、持久化与评测层"]
        CHORD["packages/chord<br/>跨进程对象运行时 (v2)"]
        DUR["packages/durable<br/>持久化会话/任务/文档运行时"]
        CM["packages/codemode<br/>代码执行式工具编排"]
        EVAL["packages/evals<br/>Agent 自动化评测体系"]
        ROAM --> CHORD
        ROAM --> DUR
        ROAM --> CM
        DUR --> CHORD
        DUR --> CM
    end

    subgraph L2["2. Agent 核心引擎与工具底座层"]
        AGENT["packages/agent<br/>核心 Agent Loop"]
        ENV["packages/env<br/>本地/远程环境抽象 & Rust Daemon"]
        MCP["packages/mcp<br/>MCP 协议客户端与传输层"]
        CA --> AGENT
        CA --> MCP
        DUR --> ENV
        ROAM --> ENV
    end

    subgraph L1["1. 地基与契约层"]
        AI["packages/ai<br/>统一多厂商 LLM 抽象层"]
        SCHEMA["packages/schema<br/>结构化 Schema 定义与校验"]
        TEL["packages/telemetry<br/>厂商中立遥测与指标契约"]
        AGENT --> AI
        AI --> SCHEMA
        AI --> TEL
        CHORD --> TEL
    end
```

> **非代码可视化图解**（无需支持 Mermaid 渲染即可直接浏览）：

![Pi 项目五层整体架构全景（非代码可视化图解）](./assets/00-modules-overview-arch.svg)

---

## 二、全模块速查总表

### 1. `packages/` 核心包（12 个）

| 层次 | 目录 | 包定位 | 一句话职责 |
| :--- | :--- | :--- | :--- |
| 地基与契约 | `packages/ai` | `@earendil-works/pi-ai` | 统一多厂商 LLM 流式调用、Tool Calling、认证与模型目录管理 |
| 地基与契约 | `packages/schema` | 结构化 Schema 引擎 | 提供 TypeBox 风格静态类型推导、Schema 编译校验、类型转换与错误解释 |
| 地基与契约 | `packages/telemetry` | `@earendil-works/pi-telemetry` | 厂商中立的遥测契约、指标定义、内存/空实现适配器与一致性测试 |
| 核心与底座 | `packages/agent` | `@earendil-works/pi-agent-core` | 极简核心 Agent Loop、消息状态管理与流式工具调度中枢 |
| 核心与底座 | `packages/env` | 跨平台运行环境底座 | 封装进程、终端 PTY、文件检索/监听、SSH 远程连接与 Rust 守护进程 |
| 核心与底座 | `packages/mcp` | MCP 协议接入层 | 实现 Model Context Protocol 客户端、传输层、OAuth 认证与工具输出限流 |
| 产品与交互 | `packages/tui` | `@earendil-works/pi-tui` | 支持差分渲染、流式 Markdown/LaTeX、终端图片与富文本编辑器的终端 UI 库 |
| 产品与交互 | `packages/coding-agent` | `@earendil-works/pi-coding-agent` | 完整的终端编程助手，集成会话管理、上下文压缩、内置工具、扩展/Skill 与 SDK |
| 编排与进阶 | `packages/chord` | `@earendil-works/chord` | 跨进程应用对象运行时（契约、文档、存储、同步、热重载插件、HTTP/Worker/多端客户端） |
| 编排与进阶 | `packages/durable` | `@earendil-works/pi-durable` | 支持断点续跑、分支（fork）、事务写入与多存储后端的持久化会话/任务/文档运行时 |
| 编排与进阶 | `packages/codemode` | 代码执行模式引擎 | 通过工具发现、排序与声明生成，让模型以编写并执行代码的方式编排工具调用 |
| 编排与进阶 | `packages/evals` | Agent 评测框架 | 基于 Docker 隔离环境的自动化评测计划编排、执行器与结果报告系统 |

### 2. `apps/` 应用层（3 个）

| 目录 | 技术栈 | 一句话职责 |
| :--- | :--- | :--- |
| `apps/roam` | TypeScript / Node / Web | Pi Roam 模块化工作台服务端与 Web 前端，内置 40+ 业务插件 |
| `apps/roam-mac` | Swift / Xcode (`PiKit`) | Pi Roam 的 macOS 原生桌面客户端外壳与宿主桥接 |
| `apps/roam-windows` | C# / .NET (`Pi.Core`) | Pi Roam 的 Windows 原生桌面客户端外壳、WebView 桥接与本地通信管道 |

---

## 三、`packages/` 各模块详解

### 第一层：地基与契约层

#### 1. `packages/ai`（统一多厂商 LLM 抽象层）
* **解决什么问题**：不同大模型厂商在流式事件格式、Tool Calling 协议、思考过程（thinking/reasoning）、认证方式（API Key / OAuth）和模型参数上差异巨大。`packages/ai` 向上暴露统一接口，屏蔽底层厂商差异。
* **核心源码结构**：
  * `src/providers/`：内置数十家模型厂商与网关适配器（OpenAI、OpenAI Codex、Anthropic、Google、Google Vertex、Google AI Ultra、Amazon Bedrock、Azure、DeepSeek、Mistral、xAI、Groq、Cerebras、Fireworks、Together、OpenRouter、Cloudflare AI Gateway / Workers AI、Vercel AI Gateway、Hugging Face、GitHub Copilot、MoonshotAI / Kimi Coding、Qwen Token Plan、MiniMax、Xiaomi、ZAI 等），并配套各自的 `*.models.ts` 清单以及 `images/`、`classifiers/` 子能力。
  * `src/model-catalog.ts` / `src/models-store.ts` / `src/models.generated.ts`：模型目录管理与自动生成的模型元数据。
  * `src/auth/`、`src/oauth.ts`、`src/bun-oauth.ts`、`src/env-api-keys.ts`：环境变量密钥读取与多端 OAuth 登录流程。
  * `src/cache-warming.ts`、`src/compat/`、`src/telemetry.ts`：Prompt 缓存预热、跨厂商兼容层与遥测埋点。
* **学习重点**：看它是如何定义统一的流式响应抽象、如何组织多厂商模型目录，以及如何实现按需懒加载（如 `lazy-bedrock-provider.ts`、`lazy-oauth.ts`）以降低启动开销。

#### 2. `packages/schema`（结构化 Schema 定义与校验层）
* **解决什么问题**：Agent 的工具入参、模型结构化输出、配置文件和跨进程契约都需要严格的类型约束与运行时校验。
* **核心源码结构**：
  * `src/builders.ts` / `src/typebox-static.ts`：Schema 构建器与静态 TypeScript 类型推导。
  * `src/compiler.ts` / `src/validator.ts` / `src/checks.ts`：Schema 编译与高性能运行期校验。
  * `src/coerce.ts` / `src/formats/` / `src/resolver.ts`：类型强制转换、常用格式校验器与引用解析。
  * `src/annotations.ts` / `src/explain.ts`：元数据注解与面向人类/模型的可读校验错误解释。
* **学习重点**：重点看 `explain.ts` 和 `coerce.ts`——在 Agent 场景下，把校验失败清晰地反馈给模型以引导自我纠错非常关键。

#### 3. `packages/telemetry`（厂商中立遥测契约层）
* **解决什么问题**：避免核心业务代码与特定监控厂商（如 OpenTelemetry 某实现或某 SaaS 平台）强耦合。
* **核心源码结构**：
  * `src/index.ts` / `src/metrics.ts`：遥测核心接口与指标模型。
  * `src/memory.ts` / `src/noop.ts`：内存参考实现（便于测试和调试）与零开销空实现。
  * `src/render.ts` / `src/testing/`：遥测数据渲染与适配器一致性测试套件（conformance tests）。
* **学习重点**：学习如何通过“契约 + Noop 默认实现 + 内存参考实现 + 一致性测试”来设计干净的可观测性抽象。

---

### 第二层：核心引擎与工具底座层

#### 4. `packages/agent`（核心 Agent Loop）
* **解决什么问题**：抽象出最纯粹、与 UI 和具体工具解耦的 Agent 执行循环。
* **核心源码结构**（全包仅 6 个核心源码文件，非常干净）：
  * `src/agent.ts`：面向调用方的 `Agent` 封装与状态管理。
  * `src/agent-loop.ts`：核心执行循环（请求模型 → 消费流式输出 → 解析并执行 Tool Calls → 回填 Tool Results → 判断继续迭代或终止）。
  * `src/stream-fn.ts` / `src/proxy.ts`：流式调用函数抽象与代理支持。
  * `src/types.ts` / `src/index.ts`：核心消息、事件、工具与状态类型定义。
* **学习重点**：**整个仓库最优先精读的模块**。代码量极小，能让你在最短时间内吃透 Pi 的核心控制流、事件流推送和中断/错误处理设计。

#### 5. `packages/env`（本地/远程运行环境抽象与守护进程）
* **解决什么问题**：Agent 不仅要在本地跑，还要支持远程机器（SSH）或统一守护进程管理；同时需要跨平台（macOS / Linux / Windows）稳定执行命令、读写与搜索文件、管理 PTY 终端。
* **核心源码结构**：
  * TypeScript 侧（`src/`）：`process.ts`（进程执行）、`terminal.ts`（终端会话）、`file-search.ts` & `list-files.ts`（文件检索）、`paths.ts`（路径规范化）、`watch.ts`（文件变更监听）、`http.ts`、`ssh.ts` & `remote-env.ts`（SSH 远端环境）、`connection.ts` & `daemon-commands.ts`（守护进程协议）。
  * Rust 侧（`daemon/`）：独立 Cargo 工程（`Cargo.toml`、`build.rs`、`src/`），提供高性能本地/远端环境守护进程。
* **学习重点**：理解 TS 控制面与 Rust 守护进程如何分工协作，以及如何把“本地环境”和“SSH 远程环境”抽象为统一接口。

#### 6. `packages/mcp`（MCP 协议客户端与接入层）
* **解决什么问题**：让 Pi 无缝对接外部 Model Context Protocol (MCP) 工具服务器，并安全地把外部工具转换为模型可调用的工具定义。
* **核心源码结构**：
  * `src/client.ts`、`src/protocol/`、`src/transports/`：MCP 客户端核心、协议消息处理与多种传输方式。
  * `src/auth-provider.ts`、`src/oauth/`：MCP 服务的认证与 OAuth 授权支持。
  * `src/config.ts`、`src/config-schema.ts`、`src/input-schema.ts`、`src/result-schema.ts`：配置解析与入参/出参 Schema 校验。
  * `src/naming.ts`、`src/model-content.ts`、`src/output-limit.ts`：工具命名防冲突、内容格式转换与大输出截断保护。
* **学习重点**：关注 `output-limit.ts`（防止外部工具返回海量内容撑爆上下文）和 `input-schema.ts`（外部 Schema 兼容清洗）。

---

### 第三层：终端交互与 Coding Agent 产品层

#### 7. `packages/tui`（差分渲染终端 UI 库）
* **解决什么问题**：终端 AI 助手需要高频流式刷新 Markdown、代码高亮、折叠面板、多行输入框和图片，传统全量重绘会导致严重闪烁和卡顿。
* **核心源码结构**：
  * 核心引擎：`src/tui.ts`、`src/tui-main-screen.ts`、`src/tui-alt-screen.ts`（主屏与备用屏管理）、`src/layout.ts` / `src/layout-node.ts`（布局系统）、`src/terminal.ts`、`src/stdin-buffer.ts`。
  * 输入与编辑体验：`src/editor-component.ts`、`src/autocomplete.ts`、`src/fuzzy.ts`、`src/kill-ring.ts`、`src/undo-stack.ts`、`src/keys.ts`、`src/keybindings.ts`、`src/wheel-scroll.ts`、`src/word-navigation.ts`。
  * 渲染增强：`src/oklab.ts` / `src/colors.ts` / `src/terminal-colors.ts`（色彩空间与主题适配）、`src/latex.ts`（公式渲染）、`src/terminal-image.ts`（终端图片渲染）、`native/`（原生平台能力）。
  * 组件库（`src/components/`）：`markdown.ts`、`editor.ts`、`input.ts`、`select-list.ts`、`settings-list.ts`、`scroll-view.ts`、`box.ts`、`h-stack.ts`、`v-stack.ts`、`stack.ts`、`image.ts`、`loader.ts`、`cancellable-loader.ts`、`mouse-region.ts` 等。
* **学习重点**：如只关注 Agent 后端原理，可先略读；若对终端渲染性能优化、差分更新或富交互 CLI 感兴趣，非常值得深入。

#### 8. `packages/coding-agent`（交互式编程助手 CLI & SDK）
* **解决什么问题**：将底层能力整合为开箱即用、高度可定制的终端编程助手，同时支持脚本自动化与嵌入式集成。
* **核心源码结构**：
  * **多运行模式（`src/modes/` + 入口文件）**：
    * `interactive/`：完整终端交互模式（配合 `packages/tui`）。
    * `print-mode.ts` & `json-event.ts`：非交互式单次打印与结构化 JSON 事件流模式。
    * `rpc/` & `src/rpc-entry.ts`：面向外部宿主进程控制的 RPC 模式。
    * `src/core/sdk.ts`：TypeScript SDK 编程接口。
  * **会话与上下文治理（`src/core/`）**：
    * `agent-session.ts`、`agent-session-runtime.ts`、`session-manager.ts`：会话生命周期与持久化。
    * `compaction/`（`compaction.ts`、`branch-summarization.ts`）：长对话上下文自动压缩与分支摘要。
    * `export-html/` & `session-export.ts`：会话导出为独立 HTML。
    * `system-prompt.ts`、`messages.ts`、`output-guard.ts`、`nested-tool-calls.ts`、`usage-totals.ts`、`cache-warmer.ts`。
  * **内置编程工具（`src/core/tools/`）**：
    * 文件与检索：`read.ts`、`write.ts`、`edit.ts`（含 `edit-diff.ts`）、`find.ts`、`grep.ts`、`ls.ts`。
    * 命令执行：`bash.ts`、`powershell.ts`。
    * 并发与输出控制：`file-mutation-queue.ts`（文件变更串行保护）、`output-accumulator.ts`、`truncate.ts`、`renderers/`。
  * **可扩展生态（`src/core/`）**：
    * `extensions/`（`loader.ts`、`runner.ts`、`jiti-loader.ts`、`virtual-modules.ts`）：基于 jiti 的 TypeScript 扩展加载与运行机制。
    * `skills.ts`、`prompt-templates.ts`、`slash-commands.ts`、`mcp-servers.ts`、`package-manager.ts`（Pi 包安装与管理）。
    * `project-trust.ts`、`trust-manager.ts`、`auth-storage.ts`、`model-registry.ts`、`virtual-models.ts`。
* **学习重点**：**工程实战价值最高的模块**。重点吸收其 `compaction`（上下文压缩）、`tools/`（尤其是 `edit-diff`、`file-mutation-queue`、`truncate`）、`extensions` 扩展架构和 `skills` 机制。

---

### 第四层：运行时编排、持久化与评测层

#### 9. `packages/chord`（跨进程应用对象运行时）
* **解决什么问题**：当应用演进为多进程/多端协同的工作台（如 `apps/roam`）时，需要一套统一的跨进程对象状态同步、持久化、插件热重载与多端渲染底座。
* **核心源码结构**（Chord v2）：
  * 核心抽象：`src/contracts/`（契约）、`src/documents/`（文档模型）、`src/state/`（状态机）、`src/delta/` & `src/sync/`（增量状态同步）、`src/registries/`。
  * 存储与通信：`src/store/`、`src/sqlite/`、`src/link/`、`src/remote/`、`src/host/`、`src/jobs/`。
  * 运行时与多端接入：`src/node/`（HTTP 服务、Workers、热重载插件运行时）、`src/surfaces/`、`src/web/`、`src/react/`、`src/tui/`。
  * 观测：`src/telemetry.ts`、`src/telemetry-ingest/`、`src/telemetry-sqlite/`。
* **学习重点**：理解它如何作为 `apps/roam` 的底层微内核，把状态契约、SQLite 持久化、增量同步与插件热重载统一起来。

#### 10. `packages/durable`（持久化会话、任务与文档运行时）
* **解决什么问题**：普通的内存 Agent Loop 进程一退出就丢失状态；复杂长时任务需要断点续跑、事务一致性、会话分叉（fork）、定时唤醒与外部信号驱动。
* **核心源码结构**：
  * 会话与事务（`src/session/`）：`session.ts`、`transaction.ts`、`writer.ts`、`forks.ts`、`conversation-tails.ts`、`cached-storage.ts`。
  * 多后端存储（`src/storage/`）：`memory.ts`、`jsonl/`、`sqlite/`、`indexeddb.ts`（浏览器端支持）、`store/`、`scan.ts`。
  * 长时编排原语：`src/tasks.ts`、`src/documents.ts`、`src/entries.ts`、`src/signals.ts`、`src/timers.ts`。
  * 运行时集成：`src/harness/`、`src/env/`、`src/codemode/`、`src/tools/`、`src/tool-search/`、`src/images/`。
* **学习重点**：非常值得对比 `packages/coding-agent` 的会话管理，学习它是如何通过事务日志、分叉指针和可插拔存储层实现 Durable Execution（持久化执行）的。

#### 11. `packages/codemode`（代码执行式工具编排）
* **解决什么问题**：传统单步 Tool Calling 在需要循环、条件分支或组合多个工具时交互轮次过多、Token 消耗大。Code Mode 允许模型直接写一段代码来组合调用工具并在沙箱中执行。
* **核心源码结构**：
  * `src/discovery.ts` & `src/ranking.ts`：工具发现与相关性排序。
  * `src/declarations.ts` & `src/names.ts` & `src/source.ts`：将工具定义转换为类型声明与可调用源码。
  * `src/runtime/`、`src/portable.ts`、`src/wasm.ts`、`src/cloudflare.ts`：多种代码执行运行时后端（便携式环境、WASM、Cloudflare）。
* **学习重点**：了解 Code Mode（CodeAct 思想的工程落地）如何解决工具数量膨胀和复杂多步调用的效率问题。

#### 12. `packages/evals`（Agent 自动化评测体系）
* **解决什么问题**：改了提示词、工具或压缩策略后，如何客观验证 Agent 能力是变强了还是退化了。
* **核心源码结构**：
  * `src/cli.ts`、`src/plan.ts`（评测计划）、`src/harness.ts`（评测驱动）、`src/docker.ts`（容器隔离执行）、`src/report.ts`（结果汇总报告）。
  * `evals/`（评测数据集/任务定义）、`docker/`（评测镜像定义）、`lab/`（实验脚本）。
* **学习重点**：参考其 Docker 隔离评测与报告生成流程，建立“改动必须可量化评估”的工程习惯。

---

## 四、`apps/` 跨端工作台应用详解

#### 1. `apps/roam`（Pi Roam 工作台核心与插件生态）
* **定位**：基于 `chord` + `durable` + `env` + `codemode` 构建的新一代跨端 Agent 工作台（Web + 本地服务 + 守护进程）。
* **核心源码结构**：
  * 宿主与生命周期（`src/`）：`server.ts`、`supervisor.ts`、`worker.ts`、`codemode-worker.ts`、`daemons.ts`、`plugin-kit/`、`plugin-sources/`、`plugin-policy.ts`、`api/`、`web/`、`terminal-menu.ts`、`terminal-qr.ts`。
  * 高度插件化的业务能力（`plugins/`，40+ 个内置插件）：
    * **Agent 与协作**：`coding`、`sessions`、`subagents`、`agent-to-agent`、`prompt`、`context`、`transcript`、`mentions`、`tools`、`model-tools`、`mcp`、`harness`、`runner`。
    * **工作区与界面**：`canvas`、`html-widgets`、`markdown-documents`、`layout`、`chrome`、`home`、`terminals`、`files`、`search`、`docs`、`translations`。
    * **开发与运维底座**：`git`、`vcs`、`environments`、`ssh`、`shell-env`、`ports`、`host-bridge`、`auth`、`sign-in`、`secrets`、`providers`、`backup`、`debug`、`control`、`preferences`、`onboarding`、`public-address`、`radius`。

#### 2. `apps/roam-mac`（macOS 原生桌面端）
* **定位**：使用 Swift / Xcode 开发的 macOS 原生应用外壳（核心库位于 `PiKit/`），负责将 Pi Roam 以原生桌面应用形态运行在 macOS 上，提供原生窗口、系统集成与 UI 自动化测试（`Tests/`、`AppTests/`、`UITests/`）。

#### 3. `apps/roam-windows`（Windows 原生桌面端）
* **定位**：使用 C# / .NET 开发的 Windows 原生应用外壳（核心逻辑位于 `Pi.Core/`），通过 `WebViewBridge.cs`、`HostBridge.cs`、`LocalPiChannel.cs` 与本地 Pi Roam 服务通信，管理窗口状态、自定义标题栏布局（`TitlebarLayout.cs`）及应用更新通道（`UpdateFeed.cs`）。

---

## 五、仓库级工程支撑目录

除了 `packages/` 和 `apps/`，根目录还有几个值得了解的支撑目录：

* **`scripts/`**：包含 70+ 个工程脚本，覆盖代码检查（`biome-check.mjs`、`check.mjs`）、依赖与供应链安全校验（`check-pinned-deps.mjs`、`check-runtime-deps.mjs`、`check-lockfile-commit.mjs`）、浏览器与二进制 Smoke Test、模型目录更新（`update-model-catalog-pin.mjs`）、本地联调打包（`pack-packages.mjs`、`use-local-packages.mjs`）以及工具/会话统计分析（`cost.ts`、`tool-stats.ts`、`session-context-stats.mjs`）。
* **`nix/`**（配合根目录 `flake.nix` / `flake.lock`）：提供离线可复现的 Nix 构建配置，并通过 `nix/model-catalog.json` 固定离线构建所用的模型目录快照。
* **`study-docs/`**：`study` 分支专属学习笔记与源码拆解文档存放目录。

---

## 六、推荐阅读顺序

如果目标是**快速掌握构建生产级 AI Agent 的核心架构**，建议按以下优先级阅读：

1. **核心必读（打通最小闭环）**：`packages/agent` → `packages/ai` → `packages/schema`
2. **实战核心（掌握完整 Coding Agent）**：`packages/coding-agent`（重点看 `core/tools`、`core/compaction`、`core/extensions`、`core/session-manager.ts`）→ `packages/mcp` → `packages/env`
3. **进阶架构（长时运行与平台化）**：`packages/durable` → `packages/codemode` → `packages/chord` → `packages/telemetry` & `packages/evals`
4. **按需选读（UI 与桌面端）**：`packages/tui` → `apps/roam` → `apps/roam-mac` / `apps/roam-windows`
