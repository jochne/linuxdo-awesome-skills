# simple_claude_deep_research_agent

## 快速判断

`simple_claude_deep_research_agent` 是 `liangdabiao` 基于 Anthropic `claude-cookbooks` 研究提示词整理出的极简多智能体调研模板，同时也是一个“用几份需求 Markdown 快速生成一个 Agent 系统”的教学示例。仓内包含 `deep-research`（主导代理）、`research-subagent`（并行子代理）和 `citations`（引用代理）三个 `SKILL.md`，适合零代码理解主从子代理、调用预算控制与独立引用补充的架构思路，也曾在话题 `1440729` 中和 [tikhub_api_skill](tikhub-api-skill.md) 组合做社媒深度调研。

## 适合场景

- **学习多智能体设计拆解**：想直观看到一个从需求文档（`research_lead_agent.md`、`research_subagent.md`、`citations_agent.md`）演化为 `.claude/skills/` 目录下三套协作技能的最小完整案例。
- **轻量级多视角网页调研**：针对简单事实（1 个子代理）、横向多主题比较（3 个子代理）或深度多视角问题（4–6 个子代理）自动分层并控制工具调用开销。
- **二次拼接垂域取数技能**：用本模板充当主调研协调框架，搭配如 [tikhub_api_skill](tikhub-api-skill.md) 等垂域技能完成特定赛道报告。

## 前置要求

- **支持子代理的 Agent 环境**：支持读取 `SKILL.md` 及派发子代理、调用 `web_search` 与 `web_fetch`。
- **Playwright MCP（可选）**：仅当需要读取 React/Vue 等动态渲染页面时启用。
- **安装前注意重名**：本仓库内主技能名是 `deep-research`，如果本机已经安装第 13 条的 `hoolulu/deep-research`，全局安装会产生同名冲突。

## 输入与输出

输入：

- 研究问题（支持 `deep-research <问题>` 或 `@deep-research <问题>`，README 提示勿用斜杠命令 `/deep-research`）
- 可选二次输入：将初稿文本交给 `citations` 补充来源引用

输出：

- 由主导代理综合多路子代理发现后的结构化研究报告
- 经过 `citations` 独立阶段处理、标明事实与数据出处的引用增强版本

## 核心特色

- **按问题复杂度动态派单**：先归类为直接查询（约 1–2 分钟）、广度优先（约 3–5 分钟）或深度优先（3–15 次工具调用/代理），再派出 1–6 个子代理并行检索。
- **内置工具预算硬约束**：每个 `research-subagent` 设置最少 3 次、最多 **20 次**工具调用的硬上限，避免单个分支无限发散。
- **需求设计稿与成品技能对照保留**：仓库同时留存原始 3 份代理需求说明、`skills.md` 索引提示与改造记录，便于初学者照着这套“写文档 → `/init` → 生成与修正技能”模式复用到其他场景。

## 和相近技能的差异

- 与 [deep-research](deep-research.md)（第 13 条，`hoolulu/deep-research`）相比：第 13 条是面向生产使用打磨过的完整工具链，支持 19 种语言自动适配、SearXNG + Scrapling 搜索抓取、本地 PDF/DOCX/MD 混合输入和质量门禁；本条体量小得多，定位偏向轻量多代理教学样本与快速改造型模板，不带自建搜索引擎或本地文件解析流程。
- 与 [tikhub_api_skill](tikhub-api-skill.md)（第 35 条）的配合：本条只管通用网页搜索与多线程报告综合，第 35 条提供社媒平台接口取数，两者在话题 `1440729` 中被组合使用。

## 工作流程

1. **参照设计稿或直接使用技能**：查看三份代理需求文档了解职责边界，并按需调整子技能指令。
2. **判断查询类型并规划子代理**：主导代理接收问题，识别是事实查询、多主题并列还是多视角深度调研。
3. **并行检索与动态兜底**：2–6 个子代理并行使用 `web_search` 与 `web_fetch` 获取静态网页内容；遇到 JS 动态加载页面时改用 Playwright MCP。
4. **综合报告与补充引用**：主导代理汇总各路返回结果产出正文，随后按需调用 `citations` 补齐事实统计的来源标注。

## 当前限制

- 仅面向通用公开网页检索（不支持 GDrive、Gmail 等内部工具），没有本地文档读取或多格式办公文档导出能力。
- 遇到强反爬电商站点或平台私域/接口数据时（如亚马逊或主流短视频平台），需额外搭配 Bright Data MCP 或 TikHub API 等技能。
- 仓库根目录没有独立 `LICENSE` 文件，README 声明本项目为“用于教育目的的演示项目”，不建议直接当作生产级调研框架原封照搬。

## 链接

- 项目仓库：<https://github.com/liangdabiao/simple_claude_deep_research_agent>
- 技能目录：<https://github.com/liangdabiao/simple_claude_deep_research_agent/tree/main/.claude/skills>
- 收录来源：<https://linux.do/t/topic/1375693>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `1375693` 与 GitHub 原仓库 `README.md` 及 `.claude/skills/` 下 3 个 `SKILL.md` 文件提炼而成，不保存帖子原文存档。
