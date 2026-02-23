# **📊 Metrics & Reporting**

The **Metrics & Reporting** layer transforms raw backtest results into meaningful analytics, summaries, and visualizations.  
It is the analytical heart of the framework — where performance, risk, and behavior of a strategy become visible and interpretable.

This page explains how metrics are computed, how reporting works, and how to extend this layer.

---

## **📐 Overview**

The metrics subsystem is organized into three modules:

```
backtester/metrics/
│
├── performance.py   # returns, sharpe, volatility, equity stats
├── drawdown.py      # drawdown series, max drawdown, duration
└── turnover.py      # position changes, trading activity
```

And the reporting subsystem:

```
backtester/reporting/
│
├── plots.py         # equity curves, drawdowns, bar charts
└── report.py        # summary report generation
```

Together, they provide a complete evaluation toolkit.

---

# **📈 Performance Metrics**

Located in: `metrics/performance.py`

This module computes core performance statistics such as:

### **Returns**
- cumulative return  
- per‑period returns  
- log returns  

### **Volatility**
- standard deviation of returns  
- annualized volatility  

### **Sharpe Ratio**
```
Sharpe = mean(returns) / std(returns)
```

### **Equity Curve Statistics**
- final equity  
- peak equity  
- trough equity  
- total return  

### **Summary Output**
The module typically returns a dictionary:

```python
{
    "total_return": ...,
    "volatility": ...,
    "sharpe": ...,
    "final_equity": ...,
}
```

This is used by the reporting layer.

---

# **📉 Drawdown Analysis**

Located in: `metrics/drawdown.py`

Drawdowns measure the decline from a peak in the equity curve.

The module computes:

### **Drawdown Series**
```
drawdown[t] = equity[t] - max_equity_up_to_t
```

### **Max Drawdown**
Largest peak‑to‑trough decline.

### **Drawdown Duration**
How long it takes to recover from a drawdown.

### **Summary Output**
```python
{
    "max_drawdown": ...,
    "max_duration": ...,
}
```

Drawdowns are essential for understanding risk, not just returns.

---

# **🔄 Turnover Metrics**

Located in: `metrics/turnover.py`

Turnover measures how frequently the strategy changes positions.

### **Absolute Position Changes**
```
abs_diff = abs(position[t] - position[t-1])
```

### **Total Turnover**
Sum of all absolute changes.

### **Average Turnover**
Mean of absolute changes.

### **Use Cases**
- evaluating trading frequency  
- estimating transaction costs  
- comparing strategies  

Turnover is especially important for high‑frequency or mean‑reversion strategies.

---

# **📊 Reporting Layer**

The reporting subsystem turns metrics into readable outputs and visualizations.

---

## **📈 Plots**

Located in: `reporting/plots.py`

Includes functions to generate:

- equity curve plots  
- drawdown plots  
- bar charts for returns  
- turnover visualizations  

These plots help visualize:

- performance over time  
- risk exposure  
- trading behavior  

---

## **📄 Report Generation**

Located in: `reporting/report.py`

This module assembles:

- performance summary  
- drawdown summary  
- turnover summary  
- plots  
- metadata  

into a structured report object.

This can be extended to:

- export PDFs  
- generate HTML dashboards  
- integrate with Jupyter notebooks  

The current implementation focuses on clean, modular Python outputs.

---

# **🧱 Extending Metrics & Reporting**

You can easily add:

### **New Metrics**
- Sortino ratio  
- Calmar ratio  
- Beta / alpha  
- Value‑at‑Risk  
- Expected shortfall  

### **New Plots**
- rolling Sharpe  
- rolling volatility  
- exposure charts  
- trade markers on price charts  

### **Custom Reports**
- multi‑strategy comparison  
- walk‑forward analysis  
- parameter sweeps  

The modular design makes this straightforward.

---

# **📦 Summary**

The Metrics & Reporting layer:

- computes performance, risk, and trading activity  
- visualizes equity curves and drawdowns  
- produces structured summaries  
- supports extension and customization  
- turns raw backtest output into actionable insight  

It is the analytical engine of the framework and a key part of evaluating systematic strategies.