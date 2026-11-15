---
name: deepseek-tts-api-streaming
description: Integrate DeepSeek's /v1/tools/tts HTTP POST and WebSocket streaming text-to-speech APIs with proper character billing and truncation handling.
category: ai-agents
quality_score: 79
source_urls:
  - https://x.com/swordBluesy/status/2121795291250630848
authors:
  - "@swordBluesy"
date_collected: 2026-11-15
---

# DeepSeek TTS API 接入与流式 WebSocket 实战指南

## 适用场景（When to Use）
- 为聊天机器人、语音助手或 Agent 输出直接增加多语种语音播报，希望复用 DeepSeek 同一个 API Key，无需额外对接第三方配音服务。
- 需要区分整段文本一次转语音（HTTP POST）与大模型边生成边朗读（WebSocket 流式）两种接入模式。

## 核心原理 / 背景（Core Concept）
DeepSeek 官方在 `api.deepseek.com` 提供了 `/v1/tools/tts` 接口：
- **音色与语言**：内置两个音色 `stella`（女声，默认）与 `tide`（男声）。无显式语言参数，由服务端根据文本自动识别，支持 10 种语言：普通话 `zh`、粤语 `yue`、英文 `en`、日文 `ja`、韩文 `ko`、马来文 `ms`、阿拉伯文 `ar`、印尼文 `id`、泰文 `th`、越南文 `vi`。
- **Markdown 过滤**：`filter_markdown` 默认为 `true`，会自动剥离 Markdown 语法后再朗读，可直接传入聊天回复原文。
- **计费规则**：按每 10,000 计费字符收费（官方列价 0.45 美元，曾有限时 5 折 0.225 美元，以官网为准）。**每个汉字计为 2 个字符**，字母、数字、空格各计 1 个字符。

## 实操步骤（Step-by-Step）

### 方式一：整段文字一次转（HTTP POST）
向 `https://api.deepseek.com/v1/tools/tts` 发送 `POST` 请求（Bearer Token 鉴权）：
- 必填字段：`text`（非空，单次上限 10,000 计费字符，请求体上限 64 KiB）。
- 可选字段：`voice_id`（`stella` 或 `tide`）、`format`（`wav` 默认，或 16-bit 单声道 24 kHz 原始 `pcm`）、`filter_markdown`（默认 `true`）。

```bash
curl https://api.deepseek.com/v1/tools/tts \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello from DeepSeek.", "voice_id": "stella"}' \
  --output speech.wav
```
单次请求最多返回 30 分钟音频，响应边合成边返回。

### 方式二：边写边念（WebSocket 流式）
连接 `wss://api.deepseek.com/v1/tools/tts`（可通过查询参数指定 `voice_id`、`format`、`filter_markdown`，其中 `format` 默认为 `pcm`，也可选 `opus`）：
1. **鉴权**：使用请求头 `Authorization: Bearer <YOUR_KEY>`，或在浏览器环境下使用子协议 `Sec-WebSocket-Protocol: tts, bearer.<YOUR_KEY>`。
2. **发送文本块**：每生成一段文本发送：
   ```json
   {"event": "text", "text": "..."}
   ```
3. **结束输入**：最后一块发送完成后发送：
   ```json
   {"event": "finish_text"}
   ```
4. **接收音频与结束状态**：服务端以二进制消息返回音频流，结束时返回 `{"event": "finish"}`（`code` 为 `success` 表示成功；失败常见值包括 `invalid_input`、`content_filter`、`input_timeout`、`service_error`）。Python 推荐使用 `websockets >= 14`。

## 常见坑点与注意事项（Pitfalls & Gotchas）
- **汉字双倍计费导致额度减半**：10,000 计费字符上限实际仅够约 **5,000 个汉字**，长文本需提前按计费规则切分。
- **能力限制**：官方明确不支持调节语速，也不支持断点续传。
- **WebSocket `opus` 无容器封装**：流式选择 `opus` 时返回的是不带容器的裸数据包，**不能直接保存为 `.ogg` 文件**。
- **会话超时与并发**：WebSocket 60 秒未发送文本会断开，单会话最长 30 分钟（上限 10,000 计费字符 / 64 KiB），服务端每 25 秒发送一次 ping；单账号并发请求上限为 50 个。
- **流式截断必须视为失败**：若音频已开始返回后合成失败，服务端会直接截断响应；客户端**不能把提前结束的响应当成成功**，必须触发重发或告警。
- **常见错误码**：`400`（无可读文字或触发 `Content Exists Risk` 内容审核）、`429`（并发超 50 上限）、`503`（服务忙）、`504`（合成超时）。

## 验证方式（Verification）
- 使用测试文本 `"大家好，我是 DeepSeek 的朗读测试。今天是星期日，祝你周末愉快。"` 执行 `curl` 命令，确认当前目录生成可正常播放的 `speech.wav`。
- 在 WebSocket 接入中确认收到 `{"event": "finish"}` 且 `code == "success"` 后再关闭音频流写入。

## 参考来源（References）
- 原帖：[@swordBluesy](https://x.com/swordBluesy/status/2121795291250630848)
- 官方文档入口：[api.deepseek.com](http://api.deepseek.com)
