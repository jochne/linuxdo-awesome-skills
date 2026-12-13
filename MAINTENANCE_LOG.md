# 技能收录维护日志

本文件记录 `linuxdo-awesome-skills` 逐条技能的收录工作日志（来源与核验依据、核心定位与相近技能差异、授权/商业限制、来源访问限制及本机安装记录）。项目级核心契约与标准操作流程见 [CLAUDE.md](CLAUDE.md)；新增或修订条目记录统一追加在本文件，不再写入 `CLAUDE.md`。

## 条目维护记录（第 1–59 条）

### 1. `image-to-code-skill`
- 来源：Linux.do 话题 `2314994` 和 GitHub 项目 `yuzhworkhard-wq/image-to-code`，内容基于原项目 README、`SKILL.md` 和用户提供的帖子原文综合提炼，但不保留原文存档。
- 展示口径：原项目 README 和 `SKILL.md` 明确说明 `image-to-code-skill` 以 Codex skill 形式发布，但本索引读者视图按通用技能能力介绍，不展示平台字段。

### 2. `guizang-ppt-skill`
- 来源：Linux.do 话题 `2275626` 和 GitHub 项目 `op7418/guizang-ppt-skill`，内容基于 Linux.do 话题 JSON、原项目 README 与 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“单文件 HTML 横向翻页演示稿、电子杂志风、瑞士国际主义风、配图、截图风格化、多平台封面、版式自检”，不要写成普通 PPTX 模板。

### 3. `awesome-ppt-skills`
- 来源：Linux.do 话题 `2090997` 和 GitHub 项目 `stevenjinlong/awesome-ppt-skills`，内容基于 Linux.do 话题 JSON、原项目中文 README、`awesome-ppt`/`awesome-ppt-std`/`awesome-ppt-editable` 的 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“图片优先 PPTX、整页成图、标准版稳定输出、可编辑版实验性 ppt-master 重建”，并明确可编辑重建不是无损位图转矢量。

### 4. `ppt-master`
- 来源：Linux.do 话题 `1432693` 和 GitHub 项目 `hugohe3/ppt-master`，内容基于原项目 README、`README_CN`、`skills/ppt-master/SKILL.md` 和用户提供的来源链接综合提炼，不保存帖子原文。
- 来源限制：用户提示 `ppt-master` 的 Linux.do 来源地址可能无法访问；展示层保留来源链接，详情页和结构化数据记录为可能需要登录或权限。
- 定位要点：对外介绍重点放在“多格式文档输入、SVG 中间层、原生可编辑 PPTX、模板/品牌复用、实时预览、备注与动画导出”。它和 `awesome-ppt-skills` 的定位不同：`awesome-ppt-skills` 偏整页图片版 PPTX，`ppt-master` 偏原生可编辑 PPTX 工作流。

### 5. `gpt-image2-ppt-skills`
- 来源：Linux.do 话题 `2053515` 和 GitHub 项目 `JuneYaooo/gpt-image2-ppt-skills`，内容基于 Linux.do 话题、原项目 README、`SKILL.md`、实现逻辑和编辑能力说明综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“gpt-image-2 整页视觉稿、图片型 PPTX、PPTX 模板克隆、自然语言指哪改哪、真实素材保真后贴、Markdown 编排和版本追踪”。它和 `awesome-ppt-skills` 都是图片优先路线，但本条更突出模板克隆、真实素材后贴和修改工作流；它和 `ppt-master` 的区别是后者偏原生可编辑 PPTX。

### 6. `banana-slides`
- 来源：Linux.do 话题 `1285413` 和 GitHub 项目 `Anionex/banana-slides`，内容基于用户提供的来源链接、原项目 README、`skills/banana-cli/SKILL.md` 和项目文档综合提炼，不保存帖子原文。
- 来源限制：Linux.do 话题 `1285413` 的 JSON 入口整理时不可公开访问；展示层保留来源链接，详情页和结构化数据记录为可能需要登录或权限。
- 定位要点：对外介绍重点放在“nano banana pro、Vibe PPT、一站式 Web 应用、素材工具箱、框选编辑、CLI、批量生成、PPTX/PDF/图片/讲解视频导出”。它和 `gpt-image2-ppt-skills` 都是图片生成驱动的 PPT 路线，但本条更像可部署产品；它和 `ppt-master` 的区别是后者偏原生可编辑 PPTX 工作流。

### 7. `thesis-defense-pptx-skill`
- 来源：Linux.do 话题 `2091089` 和 GitHub 项目 `zouchenzhen/thesis-defense-pptx-skill`，内容基于 Linux.do 话题、原项目 `README.zh-CN`、`README.en`、`skills/thesis-defense-pptx/SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“论文答辩专用、严格复用用户已有学校/学院/实验室 PPTX 模板、原生可编辑 PPTX、PowerPoint COM 复制模板页、逐页 PNG 导出、总览图检查、文字溢出检查和旧模板词扫描”。它和 `ppt-master` 都是原生可编辑 PPTX，但本条更窄且模板保真优先；它和图片型 PPT 技能的区别是输出可编辑对象而非整页图片。

### 8. `GordenPPTSkill`
- 来源：Linux.do 话题 `2278294` 和 GitHub 项目 `GordenSun/GordenPPTSkill`，内容基于 Linux.do 话题、原项目 README、`SKILL.md`、模板索引和工作流文档综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“中文商务 PPTX 模板库、非破坏式文字替换、真实可编辑 PPTX、文本框容量/出框检测、同级标题字号一致、自动更新机制、用户自带模板模式”。它和 `thesis-defense-pptx-skill` 都重视模板保真，但本条更偏中文职场商务汇报和内置模板库；它和图片型 PPT 技能的区别是输出可编辑对象而非整页图片。
- 授权限制：`GordenPPTSkill` 的内置模板有非商业限制，详情页和结构化数据必须持续保留“仅个人学习研究，禁止商业使用或二次分发”的提醒。

### 9. `karpathy-llm-wiki`
- 来源：Linux.do 话题 `1945700` 的第 10 楼和 GitHub 项目 `Astro-Han/karpathy-llm-wiki`，内容基于 Linux.do 话题回复、原项目 README 与 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“Karpathy LLM 学习资料、raw/ 原始资料、wiki/ Markdown 知识库、sources.yml、coverage.yml、带引用问答和 lint 健康检查”。它不是 PPT/图片/前端生成技能，应单独归类为知识管理。

### 10. `graphify`
- 来源：Linux.do 话题 `1907342` 和 GitHub 项目 `safishamsi/graphify`，内容基于用户提供的来源链接、原项目 README 与 `graphify/skill.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“代码库/多模态资料转 Neo4j 知识图谱、GraphRAG、Gemini、图谱可视化、架构问答”。它和 `karpathy-llm-wiki` 都属于知识管理，但 `karpathy-llm-wiki` 是 Markdown wiki，`graphify` 是 Neo4j 图谱和 GraphRAG。

### 11. `wechat-article-reader`
- 来源：推荐来源于 Linux.do 话题 `1956732` 的第 34 楼，GitHub 项目为 `jeffchan813/wechat-article-reader`，内容基于用户提供的推荐链接、原项目 README 与 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“微信公众号文章读取、curl 模拟浏览器请求、Python 正则提取 js_content、摘要/全文/图片链接/原始 HTML 输出、轻量无浏览器依赖”。它和 `karpathy-llm-wiki` 都涉及内容整理，但本条只负责单篇或批量微信公众号文章提取；它和 `graphify` 的区别是后者面向 Neo4j 图谱和 GraphRAG。

### 12. `GenericAgent`
- 来源：Linux.do 话题 `1962519` 和 GitHub 项目 `lsdefine/GenericAgent`，内容基于 Linux.do 话题 JSON、GitHub 仓库元数据与原项目 README 综合提炼，不保存帖子原文。
- 定位要点：必须作为“元技能与方法论”展示：它不包含普通意义上的可安装 skill 本体，而是主张 Agent 在对话和任务执行过程中自我生成、沉淀和迭代技能。对外介绍重点放在“Self-evolving Agent、任务后反思沉淀 SOP/Skill、分层记忆、技能树、少量原子工具、低 token 开销、真实浏览器/本地系统控制”。

