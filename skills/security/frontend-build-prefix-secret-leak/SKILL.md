---
name: frontend-build-prefix-secret-leak
description: Diagnose and remediate accidental secret exposure caused by Next.js NEXT_PUBLIC_, Vite VITE_, Expo EXPO_PUBLIC_, and CRA REACT_APP_ build-time environment variable prefixes.
category: security
quality_score: 81
source_urls:
  - https://x.com/ndgmlondon/status/2121705667580899437
authors:
  - "@ndgmlondon"
date_collected: 2026-11-15
---

# 前端构建前缀密钥泄露排查与服务端边界修复

## 适用场景（When to Use）
- 使用 Next.js、Vite、Expo 或 Create React App 开发前端应用，尤其是借助 AI 编程助手快速接入 Stripe、数据库或第三方 API 时。
- 上线前安全自检，或怀疑敏感凭据被打包进了浏览器端 JavaScript 资源中。

## 核心原理 / 背景（Core Concept）
现代前端构建工具约定了一批“浏览器安全”环境变量前缀：
- Next.js：`NEXT_PUBLIC_`
- Vite：`VITE_`
- Expo：`EXPO_PUBLIC_`
- Create React App：`REACT_APP_`

这些变量**不是在运行时从服务端拉取或代理**，而是在构建（build）阶段直接以**明文字符串**内联进发往每个用户浏览器的 JavaScript Bundle 中。AI 编程助手为了快速跑通本地 Demo，常将 Stripe 密钥、数据库 URL 或服务 JWT 命名为 `NEXT_PUBLIC_*`；代码在 localhost 上能正常工作，但打包产物一旦部署即等同于向全网公开凭据，且会被自动化爬虫批量收割。

## 实操步骤（Step-by-Step）
### 1. 两分钟快速诊断
1. 打开已部署的生产站点，查看页面源码（View Source）或网络面板，获取主 JS Chunk 文件。
2. 在该 JS 文件中搜索密钥的典型特征片段（例如 Key ID 前缀、主机名或 Token 的前几个字符）。
3. **判定标准**：只要该值出现在下发的 JavaScript 中，它就已经是公开信息，从未处于保密状态。

### 2. 生产级服务端边界修复（4 步）
1. **将凭据严格限制在服务端作用域**：
   - 在 Next.js 中使用无 `NEXT_PUBLIC_` 前缀的普通环境变量，且仅在 Server Components、Route Handlers 或 Middleware 中读取。
   - 在 Vite 项目中，确保只有服务端代码接触包含敏感值的 `import.meta.env`（不暴露给客户端构建）。
2. **建立 API 代理边界**：
   - 浏览器端永远不直接携带密钥请求第三方服务。
   - 改为浏览器调用你自己的 API Route 或 Edge Function，由服务端函数注入凭据并转发请求，确保密钥不经过公网传输到客户端。
3. **按最小权限收窄凭据作用域**：
   - 为非人类身份（Non-Human Identity）配置最小权限凭据，例如使用仅允许创建 Payment Intent 的 Stripe 受限密钥（restricted key），而非全权限 Secret Key。
4. **立即轮换所有已暴露的凭据**：
   - 一旦某个密钥曾出现在客户端 Bundle 中，无论是否观察到滥用迹象，都必须假定其已泄露并立即轮换（Rotate）。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **AI 助手缺乏部署边界意识**：AI 只要看到本地 Demo 能跑通就会交付 `NEXT_PUBLIC_` 代码。Code Review 时只需守住一条核心问题：**“这个值会出现在发往浏览器的 JavaScript 里吗？”**——如果会，它就是公开的。
- **静态扫描与发布门禁**：在每次发布前检查构建产物（bundle），确认没有任何私有凭据特征字符串被内联。

## 验证方式（Verification）
- 重新执行生产构建（`next build` / `vite build` 等），在生成的客户端静态 JS Chunk 中全局搜索密钥前缀或 Key ID，确认返回零匹配。
- 通过浏览器 DevTools Network 面板验证第三方请求均通过己方 API Route / Edge Function 代理，请求头与载荷中不包含敏感密钥。
- 确认旧密钥已在对应服务商控制台吊销或轮换，新密钥仅配置于服务端环境变量中。

## 参考来源（References）
- 原帖：[@ndgmlondon](https://x.com/ndgmlondon/status/2121705667580899437)
