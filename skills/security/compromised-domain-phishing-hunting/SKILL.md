---
name: compromised-domain-phishing-hunting
description: 针对利用老旧被入侵合法域名（Compromised Aged Domains）与 SendGrid 点击追踪滥用开展凭证钓鱼的威胁狩猎、YARA/套件指纹提取与 Defender XDR 排查 SOP。
category: security
quality_score: 92
source_urls:
  - https://x.com/Darkfibr3/status/2121711407897137302
authors:
  - "@Darkfibr3"
date_collected: 2026-11-15
---

# 被入侵老旧域名（Aged-Domain）凭证钓鱼威胁狩猎与排查 SOP

## 适用场景（When to Use）
- 重大云服务故障（如 Microsoft 365 / Exchange Online 宕机事件 `EX1550543`）期间或之后，企业邮箱出现“24 小时内邮件将被删除，点击恢复”的危机诱导钓鱼邮件。
- 常规域名信誉库（如 VirusTotal）与 SPF/历史流量检测均显示“干净且注册多年”的域名却疑似发起钓鱼攻击，需要溯源与批量封堵时。

## 核心原理 / 背景（Core Concept）
攻击者不再使用新注册的“高危新域名”，而是入侵注册于 1996–2015 年、曾有真实 Alexa 排名（287k–970k）与干净行业分类（旅游、新闻、生活方式、商业）的老旧合法站点，借用其**既有历史信誉与 SPF 记录**绕过垃圾邮件网关，并滥用合法邮件服务商（如 SendGrid）的点击追踪链接作为跳转层。
此外，钓鱼落地页外壳与诱饵完全解耦（如伪装成“正念博客”通用模板，仅在携带特定受害者会话 / SendGrid `upn` 参数时才渲染凭证表单），导致静态扫描与人工直访难以察觉。

## 实操步骤（Step-by-Step）
1. **在 Microsoft Defender XDR 中执行高级狩猎（Advanced Hunting）**：
   - 排查表：`EmailEvents`、`EmailUrlInfo`、`UrlClickEvents`。
   - 主题特征（Subject）：`"Outage - "` 后接 6 位字符代码。
   - 发件人显示名（Sender Display Name）：`<组织前缀> + "Outage Notification"` 或 `"Service Health"`。
   - 诱饵话术：声称故障期间滞留邮件将在 24 小时内删除，诱导点击 `"restore"`（引用真实事件编号如 `EX1550543` 提高可信度）。
2. **封堵与排查已确认的被入侵基础设施与跳转特征**：
   - 发件域名：`moments-notice[.]com`（1996 年注册）、`planetmaison[.]com`（2015 年注册）、`newbooker[.]com`（2015 年注册）。
   - 跳转/钓鱼宿主：`reallifeaccounting[.]com/themelist0.html`（及根路径 `index.php`，1999 年注册，Cloudflare 前端，证书透明度记录中曾有赌博垃圾子域 `mahkota188` 入侵史）。
   - 被滥用的 SendGrid 追踪层：`url7489.newbooker[.]com/ls/click?upn=...` 与 `url.newbooker[.]com/wf/open?upn=...`。
   - 关联可疑随机子域模式：`*.mivorantul[.]com`（10 位随机字符子域，如 `uoowsdiftk.mivorantul[.]com`）。
3. **基于套件指纹（Kit Fingerprint）进行狩猎与特征提取**：
   - **随机化 CSS 类名**：`<语义前缀>-<10~12 位随机字母数字>`（如 `thumbnail-JDExtckwJTX`、`container-xhdTOqwOzMD`、`sf-contact`、`sf-vis`）。
   - **内联单受害者追踪信标**：页面加载时拼接随机串并通过 `new Image().src = t + "/" + <img-path>` 上报。
   - **静态资源路径约定**：`site-assets/img-laxd-<hash>.jpg`。
   - **通用伪装外壳**：例如 `"The Power of Mindfulness"`、`"Elevate Your Celebrations"` 等搭配虚构作者名，无有效 `upn`/会话参数时仅展示无关表单（如仅含 Phone 字段提交至 `index.php`）。
4. **安全取样与人工核验规范**：
   - 仅使用隔离 VPS 进行只读抓取（不提交任何凭证、不与后端交互），留存样本哈希（如 `themelist0.html` SHA256: `36098228f1b932f8ebd300b959cb58b7132536f54a91dfa4a57601988f79e074`）。
   - 核验微软服务状态时，**必须直接手动打开官方 Microsoft 365 Admin Center**，绝不点击邮件内的状态或恢复链接。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **“域名年龄”和“VirusTotal 零报毒”已不再是安全信号**：4 个涉案域名中 3 个在爆发初期 VirusTotal 检出数为 0，因为入侵速度远快于信誉引擎收敛速度。
- **直接访问钓鱼 URL 可能只看到普通博客**：由于凭证表单强依赖邮件中的 `upn` 会话参数门控，安全人员若直接剥离参数访问根域名极易误判为误报。

## 验证方式（Verification）
- 在 Defender XDR / 邮件网关中检索上述主题正则与 SendGrid `upn` 跳转模式，确认是否命中漏网邮件及员工点击记录（`UrlClickEvents`）。
- 结合 Cert Transparency（证书透明度）历史记录核查发件域名的历史子域异常，辅助定性老域名是否曾遭入侵。

## 参考来源（References）
- 原帖分析与技术附录：[@Darkfibr3](https://x.com/Darkfibr3/status/2121711407897137302)（引用 Microsoft Threat Intelligence 2026-11-14 公告、VirusTotal、URLhaus/ThreatFox/MalwareBazaar 及 Verisign RDAP 数据）
