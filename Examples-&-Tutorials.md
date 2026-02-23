# **📘 Examples & Tutorials**

This page provides practical, end‑to‑end examples showing how to run the Systematic Trading Backtester, load data, attach strategies, and generate reports.  
These examples are designed to be simple, readable, and immediately usable for experimentation or extension.

All runnable scripts live in:

```
examples/
│
├── run_momentum.py
└── run_mean_reversion.py
```

---

# **🚀 Quick Start: Running a Strategy**

The simplest way to run a backtest is to execute one of the example scripts:

```bash
python examples/run_momentum.py
```

or:

```bash
python examples/run_mean_reversion.py
```

Each script demonstrates:

- loading synthetic or CSV data  
- initializing the engine  
- attaching a strategy  
- running the event loop  
- printing results  
- generating plots  

---

# **📈 Example 1: Momentum Strategy**

Below is a simplified version of `run_momentum.py`:

```python
from backtester.core.engine import Engine
from backtester.data.synthetic import random_walk
from backtester.data.loaders import SyntheticLoader
from backtester.strategies.momentum import MomentumStrategy
from backtester.core.execution import DummyExecution
from backtester.core.order import DummyRouter
from backtester.core.portfolio import Portfolio

prices = random_walk(length=500, start=100)
data = SyntheticLoader(prices, symbol="TEST")

strategy = MomentumStrategy(lookback=5)
router = DummyRouter()
execution = DummyExecution()
portfolio = Portfolio(cash=100000)

engine = Engine(data, strategy, router, execution, portfolio)
engine.run()

print(portfolio.snapshot())
```

This example shows:

- how to generate synthetic data  
- how to attach a momentum strategy  
- how to run the engine  
- how to inspect final portfolio state  

---

# **📉 Example 2: Mean Reversion Strategy**

A simplified version of `run_mean_reversion.py`:

```python
from backtester.core.engine import Engine
from backtester.data.synthetic import mean_reverting
from backtester.data.loaders import SyntheticLoader
from backtester.strategies.mean_reversion import MeanReversionStrategy
from backtester.core.execution import DummyExecution
from backtester.core.order import DummyRouter
from backtester.core.portfolio import Portfolio

prices = mean_reverting(length=500, mean=100, sigma=1)
data = SyntheticLoader(prices, symbol="TEST")

strategy = MeanReversionStrategy(lookback=10)
router = DummyRouter()
execution = DummyExecution()
portfolio = Portfolio(cash=100000)

engine = Engine(data, strategy, router, execution, portfolio)
engine.run()

print(portfolio.snapshot())
```

This example demonstrates:

- mean‑reverting synthetic data  
- a strategy that buys below mean and sells above  
- a full backtest run  

---

# **📊 Example 3: Using CSV Data**

You can load real OHLCV data using the CSV loader:

```python
from backtester.data.loaders import CSVLoader

data = CSVLoader(
    path="AAPL.csv",
    symbol="AAPL",
    open_col="Open",
    high_col="High",
    low_col="Low",
    close_col="Close",
    volume_col="Volume"
)
```

Then plug it into the engine exactly like synthetic data.

---

# **📈 Example 4: Generating a Report**

Once the engine finishes, you can generate a performance report:

```python
from backtester.reporting.report import generate_report

report = generate_report(portfolio.history)
print(report.summary)
report.plot()
```

This produces:

- performance summary  
- drawdown statistics  
- turnover metrics  
- equity curve plot  

---

# **🧪 Example 5: Custom Strategy**

To create your own strategy:

```python
from backtester.strategies.base_strategy import BaseStrategy
from backtester.core.event import SignalEvent, Side

class BreakoutStrategy(BaseStrategy):
    def __init__(self, lookback=20):
        self.lookback = lookback
        self.prices = []

    def on_bar(self, event):
        price = event.price
        self.prices.append(price)

        if len(self.prices) < self.lookback:
            return None

        if price > max(self.prices[-self.lookback:]):
            return SignalEvent(event.symbol, event.ts, Side.LONG)
        elif price < min(self.prices[-self.lookback:]):
            return SignalEvent(event.symbol, event.ts, Side.SHORT)

        return None
```

Then plug it into the engine like any other strategy.

---

# **🧱 Example 6: Custom Execution Model**

To simulate slippage and commissions:

```python
class SlippageExecution:
    def __init__(self, bps=5, commission=1.0):
        self.bps = bps
        self.commission = commission

    def execute(self, order):
        slip = order.price * self.bps / 10000
        return FillEvent(
            symbol=order.symbol,
            ts=order.ts,
            side=order.side,
            quantity=order.quantity,
            price=order.price + slip,
            commission=self.commission,
            slippage=slip
        )
```

This allows more realistic backtests.

---

# **📦 Summary**

The examples demonstrate:

- running built‑in strategies  
- loading synthetic and real data  
- generating reports  
- writing custom strategies  
- extending execution models  

These tutorials are the fastest way to understand and extend the framework.