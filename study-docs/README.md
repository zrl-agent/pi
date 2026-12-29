# `study-docs/` 学习资料目录

本目录用于集中存放学习 `pi` 源码过程中产出的所有教学文档、模块拆解笔记、流程图和复盘总结。

> **⚠️ 写作规范（必读）**：凡是在本目录撰写、改写或补充任何**教学资料 / 模块原理拆解文档**，**必须使用专属编写 Skill：[`skills/study-doc-writer/SKILL.md`](./skills/study-doc-writer/SKILL.md)**（强制遵循「第一性原理推导 + 零代码 0 基础可读 + 双轨图解（Mermaid & 非代码 SVG）+ 结尾费曼学习法总结」规范）。

## 教学资料编写 Skill

* [`skills/study-doc-writer/SKILL.md`](./skills/study-doc-writer/SKILL.md) —— **教学资料编写 Skill（写教学文档必用）**：规定了第一性原理切入、能不用项目代码就不用代码、Mermaid 与非代码 SVG 双轨图解、真实源码路径映射以及结尾费曼学习法总结的完整标准与自检清单。

## 已有学习资料导航

* [`00-modules-overview.md`](./00-modules-overview.md) —— **Pi 项目全模块全景介绍**：涵盖 `packages/`（12 个核心包）、`apps/`（3 个跨端应用）及工程支撑目录的架构分层、核心源码路径与推荐阅读顺序（含非代码 SVG 架构图）。
* [`00-branches-guide.md`](./00-branches-guide.md) —— **Pi 仓库全分支归类与用途说明**：将仓库全部 202 个分支归纳为 11 大类，逐一说明各分支的目标、功能或修复内容。
* [`01-agent-loop.md`](./01-agent-loop.md) —— **从第一性原理看懂 `packages/agent`（0 基础零代码版）**：用 5 条生活常识推导 6 文件极简循环引擎、并串行工具调度、中断协议不变量与流式代理设计，附非代码 SVG 图解与费曼总结。
* [`02-schema.md`](./02-schema.md) —— **从第一性原理看懂 `packages/schema`（0 基础零代码版）**：遵循 `study-doc-writer` Skill 编写的首篇示范文档，用 5 条生活常识推导整个 Schema 引擎设计，附非代码 SVG 图解与费曼总结。
* [`03-coding-agent-and-extensions.md`](./03-coding-agent-and-extensions.md) —— **从第一性原理看懂 `packages/coding-agent`（0 基础零代码版）**：用 5 条生活常识推导四层扩展机制、树形会话与分支摘要、智能上下文压缩、项目信任闸门与四种驱动模式，附非代码 SVG 图解与费曼总结。
* [`04-env.md`](./04-env.md) —— **从第一性原理看懂 `packages/env`（0 基础零代码版）**：用 5 条生活常识推导 TS 传令官 + 单文件 Rust 守护进程架构、进程树全清与原子暂存写、Windows ConPTY 与断线不死终端、流式代理与三大系统差异抹平，附非代码 SVG 图解与费曼总结。
* [`05-chord.md`](./05-chord.md) —— **从第一性原理看懂 `packages/chord`（0 基础零代码版）**：用 5 条生活常识推导跨进程对象运行时、契约与活引用、Facet 多面体分片、增量差分同步、身份印章隔离与逐宿主热重载，附非代码 SVG 图解与费曼总结。
* [`05-durable.md`](./05-durable.md) —— **从第一性原理看懂 `packages/durable`（0 基础零代码版）**：用 5 条生活常识推导单行原子账本、任务检查点状态机、先记账再执行与 `replay: "safe"` 防重放、零进程停放（Park/Signal/Timer）与无损分叉/虚拟时钟，附非代码 SVG 图解与费曼总结。
* [`05-codemode.md`](./05-codemode.md) —— **从第一性原理看懂 `packages/codemode`（0 基础零代码版）**：用 5 条生活常识推导 QuickJS Wasm 零信任沙盒、三形态运行解耦、BM25 按需工具发现、宽容找名与迟到命名空间等待、以及确定性时间胶囊重放，附非代码 SVG 图解与费曼总结。
* [`05-evals.md`](./05-evals.md) —— **从第一性原理看懂 `packages/evals`（0 基础零代码版）**：用 5 条生活常识推导成对双盲对照实验、防作弊 Docker 封闭考场、真实运行时与本地模拟靶场客观判卷、42 个 MCP / 1,230 工具噪声实验室与单变量旋钮实验，附非代码 SVG 图解与费曼总结。
* [`05-telemetry.md`](./05-telemetry.md) —— **从第一性原理看懂 `packages/telemetry`（0 基础零代码版）**：用 5 条生活常识推导厂商中立契约与零开销 NOOP、强类型埋点与克制信号、跨进程接力护照与因果超链接、统一查询库与防注入渲染器、以及一致性验收考卷，附非代码 SVG 图解与费曼总结。

