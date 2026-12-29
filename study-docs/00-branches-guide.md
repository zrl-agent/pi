# Pi 仓库全分支归类与用途说明

本仓库（`zrl-agent/pi`）在从上游 `earendil-works/pi` Fork 时完整保留了上游的 201 个分支，并在本地新增了专属的 `study` 分支，**当前共 202 个分支**。

为了避免面对两百多个分支无从下手，本文档将**全部 202 个分支**按用途归为 **11 大类**，说明每类及每个分支各自为了实现、修复或验证什么。

> **学习建议**：日常源码学习只需要停留在 **`study`**（笔记与拆解）和 **`main`** / **`stable`**（对照最新或稳定代码）即可；其他特性/修复分支可作为“专题案例库”，当你想研究某一项具体机制（例如上下文压缩、Code Mode 的 WASM 引擎替换、MCP 协议优化或 TUI 差分渲染）时，再按需查阅对应分支的提交记录。

---

## 分支分类总览

| 编号 | 分类 | 分支数 | 核心定位 |
| :--- | :--- | :---: | :--- |
| 1 | 核心主干与学习分支 | 3 | 仓库默认主线、稳定发布线与个人源码学习线 |
| 2 | 模型厂商、推理能力与认证 | 24 | 多厂商 Provider 适配、模型目录、OAuth/密钥与推理级别 |
| 3 | Agent 核心、上下文压缩与安全审批 | 19 | Agent Loop 演进、Compaction 策略、工具审批与会话安全 |
| 4 | Code Mode、MCP 与 Schema | 9 | 代码执行沙箱（含 `dquickts`）、MCP 接入与结构化 Schema |
| 5 | Durable 持久化与 Chord 运行时 | 11 | 长时会话存储、SQLite 锁机制、跨进程同步与性能基准 |
| 6 | Pi Roam 工作台专项迭代（`p3`/`p4`/`rw-*` 等） | 73 | 上游研发 Pi Roam（早期代号 p3/p4/Roam Workspace）的密集功能与 UI 分支 |
| 7 | TUI 终端渲染与 CLI 交互体验 | 17 | 终端重绘优化、高亮/补全、Kitty 图片、鼠标滚轮与备用屏修复 |
| 8 | Env 环境、文件编码与跨平台兼容 | 14 | Windows/WSL2 兼容、UTF-8/UTF-16 编码处理、文件搜索与进程管理 |
| 9 | 自动化 Issue 修复（`triagent/issue-*`） | 10 | 自动化 Agent `triagent` 针对社区 Issue 生成的定向修复分支 |
| 10 | 工程基建、依赖治理与历史实验 | 15 | 构建/测试提速、依赖锁文件治理、紧急版本补丁与早期实验 |
| 11 | 文档与本地化 | 7 | 文档目录整理、特定主题文档补充与多语言文档刷新 |
| **合计** | **全部分支** | **202** | — |

---

## 一、核心主干与学习分支（3 个）

| 分支名 | 用途与定位 |
| :--- | :--- |
| `main` | 上游同步的主开发分支，包含最新合入的功能与改动。 |
| `stable` | 稳定发布分支，指向最新正式发布的稳定版本（Nix 等渠道默认引用此分支）。 |
| `study` | **本仓库专属学习分支**，用于存放 `study-docs/` 学习资料、源码拆解笔记与中文教学总纲，与上游主线隔离。 |

---

## 二、模型厂商、推理能力与认证（24 个）

