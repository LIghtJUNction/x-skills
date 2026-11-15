---
name: supabase-rls-authorization-audit
description: Audit and test Supabase Row Level Security (RLS), database grants, and cross-tenant isolation before shipping AI-generated (vibe-coded) SaaS applications.
category: security
quality_score: 74
source_urls:
  - https://x.com/HimanshuRawal05/status/2121889327152308594
authors:
  - "@HimanshuRawal05"
date_collected: 2026-11-15
---

# Supabase RLS 与多租户权限隔离上线前核查清单

## 适用场景（When to Use）
- 使用 Lovable、Cursor、Codex 等 AI 编程工具快速构建（vibe-coded）并接入 Supabase 的 SaaS 应用，准备上线或对外开放测试前。
- 登录注册流程表面正常，但尚未验证「未登录访问」与「跨用户越权读写删」等数据库层授权（Authorization）边界。

## 核心原理 / 背景（Core Concept）
研究团队对 159,041 个 Lovable 构建的项目进行排查时，发现多起通过 Supabase 集成直接暴露敏感数据的案例（其中单应用曾暴露超过 200,000 条聊天记录和 80,000 份用户资料），且无需登录即可读取。
问题不在于登录页面或平台漏洞，而在于**把「应用能跑通（Authentication）」误当成「数据已隔离（Authorization）」**：AI 编程工具很容易写出看似完整的注册/登录/看板代码，但常遗漏数据库表的 Row Level Security（RLS）或写出错误策略。

## 实操步骤（Step-by-Step）

### 1. 核查表级 RLS 与数据库 Grants
- 检查所有包含私有数据的暴露表（exposed Supabase tables），确认均已启用 **Row Level Security (RLS)**。
- 逐条审查实际的 **RLS 策略（policies）** 以及 **数据库权限授予（database grants）**——仅开启 RLS 开关本身并不代表规则正确。
- 确认前端代码中绝对没有泄露 Supabase `service_role` key 或其他 secret key。

### 2. 执行双维度隔离实测
1. **未登录状态测试**：在完全登出（logged out）状态下直接请求私有表接口，确认无法读取任何私有记录（注意区分业务上明确设计为公开的表）。
2. **双账号跨租户测试**：创建两个独立测试账号（User A 与 User B），逐一验证 User A 无法读取（read）、修改（edit）或删除（delete）User B 的私有记录。

### 3. 编写数据库策略测试并在临时环境运行
为 Supabase 项目编写 RLS policy 测试，先在临时/抛弃型项目（throwaway project）上验证，再将审查通过的变更应用到正式环境：
```bash
supabase test db
```

### 4. 平台安全扫描兜底（如适用）
- 若使用 Lovable 等平台，运行其内置安全扫描并逐条审查发现项，但**不要把「扫描通过」当作权限隔离测试的替代品**。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **仅开启 RLS 开关不够**：如果策略条件写错（例如 `USING (true)`）或 `grants` 配置过宽，开启了 RLS 依然会泄露数据。
- **不要直接在生产库跑破坏性测试**：策略测试与修复务必先在 throwaway 测试项目上跑通 `supabase test db`，确认无误后再同步到生产库。

## 验证方式（Verification）
- `supabase test db` 所有 RLS 策略测试全部通过。
- 手动或自动化脚本验证：未登录请求私有表返回空/拒访；User A 携带自身 token 请求/修改/删除 User B 的记录均被拒绝。

## 参考来源（References）
- 原帖作者 `@HimanshuRawal05`：https://x.com/HimanshuRawal05/status/2121889327152308594
