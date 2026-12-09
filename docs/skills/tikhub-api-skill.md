# tikhub_api_skill

## 快速判断

`tikhub_api_skill`（仓内技能名 `tikhub-api-helper`）是 `liangdabiao` 开源的多平台社交媒体数据调用 Skill。仓库本身只有 5 个文件，根目录就是完整技能目录：不联网查文档、不把上千个接口塞进提示词，而是把 OpenAPI `V5.3.1` 规范（`1067` 个端点、`51` 个分类）随仓放进本地 `openapi.json`，由 `api_searcher.py` 精确检索端点和参数，再交给 `api_client.py` 发起请求。在话题 `1440729` 中，作者正是用它和 [simple_claude_deep_research_agent](simple-claude-deep-research-agent.md) 拼出了跨平台“社媒调研智能体”。

## 适合场景

- **多平台社媒公开数据采集**：需要统一调取抖音、TikTok、小红书、B 站、微博、知乎、快手、Instagram、YouTube、X/Twitter、Reddit、Lemon8 的账号资料、帖子视频、评论与热榜趋势。
- **跨平台话题与舆情调研**：作为研究型 Agent 的数据源技能，给深度调研工作流提供一手的社交讨论、用户反馈与视频评论。
- **防止大接口撑爆上下文**：接口返回 JSON 往往很大，可以用脚本自带的 `--summary` 只看字段结构，或直接 `--output result.json` 落盘后再局部读取。

## 前置要求

- **Python 环境**：本地安装 Python，能执行仓库根目录的 `api_searcher.py` 与 `api_client.py`。
- **TikHub API Token**：从 TikHub 用户后台获取 API Key 并设置环境变量 `TIKHUB_API_TOKEN`（公开免鉴权健康检查端点可加 `--no-auth`）。
- **网络接入（按需）**：默认请求 `https://api.tikhub.io`；大陆访问受限时加 `--china`（`https://api.tikhub.dev`）或设置 `TIKHUB_BASE_URL`。

## 输入与输出

输入：

- 自然语言需求或平台关键词（用于本地检索接口）
- `HTTP METHOD`、端点路径及请求参数（GET query / `--body` JSON）与个人 `TIKHUB_API_TOKEN`

输出：

- 终端匹配的 TikHub 端点路径、必填参数与用法说明
- 平台公开数据 JSON（支持 `--summary` 摘要视图或 `--output` 保存到本地文件）

## 核心特色

- **目录极简、开箱自包含**：整个仓库就是技能本体（`SKILL.md`、`api_searcher.py`、`api_client.py`、`openapi.json`、`README.md`），无需多层子目录查找，既能给 Agent 当 Skill，也能直接当命令行工具跑。
- **按需查规范，节省上下文**：先搜索再 `detail:` 读取单条 OpenAPI 定义，不把 1067 个端点的完整文档一次性读进上下文。
- **贴近实战的计费与防呆约束**：针对按次计费特点默认**关闭自动重试**（需重试时显式传 `--retries N`）；提示绕开 `/api/v1/demo/...` 缓存测试接口；提醒区分抖音 `sec_user_id` 与 TikTok `uniqueId`/`secUid`，并对 `422`/`429`/`400` 给出明确排查提示。

## 和相近技能的差异

- 与 [redfox_api_skill](redfox-api-skill.md)（第 57 条）相比：同为 `liangdabiao` 在话题 `3180628` 联合推荐的根目录自包含取数技能，本条面向 TikHub V5.3.1 的 `1067` 个 OpenAPI 端点，适合海外平台与常规短视频深度调用；`redfox_api_skill` 对接 RedFoxHub 的 `28` 类 `201` 个端点，补齐了微信公众号、微信视频号、全网热点榜、汽车/电商与 AI 搜索能力。
- 与 [wechat-article-reader](wechat-article-reader.md) 相比：`wechat-article-reader` 零账号成本直接抓取微信公众号单篇链接正文；`tikhub_api_skill` 依托付费 OpenAPI 覆盖国内外十余个主流短视频与社交平台，侧重检索、评论与趋势接口调用。
- 与 [simple_claude_deep_research_agent](simple-claude-deep-research-agent.md)（第 37 条）的协同：第 37 条提供通用网页检索与多线程报告编排，本条提供社媒垂域取数接口，两者组合即为话题 `1440729` 的“社媒 + 深度调研”方案。

## 工作流程

1. **配置环境变量凭证**：在系统环境变量写入 `TIKHUB_API_TOKEN`，避免把密钥写进没有 `.gitignore` 的仓库目录。
2. **检索并核对端点**：运行 `api_searcher.py` 用中英文关键词搜端点，随后用 `detail:` 查看确切路径、query/body 格式与字段名。
3. **发起调试与取数请求**：用 `api_client.py` 调取数据（先 `--summary` 看结构，大响应直接 `--output` 落盘，大陆网络加 `--china`）。
4. **字段对齐与上层汇总**：针对不同平台差异（如 Reddit `commentForest`、YouTube 相对时间、TikTok `search_item_list`）整理字段后再做分析。

## 当前限制

- 除极少数免鉴权接口外，所有数据调用均按次消耗 TikHub 付费额度；`V5.3.1` 规范中有极少数端点本身处于不可用状态（清单见 `SKILL.md`）。
- 仓库既没有独立 `LICENSE` 文件也没有 `.gitignore`，README 明确标注“仅供学习和参考使用”，商用前请核实许可和目标平台数据合规要求。
- 接口限流约为每个端点 10 QPS，且各平台参数与返回结构差异较大，调用前须先核对 `detail:` 输出。

## 链接

- 项目仓库：<https://github.com/liangdabiao/tikhub_api_skill>
- 技能定义：<https://github.com/liangdabiao/tikhub_api_skill/blob/main/SKILL.md>
- 收录来源：<https://linux.do/t/topic/1440729>
- 关联收录来源：<https://linux.do/t/topic/3180628>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `1440729`、`3180628` 与 GitHub 原仓库 `README.md`、`SKILL.md` 提炼而成，不保存帖子原文存档。
