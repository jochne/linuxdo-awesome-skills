# task-archive

## 快速判断

`task-archive` 是 `ichenpipi` 开源的检查点式 AI 编程任务归档工具与技能（`MIT` 许可），核心思路是**不等会话结束再总结，而是在出方案、改方案、跑完验证等关键节点顺手写盘**。项目只依赖 Python 3.8+ 标准库，同时提供通用纯 Skill（`skills/task-archive/`）与可选开场自动提醒 Plugin（支持 Antigravity、Claude Code、Codex、WorkBuddy、Cursor），即使当前会话聊偏、上下文打满或突然中断，另开新会话也能对照工作区代码接上。

## 适合场景

- **跨会话接力开发或排错**：需要分多个阶段、跨多次会话推进的功能开发、复杂重构或疑难排查，避免重开会话后从头再摸一遍代码与方案。
- **方案多轮评审与反复修订**：记录每次方案调整的起因、取舍和验证范围，防止新会话把先前明确否决的做法再写一遍。
- **验证证据集中留存**：把测试报告、运行日志和对比截图收进当前任务目录的 `evidence/` 下，消除正文里指向系统临时目录的失效链接。
- **多客户端协同开发**：同一仓库先后使用 Claude Code、Codex、Cursor 或 Antigravity 时，借助 `.agent-archive/` 目录共享结构化的任务现场。

## 前置要求

- **Python 环境**：Python 3.8 及以上版本（仅使用标准库，零第三方包依赖）。
- **运行方式**：所有支持 `SKILL.md` 的 Agent 均可直接使用纯 Skill 版；若希望每次新开会话自动将未结束任务注入上下文，需按仓库说明额外安装对应客户端的 Plugin 与 `SessionStart` Hook。
- **任务复杂度门槛**：仅适用于多阶段、跨会话或需要保留验收证据的任务；简单单轮问答、只读检索或一行小改无需建档。

## 输入与输出

输入：

- 用户的跨会话开发/排查/评审任务目标、任务代号与阶段变更信息
- 验证产物文件（测试 JSON/文本日志、对比截图等）

输出：

- `.agent-archive/INDEX.md`：按状态分组的总览索引（对长期未更新的 `draft` / `in_progress` 任务自动标出停滞天数）
- `.agent-archive/config.json`：可选仓库默认语言（`lang`）、停滞天数阈值与自定义文案覆写
- `.agent-archive/tasks/YYYYMMDD_<slug>/`：单任务归档目录，内含单一事实源 `meta.json`、自动同步头部的 6 段式交接主文档 `TASK.md`、修订台账 `CHANGELOG.md`、会话索引表 `SESSIONS.md` 与自包含证据目录 `evidence/{reports,screenshots}/`

## 核心特色

- **节点写盘而非结尾补记**：把每一个有实质产出的回合都当成可能中断的最后一轮，关键节点立即落盘；新会话接手后先核验实时代码与 Git 状态，再用 `--supersede-active` 把旧会话标为“已接替（`superseded`）”。
- **零依赖标准库实现 + 10 种内置语言**：核心脚本 `skills/task-archive/scripts/task_archive.py` 与 `hooks/session_start.py` 不引入任何三方库，内置 `en`、`zh`、`zh-tw`、`ja`、`ko`、`es`、`fr`、`de`、`pt`、`ru` 十套本地化模板并在首次 `init` 时自动记住默认语言。
- **Skill / Plugin 双形态与零开销静默退场**：独立 Skill 不绑定外层清单即可跨端复用；完整 Plugin 版在检测到项目存在 `.agent-archive/` 时自动注入最多 8 条活跃任务摘要，而在无归档的普通项目中静默输出 `{}` 退出，不占用额外上下文。
- **`checkpoint` 一条命令与 `doctor` 全库体检**：单个 `checkpoint` 命令即可同步状态、追加修订日志、刷新会话摘要、复制归档证据、更新 `TASK.md` 头部、查链接并重建总索引；`doctor` 可集中揪出损坏元数据、失效相对路径、临时目录或本机绝对路径残留以及已关任务下的未关闭会话。

