# pstack

## 快速判断

`pstack` 是前 Meta / Netflix / Cursor 工程师、React 核心团队成员 Lauren Tan（`@poteto`，社区常称“土豆姐”）在 `cursor/plugins` 仓库开源的 **60 技能高严格度工程套件**（`pstack/` 目录采用 `MIT` 许可）。面对越来越多人用 AI 堆出一堆无人敢接手的“slop code”，`pstack` 的立意很明确：**要跑得快，先往深里走（if you want to go fast, go deep first）**。它把日常交付拆成 22 套 `/poteto-mode` 剧本和 60 个细粒度技能，主打先取证、多模型交叉拆台和可控并行，本索引第 43 条单独收录的 [sharpen](sharpen.md) 就出自该套件。

## 适合场景

- **用固定工程剧本压住复杂任务质量**：面对疑难 Bug 复现、性能优化、多阶段重构或跨 PR 合栈，希望 Agent 自动遵循“先立计划、再取证、验证后收口”的刚性纪律。
- **多模型协同并行与互相挑刺**：希望用 `/arena` 让多个模型各自求解再择优、用 `/swarm` 分片并行汇总，或用 `/interrogate` 让不同模型实跑挑出 Diff 缺陷。
- **改大模块前的深水考古与影响证明**：用 `/why` 从提交历史和 PR 讨论还原设计初衷，用 `/architect` 先定接口契约，再用 `/blast-radius` 用实跑结果证明没改坏别处。
- **只重塑单个模糊任务或概念定义**：单独召唤 `/sharpen` 深化提示词，或用 `/reframe` 从代码与跨学科领域找更准确的工程术语重述问题。

## 前置要求

- **支持环境**：Cursor（原生执行 `/add-plugin pstack`）或 Claude Code（`/plugin marketplace add cursor/plugins` 后执行 `/plugin install pstack@cursor-plugins`，通过自带适配器自动映射为 `/pstack:*` 并写入 `~/.claude/rules/pstack-models.md`）。
- **模型配置**：安装后需先运行一次 `/setup-pstack`，设置推理预算与各角色对应模型。
- **轻量复用替代**：若使用其他不支持 Cursor/Claude 插件体系的客户端，可按第 43 条单独安装通用的 [sharpen](sharpen.md) 单技能。

## 输入与输出

输入：

- 工程需求、线上缺陷现象、性能慢点、Profiling 产物（`cpuprofile`、`trace`、`spindump`、`heap snapshot`）、待审 PR 或模糊想法
- 用户在 `/setup-pstack` 选择的模型路由偏好与各阶段人工拍板

输出：

- 按命中剧本展开的步骤清单与逐阶段实时执行追踪
- 基于运行时复现、性能对比或提交历史的证据结论（只保留跑通验证的发现）
- 去 AI 味（`/unslop`）的精炼工程回复、分支小步提交、Ready PR 或安全暂停上下文

## 核心特色

- **22 套 `/poteto-mode` 工程剧本做总控**：涵盖 `investigation`、`bug-fix`、`perf-issue`、`hillclimb`（盯住单一指标持续对照调优、每赢一次一提交）、`runtime-forensics`、`trace-forensics`、`visual-parity`、`babysit`、`shipping`、`autopilot-full`、`pause-safely`、`worktree-cleanup` 等完整研发闭环。
- **天生面向多模型并行与“对抗式”验真**：通过 `/arena`、`/swarm` 与 `/interrogate` 让擅长代码、散文与审校的不同模型各司其职并相互验证，不把成败押在单模型一次性输出上。
- **强证据纪律，拒绝口头保证**：`/blast-radius` 要求必须有实跑结果撑腰；`/why` 严格从 Git/PR 历史取证、区分原文引用与自身推断并直白承认史料空白；`/interrogate` 只保留运行证明的缺陷。
- **内置大量独到效率技能**：除众所周知的 `/sharpen`（深而不大重写 Prompt）外，还包括帮你反查目标词表的 `/reframe`、重构聊天增量的 `/ketchup`、自动重建专题上下文的 `/recall`、强制小步注释自律的 `/no-comments` 等。

## 和相近技能的差异

- 与 [sharpen](sharpen.md) 相比：`sharpen` 是 `pstack` 中独立通用性最高的单一提示词元技能；本条收录的是包含全部 60 个技能、22 套 `/poteto-mode` 剧本与多模型路由规则的完整套件。
- 与 [mattpocock-skills](mattpocock-skills.md) 相比：`mattpocock-skills` 强调 40 个轻巧、随手拆改的单兵技能，不绑定特定多模型配置；`pstack` 则是面向前沿模型矩阵的重装规范套件，配备完整剧本路由、取证流程与 PR 合栈自动流。

## 工作流程

1. **安装插件**：在 Cursor 中运行 `/add-plugin pstack`；或在 Claude Code 中运行 `/plugin marketplace add cursor/plugins` 与 `/plugin install pstack@cursor-plugins`（推荐开启自动更新）。
2. **完成初始配置**：调用 `/setup-pstack`（Claude Code 中为 `/pstack:setup-pstack`），选定推理预算与代码/文本/评审角色所使用的模型。
3. **以 `/poteto-mode` 切入任务**：说明需求（在 Cursor 可用 `Option+Enter` / `Alt+Enter` 设为持续自定义模式，并可配合 `/loop` 执行长任务），Agent 会先匹配剧本并列明执行台阶。
4. **按需直调专项技能**：单步需求可直接敲 `/sharpen`、`/reframe`、`/why`、`/blast-radius`、`/interrogate`、`/architect`、`/recall` 或 `/ketchup`。
5. **验真与体面收口**：由 `shipping` / `opening-a-pr` / `pause-safely` 完成验证、拆小提交或安全挂起保留现场。

代表技能与剧本分组：总控与配置（`poteto-mode`、`setup-pstack`、`poteto-help`、`in-your-own-words`）；提示词与认知（`sharpen`、`reframe`、`why`、`how`、`recall`、`ketchup`）；多模型协作与质量门（`architect`、`blast-radius`、`arena`、`swarm`、`interrogate`、`unslop`、`tdd`、`no-comments`、`technical-writing` 等共 60 项）。

## 当前限制

- 完整工作流绑定 Cursor 插件规范与 Claude Code 适配器（`pstack/docs/harness/claude-code.md`），其中依赖 Cursor Bugbot 或 Automations 的少量步骤会在 Claude Code 环境下自动跳过。
- 默认多模型并发评审会消耗更多推理额度与等待时间，需要预先配置好对应模型权限与推理档位。
- 整套包含 60 个技能且重度依托剧本体系，不建议绕过原生插件机制用通用管理器整包平铺安装；只需通用提示词深化能力时，建议只装第 43 条 [sharpen](sharpen.md)。

## 链接

- 项目仓库（Cursor Plugins）：<https://github.com/cursor/plugins>
- pstack 主目录：<https://github.com/cursor/plugins/tree/main/pstack>
- pstack 使用指南：<https://github.com/cursor/plugins/tree/main/pstack/docs/guide>
- 关联单技能详情：[sharpen](sharpen.md)
- 收录来源：<https://linux.do/t/topic/3311434/139>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 139 楼推荐与 `cursor/plugins` 仓库 `pstack/README.md`、`pstack/LICENSE` 及技能树清单提炼而成，不保存帖子原文存档。当前本机已单独安装其中零依赖的 `sharpen` 技能。
