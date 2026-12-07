# sif-amazon-research

## 快速判断

`sif-amazon-research` 是 `liangdabiao` 基于 Sif MCP 开发的亚马逊卖家数据调研平台，涵盖流量、市场与广告三大分析域。它本身是一套可本地运行的 Node.js 工程（Express 后端 + Chart.js 前端仪表盘 + JavaScript SDK），与同作者在 [amazon-sorftime-research-MCP-skill](amazon-sorftime-research-MCP-skill.md) 中发布的同名子技能配套使用：前者方便直接在浏览器看板或脚本里批量查数、沉淀报告，后者负责在 Agent 对话里按既定分析框架调用 Sif MCP。

## 适合场景

- 你已经在使用 Sif MCP，但希望在可视化页面里集中查看 ASIN 流量趋势、渠道构成、关键词排名与广告结构，而不是只在聊天窗口看文本表格。
- 团队需要一套可本地部署的 RESTful API 或 JavaScript SDK，把 Sif 的运营、关键词、广告和竞品数据接进内部看板或定时脚本。
- 遇到 Listing 流量突然下跌时，需要快速跑通“市场需求 + 竞品表现 + 流量分布 + 广告投放”多维度排查并自动保存诊断报告。
- 在 13 个亚马逊站点（`US`、`UK`、`DE`、`CA`、`JP`、`FR`、`ES`、`IT`、`MX`、`AU`、`AE`、`BR`、`SA`）之间切换做上新可行性验证与价格带评估。

## 前置要求

- **Node.js 环境**：Node.js `>= 16.0.0` 与现代浏览器（Chrome / Edge / Firefox / Safari）。
- **Sif MCP 访问密钥**：需要在 `config.json` 中填入有效的 Sif MCP `secretKey`，接入端点 `https://mcp.sif.com/mcp`。
- **调研目标参数**：待分析的亚马逊 ASIN（如 10 位产品编码）、核心关键词列表与站点代码（默认 `US`）。
- **Agent 技能形态配套（可选）**：若希望在编码 Agent 中以 `SKILL.md` 形式触发，需另外安装 `liangdabiao/amazon-sorftime-research-MCP-skill` 仓库下的 `SKILLS/skills/sif-amazon-research` 子技能。

## 输入与输出

输入：

- 目标 ASIN、关键词数组、国家站点代码以及时间窗口参数（`latelyDay` / `week` / `month`、`lastMonths`、`topN`）
- `config.json` 中的 Sif MCP 鉴权与阈值配置（最小搜索量、最大集中度、目标价格带等）

输出：

- **Web UI 可视化页面**（`http://localhost:3000`）：包含仪表盘概览、流量分析、关键词研究、竞品分析、广告分析、流量诊断、关键词机会、市场验证与报告中心 9 个视图，附带 Chart.js 图表。
- **RESTful API JSON 响应**（`/api/*`）：统一包含 `success`、`data` 与 `meta.timestamp` 的结构化数据，可直接供脚本消费。
- **本地归档报告**：分析结果自动保存在项目 `reports/` 目录下，支持在报告中心回溯列表、查看详情与导出。

## 核心特色

- **双形态接入底层 30+ Sif MCP 工具**：将 Operations（运营）、Keywords（关键词）、Ads（广告）和 Scenarios（场景）四大模块封装成统一的 JavaScript SDK，同时对外暴露 10+ 组 RESTful API 与 9 个 Web UI 视图。
- **即用型 CLI 示例覆盖常见调研链路**：`examples/demo.js` 预置 8 套演示任务（1 流量报告、2 关键词审计、3 广告报告、4 流量诊断、5 竞品分析、6 关键词机会、7 市场验证、8 综合调研），可先用命令行跑通单模块再接入前端。
- **面向业务判断的数据指标分类**：内建关键词健康度（`keyword_health`）、排名演化状态（`rank_evolution`）与竞争位置分类等字典规则，用于把零散指标归拢为机会发现或应急诊断结论。
- **报告中心自动留存历史结果**：每次调研结果写入本地 `reports/`，配合 `/api/dashboard/summary` 与 `/api/reports` 方便跨时间对比同一 ASIN 的波动。

## 和相近技能的差异

- 与 [amazon-sorftime-research-MCP-skill](amazon-sorftime-research-MCP-skill.md)（第 30 条）相比：第 30 条是多数据源（Sorftime、卖家精灵 v2、西柚洞察、Sif）的 Agent Skills 集合与 1688 寻源流水线，重点在对话式分析流程与 `1688-xuanpin-sourcing` 寻源编排，并在 `SKILLS/skills/sif-amazon-research/SKILL.md` 中提供了本项目的标准 Skill 入口；本条 `sif-amazon-research` 则是独立的 Node.js Web UI 与 REST API 工程，专门服务需要可视化图表、接口二次开发和本地报告库的使用场景。
- 与 [deep-research](deep-research.md) 相比：`deep-research` 依赖通用网页搜索与本地文档完成多语言深度报告撰写，不连接电商专有指标接口；`sif-amazon-research` 专攻亚马逊 ASIN、关键词、自然/广告流量与竞品份额数据。

## 工作流程

1. **安装与校验密钥**：安装依赖后检查并配置 `config.json` 中的个人 Sif MCP `secretKey`，运行 `node examples/test-mcp.js` 确认 MCP 连通。
2. **启动本地服务或运行示例**：Windows 可通过 `start.bat`，跨平台环境运行 `npm start` 启动 `http://localhost:3000`；只需脚本取数时可直接运行 `node examples/demo.js 1..8`。
3. **按模块提交调研参数**：在 Web UI 或通过 `POST /api/research/*` 传入 ASIN、关键词和目标站点，执行流量、关键词、广告、竞品或市场验证分析。
4. **阅读诊断与留存报告**：结合 Chart.js 趋势图与关键词/广告分类定位问题或机会，结果自动存入 `reports/` 供后续对比与导出。

## 当前限制

- 仓库本体是 Express + Chart.js 应用，**不包含独立 `SKILL.md` 文件**；若要作为标准 Agent Skill 加载，请使用伴随仓库中的 `SKILLS/skills/sif-amazon-research/SKILL.md`。
- 分析数据完全依赖第三方商业 Sif MCP 服务与有效 `secretKey` 额度；本地部署时应检查仓库中的 `config.json`，按需替换为自己的密钥并注意保密。
- 作者在论坛发布的在线体验地址（`https://sif.348349.xyz/`）仅挂载有限测试积分，积分耗尽后即停用，长期使用需自行本地运行并配置密钥。
- `README.md` 与 `package.json` 均声明 MIT License，但仓库根目录未放置独立 `LICENSE` 文件，商用或二次分发前建议先确认授权边界。

## 链接

- 项目仓库：<https://github.com/liangdabiao/sif-amazon-research>
- 伴随 Agent Skill：<https://github.com/liangdabiao/amazon-sorftime-research-MCP-skill/blob/main/SKILLS/skills/sif-amazon-research/SKILL.md>
- 收录来源：<https://linux.do/t/topic/2386412>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `2386412` 与 GitHub 原仓库 `README.md`、`package.json` 及同作者伴随子技能 `sif-amazon-research/SKILL.md` 提炼而成，不保留帖子原文存档，也不读取、不转存原仓库 `config.json` 中的任何密钥。
