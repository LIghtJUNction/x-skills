---
name: project-zero-full-x-patch-gap-pipeline
description: 应对 Google Project Zero "Full X" 披露政策（补丁即暴露、零缓冲期）的下游依赖更新、快速发布与供应链冷却期分流流水线设计。
category: security
quality_score: 82
source_urls:
  - https://x.com/dnlpearce/status/2121905591639539882
authors:
  - "@dnlpearce"
date_collected: 2026-11-15
---

# 应对 Project Zero "Full X" 披露政策的 Patch Gap 流水线治理

## 适用场景（When to Use）
- 维护生产 Web 应用或后端服务，需要缩短上游安全补丁发布到己方生产部署之间的暴露窗口（Patch Gap）。
- 需要在“快速跟进安全修复”与“防范包管理器供应链投毒（被劫持维护者发布的恶意新版）”之间建立可落地的分流机制。

## 核心原理 / 背景（Core Concept）
Google Project Zero 已取消自 2021 年起实行的 `"90 + 30"` 披露政策（90 天修复期 + 30 天补丁缓冲期/soak time），转向 `"Full X"` 政策：报告后满 `X` 天无论是否修复均公开细节（目前 `X = 90`，2027 年 2 月 2 日起 `X = 60`，2028 年 1 月 3 日起 `X = 30`）。

其核心判断是：**LLM 使攻击者几乎能在上游补丁合入公开仓库的瞬间从 diff 中逆向出漏洞原理**，将“补丁发布到被利用时间（patch-to-exploitation time）”视为接近零。这意味着：
- 过去“仅在 release notes 写 security fixes 而不公开细节”提供的 30 天隐蔽缓冲已失效；**风险暴露始于上游合并修复的那一刻，而非漏洞报告公开日**。
- **Patch Gap（上游发版到你部署上线的时间）完全取决于你自身的发布流水线与升级节奏**，而非上游厂商的响应速度。

## 实操步骤（Step-by-Step）
1. **完整盘点直接与传递依赖（Transitive Dependencies）**
   - 不要依赖 Wiki 里的“主依赖清单”，因为三层以下的传递依赖漏洞同样由你承担。
   - 基于 Lockfile 配合包管理器审计命令持续追踪：
     ```bash
     # .NET 项目（包含传递依赖）
     dotnet list package --vulnerable --include-transitive

     # Node.js / npm 项目
     npm audit
     ```
2. **保持小步高频的依赖升级节奏**
   - 建立每周合入 Minor/Patch 版本更新的常态化节奏，避免长期积压导致关键安全修复仅存在于尚未迁移的大版本中（把打补丁拖成大型迁移项目）。
3. **建立可信自动化测试，实现绿灯即发布**
   - 提升自动化测试套件的可信度，使绿色构建（Green Build）可以直接触发当天合入并部署生产，而不是开启新一轮漫长的人工回归测试周期。
4. **为高风险代码路径预留无补丁缓解开关**
   - 对上传解析器（upload parser）、可选端点或非核心解析路径配置 Feature Flag 或配置开关，以便在正式补丁验证或发布期间立即关闭受影响路径、保护用户。
5. **按变更类型拆分更新通道（化解供应链投毒矛盾）**
   - **常规更新通道**：配置最小发布年龄（Minimum Release Age / Cooldown），让新版本在公共仓库沉淀几天后再自动采纳，规避维护者账号被劫持后刚发布的恶意版本。
   - **安全公告快速通道**：针对关联已发布安全公告（Advisory）的更新，跳过冷却期，由工程师直接人工审阅 Diff 后走既定快速通道合并发布。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **不要等故障发生时才临时搭建快速通道**：快速跳过冷却期并人工审阅 Diff 的流程必须在平时演练并跑通，否则事故发生时仍会被流程阻塞。
- **单一全局冷却期设置无法兼顾速度与安全**：一刀切的“零延迟全自动升级”会放大供应链投毒风险，而一刀切的“长冷却期”又会在零缓冲期时代拉长漏洞暴露窗口，必须按“常规 vs 安全公告”分流。

## 验证方式（Verification）
- 在 CI 中定期执行 `dotnet list package --vulnerable --include-transitive` 或 `npm audit`，确认能覆盖传递依赖并输出当前已知漏洞清单。
- 模拟一次非破坏性依赖安全公告更新，验证从审阅 Diff、跳过冷却期、CI 绿灯到生产部署是否能在同一天内完成，且对应 Feature Flag 开关可独立生效。

## 参考来源（References）
- 原帖作者：[@dnlpearce](https://x.com/dnlpearce/status/2121905591639539882)