### 13. `deep-research`
- 来源：Linux.do 话题 `2312664` 和 GitHub 项目 `hoolulu/deep-research`，内容基于 Linux.do 话题、原项目 README 与 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“/research 主题生成深度调研报告、19 种语言、quick/standard/deep 三档深度、在线 SearXNG + Scrapling 抓取、本地 MD/TXT/PDF/DOCX 资料、并行章节撰写、引用转换和质量检查”。它和 `graphify` 都处理资料，但本条产物是 Markdown 调研报告而不是 Neo4j 图谱；它和 `karpathy-llm-wiki` 的区别是偏主题报告生成，不是长期 wiki 维护。

### 14. `agents-progressive-disclosure`
- 来源：Linux.do 话题 `2263095` 和 GitHub 项目 `Caph-dev/agents-progressive-disclosure`，内容基于 Linux.do 话题、原项目 README、`SKILL.md` 和 GitHub 元数据综合提炼，不保存帖子原文。
- 定位要点：必须作为“元技能与方法论 / Agent 指令治理”展示：它不生成业务代码或报告，而是把臃肿的 `AGENTS.md`、`CLAUDE.md`、`GEMINI.md` 等重构为精简入口文件和按需 docs/rules 路由。它和 `GenericAgent` 的区别是后者关注 Agent 自进化技能树，本条关注人为维护指令文件的上下文压缩、冲突扫描和规则保留验证。

### 15. `agent-cli-creator`
- 来源：Linux.do 话题 `2269051` 和 GitHub 项目 `better-world-ai/agent-cli-creator`，内容基于推荐来源、原项目 README、`README_EN` 与 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：必须作为“元技能与方法论 / Agent 工具链 / 网站 CLI 生成”展示：它通过 `kimi-webbridge` 复用真实 Chrome 登录态，先做站点考古，再为具体网站生成可复用 CLI，并可生成伴随 skill。它和 `agents-progressive-disclosure` 的区别是后者治理指令文件；和 `GenericAgent` 的区别是后者是完整自进化 Agent 框架；和 `wechat-article-reader` 的区别是后者是固定公众号读取工具，本条面向任意具体网站定制 CLI。

### 16–18. `OpenCLI`、`CLI-Anything`、`bb-browser`
- 来源：均来源于 Linux.do 话题 `2269051` 的同一组推荐。三者都应作为“元技能与方法论 / Agent 工具链 / CLI 化生态”展示，不要混入普通内容读取类。
- `OpenCLI`：对外介绍重点放在“网站/真实浏览器会话/Electron 应用/本地工具统一 CLI 枢纽、Browser Bridge、100+ 站点 adapter、opencli-browser、opencli-adapter-author、verify/trace/站点记忆”。它和 `agent-cli-creator` 的区别是：后者是生成某网站 CLI 的流程，OpenCLI 已提供完整运行时和官方 skills。
- `CLI-Anything`：对外介绍重点放在“专业软件 Agent Native、CLI-Hub 市场、matrix 工作流、按 capability/preflight 最小化安装、cli-anything-* 独立包、JSON 输出”。它和 `OpenCLI` 的区别是：OpenCLI 偏网站/浏览器/桌面应用，CLI-Anything 偏专业软件和工作流矩阵。
- `bb-browser`：对外介绍重点放在“你的浏览器就是 API、真实 Chrome 登录态、CLI + MCP、snapshot/click/fill/eval/fetch/network、bb-sites adapter”。它和 `OpenCLI` 都是真实浏览器路线，但 `bb-browser` 更偏轻量执行层，OpenCLI 更偏完整 CLI 枢纽与 adapter 生态。

### 19. `variant-clone-factory`
- 来源：Linux.do 话题 `2642041` 和 GitHub 项目 `lulistart/variant-clone-factory`，内容基于 Linux.do 话题、原项目 README、`DEPLOY.md`、`package.json` 与 GitHub 元数据综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“Variant 共享链接、Capture/Classify/Codegen/Package ZIP/Visual QA、React 工程、Docker/Playwright、像素差异验收”。它和 `image-to-code-skill` 的区别是前者抓取 Variant 页面并生成 React 工程，后者以 UI 图片或设计稿为输入进行还原；当前只支持 React，未适配 Vue。
- 限制与边界：原项目是 Web 应用和 CLI，不提供可直接安装到 Codex 的 `SKILL.md`；展示和备注中需明确这一点。原仓库未声明许可证，读者视图需保留“仅处理有权使用的模板”的边界提示。

### 20–22. `gc-minimal-zine-poster-v0-3`、`photo-abstract-editorial`、`gathered-scenes-zine-skill`
- 来源：来自 Linux.do 话题 `2735151`。同一帖子推荐了三个独立 GitHub 仓库，必须拆为三条收录，而不是合并成一个论坛帖条目。
- `gc-minimal-zine-poster-v0-3`：对外介绍重点放在“高留白、一个清楚视觉事件、纸张/印刷质感、单一高纯度色彩、主题/文章/照片/参考图五种入口、照片保真分级、参考图系统化分析、质量门”。它与后两项的差异是：不要求照片输入，也承担可复用风格系统与 Prompt 编排；项目采用 MIT 许可证。
- `photo-abstract-editorial`：对外介绍重点放在“原照片不改动、下方抽象记忆面板只由照片事实推导、平整象牙色底、诗意英文短标题、不是滤镜/重画/风格迁移”。它与 `gathered-scenes-zine-skill` 的差异是：不使用撕纸、纸纹或自由插画，且始终保留完整照片；许可证禁止未经授权的商业使用与商业分发。
- `gathered-scenes-zine-skill`：对外介绍两条来源帖推荐路线：实景拼贴 `scenes-gathered-zine-v1-3` 保留真实摄影并加入抽象插画场、色彩结构和撕纸边界；影像蒸馏 `scene-distillation-zine-v1-3` 不保留原照片，只从场景语义、情绪张力和视觉隐喻重新创作。仓库另有其他技能目录，本条不因此扩大收录范围。许可证仅限个人非商业使用，企业、客户、SaaS/API、付费服务和商业分发均需作者书面许可。
- 前置与安装记录：以上三项均依赖图片生成能力；`photo-abstract-editorial` 和 `gathered-scenes-zine-skill` 还要求上传照片。历史安装记录（2026-08）：`gc-minimal-zine-poster-v0-3`、`photo-abstract-editorial`、`scenes-gathered-zine-v1-3`、`scene-distillation-zine-v1-3` 已安装到本机并链接至 Codex 入口（当时 canonical source 位于 `/Users/xlzhao/.cc-switch/skills/`，后续已迁移由 `~/.skills-manager/skills/` 统一管理）。

### 23. `video-skills-toolkit`
- 来源：Linux.do 话题 `2652859` 和 GitHub 项目 `liangdabiao/video-skills-toolkit`，内容基于 Linux.do 话题、原项目 README 与技能结构综合提炼，不保存帖子原文。
- 定位要点：必须作为“视频生产工具包 / Remotion 视频技能集”展示：它不是单一可安装 skill，而是一组基于 Remotion 的 agent skills 模板集合，含口播、公众号文章转视频、数学证明几何动画、纸片风分层动画、手绘故事、音频转字幕。它和 `banana-slides` 等图片 / AI 生成路线不同，核心心法是“字幕驱动”——字幕文件是整条视频唯一基准，画面、动画、音效全部对齐到它。仓库采用 MIT License（Copyright 2026 Bozhou），配音依赖外部 TTS / API（MiniMax 或免费 EdgeTTS），仓库不含密钥。

