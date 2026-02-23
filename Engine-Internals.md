<html>
<body>
<h1><strong>⚙️ Engine Internals</strong></h1>
<p>The <strong>Engine</strong> is the central orchestrator of the Systematic Trading Backtester.<br>
It coordinates all components — data handler, strategy, router, execution model, and portfolio — using a clean, event‑driven loop.</p>
<p>This page explains how the engine works under the hood, how events flow through it, and how to extend or customize its behavior.</p>
<hr>
<h2><strong>📐 Overview</strong></h2>
<p>The engine is responsible for:</p>
<ul>
<li>Pulling market data</li>
<li>Dispatching events to the correct components</li>
<li>Maintaining the simulation loop</li>
<li>Tracking when the backtest should stop</li>
<li>Ensuring each component receives the right event at the right time</li>
</ul>
<p>It does <strong>not</strong> contain trading logic — that belongs to the strategy, router, and execution model.</p>
<hr>
<h2><strong>🔄 Event Loop</strong></h2>
<p>At the heart of the engine is a simple but powerful loop:</p>
<pre><code>while data.has_next():
    event = data.next()
    dispatch(event)
</code></pre>
<p>Each event triggers a specific dispatch path:</p>

Event Type | Dispatch Method | Target Component
-- | -- | --
MarketEvent | _dispatch_market() | Strategy
SignalEvent | _dispatch_signal() | Router
OrderEvent | _dispatch_order() | Execution
FillEvent | _dispatch_fill() | Portfolio


<p>This keeps the engine clean and predictable.</p>
<hr>
<h2><strong>🧩 Engine Responsibilities</strong></h2>
<h3><strong>1. Pull Market Data</strong></h3>
<p>The engine calls:</p>
<pre><code class="language-python">event = data_handler.next()
</code></pre>
<p>This produces a <code>MarketEvent</code>, which starts the event chain.</p>
<hr>
<h3><strong>2. Dispatch Market Events</strong></h3>
<p>Market events go to the strategy:</p>
<pre><code class="language-python">signal = strategy.on_bar(event)
</code></pre>
<p>If the strategy returns a <code>SignalEvent</code>, the engine dispatches it immediately.</p>
<hr>
<h3><strong>3. Dispatch Signal Events</strong></h3>
<p>Signals go to the router:</p>
<pre><code class="language-python">order = router.route(signal)
</code></pre>
<p>The router converts signals into executable orders.</p>
<hr>
<h3><strong>4. Dispatch Order Events</strong></h3>
<p>Orders go to the execution model:</p>
<pre><code class="language-python">fill = execution.execute(order)
</code></pre>
<p>Execution models simulate fills, slippage, and commissions.</p>
<hr>
<h3><strong>5. Dispatch Fill Events</strong></h3>
<p>Fills go to the portfolio:</p>
<pre><code class="language-python">portfolio.on_fill(fill)
</code></pre>
<p>The portfolio updates:</p>
<ul>
<li>positions</li>
<li>equity</li>
<li>cash</li>
<li>history</li>
</ul>
<hr>
<h2><strong>📦 Engine Structure</strong></h2>
<p>A simplified version of the engine looks like this:</p>
<pre><code class="language-python">class Engine:
    def __init__(self, data, strategy, router, execution, portfolio):
        self.data = data
        self.strategy = strategy
        self.router = router
        self.execution = execution
        self.portfolio = portfolio

    def run(self):
        while self.data.has_next():
            event = self.data.next()
            self._step(event)

    def _step(self, event):
        if event.is_market():
            self._dispatch_market(event)
        elif event.is_signal():
            self._dispatch_signal(event)
        elif event.is_order():
            self._dispatch_order(event)
        elif event.is_fill():
            self._dispatch_fill(event)
</code></pre>
<p>Each dispatch method is small and focused.</p>
<hr>
<h2><strong>🧠 Why This Architecture Works</strong></h2>
<h3><strong>Decoupled</strong></h3>
<p>The engine doesn’t know strategy logic, execution rules, or portfolio accounting.</p>
<h3><strong>Extensible</strong></h3>
<p>You can plug in:</p>
<ul>
<li>new strategies</li>
<li>new execution models</li>
<li>new routers</li>
<li>new data feeds</li>
</ul>
<p>without modifying the engine.</p>
<h3><strong>Testable</strong></h3>
<p>Each component can be tested independently using synthetic events.</p>
<h3><strong>Realistic</strong></h3>
<p>Professional OMS/EMS systems use the same event‑driven pattern.</p>
<hr>
<h2><strong>📊 Example Event Flow</strong></h2>
<p>Here’s a full cycle for one bar of data:</p>
<pre><code>MarketEvent(symbol="AAPL", ts=1, price=150)
    ↓
Strategy.on_bar → SignalEvent(LONG)
    ↓
Router.route → OrderEvent(MARKET BUY 10)
    ↓
Execution.execute → FillEvent(price=150)
    ↓
Portfolio.on_fill → update positions &amp; equity
</code></pre>
<p>This repeats until the data handler is exhausted.</p>
<hr>
<h2><strong>🧱 Extending the Engine</strong></h2>
<p>You can extend the engine by:</p>
<ul>
<li>Adding pre‑ or post‑processing hooks</li>
<li>Injecting risk checks</li>
<li>Adding logging or analytics</li>
<li>Supporting multi‑asset event batching</li>
<li>Adding asynchronous execution models</li>
</ul>
<p>The engine is intentionally minimal so extensions remain clean.</p>
<hr>
<h2><strong>📦 Summary</strong></h2>
<p>The engine:</p>
<ul>
<li>Drives the entire backtest</li>
<li>Routes events between components</li>
<li>Maintains a clean event‑driven architecture</li>
<li>Enables modular, testable, extensible system design</li>
</ul>
<p>It is the backbone of the framework and the reason the system remains clean and scalable.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>