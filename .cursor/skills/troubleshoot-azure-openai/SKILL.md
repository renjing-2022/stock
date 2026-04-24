---
name: troubleshoot-azure-openai
description: Diagnoses Azure OpenAI failures (auth, deployment not found, quota, timeout, empty responses) and applies safe mitigations (env checks, smaller prompts, retries, JSON enforcement). Use when 02_analysis.py or 03_stock_prediction.py prints API调用失败 or returns empty analysis.
---

# Troubleshoot Azure OpenAI

## 先做环境检查（必做）

确认 `.env` 或系统环境变量存在：
- `AZURE_OPENAI_ENDPOINT`
- `AZURE_OPENAI_API_KEY`
- `AZURE_OPENAI_DEPLOYMENT`（例如 `gpt-5`）
- `AZURE_OPENAI_API_VERSION`

并确认代码里**没有硬编码 key**（应只从环境变量读取）。

## 常见报错与处置

- **401/403**
  - key 错误、endpoint 错误、资源权限不够
  - 先核对 endpoint 是否形如 `https://<resource>.cognitiveservices.azure.com/`

- **404 / deployment not found**
  - `AZURE_OPENAI_DEPLOYMENT` 与 Azure Portal 的 deployment name 不一致

- **429 / quota**
  - 降低并发、降低 max tokens、缩短 prompt；必要时加重试与退避

- **超时 / 长时间无输出**
  - 缩短 prompt（减少原始表格文本量），或先做摘要再问大模型

## 质量/稳定性策略（在不改业务逻辑前提下）

- 优先让 02 只分析 `summary + index + 少量结构统计`
- 03 的板块/个股结果先本地评分，LLM 只负责“解释与建议”

