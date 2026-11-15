---
name: excalidraw-customdata-iframe-xss
description: Understand and mitigate CVE-2026-97224 stored XSS in Excalidraw where unfiltered customData renders attacker-controlled HTML in an iframe allowing forms and downloads.
category: security
quality_score: 77
source_urls:
  - https://x.com/HakaiOffsec/status/2121672492758548717
authors:
  - "@HakaiOffsec"
  - "@kaardeco"
date_collected: 2026-11-15
---

# Excalidraw `customData` 存储型 XSS 与 Iframe 沙箱绕过风险分析（CVE-2026-97224）

## 适用场景（When to Use）
- 团队内部或产品中集成了 Excalidraw，允许用户导入、打开或协作共享外部 `.excalidraw` 文件。
- 需要评估嵌入第三方/不可信内容时 `iframe sandbox` 属性的安全边界（为何仅禁用脚本仍不足以防范钓鱼与恶意下载）。

## 核心原理 / 背景（Core Concept）
安全研究员 Allan Kardec（`@kaardeco`）在 Excalidraw 中发现了编号为 **CVE-2026-97224** 的存储型 XSS 漏洞（6 月上报、8 月公开披露，截至发帖时仍无官方修复）：
- **漏洞位置**：Excalidraw 在导入 `.excalidraw` 文件时会校验多项文件属性，但 **`customData` 字段未经充分过滤即透传**。
- **渲染机制**：攻击者构造恶意 `.excalidraw` 文件后，受控内容会被渲染进画板内的 `iframe` 中，外观上宛如白板原生组件。
- **沙箱边界缺陷**：虽然 `iframe` 的 `sandbox` 限制了部分脚本执行破坏，但**仍允许表单提交（forms）与文件下载（downloads）**。这使得攻击者可以在协作白板内嵌入逼真的伪造登录框进行凭据窃取，或诱导团队成员触发恶意文件下载。

## 实操步骤（Step-by-Step）
1. **审计自建/集成的 Excalidraw 实例**：
   检查是否允许直接导入不受信任来源的 `.excalidraw` 文件，并检查渲染层对 `customData` 字段的清洗逻辑。
2. **收紧 `iframe sandbox` 策略与输入校验**：
   - 在导入或解析 `.excalidraw` JSON 时，对不需要的 `customData` 字段进行剥离或严格白名单校验。
   - 若业务无需内嵌表单或下载能力，审计并移除 `iframe sandbox` 中的 `allow-forms` 与下载相关权限，防止凭证钓鱼与恶意投递。
3. **团队安全规范**：禁止直接打开来自外部不可信渠道的 `.excalidraw` 附件，并在白板内出现异常登录提示时保持警惕。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **“禁用了 JS 的 iframe 就安全”是常见误区**：即便沙箱阻止了同源脚本窃取 Cookie，只要允许表单与下载，攻击者依然能利用用户对协同白板的信任完成高可信度钓鱼（假登录框）和恶意载荷投递。
- **官方暂无补丁**：在确认上游合并修复前，自托管或二次开发团队需在网关/前端解析层自行加防。

## 验证方式（Verification）
- 使用包含测试用 `customData` 载荷的 `.excalidraw` 样本文件测试导入流程，确认清洗逻辑已拦截非预期渲染，且 `iframe` 沙箱不再允许未授权表单提交与自动下载。

## 参考来源（References）
- 原帖：[@HakaiOffsec](https://x.com/HakaiOffsec/status/2121672492758548717)
- 研究文章：[The Drawing That Steals Passwords: Stored XSS in Excalidraw via customData (CVE-2026-97224)](http://yokai.hakaisecurity.io/en-the-drawing-that-steals-passwords-stored-xss-in-excalidraw-via-customdata-cve-2026-97224/)
