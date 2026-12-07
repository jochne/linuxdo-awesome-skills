# codebase-memory-mcp

## 快速判断

`codebase-memory-mcp` 是 `DeusData` 开源的**纯 C 本地代码智能知识图谱 MCP 服务端**（`MIT` 许可，论文 [arXiv:2603.27277](https://arxiv.org/abs/2603.27277)）。它内嵌 164 种 tree-sitter 语法解析器、SQLite 持久化图数据库与 Hybrid LSP 类型解析，**不需要 Docker、外部语言运行时或第三方大模型 API 密钥**，就能把源代码、文档/PDF 与 Docker/K8s/Terraform/CI 基础设施编织为本地图谱，暴露 **17 个 MCP 工具**及可选浏览器可视化界面 **CBM Lens（open beta v0.0.1）**。

## 适合场景

- **大型仓库毫秒级查结构与调用链**：面对跨越多目录或跨服务的陌生项目，快速查明某函数的上下游调用者、数据流与模块热点，避免 Agent 逐个读取整份源码文件浪费上下文。
- **改代码前评估爆炸半径与关联测试**：借助 `detect_changes` 将 Git diff 映射为受影响符号与风险分级，配合实验性 Smart CI 缩小测试范围。
- **把云原生与构建配置连回源码**：通过 `trace_path` 的 `topology` / `deploy` / `run` 模式，顺着 Kubernetes、Helm、Terraform/OpenTofu、Dockerfile、Make 与 CI 任务反查到底层容器启动代码与环境变量。
- **可视化看图谱并沉淀架构决策**：启动本地 CBM Lens 浏览架构地图、热点扇入与覆盖缺口，并用 `manage_adr` 精细维护 ADR 文档章节。

## 前置要求

- **原生可执行文件**：在 macOS / Linux / Windows 安装 `codebase-memory-mcp`（提供一键脚本、预编译压缩包、Nix Flake 与 AUR `codebase-memory-mcp-bin`），纯 C 单二进制零语言运行时依赖；项目中不含单独可拆装的 `SKILL.md`。
- **MCP 客户端或命令行**：官方安装器支持 46 种自动或条件客户端集成（含 Claude Code 插件市场、Codex、Cursor、Windsurf 等），也支持脱离客户端直接通过 `codebase-memory-mcp cli` 调用。
- **无外部 LLM 密钥门槛**：全量索引与图谱查询均在本地离线运行；只有在浏览器端 CBM Lens 显式开启本地代码问答时才会按需下载端侧模型。

## 输入与输出

输入：

- 目标仓库路径（支持同步或守护进程后台异步建索引）与忽略规则配置（`.codebase-memory.json`）
- 图谱检索正则 / glob 条件、调用链追踪方向与模式、类 Cypher 只读查询、Git diff 或运行期跟踪数据

输出：

- 本地持久化 SQLite 代码知识图谱（节点、调用/依赖/部署关系边及 ADR 副库 `<db>.adr.db`）
- 分页紧凑返回的结构化符号位置、源码片段、文件大纲、调用树（含自递归/环标记）、爆炸半径报告与双快照对比差异
- 本地 Web 可视化界面 CBM Lens（架构俯视图、源码阅读器、Galaxy 图谱、覆盖诊断与 ADR 管理）

## 核心特色

- **纯 C 零运行时 + 极速索引与查询**：所有解析语法（164 种语言与配置格式）直接编入 C 二进制。官方在 Apple M3 Pro 实测：Linux 内核（2800 万行代码、7.5 万文件）全量索引约 3 分钟，Django 全量约 6 秒；Cypher 关系查询低于 1 毫秒，5 层调用链追踪低于 10 毫秒，并具备面向超大仓库的内存溢写机制。
- **17 个 MCP 工具连通代码、文档与基础设施**：除 `search_graph`、`trace_path`、`detect_changes`、`query_graph` 与 `compare_graphs` 外，还能索引 Markdown/PDF 文档并连通容器镜像、K8s 路由与 CI 部署脚本；`manage_adr(mode='set_sections')` 支持按 `## 标题` 字节级保真局部更新文档。
- **守护进程异步索引与自动热同步**：活跃 MCP 会话成功索引项目后可启用 Git 轮询自适应自动同步；耗时较长的大仓库可通过 `async: true` 在后台守护进程持续构建，不因编辑器单次工具调用超时被取消。
- **CBM Lens Beta 与供应链四重验真**：发布产物同时提供 VirusTotal 全扫描报告、GitHub Actions SLSA Level 3 构建溯源、Sigstore cosign 无密钥签名与 `checksums.txt` SHA-256 校验（另有实验性 Smart CI 变更影响测试筛选）。

## 和相近技能的差异

- 与 [graphify](graphify.md) 相比：`graphify` 依托 Gemini API 与 Neo4j，突出图片/PDF/视频等多模态资料与 GraphRAG 问答；`codebase-memory-mcp` 专注代码工程、文档与云原生基础设施图谱，纯 C 本地 SQLite 运行，零外部数据库与 API 开销。
- 与 [write-notes-like-deepseek](write-notes-like-deepseek.md) 相比：后者聚焦在仓库 `.agents/notes/` 下随代码同步提交人类可读的工程决策笔记与门禁；`codebase-memory-mcp` 侧重自动抽取并实时维护全库符号/调用/部署关系图谱及 ADR 副库。

## 工作流程

1. **安装原生二进制**：运行官方脚本（macOS / Linux 可加 `--skip-config` 跳过自动改写各客户端配置）或经 `nix` / `yay` /预编译包安装，并校验 SHA-256。
2. **建立项目图谱**：在客户端触发 `index_repository`（大仓库建议先启动 `codebase-memory-mcp daemon start` 并传 `async: true`，用 `index_repository(..., status: true)` 轮询进度）。
3. **摸清全局脉络**：先调 `get_graph_schema` 确认节点边标签定义，再用 `get_architecture` 查看语言、热点、聚簇与 ADR。
4. **精准下钻与变更评估**：使用 `search_graph` / `search_code` / `get_file_outline` 定位目标，用 `trace_path`（含 `calls`、`data_flow`、`cross_service`、`topology`、`deploy`、`run` 六类模式）与 `detect_changes` 分析上下游影响，再以 `get_code_snippet` 按全限定名精准取代码。
5. **按需打开可视化界面**：运行 `codebase-memory-mcp daemon start --open --port=9749` 在浏览器查看 CBM Lens 架构图与热点诊断。

17 个 MCP 工具速查：索引组（`index_repository`、`list_projects`、`delete_project`、`index_status`、`check_index_coverage`）；查询与决策组（`search_graph`、`trace_path`、`detect_changes`、`query_graph`、`get_graph_schema`、`compare_graphs`、`get_code_snippet`、`get_file_outline`、`get_architecture`、`search_code`、`manage_adr`、`ingest_traces`）。

## 当前限制

- 属于原生编译二进制与 MCP 服务端，不提供单独可经 `skills-manager` 安装的 `SKILL.md` 包；直接运行默认安装脚本会写入本机 46 种已检测到客户端的配置文件。
- 对超大型代码库执行阻塞式同步 `index_repository` 容易被客户端超时中断，需启动守护进程并使用 `async: true` 模式。
- Smart CI 目前主要针对受支持的 C/C++ 测试体系（属于实验性特性），CBM Lens 亦处于 `open beta v0.0.1` 阶段。
- Windows 预编译未签名程序可能触发 Defender / SmartScreen 误报，安装时需核对发布说明中的哈希与扫描记录。

## 链接

- 项目仓库：<https://github.com/DeusData/codebase-memory-mcp>
- 最新发布页：<https://github.com/DeusData/codebase-memory-mcp/releases/latest>
- 安全策略：<https://github.com/DeusData/codebase-memory-mcp/blob/main/SECURITY.md>
- 论文地址：<https://arxiv.org/abs/2603.27277>
- 收录来源：<https://linux.do/t/topic/3311434/109>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 109 楼推荐与 GitHub 原仓库 `DeusData/codebase-memory-mcp` 的 `README.md`、`LICENSE` 提炼而成，不保存帖子原文存档。
