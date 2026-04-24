# 模型增强指南 - 从 stock_prediction-master 迁移核心能力

## 概述

本文档说明如何将 `stock_prediction-master` 项目的核心能力迁移到 `智能体Stock` 项目中，提升模型预测水平。

## 已创建的增强版本

### `04_lstm_gru_prediction_enhanced.py`

这是增强版的LSTM/GRU预测脚本，集成了 `stock_prediction-master` 的核心能力。

## 核心改进点

### 1. 增强的特征工程 ✅

**参考 `stock_prediction-master/src/stock_prediction/feature_engineering.py`**

#### 新增特征类型：

1. **对数收益率** (`log_return`)
   ```python
   df["log_return_1d"] = np.log(df["close"] / (df["close"].shift(1) + 1e-8))
   df["log_return_5d"] = np.log(df["close"] / (df["close"].shift(5) + 1e-8))
   ```
   - 优势：对价格变化更敏感，适合金融时间序列

2. **差分序列** (`difference`)
   ```python
   df["close_diff_1"] = df["close"].diff(1)
   df["pct_chg_diff_1"] = df["pct_chg"].diff(1)
   ```
   - 优势：去除趋势，提取变化率

3. **滑动窗口统计** (`sliding_windows`)
   ```python
   df[f"pct_chg_win5_mean"] = df["pct_chg"].rolling(5).mean()
   df[f"pct_chg_win5_std"] = df["pct_chg"].rolling(5).std()
   ```
   - 优势：捕捉短期波动特征

4. **多周期收益率**
   ```python
   for p in [1, 3, 5, 10, 20]:
       df[f"return_{p}d"] = df["close"].pct_change(p) * 100
   ```
   - 优势：多时间尺度特征

5. **更多技术指标**
   - MACD（MACD、信号线、柱状图）
   - 布林带（上轨、下轨、宽度、位置）
   - KDJ（K、D、J值）
   - CCI（商品通道指数）
   - ATR（平均真实波幅）
   - OBV（能量潮）

**特征总数**：从13个增加到40+个

### 2. 改进的数据预处理 ✅

**参考 `stock_prediction-master/src/stock_prediction/common.py` 和 `data_preprocess.py`**

#### 关键改进：

1. **防止数据泄漏**
   ```python
   # 只在训练集fit scaler，然后transform全量数据
   split_raw = int(len(df_raw) * TRAIN_RATIO)
   df_train_raw = df_raw.iloc[:split_raw].copy()
   scaler.fit_transform(df_train_raw[feature_cols])
   df_all_scaled[feature_cols] = scaler.transform(df_all_raw[feature_cols])
   ```
   - 原问题：在全量数据上fit，导致验证集虚高
   - 改进：只在训练集fit，避免未来信息泄露

2. **归一化参数保存**
   ```python
   def save_norm_params(scaler, feature_cols, stock_code, model_type):
       norm_params = {
           'mean_list': scaler.data_min_.tolist(),
           'std_list': (scaler.data_max_ - scaler.data_min_).tolist(),
           'feature_cols': feature_cols
       }
   ```
   - 优势：推理时可以正确反归一化

3. **更好的NaN和inf处理**
   ```python
   def safe_fillna(df: pd.DataFrame) -> pd.DataFrame:
       df = df.replace([np.inf, -np.inf], np.nan)
       df = df.bfill().ffill()
       return df.fillna(0)
   ```
   - 优势：避免训练时出现NaN错误

4. **数据量增加**
   - 从1年数据增加到5年数据（1825天）
   - 优势：更多历史信息，模型学习更充分

### 3. 改进的训练策略 ✅

**参考 `stock_prediction-master/src/stock_prediction/trainer.py`**

#### 新增训练机制：

1. **EarlyStopping（早停机制）**
   ```python
   class EarlyStopping:
       def __init__(self, patience=30, min_delta=1e-4, warmup=50, mode='max'):
           # warmup期间不早停，避免过早停止
   ```
   - 优势：防止过拟合，自动停止训练

2. **类别权重**（处理不平衡数据）
   ```python
   def make_class_weights(y, num_classes=3):
       counts = np.bincount(y, minlength=num_classes).astype(np.float32)
       w = counts.sum() / (counts + 1e-6)
       w = w / w.mean()
       return torch.tensor(w, dtype=torch.float32)
   
   criterion = nn.CrossEntropyLoss(weight=class_weights, label_smoothing=0.05)
   ```
   - 优势：平衡三分类中的类别不平衡问题

3. **学习率调度**
   ```python
   scheduler = torch.optim.lr_scheduler.ReduceLROnPlateau(
       optimizer, mode='max', factor=0.5, patience=10
   )
   ```
   - 优势：自适应调整学习率

4. **梯度裁剪**
   ```python
   torch.nn.utils.clip_grad_norm_(model.parameters(), GRADIENT_CLIP)
   ```
   - 优势：防止梯度爆炸

5. **权重衰减（L2正则化）**
   ```python
   optimizer = torch.optim.AdamW(model.parameters(), lr=LEARNING_RATE, weight_decay=1e-4)
   ```
   - 优势：防止过拟合

