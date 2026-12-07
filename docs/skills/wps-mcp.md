# wps-mcp

## 快速判断

`wps-mcp` 是由 `ELDment` 开源的跨平台 WPS Office MCP 服务端（PyPI 包 `wps-mcp`，45 个工具组、252 项操作）。它不直接解析或硬改 XML 文件，而是通过 COM 或内置自动化驱动接管本机 WPS Office，让 AI 直接编辑 Word（文字）、Excel（表格）、PowerPoint（演示）并导出 PDF 与预览图，适合写实验报告或修改复杂排版文档时避免格式错乱。

## 适合场景

- 你经常用 AI 撰写或修改实验报告、论文、制度文档，担心直接重写文件导致样式、页眉页脚、目录和表格格式崩溃。
- 你需要让 AI 在 WPS 表格中批量读写单元格、重算公式、设置条件格式/数据验证、更新图表或操作数据透视表。
- 你需要让 AI 在 WPS 演示中操作母版、版式、SmartArt、形状、动画，或检查并修复排版溢出。
- 你希望 AI 直接接管当前已打开的 WPS 文档窗口（Windows / macOS），并支持批量撤销分组和 PDF/图片导出核对。

## 前置要求

- **办公软件**：本机已安装 WPS Office 桌面版（Windows、Linux x86_64 或 macOS）。
- **Python 与包运行器**：Python 3.11+ 与 `uv` / `uvx`；Linux 端必须使用 CPython 3.11 并运行在 Qt5 与 X11 / XWayland 图形桌面会话中。
- **客户端接入方式**：本项目为 MCP Server，需在支持 MCP 的客户端配置 `mcpServers`（Windows/macOS 运行 `uvx wps-mcp@latest`，Linux 需传 `--no-config --python 3.11 wps-mcp@latest`），不包含标准 `SKILL.md`。
- **并发约束**：同一个 WPS 桌面实例应避免同时连接多个 MCP 服务；macOS 首次访问受限文件需先在 WPS 对话框中授予访问权限。

## 输入与输出

输入：

- 自然语言编辑指令、目标文档路径或已打开的 WPS 窗口上下文
- 可选本地模板、CSV 邮件合并数据源、图片/音视频资源与环境变量（如 `WPS_OFFICE_DIR`、`WPS_TEMPLATES_DIR`、`WPS_DRIVER_SOCKET`）

输出：

- 直接在原 WPS 文档 / 表格 / 演示文稿中生效的精细编辑结果（保留原样式、修订跟踪与撤销历史）
- 导出的 PDF 文件、单页预览图片或 Markdown 文本提取结果

## 核心特色

- **45 个工具组、252 项细粒度操作**：覆盖 WPS 文字（样式/分节/页眉页脚/修订批注/书签目录/脚注尾注/交叉引用/CSV 邮件合并）、WPS 表格（公式重算/排序筛选/条件格式/数据验证/图表/透视表）与 WPS 演示（母版/排版检查修复/连接线/自由形状/SmartArt/音视频/动画/放映）。
- **接管真实编辑器，保住原文档格式**：操作通过 WPS 原生进程接口完成，相比离线库直改文件更能保留复杂版式、宏/模板结构与可控的撤销分组。
- **跨平台三端覆盖**：Windows 依托 COM 接口能力最完整；macOS 自带内置自动化驱动，支持接管本机已打开窗口；Linux 支持由 MCP 管理的无窗口接管实例。
- **多实例与路径可配置**：支持多 WPS 进程检测（`wps_components/detect`）并通过 `WPS_DRIVER_SOCKET` 等环境变量精确绑定目标实例。

## 和相近技能的差异

- 与 `ppt-master`、`thesis-defense-pptx-skill`、`GordenPPTSkill`、`ref-to-pptx` 等演示制作技能相比：那些技能侧重“从大纲/参考稿/SVG **生成或套版输出 `.pptx` 文件**”；`wps-mcp` 是**通用办公软件运行时 MCP 控制器**，同时覆盖 Word 文字、Excel 表格与 PPT 演示三端，擅长在已有 WPS 文档中做精细增量修改与实时交互。
- 与 `CLI-Anything`、`bb-browser` 相比：`CLI-Anything` 将各类专业软件包装为 CLI 市场与工作流矩阵，`bb-browser` 接管真实 Chrome 登录态；`wps-mcp` 聚焦深度绑定 WPS Office 的高密度 252 项文档级原子操作。

## 工作流程

1. **准备环境**：安装 WPS Office 桌面版与 `uv`（Linux 准备 CPython 3.11 与图形桌面会话）。
2. **配置 MCP 客户端**：在客户端配置中添加 `"wps"` MCP 服务（Windows/macOS 用 `uvx wps-mcp@latest`，Linux 指定 `--python 3.11`）；如需绑定自定义目录或指定 WPS 进程，补充对应环境变量。
3. **连接或启动 WPS**：由 AI 检测并连接本机 WPS 实例（macOS 若提示找不到编辑器，先用 WPS 打开一个文档）。
4. **分模块操作与撤销保护**：在目标文档中执行文字、表格或演示修改，支持批量操作撤销分组。
5. **导出与核对**：调用 PDF 导出或页面预览能力输出成片结果并核验。

## 当前限制

- 本项目是 Python MCP Server，不提供可经 `skills-manager` 安装的标准 `SKILL.md` 包，须按 MCP 配置接入。
- 强依赖本机安装 WPS Office 桌面版，且同一 WPS 实例避免同时挂载多个 MCP 服务。
- 跨平台功能存在差异：Linux 不接管已打开的桌面窗口；macOS 暂不支持部分高阶功能（如演示放映控制、读取标题母版状态、连接线按方向选点、贝塞尔自由形状与节点编辑、SmartArt 节点编辑及读取图片透明色）；**图表数据修改**在 Linux/macOS 不可用、Windows 仅部分支持（要求保持既有分类数和系列数）。
- 部分能力受当前 WPS 客户端版本接口限制；网络图片插入需联网。
- 采用 `AGPL-3.0-only` 强传染性开源许可，将其用于网络服务或二次分发时需遵守 AGPL-3.0 义务。

## 链接

- 项目仓库：<https://github.com/ELDment/wps-mcp>
- PyPI 包：<https://pypi.org/project/wps-mcp/>
- 推荐来源：<https://linux.do/t/topic/3311434/3>
- 作者原帖：<https://linux.do/t/topic/3064793>
- 来源可见性：Linux.do 话题回复与原帖，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 3 楼推荐（`kihere` 推荐，提到常用于写实验报告防止 AI 改文档弄乱格式）、作者原帖 `3064793` 与 GitHub 原仓库 `README.md` 提炼而成。帖子原文只用于整理阶段理解用途与来源，不作为仓库存档保留。
