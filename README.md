# Pi 源码学习指南（`study` 分支专用）

> **📂 学习资料存放目录：`study-docs/`**
>
> 本分支所有系统化的学习笔记、源码拆解、架构图解和阶段总结，统一存放在根目录下的 **[`study-docs/`](./study-docs/)** 文件夹中。后续每学完一个核心模块，都会在 `study-docs/` 下按序号沉淀对应文档。
>
> **⚠️ 教学文档编写规范（必用 Skill）**：凡是要编写、改写或补充任何教学资料文档，**必须先读取并严格使用 [`study-docs/skills/study-doc-writer/SKILL.md`](./study-docs/skills/study-doc-writer/SKILL.md)**（第一性原理推导 + 零代码 0 基础可读 + 双轨图解 + 结尾费曼学习法总结）。

---

## 一、这份文档是干什么的？

在 `main` 分支中，`README.md` 是面向使用者的项目介绍；而在当前 **`study` 分支** 中，这份 `README.md` 是你的**专属教学总纲与学习导航**。

你可以通过它完成三件事：
1. **先看全局**：快速理解 Pi 整个 Monorepo 是怎么分层的，避免一头扎进源码迷路。
2. **按图索骥**：按照由浅入深的学习路线，逐个攻克核心模块。
3. **沉淀复用**：把学到的 Agent Loop、工具调用、上下文管理、MCP 集成等设计模式记录到 `study-docs/`，方便后续迁移到自己的 Agent 项目中。

---

## 二、项目全景地图（先看骨架，再看血肉）

Pi 是一个基于 **TypeScript + Monorepo** 构建的 AI Agent 工具包与运行时。核心代码全部在 `packages/` 目录下，应用端在 `apps/` 目录下。

你可以把它想象成一辆组装好的汽车，从“发动机”到“外壳”分为四层：

### 1. 地基层：模型通信与协议约束
| 目录 | 定位 | 通俗理解 |
| :--- | :--- | :--- |
| `packages/ai` | 统一 LLM 调用层 | **多模型翻译官**：抹平不同大模型 API（流式输出、Tool Calling、Token 计费）的差异。 |
| `packages/schema` | 结构化 Schema 校验 | **数据质检员**：确保发给模型的工具参数、模型吐出来的结构化数据格式合法。 |

### 2. 核心引擎层：Agent 如何“思考与行动”
| 目录 | 定位 | 通俗理解 |
| :--- | :--- | :--- |
| `packages/agent` | 核心 Agent Loop | **大脑与中枢神经**：最核心的循环控制（调用模型 → 解析工具调用 → 执行工具 → 结果回传 → 决定继续还是结束）。 |
| `packages/env` | 运行环境抽象 | **手和脚的底座**：封装文件系统读写、命令执行（Shell/Bash）及跨平台环境差异。 |
| `packages/mcp` | MCP 协议接入层 | **外接扩展坞**：让 Agent 能无缝挂载外部的 Model Context Protocol 工具服务。 |

### 3. 应用与交互层：完整的编程助手
| 目录 | 定位 | 通俗理解 |
| :--- | :--- | :--- |
| `packages/coding-agent` | 终端 Coding Agent | **整车成品**：把上面的能力组装起来，加上会话持久化、上下文压缩（Compaction）、Skills/Extensions 扩展机制，变成真正能写代码的 Agent。 |
| `packages/tui` | 终端 UI 渲染库 | **仪表盘与中控屏**：负责终端里的流式 Markdown 渲染、多行输入和交互体验。 |
| `apps/roam*` | 跨端工作台应用 | 桌面端/Web 端壳子（`roam` / `roam-mac` / `roam-windows`），初期学习可先跳过。 |

### 4. 工程进阶层：长时运行、编排与可观测
| 目录 | 定位 | 通俗理解 |
| :--- | :--- | :--- |
| `packages/durable` | 持久化长时运行 | 支持断点续跑与状态持久化，适合长链路任务。 |
| `packages/codemode` | 代码执行模式 | 探索以代码作为动作/工具编排的执行范式。 |
| `packages/chord` | 协同与编排 | 多任务/多节点协作相关能力。 |
| `packages/telemetry` | 遥测与可观测性 | 追踪 Agent 执行链路、耗时与指标。 |
| `packages/evals` | 评测体系 | 用自动化测试衡量 Agent 的真实表现。 |

---

## 三、推荐学习路线（按顺序学，不要跳着啃）

建议按照以下 **5 个阶段** 推进，每完成一个阶段就在 `study-docs/` 里产出对应笔记：

1. **阶段 0：跑通环境与整体认知**
   * 目标：搞清楚 `package.json` 的 Workspace 组织方式、构建与测试命令（`vitest` / `biome`），能在本地跑通基础单测。
   * 对应笔记：`study-docs/00-roadmap-and-setup.md`（待创建）
