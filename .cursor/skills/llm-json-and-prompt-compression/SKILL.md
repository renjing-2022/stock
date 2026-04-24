---
name: llm-json-and-prompt-compression
description: Compresses prompts and enforces strict JSON outputs for LLM calls (Azure OpenAI), including schema design, retries, timeout handling, and graceful fallback to non-LLM heuristics. Use when the user asks for “JSON输出”, “结构化输出”, “提示词太长”, “空响应/截断”, “重试/降级”, or when 05_hybrid_prediction.py/LLM fusion is unstable.
---

# LLM JSON + Prompt Compression

## 目标

- **输出可解析的 JSON**（机器可用、可评测、可落盘）
- **缩短上下文**以降低超时/截断/空响应
- **失败可恢复**：重试、退避、降级（不让流程卡死）

## JSON 输出设计（推荐模板）

1) 先定义 schema（字段名固定、类型固定、可选字段明确）
2) 约束输出：
   - 只输出 JSON
   - 不要 Markdown
   - 不要多余解释

**示例 schema（股票推荐场景）**

```json
{
  "trade_date": "YYYYMMDD",
  "market_view": {
    "sentiment": "risk-on|neutral|risk-off",
    "summary": "一句话结论",
    "key_signals": ["signal1", "signal2"]
  },
  "recommendations": [
    {
      "ts_code": "000001.SZ",
      "action": "buy|hold|avoid",
      "horizon": "1d|1w|1m",
      "confidence": 0.0,
      "reasons": ["原因1", "原因2"],
      "risk": ["风险1", "风险2"]
    }
  ],
  "errors": []
}
```

## 提示词压缩策略（按优先级）

- **优先传“统计摘要”**，不要直接塞整张 `daily` 表
  - 例如：上涨/下跌家数、涨跌停、成交额、指数涨跌幅、涨跌幅分布、成交额集中度
- **Top-K 截断**
  - 只传板块 Top-5 / 个股 Top-25
- **数值先聚合再传**
  - `groupby(industry)` 后只保留需要列与前后若干行
- **去噪**
  - 删除重复说明、长段落模板、冗余列

## 重试与解析（稳态做法）

- **重试次数**：2-3 次
- **退避**：2s、5s、10s
- **解析失败处理**：
  - 尝试提取首个 `{...}` JSON 块再 parse
  - 若仍失败：记录原始文本到 `errors`，走降级策略

## 降级策略（必须有）

- LLM 失败时仍输出 JSON：
  - `market_view` 由规则生成（基于 summary/index）
  - `recommendations` 使用本地评分/规则（例如 `03_stock_prediction.py` 的综合得分 Top-N）
  - `errors` 写入失败原因（timeout / 429 / parse_error）