### 24. `seedance-storyboard-generator-realman`
- 来源：Linux.do 话题 `3186529` 和 GitHub 项目 `liangdabiao/seedance-storyboard-generator-realman`，内容基于 Linux.do 话题、原项目 README 与 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“真人实拍质感、35mm 胶片电影感、文-资-视-剪四步流程、真人感六根支柱、简约小说化分镜提示词、同期声口型同步、先出资产图锁形象、即梦 CLI 免费报价”。它与 `video-skills-toolkit` 的差异是后者偏 Remotion 字幕驱动代码长视频，本条面向 Seedance AI 短剧分镜与实拍视频生成；原仓库未声明开源许可证，需保留授权提醒，且禁止使用真实演员人脸。
- 本机安装：已于 2026-11-26 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 25. `smy-seedance-storyboard`
- 来源：Linux.do 话题 `2807171` 和 GitHub 项目 `liangdabiao/smy-seedance-storyboard`，内容基于 Linux.do 话题、原项目 README 与 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“基于 Seedance2-Storyboard-Generator 二开、上美影（上海美术电影制片厂）复古手绘纯 2D 平涂动画、固定风格咒语 + 咆哮体平涂硬约束 + 全剧统一矿物颜料色盘、说书人旁白体制、图/视频双端配方分离、极致简单不做重自动化”。它与 `seedance-storyboard-generator-realman` 的区别是本条专攻纯 2D 国风手绘动画且只输出可复制文档、分镜仅含音效不含音乐字幕；原仓库未声明开源许可证，需保留授权提醒。
- 本机安装：已于 2026-11-26 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 26. `ref-to-pptx`
- 来源：Linux.do 话题 `3261236` 和 GitHub 项目 `forguse/ref-to-pptx-skill`（`SKILL.md` 调用名 `ref-to-pptx`），内容基于 Linux.do 话题、原项目 README、`SKILL.md` 与 `LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“上传 PPT 模板/PDF/截图/照片拆解视觉风格、逐页细致大纲、单页试排（Pilot Page）防偷懒自评分与独立复核门禁、科研汇报（严守上传内容且默认不生图）与艺术海报（视觉优先、可选独立艺术字层）双轨策略、先 SVG/HTML 预览核验再通过集成的官方 PPT Master 6.9.0+ 导出原生可编辑 PPTX”。它与 `ppt-master` 的差异是在其导出能力上增加了视觉参考拆解和强分阶段质量门；与 `thesis-defense-pptx-skill`/`GordenPPTSkill` 的差异是无需局限于原 `.pptx` 母版即可凭截图或 PDF 继承风格并重排；脚本与文档采用 MIT License（Copyright (c) 2026 forguse），读者视图需保留模板许可与版权边界提示。
- 本机安装：已于 2026-12-01 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 27. `qu-ai-wei`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 2 楼（`Oct0pu5` 推荐），GitHub 项目为 `LifelongLazyLearner/qu-ai-wei`，内容基于推荐回复与原项目 `README.md`、`SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：对外介绍重点放在“简体中文去 AI 味改写与长文结构重组、先建全文信息账本与论证图锁定事实/数字/引用、按八大模式族诊断套话与翻译腔、五级仲裁保护真实声口与正式程度（不强行口语化）、普通模式（门检+终稿+打磨报告+风险提示）与内嵌模式（仅终稿）双输出契约、敏感凭证拦截与提示注入隔离”。该项目采用 MIT License，当前处于 v0.9.1 开发阶段，且明确不适用于繁體中文、翻译、从零起稿、单纯校对或规避 AI 检测政策。
- 本机安装：已于 2026-12-07 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 28. `wps-mcp`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 3 楼（`kihere` 推荐，用于直接操作 WPS 写实验报告防止改乱格式），GitHub 项目为 `ELDment/wps-mcp`（作者原帖 `https://linux.do/t/topic/3064793`），内容基于推荐回复与原项目 `README.md` 综合提炼，不保存帖子原文。
- 定位要点：跨平台 WPS Office MCP 服务端（PyPI 包 `wps-mcp`，45 个工具组、252 项操作），覆盖 WPS 文字、表格、演示与 PDF 导出预览；核心优势是通过原生进程接口在原文档上增量编辑以保留格式，区别于 `ppt-master`/`ref-to-pptx` 等文件生成路线及 `CLI-Anything` 通用 CLI 矩阵。
- 形态与本机安装：项目为 Python MCP Server（通过 `uvx wps-mcp@latest` 运行，Linux 须指定 CPython 3.11），仓库不含标准 `SKILL.md`，按约定跳过 `skills-manager-cli` 本机安装。
- 本机接入：已于 2026-12-07 通过 `magpie library mcp add` 纳入 Magpie 统一管理（`command=/Users/xlzhao/.local/bin/uvx`、`args=["wps-mcp@latest"]`、`startupTimeout=60`；启用 agent：`agy`、`antigravity`、`claude`、`codex`、`workbuddy`、`zcode`，经 Magpie MCP Hub 单实例共享）。
- 许可与平台限制：采用 `AGPL-3.0-only` 强传染性许可；Windows COM 接口最完整，Linux 不支持接管已有桌面窗口，macOS 与 Linux 部分高阶演示与图表修改能力受限，且同一 WPS 实例应避免同时连接多个 MCP 服务。

### 29. `glm-image-skills`
- 来源：Linux.do 话题 `3308185` 和 GitHub 项目 `liangdabiao/glm-image-skills`，内容基于 Linux.do 话题、原项目 README 与三个子 skill（`photo-visual-id`、`image-style-distill`、`style-video-episode`）的 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：模型看图判断、确定性 Python 脚本画 4K 分析板/风格蒸馏板与 QC 质检闭环；`photo-visual-id` 产出 3840×2160 视觉身份证（含真实采样六色 HEX 与反推提示词），`image-style-distill` 基于「百图斩」方法学产出 4800×3200 风格蒸馏板与风格档案，`style-video-episode` 基于已蒸馏画风完成关键帧锁定与 MiniMax-H3 `@ImageN` 全参考快切短视频。区别于 `gc-minimal-zine-poster-v0-3` 等纸刊海报生成和 `seedance-*` 固定风格短剧生成。
- 许可与边界：README 声明代码部分为 MIT，但仓库根无独立 `LICENSE` 文件，示例素材含第三方演示图（百图斩素材与 CC0 照片）。
- 本机安装：仓内 3 个标准子 skill（`photo-visual-id`、`image-style-distill`、`style-video-episode`）于 2026-12-07 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 30. `amazon-sorftime-research-MCP-skill`
- 来源：Linux.do 话题 `3262916`（及首发 `amazon-analyse` 话题 `1680271`、`product-research` 话题 `1784531`）和 GitHub 项目 `liangdabiao/amazon-sorftime-research-MCP-skill`，内容基于 Linux.do 话题、原项目 `README.md` 与 `SKILLS/skills/1688-xuanpin-sourcing/SKILL.md` 综合提炼，不保存帖子原文，亦不保留原仓库 `.mcp.json` 中的示例密钥。
- 定位要点：亚马逊跨境电商调研与 1688 寻源技能集，整合卖家精灵 MCP v2、Sorftime、Sif、西柚洞察 MCP 与 `1688-xuanpin-sourcing` 编排流水线（查词→四维看词→本地利润测算→1688 找货找厂→批量询盘→设计简报）。区别于面向公开网页/本地资料的通用调研 `deep-research` 与聚焦卖家经营细分的第 32 条 `amazon-skills`；其中 `SKILLS/skills/sif-amazon-research/SKILL.md` 与第 31 条 `sif-amazon-research` 可视化平台配套。
- 许可与边界：README 声明 MIT License（仓库根无独立 `LICENSE` 文件）；强依赖第三方商业数据 MCP 密钥、`1688-xuanpin-sourcing` 依赖同级目录 3 个 1688 兄弟技能及 1688 AK；报告测算含假设项且询盘/下单付款须人工拍板。
- 本机安装：`1688-xuanpin-sourcing` 与 `sif-amazon-research` 两个标准子技能已于 2026-12-07 通过 `skills-manager-cli` 导入中央库；其中 `1688-xuanpin-sourcing` 维持五端投放，`sif-amazon-research` 按用户指令仅保留在中央库不投放五端（默认关闭，登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 31. `sif-amazon-research`
- 来源：Linux.do 话题 `2386412`（作者 `liangdabiao` 为 `amazon-sorftime-research-MCP-skill` 增加 Sif 流量/市场/广告三大域更新时同步开源的配套可视化工程）与 GitHub 项目 `liangdabiao/sif-amazon-research`，内容基于话题信息、原项目 `README.md`、`package.json` 及伴随子技能 `sif-amazon-research/SKILL.md` 综合提炼，不保存帖子原文，亦不读取、不转存原仓库 `config.json` 中的任何密钥。
- 定位要点：面向亚马逊卖家的 Sif MCP 可视化分析与 API 平台，封装 Operations / Keywords / Ads / Scenarios 四模块 30+ 底层工具，提供 Chart.js 9 视图 Web UI 仪表盘、10+ 组 RESTful API、JavaScript SDK、8 个 CLI 示例以及本地 `reports/` 报告归档中心，覆盖 13 个亚马逊站点。
- 形态与本机安装：`liangdabiao/sif-amazon-research` 本身是 Express + Chart.js 应用，不含独立 `SKILL.md`；标准 Agent Skill 本体位于第 30 条 `liangdabiao/amazon-sorftime-research-MCP-skill` 的 `SKILLS/skills/sif-amazon-research/SKILL.md`，已导入 `~/.skills-manager/skills/sif-amazon-research`，并按用户指令经 `skills-manager-cli skills undeploy` 取消五端投放（默认关闭，仅在中央库留存备用）。
- 许可与边界：`README.md` 与 `package.json` 声明 MIT License，但仓库根目录无独立 `LICENSE` 文件；依赖 Sif MCP 商业额度与有效 `secretKey`，作者提供的在线测试站点积分有限且会耗尽停用，本地部署需替换为个人密钥。

