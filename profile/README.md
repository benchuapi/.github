# 本初 API · BenchuAPI

面向对话、角色扮演与开发者的多模型聚合 API 网关，原生兼容 **OpenAI**、**Anthropic Claude** 与 **Google Gemini** 协议。

Unified AI API Gateway providing multi-upstream failover, per-request & pay-as-you-go dual billing, TLS-encrypted forwarding, and zero dialogue retention.

## 快速入口 · Quick Links

| 资源 / Resource | 链接 / URL |
| :--- | :--- |
| 官方网站 · Website | https://benchuapi.com |
| 交互式使用文档 · Interactive Docs | https://benchuapi.com/_home/docs.html |
| 模型广场与实时状态 · Model Plaza & Live Status | https://benchuapi.com/pricing |
| AI Agent 一键接入指引 · Agent Setup Guide | https://benchuapi.com/_home/agent-setup.md |
| LLM 索引 · `llms.txt` | https://benchuapi.com/llms.txt |
| 接入指南与示例仓 · Integration Docs Repo | https://github.com/benchuapi/docs |

## 核心特性 · Highlights

- **双模式透明计费**：同时提供**按次计费**（单次固定扣费，适合长上下文对话场景）与**按量计费**（按实际输入/输出 Token 计量），支持新用户体验金与低门槛起充。
- **高可用与链路优化**：主力通道配备多上游冗余与自动故障转移，实时可用率、延迟与吞吐可在「模型广场」公开查询。
- **数据安全**：全链路 TLS 加密转发，密钥加密存储，不留存用户对话内容；用量数据仅用于计费与统计报表。
- **标准协议兼容**：直接适配 SillyTavern、Chatbox、Kelivo、Cherry Studio、RikkaHub、Claude Code、Codex CLI、Cursor、OpenCode、Cline 及原生 SDK。

## 协议 Base URL 速查

| 协议 / 客户端 | Base URL | 核心端点 |
| :--- | :--- | :--- |
| OpenAI Chat Completions 兼容 | `https://benchuapi.com/v1` | `POST /v1/chat/completions` |
| OpenAI Responses / Codex CLI | `https://benchuapi.com/v1` | `POST /v1/responses` |
| Anthropic Claude / Claude Code | `https://benchuapi.com`（末尾不要加 `/v1`） | `POST /v1/messages` |
| Google Gemini / GenAI SDK | `https://benchuapi.com/v1beta` | `POST /v1beta/models/{model}:generateContent` |

## 公开元数据接口（免鉴权）

- 实时模型目录、分组与价格：`GET https://benchuapi.com/api/pricing`
- 近 24 小时可用率与延迟快照：`GET https://benchuapi.com/api/perf-metrics/summary?hours=24`

> 账号注册、令牌管理、账单充值与官方交流群入口请访问 [benchuapi.com](https://benchuapi.com)。