---
name: agent-desktop-accessibility-tree
description: 使用 Vercel Labs 开源的 Rust 工具链 agent-desktop，通过操作系统无障碍树（Accessibility Tree）而非易碎的屏幕截图与像素坐标来稳定操控桌面应用。
category: ai-agents
quality_score: 86
source_urls:
  - https://x.com/0xpipimd/status/2121900514614837471
  - https://github.com/vercel-labs/agent-desktop
authors:
  - "@0xpipimd"
date_collected: 2026-11-15
---

# `agent-desktop`：基于操作系统无障碍树的桌面操控方案

## 适用场景（When to Use）
- 构建 Computer-Use AI Agent 操控 macOS、Windows 或 Linux 桌面软件。
- 传统基于“截图 + 像素坐标点击”的方案因窗口移动、布局变化或屏幕缩放（DPI Scaling）而频繁点偏时。

## 核心原理（Core Concept）
`agent-desktop` 使用 Rust 编写，分别对接三大桌面系统的原生无障碍接口，将界面控件暴露为结构化 JSON：
- **macOS**：Accessibility APIs
- **Windows**：UI Automation
- **Linux**：AT-SPI

支持在不移动物理鼠标、不抢占窗口焦点的情况下通过无障碍 API 执行交互，并能检测界面变化导致的过期元素引用（stale element references）。

## 标准执行循环（Observe → Reference → Act → Verify）
1. **Observe**：读取目标应用的无障碍树，发现按钮、输入框、菜单等可用控件。
2. **Reference**：为当前 UI 快照中的可操作元素分配结构化引用标识符。
3. **Act**：基于元素引用（而非屏幕坐标）执行点击、输入或修改状态。
4. **Verify**：再次读取界面无障碍树，验证操作结果是否符合预期。

提供 CLI 与 C 语言动态库两种交付形态，便于嵌入现有 Agent Harness（推理与决策仍由上层 Agent 负责）。

## 局限与注意事项（Pitfalls & Gotchas）
- 依赖目标桌面应用正确暴露无障碍信息；对于自绘 UI（如部分游戏、未接入无障碍树的 Canvas/Electron 自定义控件），仍可能需要回退到基于截图的视觉交互。

## 参考来源（References）
- 项目仓库：[vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop)（Apache 2.0 License）
- 原帖解析：[@0xpipimd](https://x.com/0xpipimd/status/2121900514614837471)
