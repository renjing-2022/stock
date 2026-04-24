---
name: troubleshoot-tushare-empty
description: Diagnoses Tushare returning empty daily/index data, including “today is trading day but data empty”, permission/points issues, and automatic fallback to previous trade dates. Use when the user sees empty CSVs, summary shows 0 stocks, or Tushare warns about permissions/积分.
---

# Troubleshoot Tushare Empty Data

## 快速判断（最常见原因）

- **交易日盘中/刚收盘**：Tushare 当日 `daily` / `index_daily` 可能尚未更新 → 空数据属正常
- **权限/积分不足**：接口返回空或报权限相关错误

## 处理策略（推荐顺序）

1) **优先回退到上一个交易日**
- 让用户直接跑：`python -m stock_agent --steps 01`
- 确认控制台出现类似“自动回退到上一个交易日 YYYYMMDD”
- 确认 `a_share_out/_latest_trade_date.txt` 更新为回退日期

2) **验证数据落盘是否真实**
- 检查 `a_share_out/daily_<date>.csv` 是否行数>0
- 检查 `summary_<date>.csv` 中 `stocks` 是否>0

3) **排除 token/权限问题**
- 确认 `.env` 里 `TUSHARE_TOKEN` 非空且无多余空格
- 如果持续为空：
  - 换一个更早的交易日重试（例如 `--date 20260323`）
  - 若只有部分接口为空：优先保证 `daily` 非空（后续分析依赖它）

## 输出对齐（防止 02/03 用错日期）

- 一旦 01 回退成功，后续按：
  - `python -m stock_agent --steps 02,03`

