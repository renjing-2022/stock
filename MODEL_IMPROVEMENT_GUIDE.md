# 股票预测模型改进指南

## 问题分析

当前模型准确率在30-40%左右，主要原因：

1. **股票预测本质困难**：股票市场具有随机性，短期（1天）预测非常困难
2. **标签定义问题**：±0.8%阈值导致大部分样本都是"震荡"类别，类别不平衡
3. **特征不足**：缺少市场情绪、行业轮动、宏观经济等外部特征
4. **评估指标不当**：只看准确率，没有考虑实际收益和风险

## 改进方案

### 方案1：改变问题定义（推荐⭐⭐⭐⭐⭐）

**从分类改为回归+概率预测**

```python
# 不预测涨跌，而是预测：
# 1. 收益率（回归问题）
# 2. 上涨概率（概率预测）
# 3. 波动率（风险评估）

# 优势：
# - 更符合实际投资需求
# - 可以设置置信度阈值
# - 可以计算预期收益
```

### 方案2：使用置信度阈值（推荐⭐⭐⭐⭐）

**只对高置信度的预测给出建议**

```python
# 添加置信度评估
def predict_with_confidence(model, X):
    logits = model(X)
    probs = torch.softmax(logits, dim=1)
    max_prob = probs.max(dim=1)[0]
    
    # 只对置信度>0.6的预测给出建议
    high_confidence_mask = max_prob > 0.6
    predictions = torch.argmax(logits, dim=1)
    
    return predictions, max_prob, high_confidence_mask

# 使用方式：
# - 高置信度预测：给出明确建议
# - 低置信度预测：建议观望或减少仓位
```

### 方案3：增加外部特征（推荐⭐⭐⭐⭐）

**添加市场情绪、行业、宏观经济特征**

```python
# 1. 市场情绪特征
- 全市场涨跌家数比例
- 涨停板数量
- 成交量变化
- 指数走势

# 2. 行业特征
- 行业轮动指标
- 同行业股票表现
- 行业资金流向

# 3. 宏观经济特征
- 利率变化
- 汇率变化
- 政策事件
```

### 方案4：改变评估方式（推荐⭐⭐⭐⭐⭐）

**使用实际收益而不是准确率**

```python
# 评估指标：
# 1. 夏普比率（Sharpe Ratio）
# 2. 最大回撤（Max Drawdown）
# 3. 胜率（Win Rate）
# 4. 盈亏比（Profit/Loss Ratio）
# 5. 年化收益率

# 回测框架：
def backtest_strategy(predictions, confidence, actual_returns):
    # 只在高置信度时交易
    trades = predictions[confidence > 0.6]
    returns = actual_returns[confidence > 0.6]
    
    # 计算收益指标
    total_return = returns.sum()
    sharpe_ratio = returns.mean() / returns.std() * np.sqrt(252)
    max_drawdown = calculate_max_drawdown(returns.cumsum())
    
    return {
        'total_return': total_return,
        'sharpe_ratio': sharpe_ratio,
        'max_drawdown': max_drawdown,
        'win_rate': (returns > 0).mean()
    }
```

### 方案5：使用集成方法（推荐⭐⭐⭐）

**多个模型投票或平均**

```python
# 1. 模型集成
- LSTM + GRU + Transformer
- 不同时间窗口的模型
- 不同特征的模型

# 2. 投票机制
- 多数投票
- 加权投票（根据历史表现）
- 概率平均
```

### 方案6：调整标签阈值（推荐⭐⭐⭐）

**使用更合理的阈值或动态阈值**

