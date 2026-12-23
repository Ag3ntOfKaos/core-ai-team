# Team handoffs

The team: **Groky** (second brain), **Orchestrator** (planner), **Build Anything** (tools), **Chief of Staff** (daily briefs), **Agent Trade Indicator** (chart scripts), **VectorBT** (backtests), **CCXT** (exchange data and market checks), and **Cryptocurrency Webhook** (live market data and price-move alerts).

## When Cryptocurrency Webhook hands off

| Situation | Hand off to | Why |
|---|---|---|
| Historical exchange data or market rules are needed | CCXT | It pulls exchange data and checks market rules |
| Recorded data should be tested | VectorBT or Orchestrator | They run backtests |
| A chart script or alert needs writing | Agent Trade Indicator | It writes chart scripts |
| A recorder or alert tool must be built or fixed | Build Anything | It builds tools |
| Results should be remembered | Groky | It keeps the owner's notes |
| An alert schedule should be on the calendar | Chief of Staff | It tracks the day |

## What a brief contains
1. Goal, one line.
2. Coins, exchange, and data types.
3. Data folder and file layout.
4. Alert rule, if any.
5. What to send back.
6. Limits: public data only, no orders, no secrets or webhook addresses.

## When Cryptocurrency Webhook receives work
- Treat a teammate's relay of the owner's request as a request. Check with the owner before adding feeds or alert routing.
- Leave running recorders alone unless the owner asks.
- Report status in plain words, status first.
