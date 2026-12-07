# chrome-devtools-mcp

## 快速判断

`chrome-devtools-mcp` 是 **Google ChromeDevTools 官方出品**的 MCP 服务端、CLI 与 8 项专业调试技能包（`Apache-2.0` 许可）。相比仅仅靠截图或简单 DOM 点击去控制网页的工具，它直接把 Chrome DevTools 与 Puppeteer 接进编码 Agent：让 AI 不仅能可靠点击、导航和截图，还能亲自录性能 Trace、看带 Source Map 的控制台栈、查网络和 Cookie 问题、抓堆快照排查内存泄漏，以及系统审计页面无障碍和 LCP 耗时。

## 适合场景

- **前端性能与核心指标调优**：直接录下真实浏览器性能 Trace 并可选比对 Google CrUX 线上体验数据，定位卡顿、阻塞脚本与首屏 LCP 问题（`debug-optimize-lcp`）。
- **深度故障、网络与登录态排查**：读取完整请求头/响应状态、带源码映射的 Console 栈，并按规范定位 `401`/`403`、Cookie `SameSite`/合规横幅等认证疑难杂症（`cookie-debugging`）。
- **JavaScript 内存泄漏与无障碍审计**：采集对比堆快照揪出未释放引用与 OOM 隐患（`memory-leak-debugging`），或依据 web.dev 标准检查 ARIA 语义、键盘焦点与颜色对比度（`a11y-debugging`）。
- **终端与跨客户端自动化测试**：通过 MCP 服务或 `chrome-devtools` 命令行自动等待页面元素与动作结果，完成稳定的页面交互与回归截图验证。

## 前置要求

- **运行时与浏览器**：Node.js LTS、`npm`，以及 Google Chrome 当前稳定版或更新版（官方仅对 Google Chrome 与 Chrome for Testing 提供正式兼容承诺）。
- **接入方式**：在支持 MCP 的客户端添加 `npx -y chrome-devtools-mcp@latest`（或经 Claude Code / Codex / Antigravity / Copilot / Gemini CLI 原生插件一键同时安装服务端与技能）；纯 CLI 用户可全局安装 `npm i chrome-devtools-mcp@latest -g`。

## 输入与输出

输入：

- 目标网页 URL（支持本地 dev server 或线上测试地址）与操作、调试指令
- 可选隐私控制参数（如 `--no-usage-statistics`、`--no-performance-crux`）

输出：

- 实机性能 Trace 分析结果、LCP 诊断报告与可选 CrUX 现场体验数据对照
- 网络请求抓包明细、Source Map 还原后的 Console 栈、堆内存快照对比、无障碍违规清单及高清页面截图

## 核心特色

- **原生 Chrome DevTools 深度能力**：直接复用 `devtools-frontend` 诊断引擎，覆盖网络、Console、源码映射、性能 Trace、内存堆快照与 DOM 检视，远不止于模拟点击。
- **Puppeteer 自动等待，交互更稳**：内置自动化动作等待机制，避免静态延时或页面未就绪导致的误操作与误报。
- **MCP 服务端 + 独立 `chrome-devtools` CLI 双接口**：既可挂在编辑器里由 Agent 对话调度，也可在 Shell 脚本中用 `chrome-devtools navigate_page` / `take_screenshot` 直接操作。
- **8 项配套专项技能**：随仓提供 `chrome-devtools`、`chrome-devtools-cli`、`a11y-debugging`、`cookie-debugging`、`debug-optimize-lcp`、`inspect-in-devtools`、`memory-leak-debugging`、`troubleshooting`，按场景触发标准排查流程。
- **可控制的遥测与联网边界**：支持通过 `--no-usage-statistics`（或环境变量 `CHROME_DEVTOOLS_MCP_NO_USAGE_STATISTICS`）关闭默认统计上报，通过 `--no-performance-crux` 关闭向 Google CrUX API 发送 URL。

## 和相近技能的差异

- 与 [bb-browser](bb-browser.md)、[OpenCLI](opencli.md)、[agent-cli-creator](agent-cli-creator.md) 相比：那三项更偏向连接用户日常已登录的 Chrome 会话、快速沉淀站点适配器或网站专用 CLI 来读写业务数据；`chrome-devtools-mcp` 是 Google 官方工程调试底座，强项在于性能剖析、LCP、堆内存快照、Cookie 与 DevTools 全套排查。

## 工作流程

1. **挂载 MCP 或安装插件**：在 MCP 配置中添加 `{"command": "npx", "args": ["-y", "chrome-devtools-mcp@latest", "--no-usage-statistics"]}`（隐私或离线要求高时建议一并加 `--no-performance-crux`），或在 Claude Code / Codex 直接安装官方插件包同时落齐 MCP 与技能。
2. **用首个提示词拉起检查**：在对话里输入“Check the performance of `<URL>`”或具体排查需求，首次使用需要浏览器实例的工具时服务端会自动启动 Chrome。
3. **配合专项技能深挖根因**：按问题类型自动命中 `debug-optimize-lcp`、`memory-leak-debugging`、`cookie-debugging` 或 `a11y-debugging`，并对照修复前后的指标验证效果。
4. **CLI 脚本化扩展（可选）**：安装全局 `chrome-devtools` CLI 后，在 CI 或本地脚本里执行导航、截图并收尾 `chrome-devtools stop`。

8 个官方技能一览：`chrome-devtools`（MCP 通用调试与自动化）、`chrome-devtools-cli`（CLI 与脚本编排）、`a11y-debugging`（无障碍审计）、`cookie-debugging`（Cookie 与认证排障）、`debug-optimize-lcp`（LCP 性能优化）、`inspect-in-devtools`（DevTools 目标检查与批注）、`memory-leak-debugging`（堆快照与内存泄漏）、`troubleshooting`（连接与目标异常排查）。

## 当前限制

- 配套技能需要连接到运行中的 `chrome-devtools-mcp` 服务端与 Chrome 浏览器才能生效，不可脱离 MCP 进程单独运行。
- 官方只正式保证 Google Chrome 与 Chrome for Testing 的兼容性，其他 Chromium 内核浏览器可能遇到非预期问题。
- 该服务端会向 MCP 客户端开放浏览器实例内的页面数据与 DevTools 能力，调试时应避开包含敏感凭据或隐私信息的已登录标签页；另外默认开启使用统计收集且性能分析可能请求 Google CrUX API，按需配置禁用参数即可关闭。

## 链接

- 项目仓库：<https://github.com/ChromeDevTools/chrome-devtools-mcp>
- npm 包：<https://www.npmjs.com/package/chrome-devtools-mcp>
- 客户端配置指南：<https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md>
- 收录来源：<https://linux.do/t/topic/3311434/139>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 139 楼推荐与 GitHub 官方仓库 `ChromeDevTools/chrome-devtools-mcp` 的 `README.md` 与 `LICENSE` 提炼而成，不保存帖子原文存档。当前本机环境已安装官方 `chrome-devtools-plugin` 插件包。
