---
name: aws-emulator-local-testing
description: 使用 AWS 官方本地模拟器 AWS Emulator（2026 年 11 月 GA，Rust 构建）在本地离线测试 200+ AWS 服务的 438 个 API 模型，无需 AWS 账号或云端费用。
category: backend-infra
quality_score: 80
source_urls:
  - https://x.com/ankit_ops2799/status/2121894778849935862
  - http://aws.amazon.com/blogs/aws/test-your-applications-against-aws-locally-with-aws-emulator/
authors:
  - "@ankit_ops2799"
date_collected: 2026-11-15
---

# AWS Emulator：官方本地 AWS API 离线测试环境

## 适用场景（When to Use）
- 在本地开发机或 CI 环境中快速测试依赖 AWS API 的应用，或让 AI Coding Agent 针对 AWS API 迭代调试，而无需实际部署到 AWS Region 或产生云服务费用。

## 核心特性（Key Capabilities）
- **发布状态**：AWS 官方于 2026 年 11 月 11 日正式发布（GA）。
- **跨平台运行**：支持在 Linux、macOS、Windows 本地或 Docker 容器中运行。
- **零账号与零费用**：无需注册或登录 AWS 账号，无额外服务费。
- **覆盖范围**：采用 Rust 构建，支持 **200+ AWS 服务的 438 个 API 模型**。

## 重要限制与注意事项（Pitfalls & Gotchas）
- **切勿用于安全测试**：AWS Emulator 的 **IAM 权限行为与真实 AWS 存在差异**，AWS 官方明确提示**不要使用它来测试应用程序的安全性或权限边界**。
- 涉及真实 IAM 策略、跨账号角色假冒或生产级网络隔离的验证，仍需在隔离的 AWS 测试账号（Sandbox Account）中完成。

## 参考来源（References）
- 官方博客：[Test your applications against AWS locally with AWS Emulator](http://aws.amazon.com/blogs/aws/test-your-applications-against-aws-locally-with-aws-emulator/)
- 原帖摘要：[@ankit_ops2799](https://x.com/ankit_ops2799/status/2121894778849935862)
