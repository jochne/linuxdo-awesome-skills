# mattpocock-skills

## 快速判断

`mattpocock-skills` 是 Matt Pocock（Total TypeScript 作者）开源的 **40 件套工程与效率技能库**（`MIT` 许可）。作者旗帜鲜明地反对像 GSD、BMAD、Spec-Kit 那样强行接管整条流程的重型框架——这类框架一旦跑偏极难排错；相反，它提供 40 个小巧、可单独调用、也能随意魔改的 `SKILL.md` 模块，核心解决编码 Agent 的两大顽疾：**开工前不问清需求（用 `/grill-me` 拷问）**和**不懂项目领域行话（用 `/domain-modeling` 与 `/codebase-design` 治理）**。

## 适合场景

- **动手前防止 AI 曲解需求**：用 `/grill-me` 或 `/grill-with-docs` 让 Agent 顺着关键分支逐条追问，把隐藏约束和边界先聊透再写第一行代码。
- **按“先测试、深模块”规范交付**：将 `/research`、`/prototype`、`/tdd`、`/codebase-design`、`/improve-codebase-architecture` 与 `/code-review` 自由拼接到日常开发流程。
- **从模糊想法到可追踪规格与工单**：借助 `/to-spec`、`/to-tickets`、`/implement-spec` 与 `/triage` 拆解任务并对齐仓储文档。
- **团队交接与仓库护栏加固**：用 `/handoff` / `/claude-handoff` 跨会话交接，用 `/writing-for-agents` 精简规则提示词，并用 `/git-guardrails-claude-code` 拦住危险 Git 命令。

## 前置要求

- **兼容客户端**：支持插件或 `SKILL.md` 的主流客户端，包括 Claude Code、Codex、GitHub Copilot（CLI / VS Code）、Gemini CLI、Cursor、OpenCode 等。
- **单一安装方式**：官方插件支持启动自更新，而 `npx skills@latest add mattpocock/skills` 会复制可自由修改的本地副本；同一客户端只需选一种，以免每条技能重复出现。
- **仓库一次性初始化**：接入新项目后建议跑一次 `/setup-matt-pocock-skills`，向 Agent 说明工单系统、分诊标签和文档路径。

## 输入与输出

输入：

- 初始功能设想、现有文档/代码库、Bug 现象或 PR 审查请求
- 用户在 `/grill-me` 等交互追问环节做出的决策答复

输出：

- 经拷问对齐后的决策共识、产品规格（`/to-spec`）或结构化问卷（`/to-questionnaire`）
- 遵循红绿重构测试（`/tdd`）与深模块边界（`/codebase-design`）的代码改动与架构优化建议
- 跨会话交接简报（`/handoff`）、工程复盘（`/retro`）及 Git / Pre-commit 安全配置

## 核心特色

- **40 个小而独立的模块，拒绝流程绑架**：按 20 个工程技能（`engineering`）、7 个效率技能（`productivity`）、9 个探索中技能（`in-progress`）与 4 个杂项（`misc`）组织，只装或只调用自己顺手的那几个，不强迫套整套范式。
- **“写前拷问”文化代表作 `/grill-me`**：围绕 David Thomas 与 Andrew Hunt 提出的沟通落差问题，先用多轮定点追问补齐上下文，避免模型盲写千行后再返工。
- **把领域驱动设计与深度模块理念落到 Prompt**：用 `/domain-modeling` 建立统一项目术语，用 `/codebase-design` 和 `/improve-codebase-architecture` 识别并合并臃肿的“浅层接口”。
- **跨主流客户端开箱自更新**：为 Claude Code（`claude-plugins-official`）、Codex（`codex plugin`）与 GitHub Copilot 提供官方插件市场，自动随上游同步演进。

## 和相近技能的差异

- 与 [pstack](pstack.md) 相比：`pstack` 依托 Cursor/Claude 插件形态内置 22 套严密剧本与多模型对抗评审小组（`/arena`、`/interrogate`、`/swarm`）；`mattpocock-skills` 不预设固定模型配比，更强调轻巧的单兵技能与写前需求拷问。
- 与 [sharpen](sharpen.md) 相比：`sharpen` 聚焦把单条粗糙 Prompt 重塑成带外部客观检验标准的执行提示词；`/grill-me` 侧重通过人机问答帮需求方厘清自己尚未想全的设计决定。
- 与 [agents-progressive-disclosure](agents-progressive-disclosure.md) 相比：仓库内的 `writing-for-agents` 同样关注面向 Agent 的规则写作原则，而 `agents-progressive-disclosure` 专注将已有巨型规则文件拆分成路由和按需文档。

## 工作流程

1. **择一方式安装**：Claude Code 执行 `claude plugin install mattpocock-skills@claude-plugins-official`；Codex 执行 `codex plugin marketplace add mattpocock/skills` 与 `codex plugin add mattpocock-skills@mattpocock`；其余客户端用 `npx skills@latest add mattpocock/skills`。
2. **仓库首次配置**：运行 `/setup-matt-pocock-skills`，配置 Issue 追踪方式、标签约定及文档目录。
3. **写前先拷问**：开新功能前先执行 `/grill-me` 或 `/grill-with-docs`，直到核心分支决策全部落地。
4. **按需拼装工程环节**：按任务难度自由串联 `/domain-modeling`、`/codebase-design`、`/prototype`、`/tdd`、`/diagnosing-bugs` 与 `/code-review`。
5. **交接与固化护栏**：用 `/handoff` 保存切换现场，必要时以 `/git-guardrails-claude-code` 补齐仓库级安全拦截。

40 个技能分组概览：`engineering`（`ask-matt`、`code-review`、`codebase-design`、`diagnosing-bugs`、`domain-modeling`、`grill-with-docs`、`implement`、`implement-spec`、`improve-codebase-architecture`、`pr`、`prototype`、`research`、`retro`、`setup-matt-pocock-skills`、`tdd`、`to-spec`、`to-tickets`、`triage`、`wayfinder`、`wizard`）、`productivity`（`grill-me`、`grilling`、`handoff`、`teach`、`to-questionnaire`、`wait-what`、`writing-for-agents`）、`in-progress`（9 个实验技能）、`misc`（`git-guardrails-claude-code`、`migrate-to-shoehorn`、`scaffold-exercises`、`setup-pre-commit`）。

## 当前限制

- 全库多达 40 个技能，部分名称（如 `research`、`tdd`、`prototype`）较泛化，直接平铺安装时需留意本地是否已存在同名技能。
- 切勿在同一工具里同时装原生插件与 `skills.sh` 副本，否则每次调用都会重复出现。
- `in-progress/` 下的 9 个技能仍在快速打磨中，行为稳定性低于主干组。

## 链接

- 项目仓库：<https://github.com/mattpocock/skills>
- Skill 目录页面：<https://skills.sh/mattpocock/skills>
- 收录来源：<https://linux.do/t/topic/3311434/139>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 139 楼推荐与 GitHub 原仓库 `mattpocock/skills` 的 `README.md`、目录清单及 `LICENSE` 提炼而成，不保存帖子原文存档。本机 `skills-manager.db` 中当前已通过 `git` 源安装纳管其中 35 个技能。