聚焦 `packages/ai` 与模型配置体系，覆盖新厂商接入、推理强度统一、限流重试、模型目录兼容性及登录认证。

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `apply-fable-5-reasoning-levels-to-all-providers` | 将统一的 5 档推理强度（reasoning levels）能力推广到所有模型厂商。 |
| `auth-storage-test` | 针对认证凭证存储（`auth-storage`）的专项测试与验证。 |
| `claude/pi-model-generation-refactor-vr8jix` | 重构 Pi 模型清单自动生成流程。 |
| `codex-alignment` | 对齐 OpenAI Codex 相关接口、参数与行为规范。 |
| `feat/pi-auth-continue` | 支持中断或分步场景下继续完成 Pi 认证流程。 |
| `feat/show-llama-presents-when-autoloaded-is-true` | 当本地 Llama 模型自动加载开启时展示对应预设（presets）。 |
| `feat/13210-clef-2` | 模型能力元数据增强（如为模型补充 `imageInput` 单模型图片上限说明与相关能力定义）。 |
| `fix/backfill-reasoning-encrypted-content` | 修复推理过程中加密内容（encrypted reasoning content）回填问题。 |
| `fix/bedrock-mantle-anthropic-messages` | 修复 Amazon Bedrock Mantle 通道下 Anthropic Messages API 兼容问题。 |
| `fix/ephemeral-model-settings` | 修复临时模型配置（ephemeral model settings）的状态管理问题。 |
| `fix/handle-empty-usage-anthropic-message-delta` | 修复 Anthropic 流式 `message_delta` 返回空 `usage` 时的解析异常。 |
| `fix/model-catalog-pr-checkout` | 修复模型目录自动化 PR 检出流程问题。 |
| `fix/openai-429-prefer-retry-after-header-over-exponential-backoff` | 遇到 OpenAI 429 限流时优先遵循 `Retry-After` 响应头而非盲目指数退避。 |
| `fix/openai-completions-throw-on-missing-finish_reason` | 修复 OpenAI Completions 缺失 `finish_reason` 时的异常抛出逻辑。 |
| `fix/openrouter-native-finish-reason` | 修复 OpenRouter 原生 `finish_reason` 字段的映射与透传。 |
| `issue/9099` | 发布混合 API 模型目录时保留旧版路由兼容（如 OpenRouter 按模型分发，避免破坏 0.85.0 之前客户端）。 |
| `issue/9099-ci` | 配合 `#9099` 的 CI 流程验证分支。 |
| `issue-11692-followup-2` | 修复会话替换后模型运行时被销毁导致的登录假超时，以及 `checkAuth()` 误触发过期 OAuth 刷新的问题。 |
| `managed-llama` | 托管本地 Llama 运行时与模型管理探索。 |
| `model-registry` | 模型注册表（Model Registry）核心能力建设。 |
| `providers-bedrock-mantle` | 接入 Amazon Bedrock Mantle 模型厂商适配。 |
| `providers-hosted` | 托管模型提供商（Hosted Providers）接入与配置。 |
| `providers-payg` | 按量计费（Pay-As-You-Go）类模型提供商适配。 |
| `providers-vertex-claude` | Google Cloud Vertex AI 托管 Claude 模型适配。 |

---

## 三、Agent 核心、上下文压缩与安全审批（19 个）

聚焦 `packages/agent` 与 `packages/coding-agent` 的核心执行循环、上下文压缩（Compaction）、会话读写与权限/审批机制。

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `agent-docs-identity` | 统一 Agent 文档与身份标识说明。 |
| `agents-md-backward-compat` | 保持对项目根目录 `AGENTS.md` 规范的向后兼容。 |
| `approvals` | 工具调用审批机制（Approvals）初版实现。 |
| `better-approvals` | 工具审批交互与策略模型的改进版。 |
| `argument-finalization` | 工具调用流式参数最终定型（finalization）逻辑优化。 |
| `array-session-reader` | 基于数组结构的会话读取器实现/重构。 |
| `async-file-tools` | 将内置文件读写工具改造为异步执行以提升吞吐与响应性。 |
| `bigrefactor` | 早期大型架构重构分支（涉及 `packages/agent` 与工作区依赖整合）。 |
| `compact-groups` | 按消息分组执行上下文压缩（Compaction）的策略探索。 |
| `content-hardening` | 消息内容与输出的安全性加固。 |
| `dev-ctx` | 将调用上下文（invocation context）贯通传递到整个 Agent harness 层。 |
| `developer-messages` | 支持 `developer` 角色消息（对应新版 LLM 协议中的 developer role）。 |
| `feat/cache-friendly-compaction` | 面向 Prompt Cache 友好的上下文压缩策略，减少压缩后缓存失效成本。 |
| `feat/coding-agent-server-backend` | 为 `coding-agent` 提供服务端后端运行形态。 |
| `fix/private-session-files` | 修复私有会话文件权限与隔离保护。 |
| `harness-v2/j4` | Agent Harness v2（及 v3 规范化演进）的架构迭代分支。 |
| `loadout` | Agent 工具/配置装配（loadout）机制及编辑器更新期间保留弹窗修复。 |
| `refactor/agent-recovery-record-queries` | 重构 Agent 崩溃/中断恢复记录的查询逻辑。 |
| `tail-compaction` | 尾部上下文压缩（Tail Compaction）策略实验。 |

