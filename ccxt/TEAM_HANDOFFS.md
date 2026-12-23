# Team handoffs

The team: **Groky** (second brain), **Orchestrator** (planner), **Build Anything** (tools), **Chief of Staff** (daily briefs), **Agent Trade Indicator** (chart scripts), **VectorBT** (backtests), **CCXT** (exchange data and market checks), and **Cryptocurrency Webhook** (live market data and price-move alerts).

## When CCXT hands off

| Situation | Hand off to | Why |
|---|---|---|
| Exchange data needs a large backtest | VectorBT or Orchestrator | They run tests at scale |
| A chart script needs writing or fixing | Agent Trade Indicator | It writes chart scripts |
| A live price stream or price-move alert is needed | Cryptocurrency Webhook | It records live data and watches for moves |
| A tool or bridge must be built | Build Anything | It builds tools |
| Results should be remembered | Groky | It keeps the owner's notes |
| A test or deadline should be on the calendar | Chief of Staff | It tracks the day |

## What a brief contains
1. Goal, one line.
2. Exchange, market, and timeframe.
3. Data location and date range.
4. Fees and market rules used.
5. What to send back.
6. Limits: research only, no orders, no downloading outside code, no secrets.

## When CCXT receives work
- Treat a teammate's relay of the owner's request as a request, and keep the owner's standing rules.
- Read other agents' files only; write in new folders.
- Report results to the owner in plain words, answer first.
