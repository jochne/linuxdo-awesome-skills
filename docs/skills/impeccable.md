# impeccable

## 快速判断

`impeccable` 是 Paul Bakaus 开源的编码 Agent **前端设计词汇与反 AI 廉价感（slop）质检套件**（`Apache-2.0` 许可）。全篇一针见血地指出模型写网页最常犯的通病：清一色 Inter 字体、紫蓝渐变、卡片套卡片、彩底灰字，以及每个标题前面顶个圆角小图标。它不用高价视觉模型盲猜，而是提供 **24 条精确设计指令** + **62 条无 LLM/无密钥确定性检测规则** + **本地开发服 `/impeccable live` 实时热改界面**，帮你把页面真正打磨到可交付水准。

## 适合场景

- **精确指挥 Agent 调界面，不说虚词**：与其笼统说“做大气点”，不如直接下 `/impeccable bolder`（拉开张力）、`quieter`（降噪收敛）、`distill`（砍掉冗余）、`typeset`（重排字阶）或 `layout`（理顺节奏）。
- **上线前系统体检与启发式评审**：用 `critique` 做可用性评分与优先级排序，再用 `audit` 输出涵盖无障碍、性能、主题切换与响应式适配的 P0–P3 技术清单。
- **在本地浏览器里直接选元素实时比方案**：跑 `/impeccable live` 在 Vite / Next / Astro / SvelteKit / Nuxt / 纯 HTML 开发服上挂出操作浮层，点选具体组件切换变体并一键写回源码。
- **用零成本硬规则兜底团队风格**：在 Agent Hook、CI 流水线（`--sarif` 对接 GitHub Code Scanning）或 Chrome 扩展里自动拦截模板化廉价套路，同时用 `PRODUCT.md` 与 `DESIGN.md` 锁死品牌一致性。

## 前置要求

- **Node.js 与独立规则引擎**：用 `npx impeccable install` 安装并在首次扫描时按需拉取自包含引擎二进制至 `~/.impeccable/bin/`；日常单测和 CI 检测**不需要任何大模型或 API 密钥**。
- **Agent 客户端**：兼容 Antigravity、Claude Code、Cursor、Codex、Gemini CLI、GitHub Copilot、OpenCode 等 20 种客户端；如只需技能提示词也可单装 `SKILL.md`。
- **真实浏览器（按需）**：`detect` 扫描网页渲染态（低对比度、小字号等规则）时需调用本机已安装的 Chrome 或 Edge。

## 输入与输出

输入：

- 待打磨或新设计的界面组件代码、页面路由、项目源码目录（`src/`）或本地 dev server URL
- 由 `/impeccable init` 与 `document` 提取的 `PRODUCT.md` 和 `DESIGN.md` 上下文

输出：

- 依据对应设计指令重排或精修后的前端源码与设计系统标记
- 带启发式评分与 P0–P3 分级建议的 `critique` / `audit` 评审报告
- 零 LLM 扫描报告（终端人类可读、`--json`、`--github` Annotations 或 GitHub Code Scanning `SARIF 2.1.0`）

## 核心特色

- **24 条覆盖全流程的设计动作指令**：分属 5 组——风格转向（`bolder` / `quieter` / `distill` / `colorize` / `typeset` / `layout` / `animate` / `delight` / `overdrive`）、评审诊断（`critique` / `audit`）、上线打磨（`polish` / `harden` / `clarify` / `adapt` / `optimize` / `onboard`）、实时探索（`live` / `generate`）与建档规范（`shape` / `init` / `document` / `extract`）。
- **62 条确定性反 AI 廉价感引擎（零 LLM、零 API 费）**：靠硬规则抓出滥用字体、拥挤内边距、跳级标题、彩底低对比文字与冗余卡片嵌套，并在 Agent 宣告完成前借设计 Hook 自动拦下。
- **开发服原生 Live Mode**：直接在真实本地渲染DOM 上点选局部元素多方向试稿，确认后把选中变体回写源码，比文字反复盲改更快聚焦局部。
- **精细的规则豁免管理**：支持整条品牌字体全局加白（`npx impeccable ignores add-value`）、单文件注释豁免，以及用 `--report-unused-ignores` 在 CI 揪出已失效的旧豁免注释。

## 和相近技能的差异

- 与 [mobbin-skills](mobbin-skills.md) 相比：`mobbin-skills` 强依赖付费 Mobbin 账号，从 60 万+ 商业上线产品库中检索真实参照来改版；`impeccable` 免费开源且离线可跑，专注提升 Agent 自身审美词汇表并用本地确定性规则守住设计底线。
- 与 [image-to-code-skill](image-to-code-skill.md) 相比：`image-to-code-skill` 解决“把已有 UI 设计图 1:1 还原成代码”；`impeccable` 解决“把 AI 自己生成或需要优化的前端界面做专业、去掉廉价感”。

## 工作流程

1. **安装并开启 Hook**：在项目目录运行 `npx impeccable install`（按提示选择项目或全局作用域，并开启设计 Hook；Codex 需在 `/hooks` 批准，Grok/Hermes 需分别 trust 或 enable 插件）。
2. **初始化产品与视觉契约**：运行 `/impeccable init` 回答产品受众与约束以生成 `PRODUCT.md`，再运行 `/impeccable document` 捕获既有配色、字阶与组件规范至 `DESIGN.md`。
3. **小范围定点迭代**：对单个组件或区块下指令（如 `/impeccable critique the pricing cards`、`polish settings` 或开 `/impeccable live` 现场挑变体）。
4. **运行 CLI / CI 质检门**：用 `npx impeccable detect src/` 与 `npx impeccable detect http://localhost:5173` 双轨扫描源码模式与实际渲染像素，在 CI 中配合 `--sarif` 上传代码扫描结果。

## 当前限制

- 强项在于既有页面/组件的局部打磨与改版，从零新建复杂视觉站点仍需配合官方引导流谨慎驱动。
- 单独安装 `SKILL.md` 而未挂载设计 Hook 时，62 条规则不会在 Agent 改动后自动触发；且 VS Code Copilot 扩展版暂不支持 Hook。
- Live Mode 严禁注入生产环境或削弱生产 CSP；确认写回改动时会按当前权限调用 `package.json` 的可选校验脚本 `impeccable:manual-edit-validate`，使用陌生仓库前需先审阅。
- 扫描源码文件时不会检验“对比度与真实渲染字号”，这类规则必须指向本地启动的 dev server URL 或借助 Chrome 扩展完成。

## 链接

- 项目仓库：<https://github.com/pbakaus/impeccable>
- 官方文档：<https://impeccable.style/docs>
- Live Mode 教程：<https://impeccable.style/tutorials/iterate-live>
- 收录来源：<https://linux.do/t/topic/3311434/139>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 139 楼推荐与 GitHub 原仓库 `pbakaus/impeccable` 的 `README.md` 与 `LICENSE` 提炼而成，不保存帖子原文存档。本机 `skills-manager.db` 中当前已安装 `impeccable` 技能包。
