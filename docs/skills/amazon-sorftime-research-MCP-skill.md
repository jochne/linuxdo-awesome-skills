# amazon-sorftime-research-MCP-skill

## 快速判断

`amazon-sorftime-research-MCP-skill` 是由 `liangdabiao` 开源的亚马逊跨境电商调研与 1688 寻源技能工具集。它把 Sorftime、Sif、西柚洞察、卖家精灵 MCP v2 等商业电商数据服务与一系列标准化 Agent Skills 组合在一起，既覆盖单个 Listing 穿透、品类选品、关键词分类与差评挖掘，也通过新增的 `1688-xuanpin-sourcing` 编排技能，把“查词 → 看词 → 算利润 → 1688 找货找厂 → 批量询盘 → 设计简报”串成全链路选品寻源流程。

## 适合场景

- 你做亚马逊选品或 Dropshipping 一件代发，希望基于卖家精灵 MCP v2 的词趋势、ASIN 池、ABA 垄断度与本地利润公式算清毛利率、保本 ACoS 与 CPC 上限，再联动 1688 文字搜/图搜找货找厂。
- 你需要对单个竞品 ASIN 做全维度穿透分析，或批量拆解 1500+ 关键词分类与广告否定词/投放策略。
- 你需要基于 6 维差评痛点框架挖掘产品缺陷、服务/物流风险预警并生成客服话术或改进方案。
- 你需要接入 Sif MCP、西柚洞察 MCP 或卖家精灵 43 个数据工具输出 Markdown、Excel 与 HTML ECharts 看板报告，或结合 Cosmo/Rufus 趋势打磨 Listing 文案。

## 前置要求

- **商业数据 MCP 密钥**：按所选技能配置对应的 MCP 服务密钥（卖家精灵 MCP v2、Sorftime MCP、Sif MCP 或西柚洞察 MCP；注意卖家精灵 v1 已下线，需使用 v2）。
- **Python 环境**：Python 3 与 `requests`；导出 Excel 报告时需安装 `xlsxwriter`。
- **1688 寻源前置（仅 `1688-xuanpin-sourcing`）**：必须预先在同级 `skills/` 目录安装 `1688-product-find`、`1688-source-suppliers`、`1688-sourcing-inquiry` 三个兄弟技能并各自完成 1688 AK 配置。
- **人工决策边界**：批量询盘参数确认后方可执行，下单、付款等资金动作必须由人拍板。

## 输入与输出

输入：

- 目标产品关键词、ASIN、亚马逊站点（如 US）或品类名称
- 对应跨境数据 MCP 密钥与本地假设参数（客单价/头程/FBA 费率等）

输出：

- `1688-xuanpin-sourcing`：含市场趋势、四维词评分、利润测算表、1688 候选工厂比价表与图案设计简报的选品寻源报告（如 `r36s_US_20261128/report.md`）
- 专项分析技能：Markdown 结构化调研报告、CSV 词库、Excel 报表与 HTML ECharts 可视化看板

## 核心特色

- **`1688-xuanpin-sourcing` 全链路编排**：上游调用卖家精灵 MCP v2 获取核心词趋势、ASIN 池与头部评论，按流量等级/蓝海度/ABA 前三垄断度/相关性四维看词，由本地脚本精确算账（毛利率、保本 ACoS、CPC 上限），下游编排同目录 1688 技能族找货、找厂与询盘，并明确标注哪些是真实工具快照、哪些是假设项、哪些资质需向工厂询问，不做编造。
- **多商业数据源协同矩阵**：统一整合 Sorftime（`amazon-analyse`、`category-selection`、`keyword-research`、`review-analysis`、`product-research`）、Sif（`sif-amazon-research`）、西柚洞察（`xiyou-insight`）与卖家精灵 v2（`sellersprite-amazon-research`、`amazon-listing-builder`）等 10 项核心能力。
- **多维分析模型内置**：包含品类五维评分模型、关键词 8 维广告分类、评论 6 维痛点 + 二手/瑕疵品 >5% 风险预警、以及基于 Cosmo/Rufus 对话式购物趋势的 Listing 八步校验流水线。
- **自检与计费透明**：`1688-xuanpin-sourcing` 提供 `cli.py check` 就绪自检与每次查询计费额度提示，缺依赖时直接报错并给出对应下载指引。

## 和相近技能的差异

