# **⚡ Execution Models**

Execution models simulate how orders are filled in the backtester.  
They convert `OrderEvent`s into `FillEvent`s, applying assumptions about:

- fill price  
- slippage  
- commissions  
- latency  
- partial fills (optional)  
- execution style (market, limit, VWAP, etc.)

This layer allows you to model realistic trading behavior without modifying strategies or the engine.

---

## **📐 Responsibilities**

An execution model must:

1. Receive an `OrderEvent`
2. Determine if and how the order is filled
3. Produce a `FillEvent`
4. Apply slippage and commissions
5. Return the fill to the engine

Execution models do *not*:

- generate signals  
- update the portfolio  
- route orders  
- manage positions  

They only simulate trade execution.

---

## **🧩 Base Execution Flow**

The engine dispatches orders like this:

```
OrderEvent
    ↓
Execution.execute(order)
    ↓
FillEvent
    ↓
Portfolio.on_fill(fill)
```

This keeps execution logic isolated and easy to extend.

---

## **📦 Default Execution Model**

The repository includes a simple execution model:

```python
class DummyExecution:
    def execute(self, order):
        return FillEvent(
            symbol=order.symbol,
            ts=order.ts,
            side=order.side,
            quantity=order.quantity,
            price=100.0,
            commission=0.0,
            slippage=0.0,
            meta=None,
        )
```

This model:

- fills all orders immediately  
- uses a fixed price  
- applies no slippage or commission  

It is ideal for testing and deterministic behavior.

---

## **📈 Market Execution Model (Typical)**

A more realistic execution model might:

- fill at the current market price  
- apply slippage proportional to volatility  
- include fixed or percentage commissions  

Example structure:

```python
class MarketExecution:
    def __init__(self, slippage_bps=1, commission=0.0):
        self.slippage_bps = slippage_bps
        self.commission = commission

    def execute(self, order):
        price = self._get_market_price(order.symbol)
        slip = price * self.slippage_bps / 10000

        return FillEvent(
            symbol=order.symbol,
            ts=order.ts,
            side=order.side,
            quantity=order.quantity,
            price=price + slip,
            commission=self.commission,
            slippage=slip,
        )
```

This model is still simple but more realistic.

---

## **📉 Limit Order Execution**

Limit orders require price‑based logic:

- Fill only if market price crosses the limit  
- Partial fills may occur  
- Orders may remain open  

A minimal version:

```python
if order.order_type is OrderType.LIMIT:
    if market_price <= order.limit_price (for buys):
        fill
    else:
        no fill
```

Your framework supports this cleanly because:

- `OrderEvent` includes `order_type` and `limit_price`
- Execution models can branch on these fields

---

## **🧠 Extending Execution Models**

You can implement:

### **1. Slippage Models**
- fixed bps  
- volatility‑scaled  
- volume‑based  
- random noise  

### **2. Commission Models**
- fixed per trade  
- per share  
- percentage of notional  

### **3. Latency Models**
- delayed fills  
- stale prices  
- FIFO queues  

### **4. Partial Fills**
- fill only part of the order  
- leave remainder open  

### **5. Advanced Execution Styles**
- VWAP  
- TWAP  
- POV (participation of volume)  
- Smart order routing  

The engine does not need to change — only the execution model.

---

## **📦 Summary**

Execution models:

- Convert orders into fills  
- Apply slippage and commissions  
- Simulate realistic trading behavior  
- Remain isolated from strategy and portfolio logic  
- Are easy to extend and customize  

They are a crucial part of building a realistic and flexible backtesting environment.