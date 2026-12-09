# dsh-plugin-developer-skill

## 快速判断

`dsh-plugin-developer-skill`（仓内技能名 `dsh-plugin-developer`）是 `liangdabiao` 开源的 DeepSeek Harness（`dsh 0.2.x`）插件开发工作流与脚手架 Skill。针对 `dsh` “无特权内核、万物皆 Cordis 插件”的设计，它把需求诊断、一键骨架生成、Host/Client 双半边实现、构建自检、免额度 `mock-llm` / `dev-sandbox` 测试与发布排坑串成第 0–6 步工程流程，无需修改 `dsh` 本体源码即可扩展新工具、技能、系统提示、侧栏面板与持久化数据能力。

## 适合场景

- **从零开发 `dsh 0.2.x` 插件**：希望用现成模板一次落地工具注册（`ctx.tools.register`）、技能快照（`SkillProvider`）、系统提示注入与插件页面。
- **把外部服务、生成 API 或 CLI 接入 `dsh`**：内置 `0.2.x` 实战案例 `dsh-seedance-studio`，展示异步任务轮询、`webServer` 每请求鉴权、侧栏进度轮询与路径安全边界。
- **控制测试成本并规避构建坑**：用 `node --test` + `mock-llm` + 隔离 `DSH_HOME` 的 `dev-sandbox` 完成离线与模拟测试，并借助构建自检脚本拦截单文件 CJS 浏览器产物常见错误。

## 前置要求

- **Node.js 22.19+ 或 24+**：官方说明与实测明确要求，Node 20 无法正常运行 `dsh 0.2.x`。
- **DeepSeek Harness（`dsh`）环境**：跑单测与生成骨架不依赖 `dsh`，但做 `dev-sandbox` 调试与最终 Web 界面验收须在本地运行 `dsh`。
- **Python 3**：用于运行根目录 `scripts/scaffold_plugin.py` 生成插件工程目录。

## 输入与输出

输入：

- 目标插件包名（例如 `dsh-my-plugin` 或 `@scope/my-plugin`）与能力需求描述
- 根据任务阶段按需读取 `references/` 下 13 篇专项手册中的对应章节

输出：

- 由 `scripts/scaffold_plugin.py` 生成的完整 `0.2.x` 插件工程骨架（含 9 个离线 `node --test` 单测与 `esbuild` 构建脚本）
- 可通过 `npm pack` / `tgz` / `dsh plugin --profile web add` 安装并在 Web 界面验证通过的插件包

## 核心特色

- **双半边架构与 7 步工程工作流**：清晰拆分 Host（Node 进程：工具/技能/系统提示/HTTP/$DSH_HOME 数据）与 Client（浏览器：侧栏/会话标签/斜杠命令/右侧面板/Toolview），避免前后端耦合与权限越界。
- **可直接运行的 0.2.x 骨架与双重构建自检**：`assets/plugin-skeleton/` 开箱含完整功能闭环与 `esbuild` 打包自检（校验单文件 CJS、`__ModuleLoader__` 包装及 `require` 白名单），既适合 JS 零构建 Host，也给出 TS 双端 `tsdown` 方案。
- **13 篇按需参考手册与真实插件案例**：涵盖工具与 UI 卡片、技能聚合、`webServer` 安全、异步 HTTP、排错实录坑及多版本兼容，并附带 `dsh-seedance-studio`（0.2.x）、`weather-plugin`（0.1.x 历史案例）与 4 个开源上架插件的对照总结。

## 和相近技能的差异

- 与 [write-notes-like-deepseek](write-notes-like-deepseek.md)（第 41 条）相比：第 41 条提炼了 DeepSeek Harness 风格的仓库工程决策记录流程（`.agents/notes/`），用于防 AI 乱改代码；本条专注为 `dsh` 本身开发并发布功能插件。
- 与 [agent-cli-creator](agent-cli-creator.md)（第 15 条）相比：`agent-cli-creator` 复用浏览器登录态为外部网站制作命令行工具；本条针对 Cordis 容器架构构建运行在 `dsh` 内的 Host + Client 插件包。

## 工作流程

1. **选型与环境确认**：按能力面对照表确定是否需要 Tool、Skill、SystemPrompt 或 Client 面板，核对 `Node 22.19+/24+` 与 `dsh -v`（若在 `dsh` 对话内部开发，先以 `cordis_inspect_query` 查询结果为准）。
2. **生成脚手架并跑通基线**：运行 `python scripts/scaffold_plugin.py <目录> --name dsh-my-plugin`，进入目录先执行 `npm test && npm run build`。
3. **按需读文档实现能力**：仅加载当前需要的 `references/*.md` 实现 Host 与 Client 逻辑，处理 `engines.dsh`、`peerDependencies` 与安全清单检查。
4. **分级测试与 Web 验收发布**：依次完成 `node --test`、`dev-sandbox` 隔离网页调试与 `mock-llm` 全链路测试，最后在 Web 界面人工确认工具调用、页面渲染与深浅色主题，再打 `tgz` 或发布到 npm。

## 当前限制

- **运行版本门槛**：强依赖 `Node.js 22.19+` 或 `24+`，且最终插件质量必须在真实 `dsh` Web 界面完成验收。
- **历史案例与安装注意**：`assets/examples/weather-plugin/` 基于 `0.1.x` 构建链，目前已过时，仅作 API 思路参考；通过 `file:` / `link:` 安装插件本质是复制操作，改动源码后需重新安装才能生效。
- **开源许可说明**：`README.md` 声明项目采用 `MIT` 协议（案例目录 `assets/examples/dsh-seedance-studio/LICENSE` 含 `MIT` 文本），但仓库根目录暂未单设独立 `LICENSE` 文件。

## 链接

- 项目仓库：<https://github.com/liangdabiao/dsh-plugin-developer-skill>
- 技能定义：<https://github.com/liangdabiao/dsh-plugin-developer-skill/blob/main/SKILL.md>
- 收录来源：<https://linux.do/t/topic/3117676/8>
- 来源可见性：Linux.do 话题第 8 楼，可能需要登录或对应访问权限

## 备注

本页基于 Linux.do 话题 `3117676` 第 8 楼与 GitHub 原仓库 `README.md`、`SKILL.md` 及目录源码结构提炼而成，不保存帖子原文存档。
