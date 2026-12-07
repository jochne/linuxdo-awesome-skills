# dbx

## 快速判断

`dbx` 是 `t8y2` 开源的跨平台轻量数据库管理工具（Rust + Tauri，`Apache-2.0` 许可，体积约 `25 MB`），在支持 100+ 数据库与消息队列中间件的同时，原生内置了 **MCP Server**（`@dbx-app/mcp-server`）、**CLI + 官方 Agent Skill**（`skills/dbx/SKILL.md`）以及带签名和沙箱隔离的**插件生态**。AI 编程助手可以直接复用你已经在 DBX 里配好的数据库连接，在集中管控的权限边界内查表结构、跑 SQL 和生成 DBML 文档。

## 适合场景

- **AI 助手直连本地/自建数据库**：通过 `@dbx-app/mcp-server` 让 Claude Code、Cursor、Windsurf 等助手列出 DBX 连接、查看表字段并执行 SQL 或 Redis 查询，无需把数据库密码明文填进多个 Agent 配置文件。
- **Shell Agent 稳定取数与写 Schema 文档**：安装官方 `dbx` Skill 搭配 `dbx` CLI，使用稳定的 `--json` 输出与默认上限（`--limit 50 --timeout 10s`）安全探查库表结构或生成 DBML 文档。
- **跨库 + 中间件一站管理**：同时维护 MySQL、PostgreSQL、SQLite、Redis、MongoDB、DuckDB、ClickHouse、达梦等常见数据库以及 Kafka、RocketMQ、RabbitMQ、Nacos、etcd 等中间件控制台。
- **插件化扩展运维场景**：通过 `t8y2/dbx-store` 安装经签名校验、运行在独立沙箱 sidecar 里的 S3、Kubernetes、LDAP、SSH/SFTP 等插件，或用 Go/TypeScript SDK 自建插件。

## 前置要求

- **客户端或服务端**：需安装 DBX 桌面端（macOS Homebrew / Windows Scoop & WinGet / Linux Flatpak & Spark Store）、Docker Web 版或 `@dbx-app/cli`（`dbx` 命令）。
- **MCP 接入方式**：支持 `npx -y @dbx-app/mcp-server` 或官方独立二进制安装器；连接远程 Docker/Web 后端时需配置 `DBX_WEB_URL` 与登录密码 `DBX_WEB_PASSWORD`。
- **扩展驱动（按需）**：Snowflake、Trino、Hive、SAP HANA 等扩展类型需开启 Agent/JDBC 驱动配置。

## 输入与输出

输入：

- 已保存在 DBX 中的数据库连接与中心 MCP 策略设置
- 自然语言查询需求、SQL 语句、Redis 命令或 CLI 子命令（`dbx connections list`、`dbx query` 等）

输出：

- 面向 MCP 客户端的结构化库表元数据、SQL/Redis 查询结果，并支持直接在 DBX 桌面 UI 中打开指定表
- CLI 的 `--json` 结构化结果与 DBML / Schema 说明文档
- 桌面端虚拟滚动数据表与 CSV、JSON、Markdown、XLSX、INSERT 导出结果

## 核心特色

- **连接凭据集中托管，不向 AI 泄露密钥**：数据库连接和凭据由 DBX 统一读取（含系统钥匙串），`dbx connections list` 刻意隐藏敏感密码，MCP 助手无需接触连接串明文。
- **三档中央执行策略 + CLI 只读护栏**：在 DBX「设置 → MCP」中统一管理连接白名单与 `read_only`（只读）、`safe_write`（安全写）、`high_risk_write`（高危写）策略；CLI 默认强制只读，写操作与危险 DDL 须显式传入确认开关且严禁绕过。
- **内置 MCP Server 与官方 Agent Skill 双路径**：既可以直接走 `@dbx-app/mcp-server` 协议给 IDE/Agent 用，也可以通过 `dbx agent setup`（或 `skills/dbx/SKILL.md`）在支持 Shell 的 Agent 里离线安装规范指南。
- **签名沙箱插件生态**：区别于直接加载未审计脚本，DBX 插件包安装前强制验签并在独立 sidecar 沙箱中运行，配合 `npx @dbx-app/plugin-cli` 快速脚手架。

## 和相近技能的差异

- 与 [wps-mcp](wps-mcp.md) 相比：`wps-mcp` 接管本机 WPS 桌面端处理 Word/Excel/PPT 办公文档；`dbx` 专注于 100+ 数据库、消息队列中间件的 Schema 探测、受控查询、数据迁移及插件扩展。
- 与 [CLI-Anything](cli-anything.md) 相比：`CLI-Anything` 面向各类专业创作软件提供统一的 CLI 目录矩阵；`dbx` 是专注数据库与中间件领域的一体化工具，同时涵盖轻量桌面端、Web/Docker、MCP Server、CLI 及签名插件市场。

## 工作流程

1. **配置 DBX 连接与策略**：启动 DBX 桌面端或 Docker 版并建好数据库连接，在「设置 → MCP」设置可访问的连接白名单与默认权限档位（建议默认 `read_only`）。
2. **接入 MCP 或安装 CLI/Skill**：在 AI 助手中挂载 `@dbx-app/mcp-server`，或安装 `dbx` CLI 并启用官方 `dbx` Skill。
3. **诊断与只读探查**：由助手先执行 `dbx doctor --json` / `dbx connections list --json` 核对连接与表结构，再运行带超时与行数限制的只读查询或生成 DBML 文档。
4. **受控审批写入**：仅当用户明确审查并批准具体语句时，再按策略执行写入、结构变更或打开桌面端表视图。

## 当前限制

- 官方 `dbx` Skill（`skills/dbx/SKILL.md`）依赖本地已装可用的 `dbx` 二进制或运行中的 DBX Web/Desktop；未部署后端与 CLI 时仅加载 Skill 文本无法执行查库。
- Redis 命令与有状态多步操作不走 `dbx query` CLI，需在 DBX 工作区或 MCP 工具中完成；`dbx open` 必须依赖运行中的 DBX Desktop。
- 部分企业级数仓与小众数据库依赖 Agent/JDBC 组件或专用插件；涉及生产库写入与 DDL 操作时仍须遵循人工确认与数据库账号最小权限原则。

## 链接

- 项目仓库：<https://github.com/t8y2/dbx>
- 官方网站：<https://dbxio.com>
- 官方 Skill 定义：<https://github.com/t8y2/dbx/blob/main/skills/dbx/SKILL.md>
- MCP Server 说明：<https://github.com/t8y2/dbx/blob/main/packages/mcp-server/README.md>
- 收录来源：<https://linux.do/t/topic/3311434/9>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 9 楼推荐与 GitHub 原仓库 `README.zh-CN.md`、`skills/dbx/SKILL.md` 提炼而成，不保存帖子原文存档。
