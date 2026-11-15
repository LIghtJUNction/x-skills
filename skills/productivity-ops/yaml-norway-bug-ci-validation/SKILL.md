---
name: yaml-norway-bug-ci-validation
description: 规避 YAML 1.1 布尔值隐式转换（Norway Bug）与合法缩进错位陷阱，在 Kubernetes 与 CI 配置合入前通过引号转义与 dry-run 校验阻断故障。
category: productivity-ops
quality_score: 72
source_urls:
  - https://x.com/Felixawet/status/2121775808716968355
authors:
  - "@Felixawet"
date_collected: 2026-11-15
---

# 规避 YAML 1.1 Norway Bug 与缩进错位陷阱

## 适用场景（When to Use）
- 编写或审查 Kubernetes Manifest、GitHub Actions / CI 配置文件，尤其是使用 AI 生成 YAML 配置时。
- 配置中包含国家代码（如 `NO`）、开关词（`yes`、`on`、`off`）等易被解析为布尔值的字符串字段。

## 核心原理 / 背景（Core Concept）
- **YAML 1.1 布尔隐式转换（Norway Bug）**：YAML 1.1 规范会将未加引号的 `NO`、`yes`、`on`、`off` 等词直接解析为布尔值。例如在 Kubernetes 文档中提及的典型问题：`country: NO` 会被解析为 `country: false` 而非字符串 `"NO"`。
- **合法但语义错误的缩进**：缩进写错的 YAML 文件在语法上往往依然是“合法 YAML”，只是解析成了与预期完全不同的数据结构，人工 Code Review 时很容易因“看起来没问题”而漏过。

## 实操步骤（Step-by-Step）
1. **显式为字符串值加引号**：凡是预期为字符串的标量值（尤其是国家/地区码、开关字面量等），一律使用引号包裹：
   ```yaml
   country: "NO"
   ```
2. **上线前执行 Schema / Linter / Dry-Run 校验**，不要仅凭肉眼确认“看起来正确”：
   - Kubernetes Manifest：
     ```bash
     kubectl apply --dry-run=client -f <manifest.yaml>
     ```
   - GitHub Actions 工作流：
     ```bash
     actionlint
     ```
   - 其他工具配置：使用对应工具自带的 Schema 校验命令。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- AI 生成的 Kubernetes 清单与 CI 配置尤其容易同时踩中“未加引号的 YAML 1.1 布尔词”和“缩进错位但语法仍合法”两个坑。
- “配置看起来正常”不能替代自动化校验，必须经过 Linter 或 `--dry-run=client` 检查后才能进入生产环境。

## 验证方式（Verification）
- 运行 `kubectl apply --dry-run=client -f <manifest.yaml>` 或 `actionlint` 无报错与类型异常。
- 确认解析后的对象字段类型与结构符合预期（例如 `country` 字段为字符串 `"NO"` 而非布尔值 `false`）。

## 参考来源（References）
- 原帖：[@Felixawet](https://x.com/Felixawet/status/2121775808716968355)