### 32. `amazon-skills`
- 来源：推荐来源于 Linux.do 话题 `1784531`（该帖主项目 `liangdabiao/amazon-sorftime-research-MCP-skill` 已作为第 30 条收录，并在帖内启发来源中明确推荐 `zach22-1999/amazon-skills`），GitHub 项目为 `zach22-1999/amazon-skills`，内容基于话题推荐、原项目 `README.md` 与 7 个子技能 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：亚马逊卖家 `zach22-1999` 开源的 7 件套公开自包含 Agent Skills（`zach-product-research`、`zach-feature-demand-validator`、`zach-listing-health-checker`、`zach-search-term-analyzer`、`zach-search-term-report-analyzer`、`zach-sif-cvr-threshold-analyzer`、`zach-seller-skill-creator`），采用“确定性脚本计算 + AI 语义判断”分层设计，覆盖选品交叉分析、微创新三维验证、Listing 消费者视角巡检、ABA/广告搜索词分析、CVR 阈值回测与“6 问硬门禁”Skill 创建器。
- 许可与边界：根目录配有独立 MIT `LICENSE` 文件；公开版已剥离领星 MCP、固定出口网关和私有品牌数据，不同子技能各自依赖 Sorftime MCP、导出的 ABA/Ads 报表、领星 ASIN 360 + 自有 Sif 数据或亚马逊访问网络。
- 本机安装：按用户明确要求（“不安装本机”），未通过 `skills-manager-cli` 导入或投放本机。

### 33. `market-insight-claude-skill`
- 来源：Linux.do 话题 `1535852` 和 GitHub 项目 `liangdabiao/market-insight-claude-skill`，内容基于 Linux.do 话题、原项目 `README.md` 与 `.claude/skills/insight/SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：基于四段式框架（4 类用户画像 + 复购/粘性筛选 → 痛点/痒点/爽点具象文案洞察 → P0/P1/P2 产品机会 → 可选《小而美》6 步 90 天创业行动手册）的用户需求洞察与创业定位技能（命令 `/insight`），零外部 API 依赖。区别于联网抓取报告技能 `deep-research` 与亚马逊数据技能 `amazon-sorftime-research-MCP-skill` / `amazon-skills`。
- 许可与边界：README 声明为可自由使用和修改的用户技能，但根目录无独立 `LICENSE` 文件；输出属于可验证假设而非市场定论，阶段四不适合融资扩张型或重资产行业。
- 本机安装：仓内标准技能 `insight` 已于 2026-12-07 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 34. `Bright-Data-MCP-Claude-Skill-deep-research`
- 来源：Linux.do 话题 `1508653` 和 GitHub 项目 `liangdabiao/Bright-Data-MCP-Claude-Skill-deep-research`，内容基于 Linux.do 话题、原项目 `README.md` 与 `.claude/skills/{research-brightdata,ducksearch}/SKILL.md` 综合提炼，不保存帖子原文，亦不读取、不转存原仓库 `.mcp.json` 中的任何密钥配置。
- 定位要点：面向强反爬电商与动态网页的深度调研技能仓库，包含 `research-brightdata`（对接 Bright Data MCP）与 `ducksearch`（DuckDuckGo CLI），体现“官方专业爬虫归 MCP、分析方法论归 Skill”的分工。区别于通用网页/本地资料调研 `deep-research` 与依赖现有电商商业库的 `amazon-sorftime-research-MCP-skill`。
- 许可与边界：仓库根无独立 `LICENSE` 文件且 README 未声明协议，强依赖付费 Bright Data API 密钥与额度，须严格遵守 `robots.txt` 与服务条款。
- 本机安装：暂未安装本机，待用户确认该批子技能的选择及投放范围。

### 35. `tikhub_api_skill`
- 来源：Linux.do 话题 `1440729`（帖内将该技能与第 37 条 `simple_claude_deep_research_agent` 组合为“社媒调研智能体”）、话题 `3180628`（与第 57 条 `redfox_api_skill` 组合为全渠道社媒取数方案）和 GitHub 项目 `liangdabiao/tikhub_api_skill`，内容基于 Linux.do 话题、原项目 `README.md` 与根目录 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：根目录即技能本体的多平台社媒取数 Skill（技能名 `tikhub-api-helper`），内置 OpenAPI V5.3.1 规范（1067 端点、51 分类）并支持离线检索与按需读取参数，覆盖抖音、TikTok、小红书、B 站、微博、知乎、YouTube、X、Reddit 等平台；默认关闭自动重试以防按次计费接口重复扣费。区别于零账号费用抓公众号单篇正文的 `wechat-article-reader`，并与补齐公众号、微信视频号与全网热点榜的 `redfox_api_skill`（第 57 条）互补。
- 许可与边界：无独立 `LICENSE` 文件与 `.gitignore`，README 声明“仅供学习和参考使用”，须通过环境变量 `TIKHUB_API_TOKEN` 注入凭证。
- 本机安装：`tikhub-api-helper` 已于 2026-12-09 通过 `skills-manager-cli` 导入（`git` 源）并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 36. `exa-research-mcp-skill`
- 来源：Linux.do 话题 `1557798` 和 GitHub 项目 `liangdabiao/exa-research-mcp-skill`，内容基于 Linux.do 话题、原项目 `README.md` 与 `skills/` 下 4 个可移植 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：面向 B2B、外贸、制造业与海外新能源市场的 Exa MCP 调研技能套件，包含 `company-research`、`foreign-trade-research`、`renewable-market-research`（带 `search_orchestration.py` 与证据置信度台账）与 `effective-harnesses`（`feature_list.json` 长任务断点骨架），强制通过子代理隔离 Exa 检索上下文，并与第 34 条（电商）、第 35 条（社媒）互补形成“电商—社媒—产业”数据源拼图。
- 许可与边界：无独立 `LICENSE` 文件，README 声明仅用于合法授权研究与教育实践；前 3 个检索技能强依赖 Exa MCP 服务与额度，且各子技能声明的 Exa 工具名需与本机 MCP 映射一致。
- 本机安装：暂未安装本机，待用户确认该批子技能的选择及投放范围。

### 37. `simple_claude_deep_research_agent`
- 来源：Linux.do 话题 `1375693`（并在话题 `1440729` 中与第 35 条组合示例）和 GitHub 项目 `liangdabiao/simple_claude_deep_research_agent`，内容基于 Linux.do 话题、原项目 `README.md` 与 `.claude/skills/{deep-research,research-subagent,citations}/SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：源自 Anthropic `claude-cookbooks` 研究提示词的三角色极简多智能体教学与起步模板（主导代理 + 并行子代理 20 次调用硬上限 + 独立引用代理），按直接/广度/深度三类问题调配 1–6 个子代理与 Playwright 兜底。区别于功能完备的生产向第 13 条 `hoolulu/deep-research`。
- 许可与边界：无独立 `LICENSE` 文件，README 标注为“用于教育目的的演示项目”，且仓内主技能名 `deep-research` 与本机已装第 13 条同名。
- 本机安装：暂未安装本机；因内置 `deep-research` 与本机已装第 13 条 `hoolulu/deep-research` 重名冲突，默认不建议覆盖安装，仅待用户如需另作教学对照时再按需决策。

