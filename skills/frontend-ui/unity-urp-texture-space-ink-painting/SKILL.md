---
name: unity-urp-texture-space-ink-painting
description: 在 Unity 6.3 URP 中使用基于 RenderTexture 的纹理空间绘制（Texture-Space Painting）替代平面 Decal，实现贴合曲面、持久保留且带法线/高度/流淌效果的着色方案。
category: frontend-ui
quality_score: 89
source_urls:
  - https://x.com/vidar_0208/status/2121830675456090581
  - https://github.com/vidar0208/vidar-game-lab/tree/main/Assets/Techniques/texture-painting
authors:
  - "@vidar_0208"
date_collected: 2026-11-15
---

# Unity URP 纹理空间持久绘制与流淌效果实战

## 适用场景（When to Use）
- 需要在游戏整个会话期间持久保留表面痕迹（如墨水、泥浆、焦痕、积雪等），而非几秒后销毁的临时贴花。
- 表面包含球体、圆柱、扭曲柱体等曲面网格，使用平面 Decal（Quad）会在边缘凸出穿帮，且每次命中都增加额外 Draw Call。
- 目标网格拥有干净、**无重叠**的 UV 布局。

## 核心原理 / 背景（Core Concept）
传统 Decal 在曲面边缘容易穿帮且随数量线性增加 Draw Call；纹理空间绘制（参考 EsProgram 的 InkPainter）将绘制信息直接写入对象自身的 `RenderTexture`：
1. **独立 RenderTexture**：每个可绘制对象在初始化时从基础纹理复制一份专属 `RenderTexture`，材质改用该纹理渲染。
2. **射线命中与 UV 空间涂抹**：命中时对 `MeshCollider` 发起射线检测获取命中点 UV，随后运行绘制 Shader 扫描整张纹理；将命中点周围旋转矩形内的像素按笔刷形状与颜色混合，其余像素原样透传（通过临时纹理 ping-pong 复制回写）。
3. **法线、高度与流淌（Drip）管线**：同一笔刷印记同步写入法线贴图（产生受光凸起边缘）与高度贴图；对于需要流淌的表面，每帧执行一次 Drip Pass（像素向上采样并在墨水足够厚时向下拉取），再通过两个转换 Pass 将高度图转为颜色与法线。

## 实操步骤（Step-by-Step）
1. **合并重写为单 Pass URP Shader**：
   - 参考 `vidar-game-lab` 仓库实现，在 Unity 6.3 URP 中将原有的 paint、normal、height、drip 与转换逻辑整合为单个 URP Shader（各阶段对应独立 Pass），保持相同的混合数学逻辑。
2. **为可绘制网格分配独立 UV 与纹理分辨率**：
   - 确保每个可绘制网格使用不重叠的自定义 UV 布局（例如按实际物理尺寸匹配纹理分辨率：8 x 4.5 m 墙面使用 `2048 x 1152`，约 4 mm/像素；地面 `2048 x 2048`；球体与木桶 `1024 x 512`；柱体 `512 x 1024`；面板 `1024 x 1024`）。
3. **将 UV 偏移换算为物理米（Meters）再做笔刷测试**：
   - 若直接按 UV 单位计算笔刷尺寸，非正方形网格（如 8 x 4.5 m 墙面挤入 1x1 UV 方格）会导致方形笔刷被拉伸。需在笔刷判定前将 UV 偏移量换算为实际米制尺寸。
4. **执行双缓冲 Ping-Pong 绘制**：
   - 每次盖章（Stamp）对每张贴图执行两次拷贝：经 Paint Shader 写入临时 `RenderTexture`，再拷回对象纹理（作者实测视频中处理了 141 次 32~76 cm 宽的笔刷印记，4 种程序化生成笔刷附带匹配的法线与高度图）。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **内置 Cube UV 重叠陷阱**：Unity 内置 Cube 将六个面映射到同一块 0-1 UV 区域，命中一面会导致六个面同时被涂色；必须使用无重叠的自定义 UV 网格。
- **UV 接缝截断**：球体等网格在 `u = 1` 与 `u = 0` 处存在 UV 接缝，靠近接缝的印记会被直线切断，除非在接缝两侧同时绘制。
- **跨边缘/棱角中断**：单次射线检测仅返回一个 UV 坐标，因此应顺着棱角流到相邻面的墨水会在边缘处停止。
- **显存占用**：每个可绘制对象都要维护一套独立贴图，仅 `2048 x 1152` 墙面单张贴图即占用 `9.4 MB` 显存，且分辨率固定。
- **流淌速率与帧率耦合 & 颜色覆盖**：Drip Pass 每帧移动固定距离，因此流淌速度取决于帧率；同时流淌通道仅保留单一墨水颜色，新颜色命中会停止旧墨水的继续流淌。

## 验证方式（Verification）
- 在 Unity 6.3 URP 场景中对平面墙体、球体、圆柱和扭曲柱体投射测试印记，确认曲面贴合无穿帮、非正方形墙体笔刷比例不变形，且在调试视图中检查 UV 接缝与多面独立性。
- 对比每帧内存占用与单次命中触发的临时纹理拷贝开销，确认在目标平台（如 M4 Mac mini）下帧率稳定。

## 参考来源（References）
- 原帖作者：[@vidar_0208](https://x.com/vidar_0208/status/2121830675456090581)
- 开源实现：[vidar-game-lab/Assets/Techniques/texture-painting](https://github.com/vidar0208/vidar-game-lab/tree/main/Assets/Techniques/texture-painting)
