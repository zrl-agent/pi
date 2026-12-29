# `study-docs/` 学习资料目录

本目录用于集中存放学习 `pi` 源码过程中产出的所有教学文档、模块拆解笔记、流程图和复盘总结。

## 已有学习资料导航

* [`00-modules-overview.md`](./00-modules-overview.md) —— **Pi 项目全模块全景介绍**：涵盖 `packages/`（12 个核心包）、`apps/`（3 个跨端应用）及工程支撑目录的架构分层、核心源码路径与推荐阅读顺序。
* [`00-branches-guide.md`](./00-branches-guide.md) —— **Pi 仓库全分支归类与用途说明**：将仓库全部 202 个分支归纳为 11 大类，逐一说明各分支的目标、功能或修复内容。
* [`02-schema.md`](./02-schema.md) —— **`packages/schema` 源码深度拆解**：详解无 `eval` 闭包编译、叶子编号内联分发、三阶段 LLM 参数容错转换（Coercion）、零依赖 TypeBox 静态类型兼容与关键边界细节。

## 文档命名规范

为了方便按学习顺序查阅，建议统一采用 `序号-主题.md` 的格式命名：

* `00-modules-overview.md`：项目全模块全景介绍与架构分层
* `00-branches-guide.md`：仓库全分支归类与用途说明
* `00-roadmap-and-setup.md`：学习路线图、Monorepo 结构与本地调试环境记录
* `01-agent-loop.md`：`packages/agent` 核心循环与状态流转逐行拆解
* `02-schema.md`：`packages/schema` 校验引擎、闭包编译与 Coercion 拆解
* `02-llm-abstraction.md`：`packages/ai` 统一模型层与流式 Tool Calling 解析
* `03-coding-agent-and-extensions.md`：`packages/coding-agent` 上下文压缩、会话管理与扩展机制
* `04-env-and-mcp.md`：`packages/env` 工具执行底座与 `packages/mcp` 协议接入
* `05-advanced-topics.md`：`durable`、`telemetry`、`evals` 等进阶模块笔记

## 当前学习进度

- [x] 初始化 `study` 分支与 `study-docs/` 学习资料目录
- [x] 重置 `study` 分支 `README.md` 为教学总纲
- [x] 整理全项目模块全景文档（`00-modules-overview.md`）
- [x] 整理全仓库分支归类说明（`00-branches-guide.md`）
- [ ] 阶段 0：Monorepo 结构与本地运行验证
- [ ] 阶段 1：`packages/agent` 核心源码拆解
- [x] 阶段 2（上）：`packages/schema` 核心源码拆解（`02-schema.md`）
- [ ] 阶段 2（下）：`packages/ai` 统一模型层解析
- [ ] 阶段 3：`packages/coding-agent`、`env`、`mcp` 拆解
- [ ] 阶段 4：进阶模块选修与总结
