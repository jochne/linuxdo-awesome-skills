# redfox_api_skill

## 快速判断

`redfox_api_skill`（仓内技能名 `redfox-api-helper`）是 `liangdabiao` 开源的 RedFoxHub（红狐数据）接口检索与调用技能，与 [tikhub_api_skill](tikhub-api-skill.md) 在 Linux.do 话题 `3180628` 作为“全渠道社媒取数”双技能一起推荐。整个仓库只有 5 个文件，根目录即技能目录：先把 28 类共 201 个端点整理进本地 `apis.json`，用纯 Python 标准库脚本离线查参数并生成可直接执行的示例命令，再按需携带 `REDFOX_API_KEY` 发起真实请求。

## 适合场景

- **公众号、小红书与视频号采集**：当 `tikhub_api_skill` 侧重海外与常规短视频平台而项目需要补足微信公众号、微信视频号、今日头条、全网热点榜数据时使用。
- **汽车、电商与跨平台舆情**：除抖音、B 站、快手、微博、知乎、TikTok、YouTube、X、Instagram、Facebook 外，还覆盖汽车之家、懂车帝、易车、Amazon、Walmart 等垂类数据。
- **可控成本的按需调参**：先离线跑 `api_searcher.py` 看清真实 `camelCase` 字段名与服务端隐含必填默认值，再单次发起请求，避免把 201 个接口文档全塞进上下文或反复试错扣费。

## 前置要求

- **Python 3 环境**：仅使用 Python 标准库（`urllib`、`json`、`argparse` 等），无需额外安装第三方依赖。
- **RedFoxHub API Key**：从 `https://redfox.hk/settings/api-keys` 申请，按 `--token` → 环境变量 `REDFOX_API_KEY` → 上级目录 `.env` 的顺序读取（请勿将 Key 放入技能仓库目录）。
- **计费积分余额**：离线检索 `apis.json` 免费；真实调取接口按次计费（最低约 ¥0.02/次，部分接口按调用量阶梯计价）。

## 输入与输出

输入：

- 平台名称或业务关键词（如 `小红书 搜索 笔记`、`platform:xiaohongshu`、`detail:douyin.search_users`）
- 目标 HTTP 方法、接口路径、请求参数（`k=v`、`--body` JSON 或 `--file`/`--field` 上传文件）以及个人 `REDFOX_API_KEY`

输出：

- 离线匹配的端点列表、真实 `api_name` 字段、必填默认值及可直接复制运行的 `example_call`
- 接口返回的 JSON 数据（支持 `--summary` 结构摘要、`--compact` 压缩输出与 `--output file.json` 落盘）

## 核心特色

- **纯标准库零依赖、根目录即技能**：只含 `SKILL.md`、`README.md`、`apis.json`、`api_searcher.py`、`api_client.py` 五个文件，同时兼容 Agent 调用与命令行单独使用。
- **修正了文档与服务端之间的真实参数坑**：`apis.json` 由官方 SDK 端点生成并标注了真实字段名与服务端实测必填默认值（如 `page`、`offset`、`sourceType`），还提示了若干“多选一至少传一个 ID”的接口。
- **明确的防多扣费与空结果区分机制**：默认 `--retries 0` 不自动重试；针对 `code: 3203` / `3801`，脚本根据服务端返回文案区分“查无数据（退出码 `0`）”与“真正参数错误（退出码 `1`）”，并把扣费说明保留在输出中便于统计成本。

## 和相近技能的差异

- 与 [tikhub_api_skill](tikhub-api-skill.md)（第 35 条）相比：两者思路同源，都是在仓库根目录放本地接口目录 + 两个 Python 标准库脚本。`tikhub_api_skill` 包含 1067 个 OpenAPI 端点，偏重海外社媒与常规短视频深度接口（含 Reddit、Lemon8 等）；`redfox_api_skill` 收敛为 28 类 201 个端点，重点补齐**微信公众号、微信视频号、今日头条、全网热点榜、汽车/电商、AI 搜索与图文视频生成**。
- 与 [wechat-article-reader](wechat-article-reader.md)（第 11 条）相比：`wechat-article-reader` 零账号与接口费用抓取已知单篇公众号链接 HTML 正文；`redfox_api_skill` 走按次计费商业 API，适合检索公众号账号/文章与跨平台榜单数据。

## 工作流程

1. **配置密钥**：在环境变量或仓库外层的 `.env` 设置 `REDFOX_API_KEY`。
2. **离线查端点与字段**：执行 `python api_searcher.py platforms` 或关键词搜索候选接口，再通过 `detail:<端点名或路径>` 读取完整参数、必填项与 `example_call`。
3. **带参发起请求**：用 `python api_client.py` 调取数据（POST 的 `k=v` 自动进 JSON body，GET 进 query；上传文件接口传 `--file <本地文件> --field file`；大响应先用 `--summary` 或 `--output` 落盘）。
4. **核对结果与跨平台字段对齐**：以 `code: 2000` 为成功，若遇到 `3203/3801` 查无数据时留意是否发生扣分；跨平台合并数据时注意换算 YouTube 相对时间（如 `"19 hours ago"`）与差异化点赞统计时刻。

## 当前限制

- **退出码 0 不等于零消费**：`3203` 查无数据常见提示为「积分未扣除」，但实测 `3801` 查无数据时返回文案包含「已扣除 0.600 积分」，批量跑数前需先控好调用量。
- **平台覆盖与数据质量限制**：抖音、小红书部分账号作品列表受优质库收录范围限制，可能返回 `3203 优质库暂未收录`；账号搜索为模糊匹配，中文复合词容易串到无关行业，不宜用编造的假关键词测试空结果；快手作品搜索关键词不得超过 6 个字。
- **特定接口协议与返回差异**：AI 搜索、图片/视频生成为「提交任务 → 查结果」两步且提交即扣费，其中 AI 搜索输出为模型生成文本，事实与数值需另行核实；TikTok 评论端点 `/story/api/tiktok/ability/commentList` 参数为 `aweme_id`（`snake_case`），不同于绝大多数端点的 `camelCase`。
- **仓库许可提醒**：仓库根目录不含独立 `LICENSE` 与 `.gitignore` 文件，使用前请勿把密钥放进技能目录，商用前须核实红狐接口授权与目标平台数据合规条款。

## 链接

- 项目仓库：<https://github.com/liangdabiao/redfox_api_skill>
- 技能定义：<https://github.com/liangdabiao/redfox_api_skill/blob/main/SKILL.md>
- 关联平台文档：<https://redfox.hk/apis>
- 收录来源：<https://linux.do/t/topic/3180628>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3180628` 与 GitHub 原仓库 `README.md`、`SKILL.md` 提炼而成，不保存帖子原文存档。
