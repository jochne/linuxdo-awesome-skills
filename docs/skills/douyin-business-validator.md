# douyin-business-validator

## 快速判断

`douyin-business-validator` 是 `liangdabiao` 基于官方抖音开放 CLI（`douyin-open-cli`，扫码登录即用、无需 API Key）打造的**只读商业创意验证技能**。你给出一个生意点子（比如“在深圳卖陈皮”或“二手自行车翻新直播”），它能自动搜抖音相关视频、补全赞/评/转/藏四项互动与口播文稿、抓取高赞评论并抽查赛道同行账号，最终输出一份带样本口径声明、内容打法拆解与 0–100 分判断的自包含 HTML 报告。

## 适合场景

- **下场投入前先验市场信号**：拿到一个开店、副业或 SaaS 点子时，用 2–3 分钟快速模式看清抖音上用户真在抱怨什么、现有方案卡在哪里。
- **做深度的抖音供给与内容调研**：切到 8–15 分钟完整模式，多词交叉抓满 20 条高互动视频、每条 50 条高赞评论，并用 `search users` 摸清头部同行的账号规模与空白带。
- **规划抖音短视频选题与钩子**：依托 `video text` 拿到的口播文稿与互动结构（比如“收藏远超点赞”或“转发高于点赞”），提炼可复制的内容起量模式。
- **跨平台互证**：将同一商业创意在小红书与抖音两端的痛点和评分交叉对照，提升可行性判断把握。

## 前置要求

- **抖音开放 CLI**：本机需安装 `douyin-open-cli` 并通过手机抖音扫码完成登录授权（无需申请 API Key，可随时在抖音「设置—授权管理」撤销授权）。
- **Python 3 环境**：仓库内 `scripts/search_videos.py` 与 `scripts/get_comments.py` 仅使用 Python 标准库，零第三方依赖。
- **Agent 客户端**：支持 `SKILL.md` 与执行本地 Shell 命令的环境。

## 输入与输出

输入：

- 一句商业创意描述或目标赛道关键词
- 运行模式选择（`快速模式` 或 `完整模式`）与扫码登录确认

输出：

- 本机临时采集数据（`data/search.json`、`data/comments.json`）
- 保存至 `reports/{创意}_{时间戳}.html` 的自包含验证报告（含 0–100 五维评分、市场验证摘要、痛点原话、热门视频与钩子、评论四维标签、用户画像、供给侧竞争分析及数据源/样本口径声明）
- 先行给到对话的一句话判断（评分 + 等级结论 + 最关键发现）

## 核心特色

- **免 API Key，借助官方只读 CLI 走通全流程**：依靠 `douyin-open-cli` 扫码即可调动视频检索、详情四项互动、口播全文稿、任意公开视频高赞评论及用户搜索，省去付费代理或第三方 Token 成本。
- **内置两轮防“宽词漂移”搜索与节流策略**：针对宽泛大词容易混入毫不相干高赞视频的问题，先用种子词搜一轮再提炼具体品类/场景词复搜去重，并在脚本内强制 0.8s–1.0s 请求间隔保护接口稳定。
- **补齐抖音独有的内容打法与供给侧抽查**：除了痛点与竞争分析，还会拆解头部视频前 3 秒钩子原话与藏/赞/转异常比值，并统计真实同行粉丝规模区间，直接回答“新手怎么进、拍什么”。
- **严谨的数据口径自检与经验回流**：明确告知无播放量、无完播率且评论无 IP 属地，不在缺少证据的维度臆造数据；实测接口变化直接回写 `experience/lessons.md`。

## 和相近技能的差异

- 与 [tikhub_api_skill](tikhub-api-skill.md) 相比：`tikhub_api_skill` 封装了 1067 个多平台公开社媒 API（按次付费 `TIKHUB_API_TOKEN`），偏向通用的全网接口查询底座；`douyin-business-validator` 则免费依托 `douyin-open-cli` 并附带完整的五维商业验证分析流和 HTML 报告模板。
- 与 [market-insight-claude-skill](market-insight-claude-skill.md) 相比：后者完全不连接外部数据接口，纯粹通过模型推演用户画像与 90 天行动手册；本条目建立在真实抖音视频文稿与评论原话取证之上。

## 工作流程

1. **检查 CLI 与授权**：核对 `douyin-open-cli --version` 与 `douyin-open-cli auth status`；若未登录则发起 `--begin` 展示二维码供用户手机扫码并完成登录，再确认选择快速模式或完整模式。
2. **两轮搜词与互动/文稿补全**：将创意拆出 3–6 个种子词并在首轮后细化防漂移，运行 `scripts/search_videos.py` 补全四项互动、口播文稿与加权互动评分（`赞 + 藏×2 + 转×3 + 评×3`）。
3. **拉高赞评论与抽查同行**：用 `scripts/get_comments.py` 抽取头部相关视频的高赞评论；完整模式额外通过 `search users` 查看赛道同行分布。
4. **五维分析与打分**：依托模型自身分析能力（不外发外部请求），分别评估需求热度、需求明确度、竞争格局、内容可行性与商业信号并给出 0–100 综合评分（80+ 🟢 / 60–79 🟡 / 40–59 🟠 / <40 🔴）。
5. **生成 HTML 报告与收尾**：将自包含报告写入 `reports/`、向用户输出一句话总评并保留口径声明，如有新接口坑点则更新 `experience/lessons.md`。

## 当前限制

- 必须先安装并扫码登录 `douyin-open-cli` 才能取数；一次授权授予全部默认权限，且官方 CLI 内置设备 SDK 会上报运行指标。
- 抖音开放接口不返回播放量、完播率、涨粉量与评论区 IP 属地，报告不能测算曝光转化率，也不适合对需要精确地区占比的业务下硬结论（仅能依据评论文本线索推断）。
- `video text` 的文稿命中率约四成（无口播视频只有标题和评论可看），且文稿中夹带画面截图链接需先行剔除再算字数。
- 仓库根目录暂未包含独立 `LICENSE` 文件，用于商用或团队集成前需自行确认授权边界。

## 链接

- 项目仓库：<https://github.com/liangdabiao/douyin-business-validator>
- 技能定义：<https://github.com/liangdabiao/douyin-business-validator/blob/main/SKILL.md>
- 数据接口与实测笔记：<https://github.com/liangdabiao/douyin-business-validator/blob/main/references/data-access.md>
- 收录来源：<https://linux.do/t/topic/3301288>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3301288` 与 GitHub 原仓库 `liangdabiao/douyin-business-validator` 的 `README.md`、`SKILL.md`、`references/data-access.md`、`scripts/search_videos.py` 及 `scripts/get_comments.py` 提炼而成，不保存帖子原文存档。
