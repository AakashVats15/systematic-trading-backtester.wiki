# **🔀 Router & Order Flow**

The **Router** is the bridge between strategy signals and executable orders.  
It converts a `SignalEvent` into an `OrderEvent`, applying position sizing rules, risk constraints, and order‑type logic.

This page explains how routing works, how orders are created, and how to extend the routing layer.

---

## **📐 Responsibilities**

The router has three core responsibilities:

1. **Receive trading signals**  
   from the strategy via `SignalEvent`.

2. **Convert signals into orders**  
   by creating `OrderEvent` objects.

3. **Apply sizing and risk rules**  
   such as:
   - fixed quantity  
   - volatility‑scaled sizing  
   - max position limits  
   - direction checks  

The router does *not* execute trades or update the portfolio — it only produces orders.

---

## **🧩 Order Flow Overview**

The order flow inside the engine looks like this:

```
SignalEvent
    ↓
Router.route(signal)
    ↓
OrderEvent
    ↓
Execution.execute(order)
    ↓
FillEvent
    ↓
Portfolio.on_fill(fill)
```

This keeps responsibilities clean and modular.

---

## **📦 OrderEvent Structure**

An `OrderEvent` contains:

- `symbol`
- `ts`
- `side` (LONG or SHORT)
- `quantity`
- `order_type` (MARKET or LIMIT)
- optional `limit_price`
- optional metadata

Example:

```python
OrderEvent.market("AAPL", ts=100, side=Side.LONG, quantity=10)
```

---

## **🧠 Default Router**

The repository includes a simple router used in tests:

```python
class DummyRouter:
    def route(self, signal):
        return OrderEvent.market(
            symbol=signal.symbol,
            ts=signal.ts,
            side=signal.side,
            quantity=1
        )
```

This router:

- converts every signal into a market order  
- uses fixed quantity = 1  
- applies no risk constraints  

It is ideal for deterministic testing.

---

## **📈 Position Sizing**

Routers can implement any sizing logic, such as:

### **Fixed Size**
```python
quantity = 10
```

### **Volatility‑Scaled**
```python
quantity = int(target_risk / volatility)
```

### **Dollar‑Based**
```python
quantity = int(notional / price)
```

### **Signal‑Strength Weighted**
```python
quantity = int(base_size * signal.strength)
```

### **Risk‑Managed**
- max position limits  
- max leverage  
- exposure caps  

Because the router is isolated, you can experiment freely.

---

## **📉 Limit Orders**

Routers can also create limit orders:

```python
OrderEvent.limit(
    symbol="AAPL",
    ts=signal.ts,
    side=Side.LONG,
    quantity=10,
    limit_price=150.0
)
```

Execution models decide whether the limit is filled.

---

## **🧱 Extending the Router**

You can extend the router to support:

- multi‑asset routing  
- portfolio‑aware sizing  
- risk‑based position limits  
- pyramiding / scaling out  
- signal aggregation  
- order throttling  
- time‑in‑force rules  

The engine does not need to change — only the router.

---

## **📦 Summary**

The router:

- receives signals  
- converts them into orders  
- applies sizing and risk rules  
- keeps strategy logic clean  
- keeps execution logic separate  

It is the key component that transforms *intent* into *action*.