---

## 四、Code Mode、MCP 与 Schema（9 个）

聚焦 `packages/codemode`、`packages/mcp` 与 `packages/schema`，展示工具发现、沙箱执行与协议校验的演进。

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `check-type-discoverability` | 检查和提升 Schema/类型系统的可发现性。 |
| `codemode` | Code Mode（以代码执行编排工具调用）核心功能主开发分支。 |
| `codemode-and-mcp` | 打通 Code Mode 与 MCP 外部工具生态的联合集成。 |
| `djs-codemode` | 开发者 `djs` 的 Code Mode 实现与调优分支。 |
| `dquickts` | 将 Code Mode 沙箱引擎从 `quickjs-wasi` 切换为 `@earendil-works/dquickts`（WASM 编译版 QuickJS），执行提速约 1.3~1.9 倍。 |
| `explicit-composite-schema` | 支持显式组合 Schema 定义与校验。 |
| `feat/p4-mcp-stdio-daemon` | 为 Pi Roam (p4) 实现基于 stdio 的 MCP 守护进程管理。 |
| `p4-mcp-final` | Pi Roam (p4) 中 MCP 集成的最终收口版本。 |
| `protocol-schemas` | 协议级结构化 Schema 定义与校验体系。 |

---

## 五、Durable 持久化与 Chord 运行时（11 个）

聚焦 `packages/durable` 与 `packages/chord`，解决长时任务断点续跑、存储性能、跨进程状态同步与代理层简化。

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `djs-durable` | 开发者 `djs` 的 Durable 持久化运行时开发分支。 |
| `durable-handoff-continuation` | 支持持久化会话在交接（handoff）后无缝续跑。 |
| `feat/durable-delete-conversations` | 支持在 Durable 存储中安全删除会话记录。 |
| `feat/durable-delete-store` | 支持清理/删除整个 Durable 存储实例。 |
| `feat/durable-storage-benchmarks` | 为 Durable 的各类存储后端（SQLite / JSONL / Store 等）建立性能基准测试。 |
| `feat/session-index-on-chord` | 在 Chord 对象运行时之上构建会话索引能力。 |
| `feat/session-sync-prototype` | 多端/跨进程会话实时同步原型验证。 |
| `fix/durable-dir-reader-unreadable` | 修复 Durable 读取目录遇到无权限/不可读条目时的异常处理。 |
| `petr/chord-watcher-unchanged-events` | 修复 Chord 文件监听器误触发未变更事件的问题。 |
| `sqlite-writer-claim` | 优化 SQLite 写入锁/写入权抢占（writer claim）机制，防止并发写冲突。 |
| `simpler-proxy` | 简化流式/网络代理层实现。 |

---

## 六、Pi Roam 工作台专项迭代（73 个）

这是仓库中数量最多的一组分支，全部围绕 **`apps/roam`、`apps/roam-mac`、`apps/roam-windows`** 展开。上游团队在内部将 Roam 的不同演进阶段/工作区称为 **`p3`**、**`p4`** 和 **`rw`（Roam Workspace）**。

