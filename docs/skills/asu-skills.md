# ASu-skills

## 快速判断

`ASu-skills` 是 `Hisn00w` 开源的中文求职与开发成长 **9 合 1 工作流插件**（`MIT` 许可），用同一套共享模板和事实账本把开源贡献、项目证据复盘、源码导学面经、简历优化、可编辑简历制作、JD 岗位匹配、浏览器填表、模拟面试追问与校招 Offer 决策串起来。它明确拒绝编造经历或伪造精确评分：信息不足时标出 `【待补】`，`/job-apply` 也强制停在最终提交按钮前，只做确认后的单个职位辅助填写。

## 适合场景

- **快速产出可编辑的中文技术简历**：从 18 套极简 HTML 模板（或 Overleaf LaTeX 版式）起步，在浏览器里直接改文字、换照片、调字体颜色并打印导出 PDF。
- **把零散开发经历变成可核验简历要点**：用 `/evidence-recap` 梳理 AI 编程对话证据链，用 `/project-guide` 从已有仓库生成源码导学课程与面试口播稿，再由 `/great-resume` 改写为招聘语言。
- **缺少实战或协作经历时的稳妥补强**：用 `/contributor` 筛选范围清晰且可验证的真实 GitHub Issue，先审 Diff、经确认后提交 PR，合并后再同步进简历。
- **精准投递、查漏补缺与多 Offer 比选**：通过 `/job-match` 核对 JD 硬门槛与能力缺口，借助 `/job-apply` 连接本机浏览器辅助填表，用 `/interview` 连续追问把简历问穿，再用 `/offer` 追踪秋招进度表与加权比选 Offer。

## 前置要求

- **支持插件或整包安装的 Agent 客户端**：原生适配 Codex、Claude Code、DeepSeek Harness Desktop、TraeWork、Qoder，并为 Cursor、OpenCode、WorkBuddy 提供桥接入口；推荐用官方 CLI（`npx github:Hisn00w/ASu-skills install`）或原生插件市场整包安装，以保留根目录共享的 `assets/` 模板与 `scripts/` 脚本。
- **真实履历与目标素材**：个人经历、项目仓库地址或目标 JD（缺事实不脑补）。
- **按需外设依赖**：仅 `/job-apply` 需要提前安装并连接 Kimi WebBridge 或浏览器控制扩展；`/make-resume` 导出 PDF 借助桌面浏览器打印，LaTeX 版支持直接上传 Overleaf 用 `XeLaTeX` 编译。

## 输入与输出

输入：

- 目标岗位与 JD 文本、已有简历/代码仓库/AI 编程对话记录、招聘邮件或截图
- 真实招聘网申页面（用于 `/job-apply`）、Offer 细节与自定义权重（用于 `/offer`）

输出：

- 可编辑单页/双页 HTML 简历（附 `assets/asu-resume-template.html` 母版衍生产物，可打印为 PDF）及可选 `.tex` LaTeX 源文件
- `导学-{简称}.md`、`面经-{简称}.md`、`tutorial.md`、`practice.md`、九段证据链与 JD 要求—证据矩阵
- 桌面校招进度看板 `application-tracker.html`（支持搜索、筛选、CSV/JSON 备份与 PDF 导出）与多 Offer 加权决策报告

## 核心特色

- **九个独立入口分工明确又可串联**：仓库根目录以 `skills.registry.json` 为单一事实源维护 9 个 `/` 命令入口，既可按需单点调用 `/make-resume` 改简历，也能从“攒经历 → 写简历 → 匹配 → 填表 → 面试 → 选 Offer”接力走通。
- **严守事实边界与反模板化**：找不到实证不编造 title、指标或匹配分；禁用缺乏校准的模糊总分掩盖证据缺口；`/job-apply` 明确禁止批量海投与发送浮夸模板开场白。
- **内置 18 套 HTML 简历模板与 3 套 LaTeX 版式**：生成真正可编辑的网页代码而非静态截图，支持浏览器本地加载字体（Chrome 103+）与免本地 TeX 环境的 Overleaf 编译模板（默认 ASu、紧凑单栏、学术风）。
- **契约化模拟面试与证据复练**：`/interview` 每次只问一个问题并按预设评分契约追问指标口径、个人贡献边界和故障细节，复盘后支持 `/interview retry` 只用变体题和反事实题回炉薄弱项。

## 和相近技能的差异

- 与 [qu-ai-wei](qu-ai-wei.md) 相比：`qu-ai-wei` 面向通用简体中文文稿做信息保真与去 AI 味润色；`ASu-skills` 是垂直于中文研发求职全周期的 9 合 1 工具集，包含简历 HTML/LaTeX 模板工程、浏览器填表脚本与面试追问契约。
- 与 [github-repo-intro](github-repo-intro.md) 相比：`github-repo-intro` 用白话带来源标记地解读陌生开源项目或技能值不值得用；`ASu-skills` 中的 `/project-guide` 与 `/contributor` 专门面向求职准备，将仓库拆成导学、面经和可验证的 PR 贡献记录。

## 工作流程

1. **整包安装**：按所用客户端选择对应命令安装完整插件包（例如 Codex 运行 `npx github:Hisn00w/ASu-skills install --codex`，或在 Claude Code 执行 `/plugin marketplace add Hisn00w/ASu-skills` 与 `/plugin install asu-skills@asu`）。
2. **沉淀真实经历**：按现状从 `/contributor`（补真 PR）、`/evidence-recap`（AI 对话九段复盘）或 `/project-guide`（仓库导学与面经）择一起步。
3. **打磨并制作简历**：用 `/great-resume` 根据目标岗位重写要点、生成 HR 开场白，再由 `/make-resume` 选定模板输出可编辑 HTML / PDF 或 LaTeX 源码。
4. **匹配与辅助投递**：用 `/job-match` 检查 JD 匹配矩阵；确定投递后通过 `/job-apply` 连接已登录浏览器填写表单，并在提交前人工检查确认。
5. **备战面试与收尾决策**：进入 `/interview` 逐题接受契约追问，并用 `/offer` 汇总邮件截图进度表及多个 Offer 权衡谈判点。

九个入口速查：`/contributor`（开源贡献）、`/evidence-recap`（证据复盘）、`/project-guide`（项目导学面经）、`/great-resume`（简历提升）、`/make-resume`（制作简历）、`/job-match`（岗位匹配）、`/job-apply`（简历投递填写）、`/interview`（面试准备）、`/offer`（校招进度与 Offer 决策）。

## 当前限制

- 9 个子技能强依赖仓库根目录的 `assets/` 模板库、`references/` 和 `scripts/` 工具脚本，不能只拷贝单个 `skills/<name>/` 目录独立使用。
- `/job-apply` 需要先安装连接 Kimi WebBridge 或浏览器控制扩展（WorkBuddy 纯技能目录桥接模式不包含该入口），登录、短信/邮箱验证、CAPTCHA 与最终提交必须人工操作。
- 严格禁止用于自动化海投、批量群发模板化求职消息或虚构个人履历。

## 链接

- 项目仓库：<https://github.com/Hisn00w/ASu-skills>
- 官方文档：<https://hisn00w.github.io/ASu-skills/>
- 技能注册清单：<https://github.com/Hisn00w/ASu-skills/blob/main/skills.registry.json>
- 收录来源：<https://linux.do/t/topic/3311434/108>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 108 楼推荐与 GitHub 原仓库 `Hisn00w/ASu-skills` 的 `README.md`、`skills.registry.json` 及 `LICENSE` 提炼而成，不保存帖子原文存档。
