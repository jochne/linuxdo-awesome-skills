# Version 0.1.0

本文件只保留项目级关键契约与标准维护流程；公开收录口径见 [docs/collection-policy.md](docs/collection-policy.md)，逐条技能收录的工作日志与差异化备注见 [MAINTENANCE_LOG.md](MAINTENANCE_LOG.md)。

## Project Contracts

- **项目定位与工作目录**：以本地维护优先的 Linux.do 社区 skill 索引。项目路径 `/Users/xlzhao/Documents/Github 项目咨询/linuxdo-awesome-skills/`；Git 仓库根目录就在该目录内，所有 `git status`、提交和推送必须在此执行，禁止在父目录 `/Users/xlzhao/Documents/Github 项目咨询/` 操作。
- **在线入口与文档站**：GitHub Pages 自定义域名 `https://linuxdo-awesome-skills.tencents.ltd/`（README 入口名称使用“在线导航页面”）；Read the Docs 入口配置为 `.readthedocs.yaml` 与 `mkdocs.yml`，新增技能须同步更新 `mkdocs.yml` 导航与 `docs/index.md`。
- **数据与展示分层**：`data/skills/*.json` 是事实来源，`docs/skills/<id>.md` 保存单条详情，`README.md` 和 `index.html` 是面向最终读者的展示层。
- **结构化数据契约**：底层 JSON 字段名保持英文，对外内容默认中文；优先在现有 JSON 结构上演进，不创建平行台账文件。不再使用顶层 `status` 字段，改用 `verified_at` 与 `verification_sources`；`skill_description.display_label` 统一为 `description`。
- **收录与原文红线**：只收录 Linux.do 社区用户发布/推荐的 skill；帖子原文仅用于提炼用途、特色、流程与局限性，禁止收录原文或保存本地转录。来源链接可保留访问限制说明，但只允许放在 JSON 与详情页。
- **README 规范**：面向最终读者，只保留项目定位、网页入口、技能清单、分类导航与阅读说明；储备、编写过程、数据结构、发布计划等放入本文件或 `docs/collection-policy.md`。表格列服务筛选与跳转（不堆叠语义重复长列），不展示平台字段和 `status`；项目地址、Stars（Shields.io 徽章）与来源论坛（Linux.do favicon：`https://cdn3.ldstatic.com/optimized/4X/c/c/d/ccd8c210609d498cbeb3d5201d4c259348447562_2_32x32.png`）独立成列；`前置要求` 保持短语化，不写安装教程；简介可附原项目 `SKILL.md` frontmatter `description`（中文用原文，英文直译不提炼）。
- **静态页 `index.html` 规范**：高屏效比索引体验（卡片短、标签小、前置要求可扫读、限制只显一句提醒）；不展示 `draft`、`status`、平台字段或 Linux.do 来源权限提示（如 `Lv1`、`登录后可查看`）；除页内锚点外的跳转链接默认 `target="_blank" rel="noopener noreferrer"`；“详情”按钮当前指向 GitHub `blob/main` 渲染页，待 Read the Docs 确认可访问后再集中替换 `getRenderedDetailUrl`。
- **详情页规范**：`docs/skills/<id>.md` 至少讲清快速判断、适合场景、前置要求、输入输出、核心特色、和相近技能的差异、工作流程、当前限制、链接与备注。
- **校验命令**：`npm run check`（`scripts/validate.mjs`），提交前必跑，覆盖 JSON 解析、必填字段、README/静态页/详情页数量一致、本地链接、读者视图禁用词与内联 JS 语法。

## Maintenance Workflow

新增技能时按以下顺序执行：

1. 阅读 Linux.do 来源和原 GitHub 项目，优先确认 README、`SKILL.md`、示例、限制、许可证或特殊前置要求。
2. 新增 `data/skills/<id>.json`。字段至少包含 `id`、`name`、`author`、`repository`、`detail_page`、`verified_at`、`verification_sources`、`source`、`tags`、`one_liner`、`prerequisites`、`skill_description`、`use_cases`、`summary`、`workflow`、`limitations`、`notes`。
3. 新增 `docs/skills/<id>.md`，覆盖快速判断、适合场景、前置要求、输入输出、核心特色、和相近技能的差异、工作流程、当前限制、链接、备注。
4. 更新 `README.md` 技能清单和对应分类简介（面向最终读者，不写维护过程、不放帖子原文）。
5. 更新 `index.html` 的 `skills` 数组、筛选标签、统计数字与 `collectionDates`（不展示来源权限提示）。
6. 更新 `mkdocs.yml` 和 `docs/index.md`，确保文档站包含新增技能详情页。
7. 更新 `MAINTENANCE_LOG.md` 的收录维护记录，尤其记清来源与核验依据、与相近技能的差异化定位、不可忽略的授权/商业限制及来源访问限制。
8. 更新 `CHANGELOG.md`。
9. 运行 `npm run check`，必要时用浏览器打开 `index.html` 做冒烟检查。
10. 校验通过并在本仓库完成本地提交后，默认直接推送 `origin/main`（`git push origin main`）发布线上；仅当用户明确要求“暂不推送”时跳过。
11. 若收录项目包含标准可安装 `SKILL.md`，默认通过 `~/.skills-manager/bin/skills-manager-cli skills install --git <repo_url>` 导入本机、投放至五端（`codex`、`claude_code`、`workbuddy`、`zcode`、`antigravity`）并在 `~/.skills-manager/技能维护日志.md` 追加记录（不含 `SKILL.md` 的框架/工具类条目跳过本机安装并在回复中说明）。

## Pre-Commit & Release Checklist

- `npm run check` 与 `git diff --check` 通过。
- `git status --short` 确认无 `.DS_Store`、`.playwright-mcp/`、截图、临时文件或帖子全文转录。
- 确认 `README.md` 和 `index.html` 不包含 `draft`、`status`、平台字段或 Linux.do 权限提示。
