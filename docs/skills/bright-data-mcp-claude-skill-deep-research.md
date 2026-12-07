# Bright-Data-MCP-Claude-Skill-deep-research

## 快速判断

`Bright-Data-MCP-Claude-Skill-deep-research` 是 `liangdabiao` 开源的电商与全网深度调研技能仓库，内置 `research-brightdata` 和 `ducksearch` 两个子技能。核心设计是把“代理池、浏览器自动化和反爬突破”交给服务商官方的 Bright Data MCP，把“市场分析维度、采集校验和报告结构”放进本地 Skill，适合做亚马逊等存在反爬限制电商平台的市场与商品数据调研。

## 适合场景

- **电商选品与竞品分析**：采集目标类目的畅销产品榜、价格区间、品牌份额和规格对比（仓内示范包括 3D 打印机报告与便携储能电源 JSON 数据）。
- **强反爬或动态渲染网页采集**：普通 `fetch` 或静态抓取容易被拦截时，改用 Bright Data MCP 的代理网络和浏览器自动化取数。
- **低成本检索 + 定向深采组合**：先用 `ducksearch`（DuckDuckGo CLI）低成本广泛搜线索，命中高价值页面后再交给 Bright Data MCP 细抓。

## 前置要求

- **Bright Data MCP 密钥**：需自行申请并配置有效的 Bright Data API 密钥与额度。
- **运行环境**：支持 `SKILL.md` 与 MCP 工具调用的编码 Agent 环境；运行 `ducksearch` 另需可用的 Node.js / `npx`。
- **合规前提**：遵守目标站点 `robots.txt` 与平台服务条款，合理控制请求频率。

## 输入与输出

输入：

- 目标市场关键词、电商品类、竞品页面 URL 或调研问题

输出：

- 结构化市场调研 Markdown 报告（如品牌份额、技术趋势、定价利润分析与竞争格局）
- 结构化商品数据 JSON（便于后续程序对比规格、容量、价格与参数）

## 核心特色

- **MCP 与 Skill 分层清晰**：不在 Skill 里重复造爬虫轮子，直接复用 Bright Data 官方 MCP 解决反爬、代理与动态渲染，把主要上下文和指令留给调研方法论与字段提取规则。
- **双工具互补**：除了商业级 `research-brightdata`，还顺带配了零密钥的 `ducksearch`（基于 `npx -y ducksearch`），日常检索与网页正文抓取不必全都消耗付费配额。
- **内置报告范例**：仓库直接保留了完整的 Markdown 报告与 JSON 数据样例，方便新接入时对照字段粒度调整自己的提示词。

## 和相近技能的差异

- 与 [deep-research](deep-research.md) 相比：`deep-research` 依赖公开搜索（SearXNG/Scrapling）与本地文件汇总通用研究报告，遇到亚马逊等高防反爬站点容易失败；本仓库专为反爬场景对接了 Bright Data MCP。
- 与 [amazon-sorftime-research-MCP-skill](amazon-sorftime-research-MCP-skill.md) 相比：后者调用 Sorftime、卖家精灵 v2 等现成电商商业数据库；本仓库直接从网页抓取原始页面、价格和规格，不受限于特定电商库是否覆盖该类目。

## 工作流程

1. **配置密钥与环境**：在本地安全环境写入自己的 Bright Data API 密钥并验证 MCP 连通，不要直接沿用他人仓库里的配置文件内容。
2. **广度搜集线索**：必要时先用 `ducksearch search` / `fetch` 查找品类范围与核心站点链接。
3. **定向采集结构化数据**：触发 `research-brightdata` 调用 Bright Data MCP 对商品列表、详情页和评论进行抽取与质量校验。
4. **整合输出报告**：生成 Markdown 分析报告并保存 JSON 原始对照数据集。

## 当前限制

- 核心抓取能力依赖付费 Bright Data MCP 配额，缺少有效密钥时只能使用 `ducksearch` 的基础搜索功能。
- 仓库根目录未放置独立 `LICENSE` 文件，README 中也没有写明开源协议条款，用于商业分发前须自行核实许可边界。
- 网页爬虫天然受目标站点反爬策略调整、页面结构变更和合规政策约束，不得用于抓取或滥用个人隐私数据。

## 链接

- 项目仓库：<https://github.com/liangdabiao/Bright-Data-MCP-Claude-Skill-deep-research>
- 主技能定义：<https://github.com/liangdabiao/Bright-Data-MCP-Claude-Skill-deep-research/blob/main/.claude/skills/research-brightdata/SKILL.md>
- 辅助搜索技能：<https://github.com/liangdabiao/Bright-Data-MCP-Claude-Skill-deep-research/blob/main/.claude/skills/ducksearch/SKILL.md>
- 收录来源：<https://linux.do/t/topic/1508653>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `1508653` 与 GitHub 原仓库 `README.md`、`.claude/skills/research-brightdata/SKILL.md`、`.claude/skills/ducksearch/SKILL.md` 提炼而成，不保存帖子原文，也不读取、不转存原仓库 `.mcp.json` 中的任何密钥配置。
