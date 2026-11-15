---
name: aspnetcore-jwt-validation-audit
description: 安全审计实战：在 14 个企业级 ASP.NET Core 应用中反复发现的同一类 JWT 认证绕过漏洞（缺失 Issuer/Audience/Lifetime 校验与默认 5 分钟 ClockSkew）。
category: security
quality_score: 88
source_urls:
  - https://x.com/AntonMartyniuk/status/2121921221293957193
  - https://antondevtips.com/blog/how-to-implement-refresh-tokens-and-token-revocation-in-aspnetcore
authors:
  - "@AntonMartyniuk"
date_collected: 2026-11-15
---

# ASP.NET Core JWT 配置审计：4 个常见认证绕过陷阱

## 适用场景（When to Use）
- 审计或配置 ASP.NET Core Web API 的 JWT Bearer 认证（尤其是从教程或旧项目拷贝的 `TokenValidationParameters` 配置）。

## 审计发现的 4 类高危错误（Common Misconfigurations）
框架本身默认是安全的，但许多教程代码为了“先跑起来”把校验设为 `false` 或留空：

1. **未校验签发者（No Issuer Validation）**：API 接受任意认证服务器签发的 Token，攻击者可自建 Auth Server 签发有效 Token 完成认证绕过。
2. **未校验受众（No Audience Validation）**：为其他 API 或 Staging 环境签发的 Token 可直接在生产 API 上复用。
3. **未校验有效期（No Lifetime Validation）**：过期 Token 永久有效，数月前泄露的 Token 依然能访问接口。
4. **忽略默认 `ClockSkew`**：ASP.NET Core 默认在 Token 过期时间后额外宽限 **5 分钟**，无意中延长了被盗 Token 的可用窗口。

## 安全配置基线（Secure Configuration）
在 `TokenValidationParameters` 中显式启用全部校验并消除宽限窗口：

```csharp
ValidateIssuer = true,
ValidIssuer = "...", // 明确指定认证服务器
ValidateAudience = true,
ValidAudience = "...", // 明确指定当前 API 标识
ValidateLifetime = true,
ClockSkew = TimeSpan.Zero // 移除默认 5 分钟宽限期
```

## 快速自检方法（Verification）
- 向受保护接口发送一个**已过期的 JWT Token**，以及一个 `aud` / `iss` 不匹配的 Token；如果请求仍返回 `200 OK`，说明存在上述配置漏洞。

## 参考来源（References）
- 原帖审计总结：[@AntonMartyniuk](https://x.com/AntonMartyniuk/status/2121921221293957193)
- 进阶指南（Refresh Token 与吊销）：[Refresh Tokens & Token Revocation in ASP.NET Core](https://antondevtips.com/blog/how-to-implement-refresh-tokens-and-token-revocation-in-aspnetcore)
