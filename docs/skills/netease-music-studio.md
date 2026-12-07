# netease-music-studio

## 快速判断

`netease-music-studio` 是 `hiSlowMo` 基于 `Vael-KY/netease-music-mcp` 二次开发的非官方网易云音乐 MCP 服务端（`MIT` 许可，内置 OAuth 2.1/PKCE 层参考 `Rainlxyl/netease-music-mcp-safe`）。它通过单一 `/mcp` 端点（同时兼容旧版 `/sse`）向 ChatGPT、Codex、Claude、Cherry Studio 等客户端暴露 **83 个核心工具**（另有「一起听」和「歌曲速写」可选扩展），覆盖歌单深度治理、面向大模型的结构化推荐证据引擎、歌词搜索、听歌报告、定时任务以及 Mac 官方 App / `mpv` / iPhone 卡片多端播放。

## 适合场景

- **交给模型精细打理网易云歌单**：不只是创建和加歌，还能批量重排曲序、去重、跨歌单搬运、按条件排序与合并，并在删除歌单前先预览核对。
- **可控可解释的个性化推歌**：让模型结合你的红心、私人雷达、历史曝光与正负反馈台账做推荐，并指定曲风、节奏范围和近期曝光回避规则，防止推荐黑盒瞎猜。
- **跨设备听歌与歌词/听歌报告查询**：直接在 Mac 官方客户端或服务主机 `mpv` 上放歌、查逐字/主题歌词，或生成月度与年度听歌时段分析。
- **周期自动发现与追更歌单**：开启 SQLite 任务调度后，按日/周/月自动发掘未听过的新歌并追加到私密歌单，同时自动过滤已有曲目。

## 前置要求

- **Python 与运行形态**：需要 Python 3.10+ 及一个已登录的网易云账号。仓库不含标准 `SKILL.md` 技能文件，而是以自托管 Python MCP Server 形态部署（不经 `skills-manager` 安装）。
- **Cookie 与认证凭据**：完整写入操作需同时具备 `MUSIC_U` 与 `__csrf`（仅填 `MUSIC_U` 容易在新建或修改歌单时遇到 `403`）。可运行内置 `--qr-login` 终端扫码自动写入 `.env`。
- **端侧可选依赖**：主机直出播放需安装 `mpv`；控制本机或配对 Mac 需 macOS 桌面会话与对应开关；接入 ChatGPT 网页版 Connector 需将服务置于公网 HTTPS 反向代理之后并配置 OAuth 参数；可选扩展「歌曲速写」需 `numpy` + `miniaudio`，「一起听」需 Node.js 依赖。

## 输入与输出

输入：

- 用户的听歌、整理歌单、找歌词或统计需求，以及歌曲/歌手/歌单名称或 ID
- 服务配置文件 `.env`（网易云 Cookie、MCP 鉴权密钥或 OAuth 公网配置、播放端开关）

输出：

- 歌单增删改排序结果、去重合并结果、歌词文本与听歌周期报告
- 包含候选检索溯源、听歌状态、音乐特征与曝光历史的 `candidate_evidence` / `decision_context` 结构化推荐数据，以及 11 项离线评估指标
- Mac 官方 App / 主机 `mpv` 实际播放状态、签名音频流 `/stream/<id>` 与带官方封面的 iPhone 打开卡片或链接

## 核心特色

- **83 个核心工具覆盖全链路**：横跨播放（16 项）、歌单治理（15 项）、推荐与决策证据（15 项）、歌手专辑（8 项）、歌词（5 项）、听歌数据（6 项）、社交与私信（12 项）、自动化调度（6 项），外加可选「一起听」与「歌曲速写」模块。
- **面向大模型的结构化推荐基础设施（`v5.0.0` / `adaptive-mmr-bandit-v4.0`）**：每次 `recommend_music` 都会输出统一歌曲实体、各召回通道来源、8 态 `listening_evidence`、带来源置信度的音乐特征与 MMR 重排轨迹，配合 7 个只读下钻工具和 6 阶段曝光反馈台账（区分显式反馈与隐式播放，不从歌单移除或未播曝光伪造负向偏好），并内置 11 项离线对照评估指标。
- **开箱扫码登录与内置 OAuth 2.1/PKCE**：提供纯 Python 终端二维码扫码（`--qr-login`）、网页端密码保护 `/login` 热更新 Cookie、自动续期开关，以及无需外部网关即可服务 ChatGPT 网页版的完整 OAuth 2.1 授权服务器（含动态注册、PKCE、HMAC 无状态令牌轮换、`netease.read`/`netease.write` 权限隔离与 `/authorize` IP 限流）。
- **智能多端播放回退与云端配对 Mac 桥接**：未指定 `target` 时优先调用本机或配对 Mac 的官方网易云 App（无需辅助功能授权），当客户端不可用或需要指定音质/多首入队时自动回退到主机 `mpv`；云端 Linux 服务器还可通过 SSH 回环隧道把播放指令安全透传给配对 Mac。
- **本地 SQLite 定时任务与只读安全开关**：启用 `MCP_AUTOMATION_ENABLED=true` 后可持久化日/周/月发现与报告任务，合并停机期间的过期触发；设置 `MCP_READ_ONLY=true` 可彻底隐藏并拦截所有写操作及主机播放调度。

