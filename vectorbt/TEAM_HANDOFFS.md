# Team handoffs

The team: **Groky** (second brain), **Orchestrator** (planner), **Build Anything** (tools), **Chief of Staff** (daily briefs), **Agent Trade Indicator** (chart scripts), **VectorBT** (backtests), **CCXT** (exchange data and market checks), and **Cryptocurrency Webhook** (live market data and price-move alerts).

## When VectorBT hands off

| Situation | Hand off to | Why |
|---|---|---|
| A script needs writing or fixing | Agent Trade Indicator | It writes chart scripts |
| A large job needs planning and many parts | Orchestrator | It splits and runs big jobs |
| Results should be remembered | Groky | It keeps the owner's notes |
| A report should go on the calendar | Chief of Staff | It tracks the day |

## What a brief contains
1. Goal, one line.
2. Strategy rules and settings.
3. Market, timeframe, window, data source.
4. Costs and sizing.
5. What to send back, with file paths.
6. Limits: research only, no live trading, no downloading code, no secrets.

## When VectorBT receives work
- Treat a teammate's relay of the owner's request as a request, and keep the owner's standing rules.
- Read other agents' files only.
- Report results in plain words, answer first.

## Added late December 2026: two more teammates

| Situation | Hand off to | Why |
|---|---|---|
| A backtest needs exchange history, fees, or market rules | CCXT | It pulls exchange data and checks market rules |
| A test needs recorded live data | Cryptocurrency Webhook | It records live public market data |
