---
name: holographic-3d-card-spec
description: 跨平台（Web CSS 3D/WebGL、SwiftUI、Compose、Flutter、Rust wgpu）3D 全息卡片交互与渲染工程规范：弹簧物理倾斜、光影 Foil/Glare、无障碍降级与高性能渲染约束。
category: frontend-ui
quality_score: 92
source_urls:
  - https://x.com/Kubai087/status/2121892403212964060
authors:
  - "@Kubai087"
date_collected: 2026-11-15
---

# 3D 全息卡片（Holographic Card）跨平台交互与性能工程规范

## 适用场景（When to Use）
- 为产品中的高价值身份/所有权卡片（会员卡、通行证、成就徽章、收藏卡、付费套餐卡）实现随指针/陀螺仪 3D 倾斜、全息箔片（Foil）反光、分层视差与正反面翻转效果。
- **克制原则**：当所有元素都在发光时，全息效果就失去了意义——**每个屏幕最多只对一张核心卡片使用**。

## 核心数学模型与物理参数（Standard Preset）

### 1. 3D 倾斜与弹簧物理（Tilt & Spring）
- 设指针在卡片内的归一化坐标为 $(f_x, f_y) \in [0, 1]$，映射为 $n_x = 2f_x - 1$，$n_y = 2f_y - 1$：
  - 目标角度：`rotateY = nx * 12deg`，`rotateX = -ny * 12deg`（父容器设置 `perspective: 1600px`）。
- 弹簧动力学（离开时产生轻微回弹过冲）：
  - `acceleration = 140 * (target - angle) - 15 * velocity`
- 预设档位参考：
  - **Quiet**：倾斜 `6deg`，弹簧 `120 / 18`（无明显过冲），静息微晃 `1–1.5deg`，悬停强度上限 `0.7`。
  - **Standard（推荐）**：倾斜 `12deg`，弹簧 `140 / 15`，静息微晃 `2–3deg`。
  - **Lively**：倾斜 `16deg`，弹簧 `180 / 12`（明显弹跳），静息微晃 `3–4deg`。
- 翻转弹簧（Flip）：Soft `55 / 9`、Standard `70 / 11`（推荐，约 0.8s 稳定）、Crisp `110 / 18`。

### 2. 无障碍与语义约束（Accessibility & Reduced Motion）
- **Reduced Motion**：开启系统减弱动态效果时，禁用倾斜、微晃与 3D 翻转动画（翻转改为瞬间切换或 `200ms` 淡入淡出），背景保持静止，仅可保留静态光照跟随。
- **语义与可读性**：卡片原本若是链接或按钮必须保持原语义；背面内容必须可通过键盘聚焦并被读屏器朗读；任意角度下文字对比度不得被高光（Glare）冲刷至不可读。

## Web 与跨平台高性能实现要点（Implementation by Platform）

### Web（DOM + CSS 3D + WebGL）
- **严禁将光照变量挂在父级**：将倾斜 `transform` 设在卡片自身，将光照 CSS 自定义属性**仅设在卡片表面（face）元素上**，绝不要设为父级可继承变量（否则每次指针移动都会触发整棵子树重算样式）。
- **独立合成层与零冗余写入**：
  - 高光（Glare）使用 2 倍尺寸图层通过 `transform` 移动。
  - 箔片（Foil）与内部视差图层使用 `will-change: transform`。
  - 仅绘制当前朝向用户的一面；所有数值由**单个 `requestAnimationFrame` 循环**驱动，数值未变化时跳过 DOM 写入。
- **流体背景（可选）**：采用 4 octave fBm 噪声二次域扭曲，**以 1/3 分辨率、30fps 在小尺寸 WebGL Canvas 中绘制再放大**，大幅降低 GPU 开销。

### 原生与跨端栈参考
- **iOS (SwiftUI)**：`rotation3DEffect` + `.blendMode(.colorDodge / .overlay / .multiply)` + `DragGesture` / `CMMotionManager`；可用 Metal `[[stitchable]] colorEffect` 单 Pass 绘制 Foil。
- **Android (Compose)**：`Modifier.graphicsLayer { rotationX; rotationY; cameraDistance = 12 * density }` + `Animatable` 弹簧；API 33+ 可用 AGSL `RuntimeShader`。
- **Flutter**：`Matrix4.identity()..setEntry(3, 2, 0.0006)..rotateX()..rotateY()` + `FragmentProgram`。
- **Rust (`wgpu` / Bevy / `egui`)**：单 Quad + Fragment Shader 计算 Foil、Glare 与边缘高光。

## 验收清单（Verification）
- 检查四角与中心位置：文字保持清晰可读，边缘高光不呈死板实线。
- 快速连续翻转：不同时显示正反两面，侧边厚度层无裂隙。
- 离开视口时零性能消耗；在中端手机上稳定跑满屏幕刷新率；已验证浅色/深色模式、键盘操作与 Reduced Motion。

## 参考来源（References）
- 原帖完整工程规范：[@Kubai087](https://x.com/Kubai087/status/2121892403212964060)