6. **标签平滑**
   ```python
   criterion = nn.CrossEntropyLoss(weight=class_weights, label_smoothing=0.05)
   ```
   - 优势：提高模型泛化能力

### 4. 增强的模型架构 ✅

**参考 `stock_prediction-master/src/stock_prediction/models/temporal_hybrid.py`**

#### 模型改进：

1. **双向LSTM/GRU**
   ```python
   self.lstm = nn.LSTM(
       ...,
       bidirectional=True  # 双向处理
   )
   ```
   - 优势：同时考虑过去和未来信息

2. **多头注意力机制**
   ```python
   self.attention = nn.MultiheadAttention(
       embed_dim=lstm_output_size,
       num_heads=4,
       batch_first=True
   )
   ```
   - 优势：关注关键时间步，提升预测能力

3. **更深的网络**
   - 序列长度：30 → 60
   - 隐藏层大小：64 → 128
   - 层数：2 → 3
   - 优势：更强的表达能力

4. **三分类设计**
   - 从二分类（上涨/下跌）改为三分类（下跌/上涨/震荡）
   - 阈值：上涨>0.8%，下跌<-0.8%，否则震荡
   - 优势：更符合实际市场情况

### 5. 改进的评估指标 ✅

**参考 `stock_prediction-master/src/stock_prediction/metrics.py`**

#### 新增指标：

1. **Balanced Accuracy**
   ```python
   balanced_accuracy_score(all_true, all_pred)
   ```
   - 优势：处理类别不平衡时的准确评估

2. **Macro F1**
   ```python
   f1_score(all_true, all_pred, average='macro')
   ```
   - 优势：三分类任务的综合评估指标

3. **详细的分类报告**
   ```python
   classification_report(all_true, all_pred, target_names=["下跌","上涨","震荡"])
   ```
   - 优势：了解每个类别的precision、recall、f1

4. **预测分布监控**
   ```python
   pred_counts = np.bincount(all_pred, minlength=num_classes)
   pred_dist = (pred_counts / pred_counts.sum()).round(3)
   ```
   - 优势：检测模型是否塌缩到单一类别

### 6. 增强的可视化 ✅

- 4个子图：损失曲线、准确率、Macro-F1、Balanced Accuracy
- 更全面的训练过程监控

## 参数对比

| 参数 | 原版本 | 增强版本 | 说明 |
|------|--------|----------|------|
| SEQ_LENGTH | 30 | 60 | 使用更长历史 |
| HIDDEN_SIZE | 64 | 128 | 更大容量 |
| NUM_LAYERS | 2 | 3 | 更深网络 |
| LEARNING_RATE | 0.001 | 5e-4 | 更稳定训练 |
| EPOCHS | 50 | 150 | 更多训练轮数 |
| 特征数量 | 13 | 40+ | 更丰富特征 |
| 数据量 | 1年 | 5年 | 更多历史 |
| 分类数 | 2 | 3 | 三分类 |
| 早停 | ❌ | ✅ | 防止过拟合 |
| 类别权重 | ❌ | ✅ | 处理不平衡 |
| 注意力机制 | ❌ | ✅ | 关注关键 |
| 双向LSTM | ❌ | ✅ | 双向信息 |

## 使用方法

### 运行增强版脚本

```bash
python 04_lstm_gru_prediction_enhanced.py
```

### 与原始版本对比

```bash
# 原始版本
python 04_lstm_gru_prediction.py

# 增强版本
python 04_lstm_gru_prediction_enhanced.py
```

## 预期改进效果

1. **准确率提升**：通过更丰富的特征和更好的训练策略，预期准确率提升5-10%
2. **更稳定的训练**：早停机制和梯度裁剪使训练更稳定
3. **更好的泛化**：防止数据泄漏和标签平滑提高泛化能力
4. **更全面的评估**：balanced accuracy和macro-F1提供更准确的评估

## 后续优化方向

1. **外生变量**：集成宏观/行业/舆情数据（参考 `feature_engineering.py` 的 `_merge_external_features`）
2. **多股票联合训练**：使用多只股票数据联合训练（参考 `multi_stock` 配置）
3. **更高级模型**：考虑集成 PTFT、V-SSM、Diffusion 等模型
4. **在线学习**：支持增量训练和模型更新

## 注意事项

1. **训练时间**：增强版训练时间会更长（更多数据、更深网络、更多轮数）
2. **内存占用**：特征数量增加，内存占用会增大
3. **GPU推荐**：建议使用GPU加速训练

## 文件说明

- `04_lstm_gru_prediction.py`：原始版本（保留作为对比）
- `04_lstm_gru_prediction_enhanced.py`：增强版本（集成stock_prediction-master核心能力）
- `ENHANCEMENT_GUIDE.md`：本文档

## 参考文档

- `stock_prediction-master/docs/system_design.md`：系统设计文档
- `stock_prediction-master/docs/model_strategy.md`：模型策略文档
- `stock_prediction-master/src/stock_prediction/feature_engineering.py`：特征工程实现
- `stock_prediction-master/src/stock_prediction/trainer.py`：训练器实现

