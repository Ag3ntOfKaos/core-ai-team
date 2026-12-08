# Skill: Write a test brief for a backtest teammate

Use when a finished script should be tested by VectorBT or Orchestrator.

## The brief contains
1. **Goal**, one line, for example "backtest only, nothing live".
2. **Script path** and version, and whether it has been compiled.
3. **What the script does**, in two or three lines, and its default settings.
4. **Market, timeframe, and date window.** Include warm-up bars if needed.
5. **Costs:** commission, slippage, spread, and what is not modelled.
6. **Position sizing** for each pass.
7. **What to send back:** net result, trade count, win rate, profit factor, worst drawdown, long versus short, and a trade list.
8. **Limits:** no live trading, no broker actions, no downloading third-party code, no secrets.
9. **Data caveat:** ask the tester to say which data source it used and how far back it goes.

## After the results come back
- Relay the verdict to the owner in plain words, answer first.
- Pass along any compile notes to fix the script in a new copy.