## 和相近技能的差异

- 与 [wps-mcp](wps-mcp.md) 相比：两者都是 Python 编写、不带 `SKILL.md` 的功能型 MCP Server；`wps-mcp` 专注于接管本地 WPS Office 桌面端编辑文字/表格/演示，本条目专注于接入个人网易云账号与多端音乐播放。
- 与 [dbx](dbx.md) 相比：`dbx` 是面向 100+ 数据库与消息队列的桌面客户端及内置 MCP/CLI/Skill 生态；`netease-music-studio` 是面向日常娱乐与个性化听歌推荐的自托管垂直 MCP 服务端。

## 工作流程

1. **初始化配置**：克隆仓库并复制 `.env.example` 为 `.env`，生成随机 `MCP_AUTH_TOKEN`（如仅限本机访问可将 `MCP_HOST` 设为 `127.0.0.1`）。
2. **扫码拿完整 Cookie**：执行 `python3 server/mcp-server/server.py --qr-login`，用手机网易云 App 扫码确认，脚本会自动将完整 `MUSIC_U` 与 `__csrf` 以 `0600` 权限写入 `.env`。
3. **启动并验活**：按需配置 `MCP_PLAYER_MAC_ENABLED`、`MCP_PLAYER_ENABLED`、`MCP_AUTOMATION_ENABLED` 后运行 `python3 server/mcp-server/server.py`，调用 `/health` 确认服务就绪；若需公网接入 ChatGPT，配合反向代理配置 `MCP_PUBLIC_URL` 与 `MCP_OAUTH_PASSWORD`。
4. **接入 MCP 客户端**：在 Cherry Studio、Claude、Codex 等支持 Streamable HTTP 的客户端添加 `http://127.0.0.1:3456/mcp` 及 `Authorization: Bearer ...`（老客户端可用 `/sse`）。
5. **在对话中调遣工具**：直接通过自然语言让模型执行歌单整理、生成依据历史听歌偏好的推荐列表、点播歌曲或设定每周发现歌单的定时任务。

## 当前限制

- 属于非官方网页端接口封装，官方接口改动可能导致部分能力失效；VIP 曲目与版权受限歌曲在未开通权限账号下仅返回试听片段（`free_trial: true`）或明确错误。
- 不包含标准 `SKILL.md`，无法用 `skills-manager` 直接安装为 Agent Skill，须自行运行服务端并管理 Cookie 安全。
- `.env` 与签名密钥属于高敏凭据，绝不可提交进仓库或通过不可信通道转发临时 `/stream` 播放链接。
- Mac 官方 App 链路当前不支持回读音量/循环状态、修改 App 现有队列或预载为暂停状态；iPhone 端仅展示官方封面卡片或链接，不会绕过系统安全确认自动开播。
- 扩展模块「一起听」需要额外安装 Node.js 依赖，「歌曲速写」需要 `numpy` 与 `miniaudio`。

## 链接

- 项目仓库：<https://github.com/hiSlowMo/netease-music-studio>
- 第三方归属说明：<https://github.com/hiSlowMo/netease-music-studio/blob/main/NOTICE.md>
- 安全说明：<https://github.com/hiSlowMo/netease-music-studio/blob/main/SECURITY.md>
- 收录来源：<https://linux.do/t/topic/3311434/47>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 47 楼推荐与 GitHub 原仓库 `hiSlowMo/netease-music-studio` 的 `README.md`、`NOTICE.md`、`.env.example` 及 `LICENSE` 提炼而成，不保存帖子原文存档。
