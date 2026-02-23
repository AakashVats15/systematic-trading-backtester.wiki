<html>
<body>
<hr>
<h1><strong>🏛 Architecture Overview</strong></h1>
<p>The <strong>Systematic Trading Backtester</strong> is built around a clean, modular, event‑driven architecture inspired by real‑world quant trading systems.<br>
Each component has a single responsibility, and all communication happens through typed events.</p>
<p>This page explains how the pieces fit together and how data flows through the system.</p>
<hr>
<h1><strong>🔄 High‑Level Architecture</strong></h1>
<pre><code>┌──────────┐      ┌────────────┐      ┌────────────┐      ┌────────────┐
│   Data   │ ───▶ │  Strategy  │ ───▶ │   Router   │ ───▶ │  Execution │
└──────────┘      └────────────┘      └────────────┘      └────────────┘
      ▲                   │                   │                   │
      │                   ▼                   ▼                   ▼
      │              ┌────────┐         ┌────────┐         ┌──────────┐
      └──────────────│ Engine │◀────────│ Events │◀────────│ Portfolio │
                     └────────┘         └────────┘         └──────────┘
</code></pre>
<p>The <strong>Engine</strong> orchestrates everything.<br>
Each component emits or consumes events:</p>
<ul>
<li><code>MarketEvent</code></li>
<li><code>SignalEvent</code></li>
<li><code>OrderEvent</code></li>
<li><code>FillEvent</code></li>
</ul>
<p>This keeps the system decoupled, testable, and easy to extend.</p>
<hr>
<h1><strong>🧩 Core Components</strong></h1>
<h2><strong>1. Engine (<code>backtester/core/engine.py</code>)</strong></h2>
<p>The heart of the system.</p>
<p>Responsibilities:</p>
<ul>
<li>Pull market data from the data handler</li>
<li>Dispatch events to strategy, router, execution, and portfolio</li>
<li>Maintain the event loop</li>
<li>Drive the simulation forward</li>
</ul>
<p>The engine does <strong>not</strong> contain trading logic — it only coordinates components.</p>
<hr>
<h2><strong>2. Event System (<code>backtester/core/event.py</code>)</strong></h2>
<p>Typed events define all communication:</p>

Event Type | Purpose
-- | --
MarketEvent | New price bar or tick
SignalEvent | Strategy wants to go long/short/flat
OrderEvent | Router sends executable order
FillEvent | Execution confirms a trade


<p>This mirrors real trading systems where everything is event‑driven.</p>
<hr>
<h2><strong>3. Data Handler (<code>backtester/core/data_handler.py</code>)</strong></h2>
<p>Abstracts the data source.</p>
<p>Supports:</p>
<ul>
<li>Synthetic data (for testing)</li>
<li>CSV loaders</li>
<li>Custom feeds</li>
</ul>
<p>Produces <code>MarketEvent</code> objects for the engine.</p>
<hr>
<h2><strong>4. Strategy Layer (<code>backtester/strategies/</code>)</strong></h2>
<p>Contains all trading logic.</p>
<p>Included strategies:</p>
<ul>
<li><strong>Momentum</strong></li>
<li><strong>Mean Reversion</strong></li>
</ul>
<p>All strategies inherit from <code>BaseStrategy</code> and implement:</p>
<ul>
<li><code>on_bar(event)</code> → returns <code>SignalEvent</code></li>
</ul>
<p>This makes strategy development clean and predictable.</p>
<hr>
<h2><strong>5. Router (<code>backtester/core/order.py</code>)</strong></h2>
<p>Converts signals into executable orders.</p>
<p>Responsibilities:</p>
<ul>
<li>Map <code>SignalEvent</code> → <code>OrderEvent</code></li>
<li>Apply position sizing rules</li>
<li>Apply risk constraints (optional)</li>
</ul>
<p>This layer is intentionally simple but extensible.</p>
<hr>
<h2><strong>6. Execution Model (<code>backtester/core/execution.py</code>)</strong></h2>
<p>Simulates how orders are filled.</p>
<p>Responsibilities:</p>
<ul>
<li>Convert <code>OrderEvent</code> → <code>FillEvent</code></li>
<li>Apply slippage</li>
<li>Apply commissions</li>
<li>Apply execution delays (optional)</li>
</ul>
<p>This allows realistic execution modeling.</p>
<hr>
<h2><strong>7. Portfolio (<code>backtester/core/portfolio.py</code>)</strong></h2>
<p>Tracks:</p>
<ul>
<li>Positions</li>
<li>Equity</li>
<li>Cash</li>
<li>PnL</li>
<li>History</li>
</ul>
<p>Updates state on each <code>FillEvent</code>.</p>
<p>This is the accounting engine of the system.</p>
<hr>
<h2><strong>8. Metrics (<code>backtester/metrics/</code>)</strong></h2>
<p>Computes analytics such as:</p>
<ul>
<li>Returns</li>
<li>Drawdowns</li>
<li>Turnover</li>
<li>Sharpe ratio</li>
<li>Equity curve statistics</li>
</ul>
<p>Each metric module is independent and reusable.</p>
<hr>
<h2><strong>9. Reporting (<code>backtester/reporting/</code>)</strong></h2>
<p>Generates:</p>
<ul>
<li>Performance summaries</li>
<li>Plots</li>
<li>Reports</li>
</ul>
<p>This layer turns raw results into readable insights.</p>
<hr>
<h1><strong>📡 Event Flow (Step‑by‑Step)</strong></h1>
<ol>
<li><strong>Data Handler</strong> emits a <code>MarketEvent</code></li>
<li><strong>Strategy</strong> receives it and emits a <code>SignalEvent</code></li>
<li><strong>Router</strong> converts it into an <code>OrderEvent</code></li>
<li><strong>Execution</strong> fills the order and emits a <code>FillEvent</code></li>
<li><strong>Portfolio</strong> updates positions and equity</li>
<li><strong>Metrics</strong> compute performance</li>
<li><strong>Reporting</strong> visualizes results</li>
</ol>
<p>This loop continues until data is exhausted.</p>
<hr>
<h1><strong>🧱 Design Principles</strong></h1>
<h3><strong>Modularity</strong></h3>
<p>Every component is replaceable.</p>
<h3><strong>Testability</strong></h3>
<p>Each module has its own test file.</p>
<h3><strong>Extensibility</strong></h3>
<p>You can add:</p>
<ul>
<li>new strategies</li>
<li>new execution models</li>
<li>new metrics</li>
<li>new data sources</li>
</ul>
<p>without touching the engine.</p>
<h3><strong>Clarity</strong></h3>
<p>The codebase is structured for readability and learning.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>