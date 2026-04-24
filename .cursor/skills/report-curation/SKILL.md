---
name: report-curation
description: Curates and summarizes generated outputs into a single human-friendly report, ensuring consistent trade_date and clear file links. Use when the user asks to “整理报告”, “汇总输出”, “生成 markdown 报告”, or wants a single deliverable from a_share_out/ and market_analysis/.
---

# Report Curation

## 输入（默认约定）

- 市场数据与分析：`a_share_out/`
  - `summary_<date>.csv/.txt`
  - `analysis_<date>.txt`
- 板块/个股报告：`market_analysis/market_sector_analysis_<date>.txt`
- 日期锚点：`a_share_out/_latest_trade_date.txt`

## 汇总目标（输出一个文件）

生成一个 `report_<date>.md`（建议放在项目根目录或 `outputs/`），包含：
- 交易日（来自 marker）
- 市场概览（summary 关键字段）
- AI 市场分析（analysis 摘要：1-2页以内）
- Top-5 板块与 Top-25 热股列表（来自 market_sector）
- 风险提示与次日观察信号（从 AI 分析抽取）

## 一致性检查（必须）

- `report_<date>.md` 中的日期必须与：
  - `a_share_out/_latest_trade_date.txt`
  - `summary_<date>`
  - `analysis_<date>`
  - `market_sector_analysis_<date>`
一致；如不一致，先修运行链路再汇总。