## 和相近技能的差异

- 与 [write-notes-like-deepseek](write-notes-like-deepseek.md) 相比：`write-notes-like-deepseek` 沉淀随代码长期入库的架构与契约决策笔记（`.agents/notes/`），防止后续开发者破坏既有设计；`task-archive` 关注具体研发任务的生命周期状态、跨会话接管记录与临时测试证据归集，默认不提交进版本库。
- 与 [agents-progressive-disclosure](agents-progressive-disclosure.md) 相比：后者专注于把臃肿的常驻规则文件（`AGENTS.md` / `CLAUDE.md`）拆分为紧凑入口与按需文档；`task-archive` 管理的是开发任务执行期动态变化的交接档案（仅在 `setup-rules` 时可选插入 2 行提醒）。

## 工作流程

1. **检查既有归档**：动手排查、设计或重构前，先用 `search`（按关键词、`--module`、`--status` 或 `--ref`）或读取 `INDEX.md`，命中后通读 `TASK.md`、`CHANGELOG.md` 并与当前代码对照。
2. **创建任务档案**：确认无重复任务后运行 `init --lang zh` 创建 `YYYYMMDD_<slug>` 目录并写满 6 段式 `TASK.md`（目标边界、上下文发现、详细方案、审批与执行计划、进度与验证、交接指引）；纯 Skill 用户若首次建档，经用户同意后可用 `setup-rules` 向 `AGENTS.md` / `CLAUDE.md` / `.mdc` 写入 2 行受管召回规则并附加 `.gitignore`。
3. **新会话接管中断任务**：在后续新会话核对磁盘现场后，调用 `log-session --supersede-active`（或在 `checkpoint` 中附带 `--supersede-active`）将前一个未关闭的 `active` 会话切换为 `superseded`。
4. **节点同步写盘**：每当方案敲定、评审返修、测试通过或遇到阻塞时运行 `checkpoint`（或按需拆分调用 `log-change`、`log-session`、`collect`），自动把报告与截图路由到 `evidence/reports/` 或 `evidence/screenshots/` 并更新索引。
5. **收尾与归档体检**：任务进入 `done`、`abandoned` 或 `archived` 时调用 `set-status --close-sessions` 关闭残留活跃会话，并运行 `doctor` 验证全库链接与元数据健康度（也可随时用 `index` 重建 `INDEX.md`）。

核心子命令一览：`init`、`search`、`checkpoint`、`setup-rules`、`log-session`、`log-change`、`collect`、`set-status`、`doctor`、`index`。支持任务状态 `draft` / `in_progress` / `blocked` / `done` / `abandoned` / `archived`，以及会话状态 `active` / `done` / `superseded` / `abandoned`。

## 当前限制

- 仅建议用于跨会话或分阶段复杂任务，琐碎问答或单行修改建档反而增加维护噪声。
- 纯 Skill 模式不具备新会话开场自动注入能力（需完整 Plugin 中的 `SessionStart` Hook，或由用户同意运行 `setup-rules` 写入 2 行触发提醒）。
- 归档前需自行确保 `TASK.md`、测试日志和截图已剥离密钥、Token、Cookie 与个人隐私数据，且 `.agent-archive/` 默认应保留在版本控制之外。

## 链接

- 项目仓库：<https://github.com/ichenpipi/task-archive>
- 中文 README：<https://github.com/ichenpipi/task-archive/blob/main/docs/README.zh-CN.md>
- 技能定义：<https://github.com/ichenpipi/task-archive/blob/main/skills/task-archive/SKILL.md>
- 收录来源：<https://linux.do/t/topic/3311434/33>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 33 楼推荐与 GitHub 原项目 `ichenpipi/task-archive` 的 `docs/README.zh-CN.md`、`skills/task-archive/SKILL.md`、`skills/task-archive/scripts/task_archive.py`、`hooks/session_start.py` 与 `LICENSE` 提炼而成，不保存帖子原文存档。