## 文档命名规范

为了方便按学习顺序查阅，建议统一采用 `序号-主题.md` 的格式命名：

* `00-modules-overview.md`：项目全模块全景介绍与架构分层
* `00-branches-guide.md`：仓库全分支归类与用途说明
* `00-roadmap-and-setup.md`：学习路线图、Monorepo 结构与本地调试环境记录
* `01-agent-loop.md`：`packages/agent` 核心循环与状态流转第一性原理拆解
* `02-schema.md`：`packages/schema` 校验引擎第一性原理拆解
* `02-llm-abstraction.md`：`packages/ai` 统一模型层与流式 Tool Calling 解析
* `03-coding-agent-and-extensions.md`：`packages/coding-agent` 上下文压缩、会话管理与扩展机制第一性原理拆解
* `04-env.md`：`packages/env` 跨平台执行底座与 Rust 守护进程第一性原理拆解
* `04-mcp.md`：`packages/mcp` 协议接入层拆解
* `05-chord.md`：`packages/chord` 跨进程对象运行时与插件热重载第一性原理拆解
* `05-durable.md`：`packages/durable` 持久化长时会话与任务运行时第一性原理拆解
* `05-codemode.md`：`packages/codemode` 沙盒化代码编排与确定性重放第一性原理拆解
* `05-evals.md`：`packages/evals` 评测与千工具对照实验室第一性原理拆解
* `05-telemetry.md`：`packages/telemetry` 厂商中立可观测契约、链路追踪与一致性验收第一性原理拆解

## 当前学习进度

- [x] 初始化 `study` 分支与 `study-docs/` 学习资料目录
- [x] 重置 `study` 分支 `README.md` 为教学总纲
- [x] 整理全项目模块全景文档（`00-modules-overview.md`）
- [x] 整理全仓库分支归类说明（`00-branches-guide.md`）
- [ ] 阶段 0：Monorepo 结构与本地运行验证
- [x] 阶段 1：`packages/agent` 第一性原理拆解（`01-agent-loop.md`）
- [x] 阶段 2（上）：`packages/schema` 第一性原理拆解（`02-schema.md`）
- [ ] 阶段 2（下）：`packages/ai` 统一模型层解析
- [x] 阶段 3（上）：`packages/coding-agent` 第一性原理拆解（`03-coding-agent-and-extensions.md`）
- [x] 阶段 3（中）：`packages/env` 第一性原理拆解（`04-env.md`）
- [ ] 阶段 3（下）：`packages/mcp` 拆解
- [x] 阶段 4（进阶）：`packages/chord` 第一性原理拆解（`05-chord.md`）
- [x] 阶段 4（进阶）：`packages/durable` 第一性原理拆解（`05-durable.md`）
- [x] 阶段 4（进阶）：`packages/codemode` 第一性原理拆解（`05-codemode.md`）
- [x] 阶段 4（进阶）：`packages/evals` 第一性原理拆解（`05-evals.md`）
- [x] 阶段 4（进阶）：`packages/telemetry` 第一性原理拆解（`05-telemetry.md`）
