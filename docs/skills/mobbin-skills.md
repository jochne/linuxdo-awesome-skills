# mobbin-skills

## 快速判断

`mobbin-skills` 是 UI/UX 设计参考平台 Mobbin 官方开源的 MCP 与 Skill 套件（`MIT` 许可）。通过云端托管的 Streamable HTTP MCP（`https://api.mobbin.com/mcp`），AI 助手可以直接按语义检索超过 60 万张真实上线产品的界面截图、用户旅程与落地页区块；同时仓库自带 `redesign-screen`、`search`、`best-practices` 与 `plain-writing` 四个配套技能，把“先定改版目标、再查真实产品参考、保持自有设计规范、输出前后对比证据”固化成可重复流程。

## 适合场景

- **开发前找成熟 App/网页参考**：用自然语言按语义查询真实产品怎么做引导注册、付费墙、结账页、深色模式设置或落地页 Hero/定价区。
- **现有页面或代码有据改版**：把界面截图、页面代码或设计稿交给 `redesign-screen`，结合真实产品范例修复体验问题，只动该改的部分而不破坏原本有效的设计系统。
- **多方向探索对比**：一次性按不同参照方向生成多个视觉方案，查看每个改动背后的真实产品依据与前后对比渲染图。
- **团队统一 MCP 接入**：支持主流 AI 编码插件一键同时安装远端 MCP 与设计技能，无需本机搭建爬虫或维护后端服务。

## 前置要求

- **付费订阅账号**：必须拥有 **Mobbin Pro、Team 或 Enterprise** 账号；首次调用时客户端会自动拉起浏览器完成 OAuth 登录授权。
- **兼容客户端**：支持官方插件市场（Claude Code、Codex、Antigravity、Gemini CLI、Cursor 等）或支持 Streamable HTTP 传输的 MCP 客户端（Cline 等需显式声明 `streamableHttp`）。
- **待改版目标（改版场景）**：现有页面截图、源码文件、设计文件或你收藏的 Mobbin合集。

## 输入与输出

输入：

- 自然语言界面设计需求或语义描述（如期望寻找的页面类型、多步流程或网页区块）
- 待改进的现有截图、代码、设计稿或指定的 Mobbin Collection 参照

输出：

- 匹配的真实 App 屏幕截图、用户流（Flows）或营销站点区块（Sections）检索结果
- 保持宿主自身设计系统后的改版代码与结构说明
- 改版前后对比渲染图及逐项对应真实屏幕证据的简要报告

## 核心特色

- **云端 MCP 免本地运行，4 技能协同落地**：官方纯 MCP 配置仓 `mobbin/mobbin-mcp-server` 明确建议优先使用本仓库，通过内置 `best-practices` 约束能力边界，再用 `search` 优化语义召回，避免关键词堆砌导致结果发散。
- **三种精细检索粒度（`search_screens` / `search_flows` / `search_sections`）**：既能单页查某个组件，也能查完整注册/支付流程，或专门查网站首屏与定价表区块；`search_flows` 还会引导展开缺少预览图的关键步骤 `image_url`。
- **防“盲目抄作业”与“过度重做”规则**：`redesign-screen` 强制先冻结不能变的基线，再只选定单一设计方向整体推进（禁止混搭两个不相干方案），照搬参考的是布局结构和信息层级，品牌文案、配色与原有好用的设计继续保留自有体系。
- **官方插件市场开箱集成**：覆盖 Claude、Codex、Antigravity、Cursor、Gemini CLI、Kimi Code CLI 等多款主流工具的一行安装方式。

## 和相近技能的差异

- 与 [image-to-code-skill](image-to-code-skill.md) 相比：`image-to-code-skill` 是在你已经敲定最终 UI 设计图之后，负责高精度 `1:1` 像素切图与前端代码还原；`mobbin-skills` 主要解决“界面还没设计好、不知道同类大厂产品怎么布局”的参考检索与基于证据的改版设计阶段。
- 与 [variant-clone-factory](variant-clone-factory.md) 相比：后者针对单个具体的 Variant 共享链接做 React 工程整站复刻；本技能则是面向海量真实产品库做组件/流程级参考与自定义系统改版。

## 工作流程

1. **安装官方插件或接入远端 MCP**：在支持的客户端里安装 `mobbin/skills` 官方插件，或在 MCP 配置中填入 `https://api.mobbin.com/mcp`。
2. **完成 OAuth 登录授权**：首次发起查询时按浏览器弹窗登录已开通 Pro/Team/Enterprise 的 Mobbin 账号。
3. **界定目标与基线**：改版任务先由 `redesign-screen` 梳理当前页面的目标、痛点和必须保留的元素，再生成语义查询。
4. **检索参考并锁定单一方向**：按 `search` 指南从 Screens/Flows/Sections 找到真实产品案例并归类，选定单一连贯方向。
5. **在自有体系内改版并交付对比**：将改动落回自身设计系统与代码形式，输出改版前后对比图与附参考出处的说明报告。

## 当前限制

- 强依赖付费的 **Mobbin Pro、Team 或 Enterprise** 账号与浏览器 OAuth 登录态，免费账号无法查询真实结果；不支持在缺少登录授权的纯无头环境直接取数。
- 移动应用检索中的 `platform` 参数只支持 `ios` 和 `web`，目前没有原生 Android 筛选器，涉及 Android 场景时需改用 `ios` 参考并注明来源为 iOS。
- 若仅手动填写 MCP URL 而未搭配 `skills/` 技能提示词，大模型容易堆砌关键词导致召回偏差，或陷入“整页照抄参考品牌/样式”的通用 AI 改版陷阱。

## 链接

- 项目仓库：<https://github.com/mobbin/skills>
- 官方 MCP 说明仓：<https://github.com/mobbin/mobbin-mcp-server>
- 产品介绍页：<https://mobbin.com/mcp>
- 收录来源：<https://linux.do/t/topic/3311434/18>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 18 楼推荐与 GitHub 官方仓库 `mobbin/skills`、`mobbin/mobbin-mcp-server` 提炼而成，不保存帖子原文存档。