- 与 `deep-research` 相比：`deep-research` 面向公开互联网搜索与本地文档的通用多语言研究报告生成；`amazon-sorftime-research-MCP-skill` 专攻**跨境电商垂直场景**，深度依赖商业数据 MCP 接口、亚马逊广告/ABA/ASIN 指标与 1688 供应链寻源编排。
- 与 `graphify`、`karpathy-llm-wiki` 相比：后两者偏通用知识图谱或个人学习 Markdown Wiki 沉淀，不涉及电商 API 数据采集、利润公式测算或 1688 找厂询盘。
- 与 [sif-amazon-research](sif-amazon-research.md)（第 31 条）的配合：本仓库 `SKILLS/skills/sif-amazon-research/SKILL.md` 提供标准 Agent Skill 入口；同作者在话题 `2386412` 另行开源了独立工程 `liangdabiao/sif-amazon-research`，把 Sif MCP 进一步封装为 Express + Chart.js Web UI 看板与 RESTful API 服务。
- 与 [amazon-skills](amazon-skills.md)（第 32 条）的差异：原作者在话题 `1784531` 发布 `product-research` 选品调研模块时引用并推荐了 Zach22 的 `zach22-1999/amazon-skills`；本工具集侧重多商业数据源（Sorftime/卖家精灵 v2/西柚洞察/Sif）与 1688 寻源流水线，第 32 条则聚焦品牌卖家精细运营（ABA 点击前三场景路由、Ads 词根继承与 CVR 阈值回测）。

## 工作流程

1. **配置数据 MCP 与依赖**：填入自身可用的卖家精灵 v2 / Sorftime / Sif / 西柚洞察密钥；使用 `1688-xuanpin-sourcing` 时同步安装 3 个 1688 兄弟技能并完成 AK 鉴权。
2. **环境自检**：运行 `cli.py check` 确认 `core_ready = true` 与所需 MCP 工具连通。
3. **市场与竞品采集**：按需求调用对应技能（如 `1688-xuanpin-sourcing`、`amazon-analyse`、`keyword-research`、`review-analysis`、`xiyou-insight`）拉取数据。
4. **本地算账与寻源比价**：根据本地利润公式测算毛利率与保本 ACoS，并通过 1688 文字搜/图搜匹配货源与工厂。
5. **输出报告与人工确认**：生成 Markdown / Excel / HTML 看板与设计简报；批量询盘与采购下单等写操作经人工审核确认后再执行。

## 当前限制

- 强依赖商业跨境数据 MCP 服务（卖家精灵 v2、Sorftime、Sif、西柚洞察）的有效账号与额度；若无商业密钥，原作者在仓库 README 中另提供了开源替代方案 `Amazon-Skills-Liang`。
- `1688-xuanpin-sourcing` 依赖同级目录安装的 3 个 1688 兄弟技能及各自 1688 AK，缺少兄弟技能时找货与询盘命令无法执行。
- 报告中 FBA 费用、CPC 与转化率等包含假设参数，1688 未公开的认证资质需人工与工厂核实，不能直接代替经营拍板。
- 批量询盘属于有外部副作用的写操作，下单与支付动作不支持自动完成。
- README 声明采用 MIT License，但仓库根目录未放置独立 `LICENSE` 文件，商用或二次分发前建议先确认。

## 链接

- 项目仓库：<https://github.com/liangdabiao/amazon-sorftime-research-MCP-skill>
- 伴随可视化平台（第 31 条）：[sif-amazon-research](sif-amazon-research.md)（话题 `2386412`）
- 同源推荐与对比（第 32 条）：[amazon-skills](amazon-skills.md)（话题 `1784531`）
- 演示报告示例：<https://github.com/liangdabiao/amazon-sorftime-research-MCP-skill/blob/main/REPORTS-ALL/xuanpin-sourcing-reports/r36s_US_20261128/report.md>
- 收录来源：<https://linux.do/t/topic/3262916>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3262916`（以及项目首发 `amazon-analyse` 话题 [`1680271`](https://linux.do/t/topic/1680271)、`product-research` 话题 [`1784531`](https://linux.do/t/topic/1784531)、Sif MCP 域更新话题 [`2386412`](https://linux.do/t/topic/2386412)）与 GitHub 原仓库 `README.md`、`1688-xuanpin-sourcing/SKILL.md` 提炼而成。帖子原文只用于整理阶段理解用途、特色、流程和局限性，不作为仓库存档保留。
