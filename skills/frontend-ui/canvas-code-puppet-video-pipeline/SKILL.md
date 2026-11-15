---
name: canvas-code-puppet-video-pipeline
description: 使用单文件 HTML5 Canvas（~1,400 行纯代码）+ Web Audio API 合成音效 + Headless Chrome 逐帧截图与 ffmpeg 合成无视频模型、零素材的动画短片工作流。
category: frontend-ui
quality_score: 79
source_urls:
  - https://x.com/consumerxai/status/2121887421641941310
authors:
  - "@consumerxai"
date_collected: 2026-11-15
---

# 纯代码 HTML5 Canvas 骨骼木偶动画与音频合成视频流水线

## 适用场景（When to Use）
- 需要用零视频生成额度（zero video credits）、零外部图片/音频采样，纯靠编码 Agent 在 1 小时内制作风格化动画宣传片或故事短片。
- 希望完全通过代码精确控制角色动作、镜头运动、光影层次与音效节奏。

## 核心原理 / 背景（Core Concept）
将整部动画收口到一个约 1,400 行的单文件 HTML（纯 Canvas，无图片资源、无视频模型）：
- **代码骨骼木偶（Code Puppets）**：用关节角度骨架（skeleton of joint angles）表示角色，通过姿态插值与正弦波（sine wave）驱动跑步等周期动作。
- **手绘感（Anime Feel）**：角色按每秒 15 帧（15 drawings/s）更新姿态，同时保持相机平滑移动，配合每帧轻微抖动的描边线条（wobbly ink lines）与挤压拉伸（squash and stretch）制造手绘质感。
- **纯代码光影与合成音效**：用全局紫色叠加层营造夜色，为台灯、电视和路灯叠加发光层（glow layers）；背景音乐与音效（如 lofi、唱片刮擦、追逐鼓点、咀嚼与金币声）全部在浏览器内通过 Web Audio 实时合成，零外部音频采样。

## 实操步骤（Step-by-Step）
1. **提取品牌素材与撰写逐秒剧本**：
   - 让编码 Agent 读取代码库提取品牌色、Logo 等基础信息，按秒撰写完整分镜故事线。
2. **构建单文件确定性绘图函数**：
   - 将整个渲染封装为单个 HTML 文件（仅 Canvas），暴露一个可接收任意时间/帧号 `t` 的渲染函数（one function draws any frame）。
3. **加入静帧自检闭环**：
   - 在全量导出前，让 Agent 抽取关键静帧图片自行检查构图、遮挡与比例问题，结合人工 1–2 轮反馈快速修正。
4. **Headless Chrome 抽帧 + `ffmpeg` 合成**：
   - 通过 Headless Chrome 步进调用绘图函数，逐帧导出全部画面（例如 750 帧），再交由 `ffmpeg` 与合成音轨封装为 `.mp4` 成片。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **不要直接让模型“盲渲染”整条视频**：角色关节角度与叠加光效极易在特定角度穿帮，必须坚持“先导静帧检查、修完再全量渲染”。
- **帧率分层**：角色动作维持在 15fps 配合平滑的相机位移（如 30/60fps），比角色与相机同频抽帧更具动画质感。

## 验证方式（Verification）
- 确认单文件 HTML 可直接在浏览器中按任意帧号 `t` 确定性重现画面。
- 校验 Headless Chrome 导出的总帧数（如 750 帧）完整无丢帧，且 `ffmpeg` 合成后的 MP4 音画同步。

## 参考来源（References）
- 原帖：[@consumerxai](https://x.com/consumerxai/status/2121887421641941310)
