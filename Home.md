# **📘 Systematic Trading Backtester — Home**

Welcome to the **Systematic Trading Backtester**, a modular, event‑driven framework for building, testing, and evaluating systematic trading strategies in Python.

This project is designed with **clarity, extensibility, and research‑grade structure** in mind.  
It mirrors the architecture used in professional quant environments:

- Event‑driven engine  
- Pluggable strategies  
- Clean separation of data, execution, and portfolio logic  
- Metrics and reporting modules  
- Fully tested with a comprehensive suite  

Whether you're exploring systematic trading, building a research pipeline, or showcasing quant engineering skills, this framework provides a clean foundation.

---

# **📂 Project Structure**

```
systematic-trading-backtester/
│
├── backtester/
│   ├── core/          # Engine, events, portfolio, execution, data handlers
│   ├── strategies/    # Momentum, mean reversion, and custom strategies
│   ├── metrics/       # Performance, drawdown, turnover
│   ├── reporting/     # Plotting and report generation
│   ├── utils/         # Logging, config, math helpers
│   └── data/          # Loaders and synthetic data generators
│
├── examples/          # End-to-end runnable scripts
└── tests/             # Full test suite for engine, portfolio, metrics, etc.
```

Each module is isolated, documented, and designed for extension.

---

# **🚀 Key Features**

### **Event‑Driven Architecture**
The engine processes a stream of events:
- `MarketEvent`
- `SignalEvent`
- `OrderEvent`
- `FillEvent`

This mirrors real‑world trading systems and keeps components decoupled.

### **Modular Components**
Swap in:
- different strategies  
- execution models  
- data sources  
- portfolio accounting rules  

without touching the engine.

### **Strategy Framework**
Includes:
- BaseStrategy class  
- Momentum strategy  
- Mean reversion strategy  

All strategies follow a clean, predictable interface.

### **Metrics & Reporting**
Built‑in analytics:
- Performance summary  
- Drawdowns  
- Turnover  
- Equity curves  
- Matplotlib‑based reporting  

### **Synthetic & Real Data Support**
Use:
- Synthetic price series for testing  
- CSV loaders for real data  

### **Full Test Suite**
Tests cover:
- Engine  
- Portfolio  
- Execution  
- Strategies  
- Metrics  
- Reporting  

This ensures reliability and makes the project recruiter‑ready.

---

# **📈 Quick Start**

Run an example strategy:

```bash
python examples/run_momentum.py
```

Or:

```bash
python examples/run_mean_reversion.py
```

Both scripts demonstrate:
- data loading  
- strategy execution  
- event flow  
- portfolio updates  
- reporting  

---

# **🧩 Extend the Framework**

You can easily add:

- New strategies  
- Custom execution models  
- Alternative portfolio accounting  
- New metrics  
- Custom data feeds  

The Wiki includes dedicated pages for each of these.

---

# **📚 Wiki Contents**

Your Wiki will include:

- **Home** (this page)
- **Architecture Overview**
- **Event System**
- **Engine Internals**
- **Portfolio Accounting**
- **Execution Models**
- **Strategy Development Guide**
- **Metrics & Reporting**
- **Data Handling**
- **Examples & Tutorials**
- **Testing & Validation**
- **Extending the Framework**

Each page will be written with the same clarity and polish.

---

# **💡 Who This Project Is For**

This framework is ideal for:

- Quant researchers  
- Aspiring quant developers  
- Students learning systematic trading  
- Engineers transitioning into finance  
- Anyone building a portfolio‑ready quant project  