2. **阶段 1：吃透 `packages/agent`（核心中的核心）**
   * 目标：拆解 Agent Loop 的主循环、消息状态管理、工具调度与中断/错误处理机制。
   * 对应笔记：[`study-docs/01-agent-loop.md`](./study-docs/01-agent-loop.md)（已完成）
3. **阶段 2：拆解 `packages/ai` 与 `packages/schema`**
   * 目标：理解统一 LLM 抽象层如何处理流式响应（Stream）、Tool 定义转换以及跨厂商适配。
   * 对应笔记：[`study-docs/02-schema.md`](./study-docs/02-schema.md)（已完成）、`study-docs/02-llm-abstraction.md`（待创建）
4. **阶段 3：深入 `packages/coding-agent`、`packages/env` 与 `packages/mcp`**
   * 目标：重点学习 **工具执行安全与超时控制**、**会话历史与上下文压缩（Compaction）**、**Extension / Skill 扩展机制** 以及 **MCP 集成**。
   * 对应笔记：[`study-docs/03-coding-agent-and-extensions.md`](./study-docs/03-coding-agent-and-extensions.md)（已完成）、[`study-docs/04-env.md`](./study-docs/04-env.md)（已完成）、`study-docs/04-mcp.md`（待创建）
5. **阶段 4：进阶专题（全部已完成）**
   * 目标：研究 `packages/chord`（跨进程对象运行时与插件热重载）、`packages/durable`（长时状态持久化）、`packages/codemode`（沙盒化代码编排与确定性重放）、`packages/evals`（Agent 评测与千工具对照实验室）以及 `packages/telemetry`（厂商中立可观测链路）。
   * 对应笔记：[`study-docs/05-chord.md`](./study-docs/05-chord.md)（已完成）、[`study-docs/05-durable.md`](./study-docs/05-durable.md)（已完成）、[`study-docs/05-codemode.md`](./study-docs/05-codemode.md)（已完成）、[`study-docs/05-evals.md`](./study-docs/05-evals.md)（已完成）、[`study-docs/05-telemetry.md`](./study-docs/05-telemetry.md)（已完成）

---

## 四、学习资料目录导航（`study-docs/`）

* [`study-docs/skills/study-doc-writer/SKILL.md`](./study-docs/skills/study-doc-writer/SKILL.md) —— **教学资料编写 Skill（写教学文档必用）**。
* [`study-docs/README.md`](./study-docs/README.md) —— 学习资料目录说明、文档命名规范与进度清单。
* [`study-docs/00-modules-overview.md`](./study-docs/00-modules-overview.md) —— Pi 项目全模块全景介绍。
* [`study-docs/00-branches-guide.md`](./study-docs/00-branches-guide.md) —— Pi 仓库全分支归类与用途说明。
* [`study-docs/01-agent-loop.md`](./study-docs/01-agent-loop.md) —— `packages/agent` 第一性原理拆解（0 基础零代码版）。
* [`study-docs/02-schema.md`](./study-docs/02-schema.md) —— `packages/schema` 第一性原理拆解（0 基础零代码版）。
* [`study-docs/03-coding-agent-and-extensions.md`](./study-docs/03-coding-agent-and-extensions.md) —— `packages/coding-agent` 第一性原理拆解（0 基础零代码版）。
* [`study-docs/04-env.md`](./study-docs/04-env.md) —— `packages/env` 第一性原理拆解（0 基础零代码版）。
* [`study-docs/05-chord.md`](./study-docs/05-chord.md) —— `packages/chord` 第一性原理拆解（0 基础零代码版）。
* [`study-docs/05-durable.md`](./study-docs/05-durable.md) —— `packages/durable` 第一性原理拆解（0 基础零代码版）。
* [`study-docs/05-codemode.md`](./study-docs/05-codemode.md) —— `packages/codemode` 第一性原理拆解（0 基础零代码版）。
* [`study-docs/05-evals.md`](./study-docs/05-evals.md) —— `packages/evals` 第一性原理拆解（0 基础零代码版）。
* [`study-docs/05-telemetry.md`](./study-docs/05-telemetry.md) —— `packages/telemetry` 第一性原理拆解（0 基础零代码版）。

---

## 五、本分支使用约定

* **专枝专用**：所有学习笔记、源码中文注释和实验性修改仅提交到 `study` 分支，保持 `main` 分支干净以便随时同步上游 `earendil-works/pi`。
* **写教学文档必用 Skill**：任何新增或改写 `study-docs/` 下的教学资料文档，都必须先遵循 [`study-docs/skills/study-doc-writer/SKILL.md`](./study-docs/skills/study-doc-writer/SKILL.md) 的规范执行。
* **带着问题读源码**：每读一个模块前，先问三个问题——*它解决了什么痛点？输入输出数据结构是什么？如果用我熟悉的技术栈重写，核心接口该怎么设计？*
