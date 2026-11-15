---
name: claude-code-react-video-pipeline
description: 使用 Claude Code 与 React 逐帧渲染代码生成长视频（4 分钟 / 7,200 帧）的工程化工作流，包含 Contact Sheet 视觉词汇提取、7 段式动态设计 Brief、Skill 模板封装及语音优先的本地渲染流水线。
category: ai-agents
quality_score: 84
source_urls:
  - https://x.com/Vladic_ETH/status/2120823408870985780
authors:
  - "@Vladic_ETH"
date_collected: 2026-11-15
---

# Claude Code + React 程序化长视频生成工作流

## 适用场景（When to Use）
- 需要使用编程 Agent（如 Claude Code）批量、可复现地生成产品宣传片、数据纪录片或技术解说视频（16:9，纯 React 代码逐帧驱动，无需 After Effects 或手动时间轴）。
- 希望在普通消费级硬件（如 i5-13400F + GTX 1050 Ti）上离线完成高质量渲染，避免“让它酷一点”带来的随机抽卡结果。

## 核心原理 / 背景（Core Concept）
将视频定义为时间函数（每一帧由 React 代码确定性渲染），并通过**结构化 Brief + 可复用 Skill 目录 + 语音驱动时间轴**替代模糊提示词：
1. **视觉词汇提取**：先从参考视频切分 Contact Sheet（2 fps，每张 36 帧），提取可描述的镜头与版式词汇（如 dark stage、headline left、product window right、serif italic accent、不切镜的连续运镜）。
2. **Skill 固化风格**：将指令、可运行模板以及工具链（语音合成、静帧预览、渲染、交付）封装进 Skill 文件夹，一次沉淀风格，后续单条 Prompt 即可复用。
3. **语音优先同步**：先生成配音并计算每个词对应的帧号，动画直接挂载到词级时间戳上；修改文案即可自动重新对齐整条视频时间轴。

## 实操步骤（Step-by-Step）
1. **准备参考 Contact Sheet**：
   - 选取目标风格的参考视频，按 `2 fps` 抽帧并拼成每张 36 帧的 Contact Sheet。
   - 提炼画面结构、配色、排版与运镜词汇写入 Prompt，复刻“视觉词汇”而非直接照搬设计。
2. **编写 7 段式 Motion Brief（建议 1,000+ 词规范）**：
   - `role`（角色定位）
   - `context`（项目/产品背景）
   - `real material`（真实素材与数据）
   - `style`（从 Contact Sheet 提取的视觉风格）
   - `scenes with seconds`（逐秒拆分的分镜脚本）
   - `hard rules`（硬性约束与避坑规则）
   - `output`（分辨率、帧率 fps、总时长，如 16:9、4:00、7,200 帧）
3. **组织 Skill 文件夹**：
   - 在 Skill 目录中固化 `instructions`、基础 React 渲染模板以及 `voice` / `stills` / `render` / `delivery` 脚本工具。
4. **执行语音优先渲染循环**：
   - **逐句配音与缓存**：先生成语音并对每一句做独立缓存（修改某一句时只重生成该句），利用时间戳工具将每个词映射到具体帧号。
   - **静帧预检（Stills before render）**：正式渲染前，每个场景抽取 1 帧拼成预览表，几秒内排查构图与排版错误。
   - **后台渲染与成片质检**：在本地后台执行全量渲染（实测 i5-13400F + GTX 1050 Ti 渲染 2,350 帧片段约 6 分 46 秒，7,200 帧完整视频约 12 分 03 秒），输出接缝检查表（seams sheet）并将音频母带响度规范化至 `-14 LUFS`。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **在线 TTS 接口限流或 403 故障**：作者在本地 PC 调用 OpenRouter 免费语音服务遇到 `403` 中断；应配置本地离线兜底方案（如 `Kokoro` 离线语音合成 + `faster-whisper` 提取词级时间戳），确保流水线不中断。
- **盲目全量渲染浪费时间**：7,200 帧完整渲染耗时超过 12 分钟，务必先用单帧/接缝 Contact Sheet 肉眼确认构图和转场，再启动全量渲染。

## 验证方式（Verification）
- 检查生成的静帧表（每场景 1 帧）和接缝表（seams sheet）无文字重叠、裁切或画面错位。
- 确认成片帧数与目标时长严格匹配（如 30fps × 240s = 7,200 帧），音画词级同步准确且最终音频响度达标 `-14 LUFS`。

## 参考来源（References）
- 原帖：[@Vladic_ETH](https://x.com/Vladic_ETH/status/2120823408870985780)
