# sharpen

## 快速判断

`sharpen` 是 Lauren Tan（`@poteto`，前 Meta / Netflix / Cursor 工程师、React 核心团队成员，国内社区常称“土豆姐”）开源工作流套件 `pstack` 中的元技能（`MIT` 许可），位于 `cursor/plugins` 仓库的 `pstack/skills/sharpen/SKILL.md`。核心思想很精炼：**让任务变得更深，而不是更大（Make a task deeper, not bigger, then rewrite the prompt）**。当你只有一个粗糙想法、不确定如何让 Agent 真干出专业水准时，用 `/sharpen` 可以先逼出“顶尖同行怎么做、从哪份一手材料入手、用什么工具、凭什么客观证明做对了”，再重写成可直接实测执行的提示词。

## 适合场景

- **动手前防止 AI 敷衍交差**：面对“优化一下性能”“调研某方案”“重构这个模块”这类容易让模型浅尝辄止的需求，用 `/sharpen` 把任务拉回专家级深度。
- **把二手讨论拉回一手材料**：模型常默认直接汇总摘要或博客二手结论；`sharpen` 会要求明确指出本该直接读取的原始源码、日志、规格文档或基准数据。
- **区分可实测决策与产品偏好**：在复杂工程或调研启动前，明确让 Agent 自己通过原型或实验解决技术选型，而不是反过来用一堆待定技术问题打扰用户。

## 前置要求

- **初始任务描述**：一段你想做但还比较宽泛、粗糙的 prompt 或任务意图。
- **运行环境**：支持 `SKILL.md` 与 `/sharpen` 命令的 Agent 客户端（注意 `SKILL.md` 声明了 `disable-model-invocation: true`，需要用户显式调用 `/sharpen` 触发，不会在后台默默介入）。
- **零额外外部依赖**：纯通用提示词方法技能，不需要配置外部 API 密钥、Python/Node 脚本或 MCP 服务。

## 输入与输出

输入：

- 用户的原始粗糙提示词或模糊需求描述

输出：

- 针对该任务的四项深度诊断（顶尖同行未明说的关键做法、最原始的一手输入、具体方法与工具、独立于人机主观评价之外的外部客观验收依据）
- 重写完成的精准执行提示词：已内置“可实验验证的技术选择先做原型并用观测结果推荐，仅把无法实验的产品与偏好决定留给人”的要求

## 核心特色

- **极其克制，只用 10 余行撬动深度思考**：没有堆砌复杂套话或伪步骤，而是直击 AI 懒惰的四个根因（需求泛化、只看二手摘要、工具模糊、缺乏外部客观校验）。
- **明确追求“更深”而非“更大”**：不会替用户胡乱扩写无关功能或加长需求列表，只在当前目标之内把专业度与证据标准拧实。
- **可实验问题交给原型，不把技术纠结抛回给人**：要求重写后的 Prompt 主动用小原型和观测数据来选型，只把纯产品方向与审美/偏好留给人类。
- **生态背书扎实**：作为 `cursor/plugins` 下 `pstack`（共 60 个高质量工程技能）中独立通用性最高的一个入口技能，开箱跨技术栈、跨专业领域复用。

## 和相近技能的差异

- 与 [agents-progressive-disclosure](agents-progressive-disclosure.md) 相比：后者专注于整理和拆分仓库级常驻规则文件（`AGENTS.md` / `CLAUDE.md`）；`sharpen` 作用于单次具体任务启动前，把单条粗糙提示词重塑为深水区执行要求。
- 与 [qu-ai-wei](qu-ai-wei.md) 相比：`qu-ai-wei` 处理的是已经写好的简体中文文稿去 AI 味；`sharpen` 处理的是开工之前如何把提问和任务标准拔高到专家水位。

## 工作流程

1. **显式触发 `/sharpen`**：在会话中直接调用 `/sharpen` 并附上你的初步想法。
2. **输出四步深度诊断**：Agent 依次列明专家隐含动作、一手原材料来源、具体专业工具方法、外部客观验证手段。
3. **生成重写版 Prompt**：Agent 按以上四点重组生成一条严谨、聚焦、自带实测与偏好边界的提示词。
4. **审阅确认后执行**：核对提示词里的产品边界无误，直接让 Agent 按新 Prompt 开工并运行原型实测。

## 当前限制

- 因 `disable-model-invocation: true` 约束，不会主动自动匹配生效，必须由用户主动键入 `/sharpen` 调用。
- 本技能只负责重塑提示词和验收门槛，具体能不能拿到一手原始材料、跑通实验原型，仍取决于后续调用的工具和仓库环境本身。
- 重写后的执行提示词通常倾向读取原文件、运行基准测试或做对比原型，执行耗时与上下文消耗会比随口一问更高，不适合过于零碎的一次性问答。

## 链接

- 项目仓库（Cursor Plugins / pstack）：<https://github.com/cursor/plugins>
- 技能定义：<https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md>
- pstack 主页：<https://github.com/cursor/plugins/tree/main/pstack>
- 收录来源：<https://linux.do/t/topic/3311434/32>
- 来源可见性：Linux.do 话题推荐，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3311434` 第 32 楼推荐与 GitHub 官方仓库 `cursor/plugins` 下 `pstack/skills/sharpen/SKILL.md`、`pstack/README.md`、`pstack/LICENSE` 提炼而成，不保存帖子原文存档。
