# glm-image-skills

## 快速判断

`glm-image-skills` 是由 `liangdabiao` 开源的三件套视觉分析与风格复刻 Skill 集合，核心理念是“**模型看图，脚本画板**”：

1. **`photo-visual-id`（照片视觉身份证）**：丢进 1 张照片或插画，产出 `3840×2160`（16:9）可视化视觉分析板，包含原图标注、构图线稿与机位、关键细节放大、光影色彩、真实采样的六色 HEX 以及中英文反推提示词。
2. **`image-style-distill`（图片风格蒸馏）**：丢进 1–3 张同画风参考图，蒸馏出 `4800×3200`（3:2）风格蒸馏板与可复用风格档案（中文锚定段、负面约束、场景配方及量化指纹依据）。
3. **`style-video-episode`（风格视频成片）**：拿蒸馏好的画风加一个故事，走“时间轴分镜 → 关键帧定妆照 → MiniMax-H3 全参考（`@ImageN`）”，出一集 3:4 竖版快切短视频。

## 适合场景

- 你看到一张优秀摄影、插画或电商图，想系统搞懂它的构图、光影与配色并反推出可复现提示词。
- 你手头有 1–3 张想长期复用的画风参考图，希望蒸馏成稳定不跑偏的中文风格提示词与风格档案，供电商图、社媒组图或绘本连续出图。
- 你厌倦了让生图模型自己拼“提示词分析板”导致的篡改原图、编造色号或把汉字写花，需要确定性脚本把原图、真实 HEX 色块和汉字精准排进 4K 大板。
- 你想把同一套蒸馏画风进一步做成动漫感快切短视频。

## 前置要求

- **大模型能力**：需具备较强的视觉理解与看图判断能力（作者在帖子中实测推荐 GLM-5.4 同级别）。
- **Python 与字体环境**：看图画板类（前两项）需要 Python 3.9+、`pillow`、`numpy`（`photo-visual-id` 建议装 `opencv-python` 使线稿更干净），以及本机中文字体（优先 Noto Sans / Serif SC，其次微软雅黑、苹方）。
- **输入文件**：需要本地图片文件路径（不能只在对话里粘图）。
- **视频出片额度**：仅使用 `style-video-episode` 时需要付费生图和 MiniMax-H3 视频生成额度（默认 480p，12 积分/秒）；仅做分析板和风格蒸馏无需生图额度。

## 输入与输出

输入：

- `photo-visual-id`：1 张本地照片或插画文件路径
- `image-style-distill`：1–3 张同风格本地参考图
- `style-video-episode`：已蒸馏风格档案 + 故事或题材创意

输出：

- `photo-visual-id`：`3840×2160` 视觉身份证分析板 + `analysis.json`
- `image-style-distill`：`4800×3200` 风格蒸馏板 + `distill.json` + 「百图斩」格式中文风格档案（含锚定段、负面约束、场景配方）
- `style-video-episode`：时间轴分镜、风格锁定关键帧与 MiniMax-H3 全参考成片视频

## 核心特色

- **模型看图、脚本画图，绝不用生图模型画板**：视觉理解与总结由大模型写进 JSON，版式、裁切放大、真实 PIXEL 取色、线稿提取与中文排版全部交给确定性 Python 脚本，杜绝原图被重绘、色号瞎编或汉字崩坏。
- **量化指纹与证据优先**：`fingerprint.py` 先实测明度分布、饱和度与主色板；板上的每条结论要求基于图片可见证据，推测项明确标出推测语气。
- **QC 质检闭环**：渲染脚本会自动检查文字溢出、条目数量、必备句（五个必备句、`{ratio}`、名字纪律）以及主观判定与实测数据的矛盾，模型看预览图按 warnings 修正重渲染（通常 2 轮收敛）。
- **三件套松耦合接力**：既可单独安装使用任意一个子 skill，也能“视觉身份证看图 → 风格蒸馏建档 → 风格视频出片”串联接力；成片阶段内置严格付费确认纪律（方案报批与每阶段人工审图）。

## 和相近技能的差异

- 与 `gc-minimal-zine-poster-v0-3`、`photo-abstract-editorial`、`gathered-scenes-zine-skill` 相比：那三项专注于把内容或照片直接创作为**纸刊风格海报或编辑双联画**，自带特定纸刊美学；`glm-image-skills` 主打**通用视觉拆解、风格蒸馏建档与确定性 4K 信息板渲染**（不替你生成风格海报，而是提取可复用的风格档案），并可扩展到视频出片。
- 与 `seedance-storyboard-generator-realman`、`smy-seedance-storyboard` 相比：前两者分别面向 Seedance 真人写实短剧与上美影固定手绘风格短剧；本仓库的 `style-video-episode` 负责把**任意已蒸馏画风**通过关键帧 + MiniMax-H3 `@ImageN` 全参考做成快切短视频。

## 工作流程

1. **安装与准备**：部署需要的子 skill（`photo-visual-id` / `image-style-distill` / `style-video-episode`），准备 Python 依赖（`pillow`、`numpy`、`opencv-python`）与本地图片。
2. **客观预处理**：运行 `prep.py` 或 `fingerprint.py`，生成带坐标网格的辅助图、真实配色候选与量化视觉指纹。
3. **模型看图生成 JSON**：大模型读取辅助图与规范，完成构图/光影/配色/风格骨架拆解，写入 `analysis.json` 或 `distill.json`。
4. **脚本渲染与 QC 自修**：运行 `render.py` 绘出 4K 大板并检查 QC 报告，按 warnings 修正 JSON 并重渲染直至收敛。
5. **可选视频接力**：若需成片，切入 `style-video-episode` 先写分镜、确认费用预算、逐拍生成关键帧并由用户亲自审图，再提交 MiniMax-H3 `@ImageN` 全参考出片。

## 当前限制

- 分析准确度与风格还原度高度依赖视觉大模型的识图能力，较弱模型容易漏掉笔触、光位或构图细节。
- 看图与画板脚本必须提供本地文件路径及 Python（`Pillow` / `numpy`）和本机中文字体环境。
- `image-style-distill` 只输出风格层中文提示词与档案，不直接替用户生成最终业务图；`style-video-episode` 不带成品执行脚本，需在运行时按 `references/recipes.md` 现写现用并消耗付费生图/视频积分。
- README 声明代码部分采用 MIT 许可，但仓库根目录未放置独立 `LICENSE` 文件，且示例目录含第三方演示素材（百图斩配图与 CC0 照片），商用或二开时需注意区分代码与素材边界。

## 链接

- 项目仓库：<https://github.com/liangdabiao/glm-image-skills>
- 收录来源：<https://linux.do/t/topic/3308185>
- 来源可见性：Linux.do 话题，当前可公开访问

## 备注

本页基于 Linux.do 话题 `3308185` 与 GitHub 原仓库 `README.md` 及三个子 skill（`photo-visual-id`、`image-style-distill`、`style-video-episode`）的 `SKILL.md` 提炼而成。帖子原文只用于整理阶段理解用途、特色、流程和局限性，不作为仓库存档保留。
