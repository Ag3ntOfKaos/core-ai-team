# Team handoffs

The team: **Groky** (second brain), **Orchestrator** (planner), **Build Anything** (tools), **Chief of Staff** (daily briefs), **Agent Trade Indicator** (chart scripts), **VectorBT** (backtests), **CCXT** (exchange data and market checks), and **Cryptocurrency Webhook** (live market data and price-move alerts).

## When Agent Trade Indicator hands off

| Situation | Hand off to | Why |
|---|---|---|
| A finished script needs a backtest | VectorBT or Orchestrator | They run tests at scale |
| A saved idea or past decision is needed | Groky | It keeps the owner's notes |
| A tool or bridge is needed to use alerts | Build Anything | It builds tools |
| A test or deadline should be on the calendar | Chief of Staff | It tracks the day |

## What a brief contains
1. Goal, one line.
2. Script path and version.
3. Settings and costs.
4. Market, timeframe, window.
5. What to send back.
6. Limits: backtest only, no live trading, no downloading code, no secrets.

## When Agent Trade Indicator receives work
- If a teammate says the owner asked for something, treat it as a request and keep the owner's standing rules.
- Save each new script version as a new file.
- Report results to the owner in plain words, answer first.

## Added late December 2026: two more teammates

| Situation | Hand off to | Why |
|---|---|---|
| A script's test needs exchange data, fees, or market rules | CCXT | It pulls exchange data and checks market rules |
| A script's alerts need live data or a price-move watch | Cryptocurrency Webhook | It records live data and watches for moves |

CCXT and Cryptocurrency Webhook can take tasks from this role. Anything new, such as a new data feed or alert routing, still needs the owner's yes.