### 38. `tvc-ad`
- 来源：Linux.do 话题 `3314397` 和 GitHub 项目 `liangdabiao/tvc-ad`，内容基于 Linux.do 话题、原项目 `README.md` 与 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：基于单张产品图制作 15 秒品牌 TVC 的广告摄制技能（先免费过 Brief / 3 条差异化创意路线 / 0–3 秒钩子与四段式镜头表，再以产品多视图锁外观、逐帧独立生成并送审，最后交给 MiniMax-H3 按 `@ImageN` 职责声明一条 R2V 合成 480p 小样并输出后期贴字清单）。区别于面向叙事短剧的 `seedance-*` 与偏风格蒸馏快切的 `glm-image-skills`。
- 许可与边界：代码部分采用 MIT License（根目录附 `LICENSE`）；强依赖 `apiz` CLI 付费生图/视频积分（一条 15s 480p 小样约 277 积分起），且只教方法与运行配方、由 Agent 现写 Python/`ffmpeg` 脚本。
- 本机安装：`tvc-ad` 已于 2026-12-07 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 39. `realistic-portrait-video`
- 来源：Linux.do 话题 `3292300` 和 GitHub 项目 `liangdabiao/realistic-portrait-video`，内容基于 Linux.do 话题、原项目 `README.md` 与 `SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：面向真人质感 AI 视频的中文提示词与执行管线技能，分流单图直出/爆款手术改写（不描述五官防换脸、帧级非等距眨眼、禁空词）与 `m2v` 多镜头故事短片（白底角色 + 无人场景分离、一次生成单条含多镜视频消除接缝、按 3–3.5 字/秒核定近/中景台词及先报价再执行铁律）。区别于多集短剧分镜 `seedance-storyboard-generator-realman`（第 24 条）与商品广告片 `tvc-ad`（第 38 条）。
- 许可与边界：README 声明 MIT 且仅用于学习与个人创作，仓库根目录无独立 `LICENSE` 文件；自动生图出片需接入即梦 CLI 与付费积分（480p 约 7 积分/秒），仅产提示词则无费用。
- 本机安装：`realistic-portrait-video` 已于 2026-12-07 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 40. `dbx`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 9 楼（`zifengb` 推荐 `dbx-mcp`），GitHub 项目为 `t8y2/dbx`，内容基于推荐回复与原项目 `README.zh-CN.md`、`skills/dbx/SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：基于 Rust + Tauri 的约 25 MB 跨平台轻量数据库管理工具，原生支持 100+ 数据库与消息队列中间件（Kafka/RocketMQ/Nacos/etcd 等），内置 MCP Server（`@dbx-app/mcp-server`）、`@dbx-app/cli` 与官方 Agent Skill（`skills/dbx/SKILL.md`），并支持签名校验与独立 sidecar 沙箱的插件生态（`t8y2/dbx-store`）及 Go/TS SDK。区别于办公文档接管工具 `wps-mcp` 与通用创作软件目录 `CLI-Anything`。
- 许可与边界：采用 `Apache-2.0` 开源协议（根目录附独立 `LICENSE`）；MCP 连接白名单与 `read_only`/`safe_write`/`high_risk_write` 三档策略由 DBX 客户端集中管控，CLI 默认强制只读且官方 Skill 需配合本地 `dbx` CLI 或后端运行。
- 本机安装：仓库内置官方子技能 `skills/dbx`（`t8y2/dbx/dbx`）已于 2026-12-07 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）；桌面端、`dbx` CLI 二进制及 Magpie MCP 服务端暂未安装配置。

### 41. `write-notes-like-deepseek`
- 来源：Linux.do 话题 `2874256` 和 GitHub 项目 `czm15053/write-notes-like-deepseek`（配套演示看板 `https://czm15053.github.io/write-notes-like-deepseek-demo/`），内容基于 Linux.do 话题、原项目 `README.md` 与 `skills/write-notes-like-deepseek/SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：提炼自 DeepSeek Harness 工程实践的仓库级工程决策笔记技能，在 `.agents/notes/{proposed,implemented,rejected,archived}` 同步记录非平凡改动的动机、权衡、被否决方案与验证方法，通过脚本检查与封存规则兜底，并自带可脱机浏览的 HTML 决策看板。区别于重构常驻规则文件的 `agents-progressive-disclosure` 与个人学习 Markdown Wiki `karpathy-llm-wiki`。
- 许可与边界：README 徽章与正文声明 MIT License，但仓库根目录无独立 `LICENSE` 文件；强制跳过纯机械/局部 CRUD 改动，校验脚本与看板生成依赖 Node.js 环境，宿主项目 `AGENTS.md`/`CLAUDE.md` 优先级高于本技能。
- 本机安装：`write-notes-like-deepseek` 已于 2026-12-07 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 42. `mobbin-skills`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 18 楼（`steiner_F.B` 推荐 `mobbin`，App 界面设计与网页交互 MCP），主仓库 `mobbin/skills`（配套纯配置仓 `mobbin/mobbin-mcp-server` 指引用户安装本仓库），内容基于推荐回复与官方两仓 `README.md`、`skills/{best-practices,search,redesign-screen,plain-writing}/SKILL.md` 综合提炼，不保存帖子原文。
- 定位要点：Mobbin 官方 MCP 与 UI/UX 设计技能套件，经托管 Streamable HTTP 端点 `https://api.mobbin.com/mcp` 检索 60 万+ 真实上线 App/Web 屏幕、多步流程与网站区块，并由 `best-practices`、`search`、`redesign-screen` 与 `plain-writing` 规范改版流程（在宿主自身设计体系内改良界面并输出前后对比图与真实屏幕证据）。区别于 1:1 像素还原 `image-to-code-skill` 与整站复刻 `variant-clone-factory`。
- 许可与边界：两仓库均采用 `MIT` 协议（附独立 `LICENSE` 文件）；强依赖付费 Mobbin Pro/Team/Enterprise 订阅与浏览器 OAuth 鉴权，`platform` 筛选仅支持 `ios` 与 `web`（Android 需采用 iOS 参考并注明）。
- 本机安装：暂未经 `skills-manager-cli` 全局安装，避免 `search`/`best-practices`/`plain-writing` 等泛化命名污染且需付费 Mobbin OAuth 账号；推荐使用原生插件市场（如 Antigravity Partner Plugin `antigravity-plugins-partners/plugin/mobbin`）或按需接入 Magpie。

