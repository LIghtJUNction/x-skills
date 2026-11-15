---
name: expo-exact-agent-ui-runtime
description: 使用 Expo 开源的 Exact 框架构建由声明式 Contract 语言与 Rust/Taffy 原生渲染驱动、内置确定性 Agent 控制接口的跨平台应用。
category: frontend-ui
quality_score: 73
source_urls:
  - https://x.com/AIchanyi/status/2120988505429901347
  - https://github.com/expo/exact
authors:
  - "@AIchanyi"
date_collected: 2026-11-15
---

# Expo Exact：面向 AI Agent 自主构建与验证的跨平台原生 UI 运行时

## 适用场景（When to Use）
- 希望让 AI Agent 在无人值守状态下自主完成跨平台应用（Web、macOS、iOS、Linux）的构建、运行、截图观察与确定性交互测试。
- 需要极低冷启动延迟（目标 100 ms p50）、首帧前零业务 JavaScript 执行，且在桌面/移动端不依赖 WebView 或 JS Bridge 的实验性架构探索。

## 核心原理 / 背景（Core Concept）
Exact（`expo/exact`）的核心目标不是传统的“一次编写、多端套壳”，而是将应用构建与验证界面一等公民地暴露给 AI Agent：
- **声明式 UI + 强类型逻辑**：界面使用小型声明式语言 **Contract** 编写，数据逻辑交由 TypeScript 或 Rust 处理。
- **多端原生编译与渲染**：
  - **Web**：编译为约 20 KB 运行时驱动的真实 DOM 与 CSS。
  - **macOS / iOS / Linux**：由 Rust Runner 执行同一编译计划（Plan），使用经过修补的 **Taffy** 按 CSS 规则计算盒模型布局，再由 **AppKit、UIKit、CoreText、wgpu** 直接绘制；底层结合 Hermes bytecode，UI 侧无 WebView、无 JS Bridge，首帧前不执行业务 JavaScript（目标冷启动到可交互首帧 100 ms p50，单行改动到呈现 100 ms p50）。
- **Agent 原生操作面与确定性时钟**：通过统一的 `scripts/agent.mjs` 在 Web、macOS、iOS 模拟器/真机与 Linux 上暴露 `tree`、`screenshot`、`tap`、`type`、`state`、`layout`、`logs`、`clock`、`prefer`、`perf` 接口。其中**时钟归 Agent 控制（Clock Set）**，两次操作之间画面不会自行推进，等待动画只需显式推进时钟。

## 实操步骤（Step-by-Step）
1. **编写界面与逻辑**：
   - 使用 Contract 声明 UI 结构，使用 TypeScript 或 Rust 编写数据逻辑。
2. **结构化构建与源码映射诊断**：
   - 运行 `Contract build --json` 获取带稳定 ID 与源码区间的结构化诊断信息；通过 Source Map 可将屏幕节点直接映射回声明它的源码行。
3. **Agent 驱动交互与跨端测试**：
   - 通过 `scripts/agent.mjs` 调用 `tree`、`screenshot`、`tap`、`type`、`state`、`layout`、`logs`、`clock`、`prefer`、`perf` 等原语在不同宿主上检查并操作应用。
   - 在 `app.test.contract` 中基于上述原语编写测试，切换宿主平台（Web / macOS / iOS / Linux）时无需重写测试逻辑。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **Pre-1.0 极早期阶段**：设计每日都在变化，**无 API 稳定性、无向后兼容性、无迁移指南**，仓库本身处于重构迭代中，不建议直接用于要求长期稳定的生产业务。
- **平台布局差异**：未明确声明的呈现效果交由各平台默认处理，与浏览器布局存在偏差的原因需要逐一排查登记。

## 验证方式（Verification）
- 执行 `Contract build --json` 确认无诊断错误且 Source Map 节点 ID 稳定。
- 通过 `scripts/agent.mjs` 在目标宿主上运行 `app.test.contract`，使用 `clock` 与 `screenshot` / `tree` 验证交互与首帧渲染。

## 参考来源（References）
- 原帖解析：[@AIchanyi](https://x.com/AIchanyi/status/2120988505429901347)
- 开源仓库：[expo/exact](https://github.com/expo/exact)