### 6.1 Roam 架构、功能与跨端分支（31 个）

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `armin/roam-restart` | 优化 Pi Roam 服务重启与恢复流程。 |
| `caren/erndl-1622-radius-enrollment-share` | Radius 组织/设备注册与分享流程（ERNDL-1622）。 |
| `caren/p4-settings-redesign` | Pi Roam (p4) 设置页面重新设计。 |
| `caren/roam-mcp-server` | 在 Pi Roam 中内置/暴露 MCP Server 能力。 |
| `christian/roam-title-bar` | Roam 桌面端/Web 端顶部标题栏实现。 |
| `christian/roam-title-bar-copy` | Roam 标题栏文案与交互微调。 |
| `colin/narrow-composer-context-bar` | 窄屏布局下的输入框（Composer）上下文状态栏适配。 |
| `colin/roam-lego-spinner` | Roam 加载态乐高风格 Spinner 动效组件。 |
| `experiment/client-capability-bindings` | 实验客户端能力绑定（Client Capability Bindings）机制。 |
| `experiment/roam-ios` | Pi Roam iOS 移动端适配实验。 |
| `feat/p3-max-roam` | p3 阶段完整版 Roam 能力集成。 |
| `feat/p4-auth-lifecycle` | p4 阶段登录认证全生命周期管理。 |
| `feat/p4-composer-recall` | p4 输入框历史记录回溯（Composer Recall）。 |
| `feat/p4-onboarding` | p4 新手引导（Onboarding）流程。 |
| `feat/p4-secrets-settings` | p4 密钥管理设置界面。 |
| `feat/p4-titlebar-tabs` | p4 标题栏多标签页支持。 |
| `fix/p4-mac-no-swipe-navigation` | 修复 macOS 版 Roam 误触发触控板滑动前进/后退导航的问题。 |
| `fix/p4-transcript-virtualization` | 修复长对话记录（Transcript）虚拟列表滚动渲染问题。 |
| `fix/roam-copy` | 修复 Roam 界面文案与复制功能问题。 |
| `fix/webkit-frame-history` | 修复 WebKit 环境下 iframe/窗口历史栈异常。 |
| `mario/pi-roam-rename` | 项目/应用统一更名为 Pi Roam 的重构分支。 |
| `p3-secrets` | p3 阶段密钥存储与管理功能。 |
| `p4-fuzzy-match` | p4 界面模糊搜索匹配优化。 |
| `p4-transcript-experiment` | p4 对话记录（Transcript）渲染与交互实验。 |
| `p4/owner-link-signed-in` | 已登录状态下的 Owner 链接跳转与权限识别。 |
| `p4/windows-folder-paths` | 修复 Windows 下文件夹路径解析与展示兼容。 |
| `pi-connect` | Pi 远端连接/互联能力探索。 |
| `radius-directory` | Radius 目录服务集成。 |
| `radius-login` | Radius 登录鉴权流程集成。 |
| `refactor/p4-shared-auth` | 抽离并重构 p4 跨端共享认证模块。 |
| `rwachtler/session-switch-flicker` | 修复切换会话时的界面闪烁问题。 |

### 6.2 Cristina 的 Roam 前端与交互打磨分支（10 个）

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `cristina/add-dialog-heading` | 为对话框组件补充标题（Heading）以提升可访问性与层次感。 |
| `cristina/continue-130` | 修复启动页 Composer 缺少组件时误渲染 `undefined` 导致的 React #130 报错。 |
| `cristina/env-http-dropped-response` | 修复 `env` HTTP 通道响应丢弃/中断处理问题。 |
| `cristina/fix-api-surface` | 修正前端/插件暴露的 API 接口面。 |
| `cristina/footer-stats` | 页脚统计信息展示组件。 |
| `cristina/ios-topbar` | iOS 视口下的顶部栏适配。 |
| `cristina/no-instead-link` | 移除或修正冗余的替代跳转链接交互。 |
| `cristina/provider-logos` | 补充与优化各大模型厂商 Logo 图标展示。 |
| `cristina/request-jump` | 支持请求定位与快速跳转交互。 |
| `cristina/thing-back` | 优化 Roam 中 “Thing” 详情页的返回导航逻辑。 |