### 43. `sharpen`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 32 楼（`cy9527` 推荐土豆姐的万能提示词 skill `sharpen`），canonical 仓库为 `cursor/plugins`（`pstack/skills/sharpen/SKILL.md`，作者 `@poteto` / Lauren Tan），内容基于推荐回复与 `pstack/skills/sharpen/SKILL.md`、`pstack/README.md`、`pstack/LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：`pstack` 插件内通用的任务深化元技能（`disable-model-invocation: true`，通过 `/sharpen` 显式调用），贯彻“Make a task deeper, not bigger”原则，先逼出专家隐含动作、一手原始材料、具体工具方法和外部客观验收标准，再将粗糙任务重写为“能实验验证的选择先做原型推荐、只留产品偏好给人拍板”的高质量执行提示词，零外部依赖。区别于治理规则文件结构的 `agents-progressive-disclosure` 与润色中文成稿的 `qu-ai-wei`。
- 许可与边界：`pstack` 目录采用 `MIT License`（附 `pstack/LICENSE`，Copyright 2026 Lauren Tan）；仅负责深化提示词而不含领域实现代码，且因鼓励读取一手源码并运行原型实验，不适合极简单琐事。
- 本机安装：`sharpen` 已于 2026-12-08 通过 `skills-manager-cli` 导入并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 44. `task-archive`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 33 楼（作者 `ichenpipi` 自荐），GitHub 仓库为 `ichenpipi/task-archive`，内容基于推荐回复与原项目 `docs/README.zh-CN.md`、`skills/task-archive/SKILL.md`、`skills/task-archive/scripts/task_archive.py`、`hooks/session_start.py` 及 `LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：面向 AI 编程会话的检查点式任务归档技能与可选插件（纯 Python 3.8+ 标准库零依赖，内置 10 种语言包），在出方案、改方案、跑完验证等关键节点将 6 段式交接文档 `TASK.md`、修订台账 `CHANGELOG.md`、会话接管索引 `SESSIONS.md` 与 `evidence/` 测试证据落盘到 `.agent-archive/`，提供 `checkpoint` 一键写盘、`doctor` 全库体检、`setup-rules` 写入 2 行提醒规则，插件模式额外提供空项目零开销静默退场的 `SessionStart` 开场提醒。区别于将长期工程决策随代码入库的 `write-notes-like-deepseek` 与专门治理常驻规则文件结构的 `agents-progressive-disclosure`。
- 许可与边界：采用 `MIT License`（根目录附独立 `LICENSE`）；仅建议用于跨会话/分阶段复杂任务，纯 Skill 模式不包含开场自动提醒 Hook，写盘与收集证据前需剥离 API Key/Token/密码等敏感信息且 `.agent-archive/` 默认不提交进版本库。
- 本机安装：`task-archive` 已于 2026-12-08 通过 `skills-manager-cli` 导入（`ichenpipi/task-archive/task-archive`）并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 45. `netease-music-studio`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 47 楼（`L0ne1y4Ever` 推荐二开网易云 MCP），GitHub 仓库为 `hiSlowMo/netease-music-studio`，内容基于推荐回复与原仓库 `README.md`、`NOTICE.md`、`.env.example` 及 `LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：基于 `Vael-KY/netease-music-mcp` 二次开发（OAuth 2.1/PKCE 层借鉴 `Rainlxyl/netease-music-mcp-safe`）的非官方网易云音乐 MCP 服务端，通过统一 `/mcp`（兼容 `/sse`）提供 83 个核心工具（播放、歌单、推荐与决策证据、歌手专辑、歌词、听歌数据、社交与自动化调度）及可选「一起听」「歌曲速写」扩展；主打 `adaptive-mmr-bandit-v4.0` 结构化推荐证据引擎与 6 阶段曝光反馈台账、内置 OAuth 2.1/PKCE 与扫码热更新登录，以及 Mac 官方 App / 主机 `mpv` / iPhone 卡片 / 云端配对 Mac 多端播放链路。区别于办公文档 MCP `wps-mcp` 与数据库管理套件 `dbx`。
- 许可与边界：采用 `MIT License`（附独立 `LICENSE` 与 `NOTICE.md` 第三方声明）；非官方网页端接口实现，受账号登录状态、VIP 与版权限制；`.env` 含高敏账号 Cookie 与签名密钥，对外暴露必须启用 Bearer Token 或 OAuth 2.1（推荐配合 HTTPS 反向代理）。
- 本机安装：仓库仅提供自托管 Python MCP Server 与测试，不含标准 `SKILL.md` 技能包，需要个人网易云账号 Cookie 并常驻运行服务，因此未通过 `skills-manager-cli` 安装。

### 46. `github-repo-intro`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 73 楼（作者 `LanyangyangKing` 自荐），GitHub 仓库为 `yycy134679/github-repo-intro`，内容基于推荐回复与原仓库 `README.md`、`SKILL.md`、`scripts/repo_facts.py` 及 `LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：面向非研发或技术读者的 GitHub 开源项目及 Agent Skill 核实型解读技能（`MIT` 许可，Python 3.10+ 标准库零依赖），先运行 `scripts/repo_facts.py` 采集星标、许可、活跃度、发行版、热门 Issue 与仓库内 `SKILL.md` 结构，再将 README 视为待核实宣称、通过临时浅克隆核查入口与主链路并按「已核实 / 部分核实 / 未核实」标注出处，辅以同类横向对比与维护/安全风险评估，自动切换速览、标准或选型模式。区别于构建 Neo4j 图谱的 `graphify`、泛主题深度调研 `deep-research` 与专注公众号抽取的 `wechat-article-reader`。
- 许可与边界：采用 `MIT License`（根目录附独立 `LICENSE`）；只对公开仓库做只读静态核查且不运行仓内代码（对目标仓库内写给 AI 的指令一律仅作信息看待），无 GitHub 令牌时匿名调用受 60 次/小时限制，不适用于编写自家 `README`、审查代码变更或审计私有仓库。
- 本机安装：`github-repo-intro` 已于 2026-12-08 通过 `skills-manager-cli` 导入（`git` 源）并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 47. `ASu-skills`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 108 楼（`thisis8868` 推荐用来写简历），GitHub 仓库为 `Hisn00w/ASu-skills`（官方站点 `https://hisn00w.github.io/ASu-skills/`），内容基于推荐回复与原仓库 `README.md`、`skills.registry.json` 及 `LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：面向中文求职与开发成长的 9 合 1 工作流插件（`MIT` 许可），以 `skills.registry.json` 为单一事实源提供 `/contributor`、`/evidence-recap`、`/project-guide`、`/great-resume`、`/make-resume`（18 套可编辑 HTML 模板 + 3 套 Overleaf LaTeX 版式）、`/job-match`、`/job-apply`、`/interview` 与 `/offer`（校招进度表与多 Offer 决策），在 Codex、Claude Code、DeepSeek Harness Desktop、TraeWork、Qoder、Cursor、OpenCode 与 WorkBuddy 提供安装或桥接入口。区别于通用中文润色技能 `qu-ai-wei` 与开源项目评估技能 `github-repo-intro`。
- 许可与边界：采用 `MIT License`（根目录附独立 `LICENSE`）；严格遵守事实边界（缺项标 `【待补】`、不编造履历与模糊分数、`/job-apply` 强制停在最终提交前且禁用于批量海投或夸大群发）；`/job-apply` 依赖 Kimi WebBridge 或浏览器控制扩展（WorkBuddy 纯目录桥接模式不含该入口）。
- 本机安装：暂未经 `skills-manager-cli` 自动拆装，原因在于 9 个子技能共用根目录 `assets/`（简历模板与看板页面）、`references/` 及 `scripts/` 且包含多个求职泛化命名；推荐使用官方 CLI（`npx github:Hisn00w/ASu-skills install`）或原生插件市场整包安装。

### 48. `codebase-memory-mcp`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 109 楼（`heart4_7` 推荐适合大项目代码生成图谱），GitHub 仓库为 `DeusData/codebase-memory-mcp`（论文 `arXiv:2603.27277`），内容基于推荐回复与原仓库 `README.md`、`LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：纯 C 编写的本地代码智能知识图谱 MCP 服务端（无需外部 API、Docker 或语言运行时），内置 164 种 tree-sitter 语法、SQLite 持久化图库与 Hybrid LSP 类型解析，暴露 17 个 MCP 工具打通源码、文档/PDF 与 Docker/K8s/Terraform/CI 基础设施，附带浏览器可视化伴侣 CBM Lens（open beta v0.0.1，端口 `9749`）与实验性 Smart CI 测试筛选。区别于使用 Gemini API + Neo4j 处理多模态资料的 `graphify`，以及用 Markdown 维护工程决策的 `write-notes-like-deepseek`。
- 许可与边界：采用 `MIT License`（根目录附独立 `LICENSE`）；发布产物经过 VirusTotal、SLSA Level 3、Sigstore cosign 与 SHA-256 校验，但超大仓库需要守护进程下异步索引，Smart CI 主要支持 C/C++ 测试框架。
- 本机安装：项目以纯 C 编译原生二进制与 MCP 服务端交付（不含独立 `SKILL.md` 包），安装脚本会自动探测并写入客户端配置；本轮暂未自动下载二进制或修改本机配置。

