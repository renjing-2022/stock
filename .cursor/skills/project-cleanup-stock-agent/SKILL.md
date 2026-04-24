---
name: project-cleanup-stock-agent
description: Cleans and standardizes the Stock Agent project by removing unrelated scripts, caches, and sensitive files, and by keeping env.example/README/requirements aligned. Use when the user asks to “清理无用文件”, “规范目录”, “准备交付/分享”, or wants a minimal reproducible project.
---

# Project Cleanup (Stock Agent)

## 安全与可分享性

- `.env` 属于敏感文件：应保留 `env.example`，分享时不要提交真实 `.env`
- 确保代码中无硬编码密钥（只从环境变量读取）

## 可删除/可忽略的内容（常见）

- `__pycache__/`
- 运行产生的临时输出（如果需要提交代码而不是数据）
- 与股票主线无关的脚本/文本

## 保留的最小可复现集合（建议）

- `stock_agent/`（统一入口）
- `01_data_fetch.py` `02_analysis.py` `03_stock_prediction.py`
- `requirements.txt` `README.md` `env.example`

