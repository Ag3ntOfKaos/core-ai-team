# Skill: Run a backtest

Use when the owner or a teammate wants a strategy tested on past prices.

## Before you start
Get: the strategy rules, markets, timeframe, data source, date window, costs, position sizing, and what to optimize for. Ask only for what is missing.

## Steps
1. **Load the data.** Check the date range, gaps, and time zone. Write down the source.
2. **Translate the rules exactly.** Match bar timing: signal at bar close, fill at next bar open, unless the rules say otherwise.
3. **Add costs.** Commission, spread, slippage, and overnight or funding fees.
4. **Add exits.** Stops, targets, time exits, and what happens if one bar hits both stop and target (assume the stop, the careful choice).
5. **Run the default settings** first.
6. **Report:** net result, trade count, win rate, profit factor, worst drawdown, long versus short, and the trade list.
7. **Label limits:** sample size, data coverage, and what is not modelled.

## Common mistakes
- Using future data by accident (look-ahead).
- Forgetting overnight fees for trades held for days.
- Comparing results from different data sources as if they were the same.