### 6.3 Roam Workspace (`rw-*`) 密集迭代分支（32 个）

这组 `rw-*` 分支对应 Pi Roam 工作区（多面板、导航栏、Things 视图、文件浏览与移动端条带布局）的连续迭代任务（多数关联内部任务号 `ERNDL-*`）：

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `rw-987` | 隐藏覆盖型 Thing 时同步向上隐藏其 kind 展示的规范与文档更新。 |
| `rw-1550` | 清理 `page.md` 中批量 Store 引用与切换器 reach 逻辑（ERNDL-1550）。 |
| `rw-1593-rail` | 侧边导航栏（Rail）交互迭代（ERNDL-1593）。 |
| `rw-1598` | Agent kind 从 v2 起记录输入信息与最近文件夹同毫秒排序规则（ERNDL-1598）。 |
| `rw-1598-rail` | 配合 ERNDL-1598 的侧边栏适配。 |
| `rw-1607` | 合并简化版侧边栏并统一人物行/人物卡片首字母徽标 `PersonInitial`（ERNDL-1607）。 |
| `rw-audit-batch` | 工作区批量审计与一致性修复。 |
| `rw-crumbs` | 面包屑导航（Breadcrumbs）组件实现。 |
| `rw-durable-sections` | 基于 Durable 的持久化分区/章节能力。 |
| `rw-durable-sections-main` | `rw-durable-sections` 对齐 `main` 的合入准备分支。 |
| `rw-files-polish` | 文件管理视图的视觉与交互打磨。 |
| `rw-fix185` | 修复 Transcript 虚拟列表滚动出视口后的高度保持与流式更新计数测试（ERNDL-1592）。 |
| `rw-fix-openswith` | 修复文件“打开方式（Opens With）”关联与触发问题。 |
| `rw-fix-status` | 修复工作区状态指示器显示异常。 |
| `rw-gamelab-base` | 允许应用自主控制外框 Chrome 显示/隐藏（`chrome: "app"`, `useChrome(visible)`），支撑 Game Lab 等全屏/无框子应用。 |
| `rw-group-iface` | 分组接口（Group Interface）抽象与重构。 |
| `rw-here-compact` | “Here” 当前位置视图的紧凑排版模式。 |
| `rw-location-move` | 工作区对象/文件跨位置移动功能。 |
| `rw-nav` | 工作区主导航体系实现。 |
| `rw-nav-fix` | 主导航边界问题修复。 |
| `rw-noadmin` | 非管理员模式下的工作区权限裁剪与展示。 |
| `rw-open` | 工作区资源打开流程重构。 |
| `rw-open-area` | 打开区域（Open Area）视图布局与状态管理。 |
| `rw-open-fix` | 资源打开流程缺陷修复。 |
| `rw-panes` | 多分屏面板（Panes）布局与管理。 |
| `rw-picker-one` | 统一单选选择器（Picker）组件交互。 |
| `rw-presence` | 在线状态/协作感知（Presence）指示功能。 |
| `rw-rail-simple` | 简化版侧边导航栏（Simple Rail）方案。 |
| `rw-rename-tool` | 工作区工具重命名与引用同步。 |
| `rw-restart` | 工作区重启与状态重建流程。 |
| `rw-sharetests` | 共享测试夹具与测试套件整理。 |
| `rw-strip` | 移动端底部/顶部横向滚动条带优化（固定 Chat 与 Things，中间标签横向流畅滚动不挤压，ERNDL-1314）。 |

---

## 七、TUI 终端渲染与 CLI 交互体验（17 个）