```python
# 当前：±0.8% → 大部分是震荡
# 改进：
# 1. 使用分位数阈值（如：前30%上涨，后30%下跌，中间40%震荡）
# 2. 使用动态阈值（根据市场波动率调整）
# 3. 使用相对阈值（相对于市场平均表现）

def create_labels_with_percentile(df, up_percentile=0.7, down_percentile=0.3):
    next_pct = df['pct_chg'].shift(-1)
    up_threshold = next_pct.quantile(up_percentile)
    down_threshold = next_pct.quantile(down_percentile)
    
    labels = []
    for pct in next_pct:
        if pct > up_threshold:
            labels.append(1)  # 上涨
        elif pct < down_threshold:
            labels.append(0)  # 下跌
        else:
            labels.append(2)  # 震荡
    
    return labels
```

## 实施建议

### 短期改进（1-2天）

1. ✅ **添加置信度阈值**：只对高置信度预测给出建议
2. ✅ **改变评估指标**：使用回测框架评估实际收益
3. ✅ **调整标签阈值**：使用分位数而不是固定阈值

### 中期改进（1周）

1. ✅ **添加市场情绪特征**：使用 `01_data_fetch.py` 获取的市场数据
2. ✅ **实现模型集成**：训练多个模型并投票
3. ✅ **改进损失函数**：使用Focal Loss处理类别不平衡

### 长期改进（1个月）

1. ✅ **添加外部数据源**：宏观经济、行业数据
2. ✅ **使用Transformer模型**：更好的序列建模能力
3. ✅ **实现强化学习**：学习交易策略而非单次预测

## 代码示例

### 示例1：置信度阈值预测

```python
def predict_with_confidence_threshold(model, X, confidence_threshold=0.6):
    """只返回高置信度的预测"""
    model.eval()
    with torch.no_grad():
        logits = model(X)
        probs = torch.softmax(logits, dim=1)
        max_probs, predictions = torch.max(probs, dim=1)
        
        # 过滤低置信度预测
        high_conf_mask = max_probs > confidence_threshold
        high_conf_preds = predictions[high_conf_mask]
        high_conf_probs = max_probs[high_conf_mask]
        
        return {
            'predictions': high_conf_preds.cpu().numpy(),
            'confidences': high_conf_probs.cpu().numpy(),
            'mask': high_conf_mask.cpu().numpy()
        }
```

### 示例2：回测评估

```python
def evaluate_strategy(predictions, confidences, actual_returns, confidence_threshold=0.6):
    """评估策略的实际表现"""
    mask = confidences > confidence_threshold
    
    if mask.sum() == 0:
        return {'error': '没有高置信度预测'}
    
    # 只考虑高置信度预测
    filtered_preds = predictions[mask]
    filtered_returns = actual_returns[mask]
    
    # 计算收益（假设：预测上涨则买入，预测下跌则卖出）
    strategy_returns = []
    for pred, ret in zip(filtered_preds, filtered_returns):
        if pred == 1:  # 预测上涨
            strategy_returns.append(ret)
        elif pred == 0:  # 预测下跌
            strategy_returns.append(-ret)  # 做空
        else:  # 震荡
            strategy_returns.append(0)  # 不交易
    
    strategy_returns = np.array(strategy_returns)
    
    # 计算指标
    total_return = strategy_returns.sum()
    sharpe = strategy_returns.mean() / (strategy_returns.std() + 1e-8) * np.sqrt(252)
    win_rate = (strategy_returns > 0).mean()
    max_drawdown = calculate_max_drawdown(strategy_returns.cumsum())
    
    return {
        'total_return': total_return,
        'sharpe_ratio': sharpe,
        'win_rate': win_rate,
        'max_drawdown': max_drawdown,
        'num_trades': len(strategy_returns)
    }
```

## 结论

**关键点：**
1. 股票预测准确率低是正常的，即使是专业投资者也很难持续获得高准确率
2. 重点应该放在**风险控制和收益优化**，而不是单纯追求准确率
3. 使用**置信度阈值**可以显著提高建议的质量
4. **回测评估**比准确率更能反映实际投资价值

**建议的实施顺序：**
1. 先添加置信度阈值（最快，效果明显）
2. 然后实现回测评估（验证改进效果）
3. 最后添加外部特征（长期改进）

