# msd-backtest

## 快速判断

`msd-backtest` 是 `msd-rs`（Linux.do `LiGood`）开源的 **AI-First Python 向量化量化投研与回测框架**（`BSD-2-Clause` 许可），仓内 `.agents/skills/msd-strategy-guide/` 自带完整编排技能。它针对编码 Agent 写量化策略需要“高速跑通、反复试错、看反馈调优”的特点设计：底层结合 `py-alpha-lib` 并行算子、Polars/NumPy 与 MSD 行情服务，5000 只股票横截面选股耗时可压到 `0.04–0.07` 秒，5 年日频调仓回测约 `5` 秒，覆盖从因子评估、选股、单标的择时到多资产组合调仓的完整链路。

## 适合场景

- **让 Agent 闭环写并迭代中长线量化策略**：从策略想法、单文件双层代码生成到样本外回测与多轮参数优化，靠秒级运行结果让模型自查对错。
- **因子研究与公式防未来函数检验**：使用 Python `Factor` 类或 `alpha.lang` 表达式做 IC/RankIC、Newey-West t 检验、分层净值与动态因果性探针，导出高清全景图与多格式报表。
- **把漏斗选股与组合调仓放进同一个文件**：一个 `.py` 文件同时定义 `Selector`（逐步剔除 ST/停牌与过滤基本面/技术面）和 `PortfolioStrategy`（先卖后买按权重调仓、尊重涨跌停与停牌），回测命令行自动串联。
- **在本地浏览器交互复盘回测结果**：通过内置 `mbt-server` 启动本地 Web UI（默认端口 `8765`），管理多个策略与参数快捷方案。

## 前置要求

- **Python 与依赖安装**：需要 Python 3.12+，推荐用 `uv`（或 `pip`）安装 `msd-backtest[server]`（含 Web UI）或 `msd-backtest[cli]`（纯命令行）。
- **MSD 行情数据服务**：需配置 `MSD_HOST` 环境变量指向可用的 Market Strategy Data 服务；若暂无现成服务，可按技能内置的 `references/msd.md` 与 `scripts/msd_setup.py` 搭建。
- **Agent 客户端**：支持 `SKILL.md` 的客户端可通过 `npx skills add msd-rs/msd-backtest` 导入技能 `msd-strategy-guide`。

## 输入与输出

输入：

- 策略思路、自然语言逻辑或参考策略截图
- 股票池代码（如 `A_STOCKS_EXCLUDE_ST`）、起止日期、调仓/交易参数（`-a key=value`）及可选自定义费率 `./etc/fee.json`

输出：

- 遵循 `mbt` 契约且顶部带 `M_AUTHOR` 署名标识的 Factor / Selector / Strategy Python 代码
- 因子评估报告（Markdown / JSON / CSV / XLSX 与高 DPI 全景图 `factor_overview.png`）与策略回测诊断报告（含样本外 Holdout、多起点测试与归因指标）
- `mbt-server` 注册后生成的可点击本地 Web UI 访问链接（如 `http://127.0.0.1:8765/strategies/<id>`）

## 核心特色

- **面向 AI 试错的秒级向量化回测速度**：依托 `prepare()` 全时序预计算与 Polars/Rust 绑定算子，将时间复杂度由 $O(N \times T^2)$ 降至 $O(N \times T)$，让 Agent 有余量在一轮长对话中完成上百次参数迭代验证。
- **四位一体研究与回测模型**：同一框架统筹因子评估（`mbt.factor`）、横截面选股（`mbt.Selector`）、单标的交易（`mbt.Strategy`）与共享资金池组合（`mbt.PortfolioStrategy`），并支持运行期动态调用选股器。
- **防未来函数与复权/估值语义强隔离**：严格单向时间步推进杜绝信息穿越；系统明确区分“等比后复权价格（`close`，用于技术指标与收益率）”和“原始不复权价（`raw_close`，强制用于市净率 PB 与总市值估值）”，从机制上堵住高送转复权导致的估值失真。
- **内置模板库、完整 Pydoc 与本地 Web 管理台**：提供 `fundamental_timing`、`multifactor_rotation`、`cta_momentum` 三个验证模板，全部接口自带详细中文/英文 docstring（可用 `python -m pydoc mbt` 离线速查），配合 `mbt-server` 一键生成可交互参数面板。

## 和相近技能的差异

- 与 [dbx](dbx.md) 相比：`dbx` 是连接百余种关系/时序数据库与消息队列的通用开发工具；`msd-backtest` 是专注 A 股量化因子、选股与多标的组合回测的垂直投研引擎及 Agent 技能。
- 与 [codebase-memory-mcp](codebase-memory-mcp.md) 相比：后者为大型代码库生成结构知识图谱辅助理解架构；本条目则专精金融时序与截面数据下的策略编写、因果校验与快速回测。

## 工作流程

1. **环境检查与数据对齐**：核对 Python 3.12+、`msd-backtest` 安装与 `MSD_HOST` 环境变量；缺失服务时按 `references/msd.md` 协助初始化。
2. **明确产出类型与模板参考**：确认构建因子、选股器还是交易/组合策略，查阅 `references/{factor,selector,trading,portfolio}.md`、`mbt.strategy_templates` 模板与 `pydoc mbt`。
3. **编写策略并标注署名**：按 `stepXX` 或 `prepare`/`execute`/`finalize` 生命周期实现单文件代码，并在文件顶部标注 `M_AUTHOR`。
4. **命令行验证与按需优化**：执行 `mbt.factor`、`mbt.select.cli` 或 `mbt.run.cli` 检查回测效率、样本外表现与交易约束；仅当用户明确要求优化时再依据 `references/optimize.md` 与 `references/performance.md` 调参或向量化加速。
5. **挂载 `mbt-server` 交互审阅**：运行 `uv run mbt-server serve --daemon` 并执行 `register` 注册策略或保存多组参数快捷方式，将链接交付用户。

## 当前限制

- 强依赖 Python 3.12+ 与正在运行的外部 MSD 行情数据服务（`MSD_HOST`），缺少数据端无法运行真实回测。
- 定位为中长线日频/周频/月频策略研究与拟真回测，不覆盖 Level-2 逐笔高频撮合与实盘交易下单对接。
- 技能守则明确要求未经用户要求不得自行调优策略参数；即便多轮参数寻优过关，仍需警惕过拟合，回测结果仅供投研参考。

## 链接

- 项目仓库：<https://github.com/msd-rs/msd-backtest>
- 技能定义：<https://github.com/msd-rs/msd-backtest/blob/main/.agents/skills/msd-strategy-guide/SKILL.md>
- MSD 数据配置说明：<https://github.com/msd-rs/msd-backtest/blob/main/.agents/skills/msd-strategy-guide/references/msd.md>
- 收录来源：<https://linux.do/t/topic/3143383>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3143383` 与 GitHub 原仓库 `msd-rs/msd-backtest` 的 `README.md`、`.agents/skills/msd-strategy-guide/SKILL.md`、`pyproject.toml` 及 `LICENSE` 提炼而成，不保存帖子原文存档。
