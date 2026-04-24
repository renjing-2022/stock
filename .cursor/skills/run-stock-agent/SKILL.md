---
name: run-stock-agent
description: Runs the stock_agent workflow end-to-end or by steps (01/02/03), ensures .env is loaded, and validates that 02/03 use the same trade_date chosen by 01. Use when the user asks how to run, “跑通流程”, “一键运行”, “步骤01/02/03”, or when outputs are out of sync across steps.
---

# Run Stock Agent

## Quick start (默认推荐)

- 在项目根目录执行：
  - `python -m stock_agent`

## 常用参数

- **指定日期（只影响 01 抓数；02/03 以步骤01最终trade_date为准）**
  - `python -m stock_agent --date 20260422`

- **只跑部分步骤**
  - `python -m stock_agent --steps 01`
  - `python -m stock_agent --steps 02,03`

## 一致性校验（关键）

此项目约定：
- 步骤01会把最终使用的交易日写入：`a_share_out/_latest_trade_date.txt`
- 步骤02/03应优先读取该文件（或由入口传 `--date`）以保证同一批数据贯穿全流程

当用户反馈“02/03 用的是老日期”，按以下顺序排查：
- 确认 `a_share_out/_latest_trade_date.txt` 是否存在且内容为8位日期
- 重新跑：`python -m stock_agent --steps 01`
- 再跑：`python -m stock_agent --steps 02,03`

## Windows 进入目录（cd 失败时）

- PowerShell：
  - `cd "E:\培训\Class1\智能体Stock"`
- cmd.exe：
  - `cd /d "E:\培训\Class1\智能体Stock"`

## 常见失败与处理

- **缺少环境变量**
  - 检查 `.env` 是否在项目根目录，是否包含：`TUSHARE_TOKEN`、`AZURE_OPENAI_ENDPOINT`、`AZURE_OPENAI_API_KEY`

- **今天是交易日但 daily/index 为空**
  - 这通常是 Tushare 数据未更新；应自动回退到上一个交易日（如未回退，按“数据为空排查”skill处理）

