# exa-research-mcp-skill

## 快速判断

`exa-research-mcp-skill` 是 `liangdabiao` 针对 B2B、外贸与制造业场景开发的 Exa MCP 研究技能套件。它的核心不是单一通用搜索提示词，而是把 **Exa 语义搜索**、**子代理上下文隔离**、**循证事实台账** 和 **长任务断点管理** 打包进了 4 个可移植技能（`skills/` 目录兼容 Codex、OpenClaw 与 Claude Code），用来完成公司情报背调、目标国竞争格局调研与海外新能源国别市场分析。

## 适合场景

- **B2B 客户与竞争对手背调**：使用 `company-research` 收集目标企业的工商简介、新闻动态、财务融资与 LinkedIn 信息，快速拉出同业竞争清单。
- **外贸与工厂出海调研**：使用 `foreign-trade-research` 按五步法拆解“目标国家 + 具体产品”，理清当地品牌商、制造商与经销商分布、定价带和渠道切入点。
- **海外风电/光伏/储能国别市场研究**：使用 `renewable-market-research` 执行两阶段高召回发现与项目台账去重，输出严格区分事实与推断的风电国别市场全量报告、精简版报告及可选执行简报。
- **跨会话长周期研究项目**：先用 `effective-harnesses` 初始化 `feature_list.json` 与进度记录，按单功能推进并在每轮会话结束留存断点。

## 前置要求

- **Exa MCP 服务与额度**：公司与市场搜索技能强依赖已接通的 Exa MCP。
- **Agent 运行环境**：支持 `SKILL.md` 的编码 Agent；仓库 `skills/` 目录附带 `agents/openai.yaml`，适配 Codex/OpenClaw 与 Claude Code。
- **Python 环境（可选）**：仅在运行 `renewable-market-research` 的 `search_orchestration.py`（搜索计划生成与覆盖率校验）时需 Python。

## 输入与输出

输入：

- 目标企业名称、国别市场 + 细分产品品类、海外新能源技术赛道与研究深度要求

输出：

- 结构化公司研究与竞品名单、外贸五步竞争与渠道建议报告
- 新能源国别市场多产物套装：核心 JSON 数据索引、项目时间轴 CSV、完整版/精简版 Markdown 报告（支持继续转出 PDF）
- 长任务进度档案：`feature_list.json`、子维度 `depth/*.json` 与可追溯事实来源列表

## 核心特色

- **强制子代理与上下文隔离**：明确要求不在主对话直接跑大量 Exa 搜索，而是派子代理搜索并只回传压缩后的结构化要点或 JSON，防止长搜索拖垮主会话窗口。
- **严谨的证据与口径治理**：尤其是 `renewable-market-research`，要求对每条核心事实标注 URL、发布机构、访问时间、置信度与不确定性边界，并通过“全量发现边界队列 + 项目池去重”减少遗漏。
- **工具名严格防漂移**：在提示词中限定只调用精确的 Exa 高级搜索工具，并由 Python 编排脚本检查各研究维度的搜索覆盖度。
- **自带长任务骨架 `effective-harnesses`**：可独立当作常规编码或调研长任务的初始化、单任务推进和交接模板使用。

## 和相近技能的差异

- 与 [deep-research](deep-research.md) 相比：`deep-research` 偏泛用百科与公开互联网问题研究；`exa-research-mcp-skill` 深度绑定 Exa MCP 语料和 B2B/外贸/新能源分析模板，且内置企业背调与项目时间轴管理字段。
- 与 [Bright-Data-MCP-Claude-Skill-deep-research](bright-data-mcp-claude-skill-deep-research.md)（第 34 条）、[tikhub_api_skill](tikhub-api-skill.md)（第 35 条）相比：第 34 条主攻强反爬电商站点网页抓数，第 35 条主攻海内外社媒接口数据，本条聚焦企业、产业链与 B2B 市场情报，三者恰好覆盖“电商—社媒—产业”三块数据源。

## 工作流程

1. **初始化（长任务可选）**：大型多维调研可先运行 `effective-harnesses` 生成 `feature_list.json` 拆分任务单元。
2. **明确研究对象与边界**：选定 `company-research`、`foreign-trade-research` 或 `renewable-market-research`，指定国家、行业或公司名单。
3. **隔离搜索与持续扩边**：由子代理调用 Exa 高级检索收集信息并扩展搜索边界，新能源调研可用 `search_orchestration.py plan` / `validate` 控制覆盖度。
4. **合成与人工复核**：汇总结构化事实、置信度与不确定性标注生成报告；涉及商务合作、投标或进入决策时由人复核原始一手信源。

## 当前限制

- 强依赖 Exa MCP 服务连通与有效额度；同时注意不同子技能对 Exa 工具名声明略有差异（如 `web_search_advanced` 与 `web_search_advanced_exa`），接入本地 MCP 时须确认工具名映射一致。
- 公开检索难以覆盖非公开财务报表或内部招投标条款，高风险商业尽调仍须借助正式权威数据库或尽调机构核查。
- 仓库根目录不含独立 `LICENSE` 文件，README 仅声明用于合法、授权的企业研究、市场分析与教育用途，须严守目标站点条款与所在地区数据合规规定。

## 链接

- 项目仓库：<https://github.com/liangdabiao/exa-research-mcp-skill>
- 可移植技能目录：<https://github.com/liangdabiao/exa-research-mcp-skill/tree/main/skills>
- 示例研究输出：<https://github.com/liangdabiao/exa-research-mcp-skill/tree/main/research-output>
- 收录来源：<https://linux.do/t/topic/1557798>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `1557798` 与 GitHub 原仓库 `README.md` 及 `skills/` 下 4 个 `SKILL.md` 文件提炼而成，不保存帖子原文存档。
