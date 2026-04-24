# 智能体Stock（股票分析与推荐 Agent）

本项目将原先分散的脚本（数据抓取 / 市场分析 / 板块与个股推荐）收敛为一个统一入口的 Agent 工作流。

## 一键运行

在项目根目录执行：

```bash
python -m stock_agent
```

可选指定日期（仅影响数据抓取步骤，格式 `YYYYMMDD`）：

```bash
python -m stock_agent --date 20260209
```

只跑部分步骤（逗号分隔）：

```bash
python -m stock_agent --steps 01,02
```

## 环境变量配置

复制 `env.example` 为 `.env` 并填写（或设置为系统环境变量）：

- `TUSHARE_TOKEN`
- `AZURE_OPENAI_ENDPOINT`
- `AZURE_OPENAI_API_KEY`
- `AZURE_OPENAI_DEPLOYMENT`（默认 `gpt-5`）
- `AZURE_OPENAI_API_VERSION`（默认 `2024-12-01-preview`）

> 注意：`.env` 属于敏感文件，不建议提交到代码仓库。

## 目录说明（核心）

- `01_data_fetch.py`: 拉取A股日行情/指数与市场情绪汇总，落盘到 `a_share_out/`
- `02_analysis.py`: 基于落盘数据生成市场分析报告（Azure OpenAI）
- `03_stock_prediction.py`: 板块热度挖掘 + 个股综合评分 + 报告输出（Azure OpenAI）
- `stock_agent/`: 统一入口与后续Agent化扩展点

