# `study-docs/` 学习资料目录

本目录用于集中存放学习 `pi` 源码过程中产出的所有教学文档、模块拆解笔记、流程图和复盘总结。

## 文档命名规范

为了方便按学习顺序查阅，建议统一采用 `序号-主题.md` 的格式命名：

* `00-roadmap-and-setup.md`：学习路线图、Monorepo 结构与本地调试环境记录
* `01-agent-loop.md`：`packages/agent` 核心循环与状态流转逐行拆解
* `02-llm-abstraction.md`：`packages/ai` 统一模型层与流式 Tool Calling 解析
* `03-coding-agent-and-extensions.md`：`packages/coding-agent` 上下文压缩、会话管理与扩展机制
* `04-env-and-mcp.md`：`packages/env` 工具执行底座与 `packages/mcp` 协议接入
* `05-advanced-topics.md`：`durable`、`telemetry`、`evals` 等进阶模块笔记

## 当前学习进度

- [x] 初始化 `study` 分支与 `study-docs/` 学习资料目录
- [x] 重置 `study` 分支 `README.md` 为教学总纲
- [ ] 阶段 0：Monorepo 结构与本地运行验证
- [ ] 阶段 1：`packages/agent` 核心源码拆解
- [ ] 阶段 2：`packages/ai` 与 `packages/schema` 解析
- [ ] 阶段 3：`packages/coding-agent`、`env`、`mcp` 拆解
- [ ] 阶段 4：进阶模块选修与总结
