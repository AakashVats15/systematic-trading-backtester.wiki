# **📥 Data Handling**

The **Data Handling** subsystem provides the market data that drives the entire backtest.  
It is responsible for loading, generating, and streaming data into the engine as a sequence of `MarketEvent`s.

This page explains how data flows through the system, how synthetic and real data are supported, and how to extend the data layer.

---

## **📐 Overview**

The data subsystem lives in:

```
backtester/data/
│
├── loaders.py      # CSV loaders, file-based feeds
└── synthetic.py    # synthetic price series for testing
```

And the abstract interface is defined in:

```
backtester/core/data_handler.py
```

The engine interacts with data exclusively through this interface.

---

# **🔌 Data Handler Interface**

All data handlers implement two key methods:

```python
has_next() -> bool
next() -> MarketEvent
```

This makes the engine completely agnostic to:

- data source  
- data format  
- data frequency  
- data size  

The engine simply pulls events until the data handler is exhausted.

---

## **📊 MarketEvent Output**

Every call to `next()` must return a `MarketEvent`:

```python
MarketEvent(
    symbol="AAPL",
    ts=timestamp,
    payload={"open":..., "high":..., "low":..., "close":..., "volume":...}
)
```

This event triggers the entire strategy → router → execution → portfolio pipeline.

---

# **🧪 Synthetic Data**

Located in: `data/synthetic.py`

Synthetic data is extremely useful for:

- testing  
- debugging  
- deterministic behavior  
- validating strategies  
- unit tests  

The module includes utilities to generate:

### **Random Walks**
```python
prices = synthetic.random_walk(length=1000, start=100)
```

### **Mean-Reverting Series**
```python
prices = synthetic.mean_reverting(length=1000, mean=100, sigma=1)
```

### **Trend Series**
```python
prices = synthetic.trend(length=1000, slope=0.1)
```

Synthetic data is used heavily in the test suite to ensure reproducibility.

---

# **📁 CSV & File-Based Loaders**

Located in: `data/loaders.py`

This module provides:

### **CSV Loader**
Load OHLCV data from a CSV file:

```python
loader = CSVLoader("AAPL.csv", symbol="AAPL")
```

### **Custom Column Mapping**
Support for different CSV formats:

```python
CSVLoader(path, symbol, open_col="Open", close_col="Close", ...)
```

### **Multiple Symbols**
You can extend the loader to support multi-asset feeds.

---

# **🔄 Data Streaming**

The data handler streams data one bar at a time:

```python
while data.has_next():
    event = data.next()
    engine._step(event)
```

This design supports:

- daily bars  
- minute bars  
- tick data  
- synthetic series  
- custom feeds  

The engine does not need to change — only the data handler.

---

# **🧱 Extending the Data Layer**

You can implement your own data handler by subclassing the base interface:

### **1. API Feeds**
- Polygon  
- AlphaVantage  
- Yahoo Finance  
- Binance  
- Interactive Brokers  

### **2. Database Feeds**
- SQL  
- Parquet  
- HDF5  

### **3. Live Data Simulation**
- replay historical data at real-time speed  
- inject delays or jitter  

### **4. Multi-Asset Data**
- stream multiple symbols  
- synchronize timestamps  
- emit batched events  

The modular design makes this straightforward.

---

# **📦 Summary**

The Data Handling subsystem:

- loads and streams market data  
- produces `MarketEvent`s for the engine  
- supports synthetic and real data  
- is easy to extend  
- keeps the engine fully decoupled from data sources  

It is the foundation of the event-driven pipeline.