聚焦 `packages/tui` 与 CLI 交互模式，展示高性能终端 UI 的各种工程细节。

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `bash-highlighter` | 为终端内的 Bash 命令提供语法高亮。 |
| `better-autocomplete` | 改进输入框斜杠命令、文件路径等的自动补全体验。 |
| `defer-highlight` | 延迟语法高亮计算以减少流式输出时的渲染卡顿。 |
| `feat/9758-mouse-wheel-settings` | 新增终端鼠标滚轮行为配置项（#9758）。 |
| `feat/unix-socket-cli` | 支持通过 Unix Domain Socket 与 CLI/后台进程通信。 |
| `fix/10256-color-reply-leaks` | 修复终端色彩查询响应序列泄漏到输入流的问题（#10256）。 |
| `fix/color-reply-leak` | 同类终端色彩响应泄漏问题的早期修复分支。 |
| `fix/11264-fullscreen-warnings` | 修复全屏模式下终端告警显示异常（#11264）。 |
| `fix/11816-overlay-blocked-status` | 修复浮层（Overlay）遮挡或阻塞状态提示的问题（#11816）。 |
| `flex-pad` | 终端布局弹性内边距（Flex Padding）支持。 |
| `flexible-reload` | 更灵活的配置/界面热重载能力。 |
| `kitty-image-ids` | 为 Kitty 终端图形协议分配与管理唯一图片 ID。 |
| `limited-repaint` | 限制局部重绘区域，进一步降低差分渲染开销。 |
| `native-only-cursor` | 仅使用终端原生光标替代模拟光标，减少闪烁并兼容输入法。 |
| `switchable-tui` | 支持在运行期动态切换 TUI 渲染模式（如主屏/备用屏）。 |
| `terminals-v2` | 第二代终端会话管理与适配架构。 |
| `theme-selector` | 交互式终端主题选择器。 |

---

## 八、Env 环境、文件编码与跨平台兼容（14 个）

聚焦 `packages/env`、文件系统工具及 Windows / WSL2 跨平台健壮性。

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `feat/telemetry-wsl2` | 在 WSL2 环境下完善遥测信息采集与适配。 |
| `fix/edit-refuse-non-utf8` | `edit` 工具主动拒绝修改非 UTF-8 编码文件，防止乱码损坏。 |
| `fix/env-dir-reader-unreadable-entries` | 修复 `env` 目录遍历遇到不可读条目时整体失败的问题。 |
| `fix/env-windows-agent-status` | 修复 Windows 下 `env` 守护进程/Agent 状态上报异常。 |
| `fix/file-encodings` | 通用文件字符编码识别与兼容修复。 |
| `fix/find-fd-10.5.1-windows` | 适配 Windows 上 `fd` 10.5.1 版本的行为变化。 |
| `fix/utf16-files` | 增强对 UTF-16 编码文件的读取与处理支持。 |
| `fix/9262-find-backslash-globs` | 修复 Windows 反斜杠路径在 `find` glob 匹配中失效的问题（#9262）。 |
| `fix/9788-manifest-glob-exclusions` | 修复包清单（manifest）glob 排除规则不生效的问题（#9788）。 |
| `fix-13542-skills-watch-loop` | 修复 Skills 文件监听触发死循环的问题（#13542）。 |
| `hands` | 修复 `env` 执行命令在未读完 stdin 即退出时产生 `EPIPE` 异常（含测试覆盖）。 |
| `pi-config-improvements` | 改进 Pi 配置文件解析、校验与默认值处理。 |
| `win-bash-fetcher` | Windows 环境下自动获取/定位 Bash 运行环境的支持。 |
| `windows-job-tree-kill` | 在 Windows 上通过 Job Object 彻底终止子进程树，防止僵尸进程残留。 |

---

## 九、自动化 Issue 修复分支（`triagent/issue-*`，10 个）

这 10 个分支由上游的自动化 Issue 处理 Agent **`triagent`** 创建，每个分支对应一个具体的 GitHub Issue 精准修复，非常具有参考价值（展示了 AI Agent 如何给自身项目提修复 PR）：

