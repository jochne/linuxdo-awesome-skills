# hiring-signal-leadgen

## 快速判断

`hiring-signal-leadgen` 是 `liangdabiao` 开源的国内市场双路径潜客名单生成技能：针对不同销售对象，分别从**企业招聘信号（BOSS 直聘在招 JD）**与**线下门店分布（腾讯地图 WebService + 高德地图 POI）**采集一线公开痕迹，再串联“找 → 筛 → 读 → 打分 → 出清单”五步脚本，把杂乱线索沉淀为附带原文证据句的 HTML 看板和可导入 CRM 的 CSV 名单。

## 适合场景

- **B2B 企业软件 / 设备 / 服务拓客**：客户是正在招销售、大客户拓展、招商或架构类岗位的公司，用 JD 原文判断真实预算与缺失能力。
- **区域代理 / 经销商 / 门店铺渠道**：经销商极少在招聘站招人扩编，需改走地图 POI 路线，批量提取带座机或手机号的同品类工程商与门店。
- **替换低质外购电销名单**：用“每条判断配原文证据句 + 未核验工商项独立标明 + 不为凑数降档”的三条纪律提升首通电话开口命中率。

## 前置要求

- **Python 3 与 Bash**：执行 `scripts/` 下采集、两轮筛选、五维打分、双源合并与 HTML 看板构建脚本。
- **`browser-skill`（`bsk` CLI）与已连接 Chrome 扩展**：采集 BOSS 直聘（JS 渲染与登录态校验，单关键词上限约 15 条，须扩关键词而勿强翻页）及高德地图页面内 XHR 时必填；不得改为 `curl`/HTTP 直连硬抓。
- **腾讯位置服务 WebService Key**：通过 `TMAP_KEY` 环境变量或 `config.json` 中 `tmap.key` 传入；须在控制台启用 `WebServiceAPI`（若只勾选小程序/移动端会令检索返回 `121` 错误而行政区接口看似正常）。

## 输入与输出

输入：

- 四个核心业务参数：**卖什么**（产品与话术基调）、**卖给谁**（决定走招聘线还是地图线）、**要几条**、**覆盖哪个城市**（城市名与编码）
- `config.json`（复制自 `assets/config.example.json`）里的多组近义关键词与评分阈值配置

输出：

- `dashboard.html` / `dashboard_tmap.html` / `dashboard_total.html`：漏斗转化统计、分级 BD 名单与每条判断对应的证据句看板
- `bd_list.csv` / `bd_list_tmap.csv` / `total_bd_pool.csv`：含电话、地址、渠道层级与数据源标注的可导入 CRM 潜客总表
- `stage2_dropped.csv`、`stage2_firms.csv` 与 `run_stats.json`：淘汰原因审计表、完整企业池及阶段漏斗统计

## 核心特色

- **按客户形态分流两条真实数据源**：面向公司端从 BOSS 直聘提取“缺什么能力”，面向线下门店端经腾讯地图（零风控、电话覆盖率较高）+ 高德地图（补充仅约 10% 重合的另一半门店）双源合并去重，并单独将“五金/水暖/管业批发”沉降到外围层避免混入区域代理名单。
- **可审计的三条硬纪律与人工补验机制**：强制每条线索附带 JD 原文句或 POI `category`/主体名称地址作为依据；把仅按在招岗位数排序易漏掉的“只招 1 个高管或 `0-1`/首任”头部公司单独挑出补验（第 3.5 步）。
- **细致的反风控与工程踩坑封装**：文档明确指出 `bsk` 命令区分 `--session`（操作参数）与 `--scope`（仅 `open` 使用）、高德 XHR 须保留 ≥25 秒间隔及 `pagesize <= 20` 防 419 滑块、腾讯配额采用 24 小时滚动窗口重置等实战规则，后续扩行业只改关键词与采集脚本，筛选/打分脚本直接复用。

## 和相近技能的差异

- 与 [exa-research-mcp-skill](exa-research-mcp-skill.md)（第 36 条）相比：第 36 条通过 Exa MCP 对外贸、制造业与新能源企业做公开网页研究汇报；`hiring-signal-leadgen` 直接面向国内销售 BD，将本地城市招聘 JD 与地图商户电话整合成可外呼名单。
- 与 [douyin-business-validator](douyin-business-validator.md)（第 53 条）及 [tool-sidehustle](tool-sidehustle.md) / [xhs-tool-sidehustle](xhs-tool-sidehustle.md)（第 54–55 条）相比：后者聚焦抖音创意需求打分或搜索/小红书长尾词选品引流，本条专注于已经明确产品方向后的精准 B2B 企业及线下经销商名单开拓。

## 工作流程

1. **定义四问与配置口径**：复制 `assets/config.example.json`，设定目标城市编码、产品说明、至少 6 组以上近义检索词与按需配置 `TMAP_KEY`。
2. **执行对应采集路径**：B2B 客户线跑 `collect_boss.sh` 并逐家深读 `.job-sec-text`；线下经销商线跑 `collect_tmap.sh`（约 24 次请求覆盖 8 关键词 × 3 页）并按需用 `collect_amap_poi.sh` 补量。
3. **粗筛去噪与人工补验**：由 `filter_stage2.py` 或 `filter_poi_stage2.py` 砍去中介/非 B2B/执行岗或维修与非目标门类，必要时执行第 3.5 步补抓单岗高管公司。
4. **打分合池与首通电话核实**：运行 `score_stage3.py` / `score_poi_stage3.py`、`merge_pool.py` 与 `build_dashboard*.py` 输出看板和名单；拿到地图候选池后，第一通电话优先确认“主营品牌、区域授权与年体量”三问以筛出真正可签单客户。

## 当前限制

- **候选池属性边界**：地图 POI 无法显示代理品牌授权与公司注册资本/参保人数/司法异常，后者在名单中一律标为「未核验」（不得用 0 分冒充没问题），且单次采集只能说明当下存在需求或门店，不支持直接推论增长趋势。
- **采集环境与接口依赖**：招聘站与高德页面采集均绑定带连接 Chrome 扩展的 `bsk` CLI，页面 DOM 或反爬策略变动可能影响字段提取；腾讯 WebService 配额耗尽按 24 小时滚动恢复。
- **许可声明缺失**：仓库根目录暂未提供独立 `LICENSE` 文件，`README.md` 与 `SKILL.md` 也未明确标注开源协议，商业二次分发前请先向作者确认。

## 链接

- 项目仓库：<https://github.com/liangdabiao/hiring-signal-leadgen>
- 技能定义：<https://github.com/liangdabiao/hiring-signal-leadgen/blob/main/SKILL.md>
- 收录来源：<https://linux.do/t/topic/3347948>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3347948` 与 GitHub 原仓库 `README.md`、`SKILL.md` 提炼而成，不保存帖子原文与示例电话明细。
