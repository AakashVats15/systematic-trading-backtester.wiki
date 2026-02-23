# **🧠 Strategy Development Guide**

Strategies are the core of the Systematic Trading Backtester.  
They define *how* trading decisions are made, transforming market data into actionable trading signals.

This page explains how strategies work, how to build your own, and how they integrate with the event‑driven architecture.

---

## **📐 Strategy Responsibilities**

A strategy has three primary responsibilities:

1. **Receive market data**  
   via `on_bar(MarketEvent)`

2. **Generate trading signals**  
   by returning a `SignalEvent` (or `None`)

3. **Maintain internal state**  
   such as indicators, rolling windows, or model parameters

Strategies do *not* place orders, execute trades, or update the portfolio — they only produce signals.

---

## **🧩 BaseStrategy**

All strategies inherit from `BaseStrategy`:

```python
class BaseStrategy:
    def on_bar(self, event: MarketEvent):
        raise NotImplementedError
```

This keeps the interface simple and predictable.

---

## **📊 Example: Momentum Strategy**

The repository includes a simple momentum strategy:

```python
class MomentumStrategy(BaseStrategy):
    def __init__(self, lookback=5):
        self.lookback = lookback
        self.prices = []

    def on_bar(self, event):
        price = event.price
        self.prices.append(price)

        if len(self.prices) < self.lookback:
            return None

        if price > self.prices[-self.lookback]:
            return SignalEvent(event.symbol, event.ts, Side.LONG, strength=1.0)
        else:
            return SignalEvent(event.symbol, event.ts, Side.SHORT, strength=1.0)
```

This strategy:

- stores recent prices  
- compares the current price to a past price  
- emits a LONG or SHORT signal  

---

## **📉 Example: Mean Reversion Strategy**

Also included:

```python
class MeanReversionStrategy(BaseStrategy):
    def __init__(self, lookback=5):
        self.lookback = lookback
        self.prices = []

    def on_bar(self, event):
        price = event.price
        self.prices.append(price)

        if len(self.prices) < self.lookback:
            return None

        mean = sum(self.prices[-self.lookback:]) / self.lookback

        if price < mean:
            return SignalEvent(event.symbol, event.ts, Side.LONG, strength=1.0)
        else:
            return SignalEvent(event.symbol, event.ts, Side.SHORT, strength=1.0)
```

This strategy:

- computes a rolling mean  
- buys when price is below mean  
- sells when price is above mean  

---

## **🧱 Writing Your Own Strategy**

To create a new strategy:

1. Create a file in `backtester/strategies/`
2. Inherit from `BaseStrategy`
3. Implement `on_bar(self, event)`
4. Return a `SignalEvent` or `None`

Example template:

```python
from backtester.core.event import SignalEvent, Side
from backtester.strategies.base_strategy import BaseStrategy

class MyStrategy(BaseStrategy):
    def __init__(self, param1, param2):
        self.param1 = param1
        self.param2 = param2
        self.state = {}

    def on_bar(self, event):
        price = event.price

        # your logic here
        if some_condition:
            return SignalEvent(event.symbol, event.ts, Side.LONG, strength=1.0)

        return None
```

---

## **📡 How Strategies Integrate with the Engine**

The engine calls:

```python
signal = strategy.on_bar(market_event)
```

If a signal is returned:

- the engine dispatches it to the router  
- the router converts it into an order  
- the execution model fills it  
- the portfolio updates  

This keeps strategy logic clean and isolated.

---

## **🧠 Best Practices**

### **Keep strategies stateless or minimally stateful**
State should be:
- small  
- explicit  
- easy to reset  

### **Avoid mixing responsibilities**
Strategies should *not*:
- place orders  
- update the portfolio  
- compute performance metrics  

### **Use rolling windows**
For indicators like:
- moving averages  
- volatility  
- momentum  

### **Return `None` when no signal is needed**
This keeps the event loop clean.

---

## **📦 Summary**

A strategy:

- receives market data  
- computes indicators or patterns  
- emits trading signals  
- remains isolated from execution and accounting  

This modular design makes strategies easy to write, test, and extend.