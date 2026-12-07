# amazon-skills

## 快速判断

`amazon-skills` 是亚马逊卖家 `zach22-1999`（公众号「Zach的进化笔记」）开源的 7 件套 Agent Skills 仓库，采用标准 `MIT` 许可。它的思路是**确定性计算与语义判断分离**：数据清洗、时间窗聚合、成交系数和 CVR 阈值回测由自带脚本算准，词根归类、属性标注和运营判断再交给 AI 完成。整体覆盖从选品立项、微创新验证、Listing 巡检到 ABA 热门词、广告搜索词与站外放量 CVR 复盘的卖家日常链路，同时附带一个专门给卖家用的中文 Skill 创建器。

## 适合场景

- **选品交叉分析**：新品立项前用 `zach-product-research` 调取 Sorftime MCP 数据，做多维度属性标注与交叉空位分析，产出标准化数据包与 Go/No-Go 决策报告。
- **微创新真伪验证**：看到竞品差异点后，用 `zach-feature-demand-validator` 综合 Review、关键词和社区讨论验证是不是用户真正在意的需求。
- **Listing 上线验收与日常巡检**：通过 `zach-listing-health-checker` 以真实消费者视角抓取检查页面可见性、价格、购物车、配送、类目节点、差评和关键词搜索展现。
- **搜索词与广告调优**：导出 Brand Analytics 热门搜索词 CSV 或 Amazon Ads SP/SB/SD 搜索词报告，分别用 `zach-search-term-analyzer`（按自家是否进入点击 TOP3 分流）和 `zach-search-term-report-analyzer`（词根级聚类与决策继承）产出否定、控成本或放量建议。
- **站外放量 CVR 阈值回测与流程沉淀**：用 `zach-sif-cvr-threshold-analyzer` 对齐领星 ASIN 360 日报与 Sif 自然排名数据找出 CVR 观察线/危险线；或用 `zach-seller-skill-creator` 把重复经营步骤沉淀成可复用 Skill。

## 前置要求

- **运行时环境**：支持 `SKILL.md` 规范的编码 Agent 环境，以及基础 Python 运行环境。
- **按子技能匹配数据源**：
  - `zach-product-research` / `zach-feature-demand-validator`：需要 Sorftime MCP 访问权限（微创新验证另可选 WebSearch 或本地评论包）。
  - `zach-listing-health-checker`：需要能正常抓取亚马逊前台页面的网络环境。
  - `zach-search-term-analyzer` / `zach-search-term-report-analyzer`：需要用户导出的 Brand Analytics 热门搜索词 CSV 或 Amazon Ads 搜索词报告。
  - `zach-sif-cvr-threshold-analyzer`：需要领星 ASIN 360（或同类日业务报表）及用户自己通过 Sif MCP 导出的日级关键词自然排名 JSON。
- **独立自包含边界**：仓库中的 7 个公开子技能均自带参考材料和脚本，不依赖作者私有工作区、真实店铺配置或领星服务端网关。

## 输入与输出

输入：

- 选品/微创新：产品关键词、类目节点、ASIN 与 Sorftime MCP 查询结果
- 广告与流量诊断：Brand Analytics 热门搜索词 CSV、SP/SB/SD 搜索词报告、领星 ASIN 360 日报与 Sif 日级自然排名 JSON
- Skill 创建：操作人围绕业务目标、历史做法、步骤与交付格式回答的 6 个前置问题

输出：

- 选品与微创新：多维交叉选品报告、标准数据包（`payload_schema_v2`）与三维验证结论
- 广告与搜索词：`zach-search-term-analyzer` 输出市场结构象限与成交系数判断；`zach-search-term-report-analyzer` 输出 Markdown、CSV、HTML 和 JSON 等多格式决策结果
- CVR 诊断：CVR 观察线、危险线与广告 CVR 确认线（含命中率、召回率、Lift 口径）

## 核心特色

- **7 个子技能覆盖精细化运营环节**：不只停留在前期选品，而是把重点延伸到了品牌分析（ABA 点击 TOP3 场景路由）、SP/SB/SD 广告词根继承分析以及站外放量后的 CVR 自然排名回测。
- **确定性脚本与 AI 分工明确**：如搜索词分析先用脚本完成清洗、7/14/30 天时间窗聚合与词根聚类，再让 AI 处理词根级语义分类，通过词根继承降低长尾词逐条误判比例。
- **内置参考 Schema 与硬门禁**：各子技能自带 `references/` 文档明确字段口径；`zach-seller-skill-creator` 额外设置“6 问硬门禁”（业务目标/过去做法/具体步骤/方法论/调用方式/期望输出），防止卖家生成只讲空话的说明书式 Skill。
- **公开边界清晰、纯 MIT 开源**：根目录提供独立 `LICENSE`（MIT），所有示例与脚本均去掉了品牌私有数据与固定服务器配置。

## 和相近技能的差异

- 与 [amazon-sorftime-research-MCP-skill](amazon-sorftime-research-MCP-skill.md)（第 30 条）相比：第 30 条由 `liangdabiao` 开发，侧重把 Sorftime、卖家精灵 v2、西柚洞察、Sif 多个商业数据源串联起来，并结合 `1688-xuanpin-sourcing` 打通“选品→算利润→1688 找货找厂→询盘”全链路（话题 `1784531` 中原作者也提到其选品模块借鉴了 Zach22 的多维交叉与结构化思路）；本条 `amazon-skills` 更侧重品牌卖家运营深水区（ABA 热门词点击前三占坑策略、广告词根决策继承、CVR 阈值回测和卖家专属 Skill 创建器）。
- 与 [sif-amazon-research](sif-amazon-research.md)（第 31 条）相比：第 31 条是面向 Sif MCP 的 Node.js Web UI 仪表盘与 REST API 工程；本条是 7 个以 `SKILL.md` 交付的纯 Agent 技能集，不提供常驻 Web 服务。

## 工作流程

1. **按需挑选并安装子技能**：从仓库 `skills/` 目录中选择需要的子技能（例如先装 `zach-product-research` 或 `zach-search-term-report-analyzer`）。
2. **先读子技能自带规范**：按提示先读取对应目录下的 `references/` 文件（字段别名、数据结构、阈值计算或判定标准）。
3. **准备原始数据或 MCP 连接**：导出对应平台 CSV/Excel 报表，或确认本机 Sorftime MCP 可用。
4. **脚本预处理 + AI 判断**：运行脚本完成聚合、统计与聚类，再由 Agent 执行词根语义判定、属性打标或页面检查。
5. **复核并落地调整**：结合产品利润结构与运营阶段核对否定词、放量动作或 Go/No-Go 建议后再执行实操调整。

## 当前限制

- 不同子技能的外部依赖各自独立：缺少 Sorftime MCP、领星日报、Sif 数据或亚马逊访问网络时，对应子技能无法直接取数。
- 公开版为保护商业隐私剥离了领星 MCP 与固定出口网关脚本，需要通过领星自动导数时须自行导出报表或另行对接。
- 广告否定词、调价放量及选品立项属于强业务风险动作，脚本输出的阈值线与建议仅作决策参考，不能替代人工核算。

## 链接

- 项目仓库：<https://github.com/zach22-1999/amazon-skills>
- 选品主技能：`skills/zach-product-research/SKILL.md`（见仓库对应路径）
- 推荐来源：<https://linux.do/t/topic/1784531>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `1784531` 的交叉推荐与 GitHub 原仓库 `README.md`、7 个 `SKILL.md` 文件提炼而成，不保存帖子原文，仅记录公开能力边界与适用前提。
