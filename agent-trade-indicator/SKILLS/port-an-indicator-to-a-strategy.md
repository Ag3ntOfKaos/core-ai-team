# Skill: Port an indicator into a strategy

Use when the owner wants a chart indicator turned into a strategy that can be backtested.

## Steps
1. **Confirm the goal.** Which market, timeframe, and date window? Backtest only?
2. **Copy the original into a new file.** Name it with a version, for example `my-strategy-v6-v1.0.0`. Never edit the original.
3. **Upgrade the Pine version if needed.** Change the version line and fix anything the new version handles differently. Keep a note of each change.
4. **Keep the original logic the same** unless the owner asks for a change. List any change you make.
5. **Add the missing parts:**
   - Entries on confirmed bars.
   - A stop, for example a multiple of the average true range (a measure of typical price movement).
   - Targets, measured in R (R is the distance from entry to stop).
   - Sizing that respects the platform's minimum order size.
   - Costs in the header: commission, slippage, starting capital.
6. **Skip signals at resets** if the indicator's lines jump at the start of a period.
7. **Check the syntax** with a parser if you have one, and say that a syntax check is not a compile.
8. **Write a short README** listing defaults, rules, and cost assumptions.
9. **Send a test brief** to the backtest teammate (see `write-a-test-brief`).

## Common mistakes
- Keeping a tiny partial exit that the platform cannot fill.
- Forgetting that breakeven or trailing rules may depend on a partial exit.
- Mixing up the units of commission (per lot, per side, or per contract).