| 分支名 | 对应 Issue 与修复内容 |
| :--- | :--- |
| `triagent/issue-10695` | `coding-agent`：等待图片缩放 Worker 正常终止后再退出（#10695）。 |
| `triagent/issue-11331` | `coding-agent`：工具搜索（`tool_search`）中将精确匹配的工具名排在首位。 |
| `triagent/issue-11377` | `coding-agent`：在 `stripAnsi` 中正确剥离带私有参数的 CSI 转义序列。 |
| `triagent/issue-11559` | `tui`：在 Apple Terminal 中将按住 Shift 的 `ESC+Return` 正确识别为 `Shift+Enter`。 |
| `triagent/issue-11670` | `tui` & `coding-agent`：通过 `OSC 7501` 转义序列将会话名称发送为终端窗口标题。 |
| `triagent/issue-11682` | `nix`：修复 Nix 打包时正确从源码检出打包 `pi-schema`（#11682）。 |
| `triagent/issue-11763` | `mcp`：停止恢复已取消或已超时 MCP 请求的响应流。 |
| `triagent/issue-11921` | `coding-agent`：`tool_search` 对已激活/已声明的 MCP 工具明确提示“已可用无需加载”，避免模型误判工具不存在（#11921）。 |
| `triagent/issue-12208` | `coding-agent`：JSON 模式下当最终响应失败时返回非零退出码（#12208）。 |
| `triagent/issue-12713` | `coding-agent`：改用测试辅助函数 `openMcpManager()` 驱动 `/mcp` 测试并补充暴露与注销覆盖。 |

---

## 十、工程基建、依赖治理与历史实验（15 个）

涵盖运行时版本升级、npm 供应链锁文件治理、测试加速、紧急版本补丁以及早期独立实验分支。

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `bump-bun-version-1-3-14` | 将构建/测试使用的 Bun 版本升级至 1.3.14。 |
| `earendil` | 早期组织/品牌迁移至 Earendil Works 时期的维护分支。 |
| `feat/do-not-track` | 支持遵循 `DO_NOT_TRACK` 环境变量以关闭遥测。 |
| `fix/availability-pass-queue` | 修复可用性检查或任务队列调度逻辑。 |
| `fix/issue-6647-retry-summary-requests` | 修复摘要请求（summary requests）失败重试逻辑（#6647）。 |
| `fix/issue-6687-export-events` | 修复事件导出逻辑问题（#6687）。 |
| `fix/issue-analysis-docker-sandbox` | 修复 Issue 分析流程中的 Docker 沙箱执行问题。 |
| `fix/reload-settings-diagnostics` | 修复重载配置时的诊断信息输出。 |
| `fix/set-legacy-peer-deps-on-pi-npm-uninstall` | 执行 `pi` npm 卸载时自动附加 `--legacy-peer-deps` 避免依赖冲突报错。 |
| `shrinkwrap-that-shit` | 早期通过 npm shrinkwrap 锁定传递依赖以加固供应链的尝试。 |
| `kill-shrinkwrap` | 移除 shrinkwrap 方案，转向自定义 `install-lock` 锁文件机制。 |
| `mario/test-speed` | 优化 Monorepo 测试套件执行速度。 |
| `pico` | 早期轻量化/精简版 Pi 探索分支（已合并过 `main`）。 |
| `rescue/0.74.2-node20-update-warning` | 针对 0.74.2 版本的紧急补丁：为 Node 20 用户提示版本升级警告。 |
| `update-brace-expansion` | 升级 `brace-expansion` 依赖（通常用于修复安全漏洞）。 |

---

## 十一、文档与本地化（7 个）

| 分支名 | 实现/展示的内容 |
| :--- | :--- |
| `chore/move-docs` | 调整和整理仓库文档存放路径。 |
| `docs/12133-recover-terminal` | 补充终端异常退出后如何恢复终端状态的排障文档（#12133）。 |
| `docs/llama-cpp-nvidia-fold` | 整理 `llama.cpp` 与 NVIDIA 显卡配置说明文档。 |
| `docs/mcp` | 补充和完善 MCP 接入与配置文档。 |
| `docs/nvidia` | 补充 NVIDIA 相关模型提供商或硬件运行文档。 |
| `fix/tmux-docs-version` | 修正文档中关于 `tmux` 最低版本要求的描述。 |
| `l10n_docs/refresh` | 刷新多语言本地化（l10n）文档。 |