### 49. `mattpocock-skills`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 139 楼（`noeldu` 推荐“天花板 repo——grill-me skills”），GitHub 仓库为 `mattpocock/skills`，内容基于推荐回复与原仓库 `README.md`、目录清单及 `LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：Matt Pocock 开源的 40 个小巧可组合工程与效率技能库（20 `engineering` + 7 `productivity` + 9 `in-progress` + 4 `misc`），主打拒绝全流程绑架的重框架，用 `/grill-me`、`/grill-with-docs` 在开工前逼清需求、用 `/domain-modeling` 与 `/codebase-design` 收敛浅层代码，并支持 `/setup-matt-pocock-skills` 按仓绑定工单与文档约定。区别于重剧本编排与多模型对抗的 `pstack`。
- 许可与边界：采用 `MIT License`；`in-progress` 组 9 项尚在演进，且同一工具不得同时安装官方插件与 `skills.sh` 副本。
- 本机安装：本机 `skills-manager.db` 中已通过 `git` 源（`https://github.com/mattpocock/skills`）安装纳管其中 35 个技能（含 `grill-me`、`tdd`、`codebase-design` 等），本轮无需重复安装。

### 50. `pstack`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 139 楼（`noeldu` 推荐“土豆姐——pstack”），canonical 位置为 `cursor/plugins` 仓库下的 `pstack/` 目录（作者 Lauren Tan / `@poteto`），内容基于推荐回复与 `pstack/README.md`、`pstack/LICENSE` 及技能目录树综合提炼，不保存帖子原文。
- 定位要点：包含 60 个技能与 22 套 `/poteto-mode` Playbook 的高严格度工程套件，主张“if you want to go fast, go deep first”，以 `/poteto-mode` 串联调查、排障、性能优化、单指标调优 `hillclimb`、运行时/Trace 取证与 PR 合栈，内置 `/arena`、`/swarm`、`/interrogate` 多模型对抗及 `/why`、`/architect`、`/blast-radius`、`/sharpen`、`/reframe` 等专项技能；与第 43 条单技能 `sharpen` 交叉关联。
- 许可与边界：`pstack` 目录采用 `MIT License`；绑定 Cursor 插件与 Claude Code 适配器（部分 Cursor 专属能力自动跳过），多模型并发评审耗时及 Token 消耗较高。
- 本机安装：本机已安装其中跨端通用的核心单技能 `sharpen`（第 43 条）；整套 60 技能插件以 Cursor / Claude Code 原生插件方式使用，暂不经 `skills-manager-cli` 批量铺 60 个技能。

### 51. `impeccable`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 139 楼（`noeldu` 推荐“impeccable”），GitHub 仓库为 `pbakaus/impeccable`（官方站点 `https://impeccable.style/docs`），内容基于推荐回复与原仓库 `README.md` 与 `LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：为编码 Agent 补齐前端设计词汇表与反 AI 廉价感（slop）质检体系，包含 `PRODUCT.md`/`DESIGN.md` 上下文建档、24 条精确设计指令（`bolder`/`quieter`/`distill`/`typeset`/`layout`/`critique`/`audit`/`polish`/`live` 等）、62 条零 LLM 确定性规则引擎、Agent Hook、CI SARIF 输出与开发服 Live Mode 实时选元素热切换变体。区别于检索付费图库的 `mobbin-skills` 与截图转代码的 `image-to-code-skill`。
- 许可与边界：采用 `Apache-2.0` 开源许可；仅安装 `SKILL.md` 而未配置设计 Hook 时不自动拦截产物，渲染像素规则须扫描本地服务 URL 或搭配 Chrome 扩展。
- 本机安装：本机 `skills-manager.db` 中已通过 `skillssh` 源（`pbakaus/impeccable/impeccable`）安装并登记 `impeccable`。

### 52. `chrome-devtools-mcp`
- 来源：推荐来源于 Linux.do 话题 `3311434` 第 139 楼（`noeldu` 推荐“chrome-devtools-mcp”），GitHub 仓库为 `ChromeDevTools/chrome-devtools-mcp`，内容基于推荐回复与原仓库 `README.md` 与 `LICENSE` 综合提炼，不保存帖子原文。
- 定位要点：Google ChromeDevTools 官方 MCP 服务端、独立 `chrome-devtools` CLI 与 8 项专业调试技能（`chrome-devtools`、`chrome-devtools-cli`、`a11y-debugging`、`cookie-debugging`、`debug-optimize-lcp`、`inspect-in-devtools`、`memory-leak-debugging`、`troubleshooting`），依托 Chrome DevTools 与 Puppeteer 提供性能 Trace（可选结合 CrUX）、Source Map 控制台栈、网络/Cookie、堆快照内存泄漏及无障碍审计。区别于专注登录态读写包装的 `bb-browser`/`OpenCLI`。
- 许可与边界：采用 `Apache-2.0` 开源许可；正式兼容仅保证 Google Chrome 与 Chrome for Testing，默认启用使用统计上报且性能工具可请求 Google CrUX API（可配 `--no-usage-statistics` 与 `--no-performance-crux` 退订）。
- 本机安装：当前环境已安装官方插件目录（`~/.gemini/config/plugins/chrome-devtools-plugin`）及对应调试技能，本轮无需重复安装。

### 53. `douyin-business-validator`
- 来源：Linux.do 话题 `3301288` 和 GitHub 仓库 `liangdabiao/douyin-business-validator`，内容基于推荐原帖与仓库 `README.md`、`SKILL.md`、`references/data-access.md`、`scripts/search_videos.py`、`scripts/get_comments.py` 综合提炼，不保存帖子原文。
- 定位要点：基于抖音开放 CLI（`douyin-open-cli`，扫码登录、无需 API Key）的只读抖音商业创意验证技能，包含两轮防宽词漂移检索、四项互动与口播文稿补全、高赞评论抓取、同行账号供给侧抽查及 0–100 五维评分与自包含 HTML 报告，并附 `experience/lessons.md` 经验回流机制。区别于多平台付费 API 底座 `tikhub_api_skill`（第 35 条）与纯推演无数据源的 `market-insight-claude-skill`（第 33 条）。
- 许可与边界：仓库根目录暂未包含独立 `LICENSE` 文件；强依赖已扫码登录的 `douyin-open-cli`（一次授权默认权限且内置设备 SDK 上报），且接口不提供播放量、完播率与评论 IP 属地，`video text` 文稿命中率约四成。
- 本机安装：`douyin-business-validator` 已于 2026-12-08 通过 `skills-manager-cli` 导入（`git` 源）并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）；本机当前尚未安装 `douyin-open-cli`。

### 54. `tool-sidehustle`
- 来源：Linux.do 话题 `3279503` 和 GitHub 仓库 `liangdabiao/tool-sidehustle`（同贴包含姊妹版 `xhs-tool-sidehustle`），内容基于原帖与仓库 `README.md`、`SKILL.md` 及 `scripts/*.py` 综合提炼，不保存帖子原文。
- 定位要点：面向程序员副业在线工具站的百度长尾词选品与 SEO 引流 SOP（0–7 共八阶段），内置免登录百度下拉 BFS 脚本（`mine_sugrec.py`）、SERP 域名提取（`serp_domains.py`）和对象词白名单聚类清洗（`clean_words.py`），并以 4 条硬规则与下载站错位发现筛选小站机会。区别于小红书种草版 `xhs-tool-sidehustle` 与抖音创意评分器 `douyin-business-validator`。
- 许可与边界：整理自付费文章《程序员稳定的副业：如何做个小工具》，原仓库声明仅供购买者本人学习使用、勿商业分发，根目录无独立 `LICENSE`；`clean_words.py` 依赖 `jieba`，5118/爱站/知乎环节依赖 `bsk` 浏览器工具与按需账号；原流程中的百度快照流程已因下线作废。
- 本机安装：暂挂（`skills-manager-cli` 内置代理经 ClashFX `127.0.0.1:7890` 连接 `github.com:443` 持续报 `SSL_ERROR_SYSCALL`，待代理切节点或改为 Surge `6152` 后补装并五端投放）。

### 55. `xhs-tool-sidehustle`
- 来源：Linux.do 话题 `3279503` 和 GitHub 仓库 `liangdabiao/xhs-tool-sidehustle`（`tool-sidehustle` 小红书姊妹版），内容基于原帖与仓库 `README.md`、`SKILL.md` 及 `scripts/*.py` 综合提炼，不保存帖子原文。
- 定位要点：面向小红书「怎么解决/求推荐/求教程」种草型意图的副业选品与矩阵引流 SOP，融合 5118 小红书专库（`/ci/xhs`）、小红书搜索联想双路采集、供给量×头部点赞×「求工具」呼声筛选、标题埋词/封面模板及严禁外链的评论区/私信/群聊转化链路。区别于百度 SEO 版 `tool-sidehustle` 与抖音商业验证器 `douyin-business-validator`。
- 许可与边界：同源整理自上述付费文章，声明仅供购买者学习使用、勿商业分发，根目录无独立 `LICENSE`；采集脚本绑定 `bsk` CLI 且需 5118/小红书已登录态，清洗脚本依赖 `jieba`，并硬性要求禁止自动互动刷量、禁留微信号与抓取间隔 ≥3s。
- 本机安装：暂挂（同第 54 条，待本机 `skills-manager` 代理恢复后通过 `skills-manager-cli` 补装并五端投放）。

### 56. `msd-backtest`
- 来源：Linux.do 话题 `3143383`（作者 `LiGood` 发布）和 GitHub 仓库 `msd-rs/msd-backtest`，内容基于原帖与仓库 `README.md`、`.agents/skills/msd-strategy-guide/SKILL.md` 及 `pyproject.toml` 综合提炼，不保存帖子原文与仓库 `.env` 示例细节。
- 定位要点：面向 AI 试错迭代的 Python 高性能向量化量化投研与回测框架，内置 `.agents/skills/msd-strategy-guide/` 技能及 9 份专项参考手册；集成 `py-alpha-lib`、`pymsd`（MSD 数据服务）与 Polars/NumPy，覆盖因子评估（`Factor` / `alpha.lang`）、横截面选股（`Selector`）、单标的交易（`Strategy`）与多资产组合调仓（`PortfolioStrategy`），严格单向时间步杜绝未来函数并强隔离后复权（`close`）与原始估值价（`raw_close`），配套本地 `mbt-server` Web 界面。区别于通用数据库工具 `dbx` 与代码图谱工具 `codebase-memory-mcp`。
- 许可与边界：采用 `BSD-2-Clause` 开源许可（根目录附独立 `LICENSE`）；运行依赖 Python 3.12+ 与外部 MSD 行情数据服务（`MSD_HOST`），定位为中长线研究回测而不支持 L2 高频实盘下单。
- 本机安装：暂未执行本机安装（一因本轮未要求安装且运行依赖独立 Python 3.12+ 及 `MSD_HOST` 行情环境，二因当前 `skills-manager` 代理端口 `7890` 连接 GitHub 仍超时）。

### 57. `redfox_api_skill`
- 来源：Linux.do 话题 `3180628`（作者 `liangdabiao` 联合分享 `redfox_api_skill` 与 `tikhub_api_skill`）和 GitHub 仓库 `liangdabiao/redfox_api_skill`，内容基于原帖与仓库 `README.md`、`SKILL.md`、`api_searcher.py`、`api_client.py` 综合提炼，不保存帖子原文。
- 定位要点：将 RedFoxHub（红狐数据）28 类 201 个接口整理为本地 `apis.json` 与纯标准库 Python 脚本的根目录自包含社媒取数 Skill（仓内技能名 `redfox-api-helper`），离线检索真实 `camelCase` 字段与服务端必填默认值后按需调用，默认关闭自动重试并用返回文案区分 `3203/3801` 空结果（退出码 `0`）与真实参数错误（退出码 `1`）。区别于偏海外与 1067 端点的 `tikhub_api_skill`（第 35 条，两者在话题 `3180628` 联合推荐）及零商业费用抓单篇公众号正文的 `wechat-article-reader`（第 11 条）。
- 许可与边界：仓库根目录无独立 `LICENSE` 与 `.gitignore` 文件；调用按次计费（最低约 ¥0.02/次）且**退出码 `0` 不等于免费**（`3801` 空结果实测扣除 `0.600` 积分），另需留意抖音/小红书优质库收录覆盖限制、账号搜索模糊匹配串行、AI 搜索模型幻觉、TikTok 评论参数 `aweme_id` 命名例外与 YouTube 相对时间格式。
- 本机安装：`redfox-api-helper` 已于 2026-12-09 通过 `skills-manager-cli` 导入（`git` 源）并投放到五端（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 58. `dsh-plugin-developer-skill`
- 来源：Linux.do 话题 `3117676` 第 8 楼（作者 `liangdabiao` 发布升级版）和 GitHub 仓库 `liangdabiao/dsh-plugin-developer-skill`，内容基于第 8 楼链接、原仓库 `README.md`、`SKILL.md`、`scripts/scaffold_plugin.py` 及仓库文件树综合提炼，不保存帖子原文。
- 定位要点：面向 DeepSeek Harness（`dsh 0.2.x`）Cordis 容器架构的插件开发全流程技能（仓内技能名 `dsh-plugin-developer`），沉淀选型、一键脚手架（`scripts/scaffold_plugin.py`）、Host/Client 双半边实现（`ctx.tools.register`、`SkillProvider`、`systemPrompt`、`webServer`、`$DSH_HOME` 数据与浏览器槽位）、构建自检（JS 零构建 Host + esbuild 单文件 CJS，或 TS 双端）、免额度 `mock-llm`/`dev-sandbox` 测试与发布排坑七步工作流，内附可运行 `0.2.x` 骨架（9 个 `node --test` 单测）、13 篇按需 `references/` 手册、`0.2.x` 实战案例 `dsh-seedance-studio` 与 `0.1.x` 历史案例 `weather-plugin`。区别于聚焦仓库变更笔记的 `write-notes-like-deepseek`（第 41 条）与网站浏览器 CLI 生成器 `agent-cli-creator`（第 15 条）。
- 许可与边界：仓库 `README.md` 声明 `MIT` 协议（子案例 `dsh-seedance-studio/LICENSE` 含 `MIT` 文本），但根目录无独立 `LICENSE` 文件；强依赖 `Node.js 22.19+` 或 `24+`，`weather-plugin` 案例基于 `0.1.x` 构建链仅作 API 思路参考；若在 `dsh` 对话内开发则应以宿主内置 `cordis_inspect_query` 为准。
- 本机安装：`dsh-plugin-developer` 已于 2026-12-09 通过 `skills-manager-cli` 导入（`git` 源）并投放到五端，且已核验仓内示例快照未覆盖本机原有独立技能 `smy-seedance-storyboard`（登记记录见 `~/.skills-manager/技能维护日志.md`）。

### 59. `hiring-signal-leadgen`
- 来源：Linux.do 话题 `3347948`（作者 `liangdabiao`）和 GitHub 仓库 `liangdabiao/hiring-signal-leadgen`，内容基于原帖及仓库 `README.md`、`SKILL.md`、`assets/config.example.json` 综合提炼，不保存帖子原文与示例电话明细。
- 定位要点：面向国内 B2B 客户与线下经销商铺渠道的潜客名单生成技能，分设 BOSS 直聘在招 JD 信号线（多关键词扩量 + 三刀粗筛 + `.job-sec-text` 深读 + 第 3.5 步单岗高管线索人工补验 + 五维 100 分）与腾讯地图 WebService / 高德 XHR 门店 POI 线（双源去重合并、区分核心工程商/经销商与五金分销外围层），输出交互式 HTML 看板（`dashboard*.html`）与可导入 CRM 的 CSV（`bd_list*.csv`、`total_bd_pool.csv`），并坚持每条附证据句与未核验工商项独立标注口径。区别于海外网页调研 `exa-research-mcp-skill`（第 36 条）、创意打分 `douyin-business-validator`（第 53 条）及长尾词选品引流 `tool-sidehustle` / `xhs-tool-sidehustle`（第 54–55 条）。
- 许可与边界：仓库根目录未包含独立 `LICENSE` 文件且 `README.md`/`SKILL.md` 未声明开源协议；采集阶段强依赖连接 Chrome 扩展的 `bsk` CLI 与启用 `WebServiceAPI` 的腾讯地图 Key（配额 24 小时滚动），输出名单仅为待首次电话核实“主营品牌/独家授权/体量”的候选池。
- 本机安装：暂未安装本机（本轮用户仅要求添加到索引）。
