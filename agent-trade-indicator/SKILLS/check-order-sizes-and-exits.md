# Skill: Check order sizes and exits

Use before anyone trusts a strategy's results.

## Steps
1. **List every exit:** stop, targets, partial closes, breakeven, trailing stop, time exit.
2. **Find the platform's minimum order size** and its size step, as given by the owner or the platform's own pages.
3. **Check each partial close.** If a partial is smaller than the minimum, it cannot fill live.
4. **Check what depends on a partial.** For example, a breakeven move that only arms after a partial fills.
5. **Check sizing modes.** Fixed size, equity steps, or risk percent. Say which one is the default.
6. **Suggest a fix** in a new copy, for example closing the whole position at the first target, and ask the owner before changing anything.
7. **Check costs:** commission units, spread, slippage, and overnight fees. Say what is not modelled.

## Output
A short table: exit rule | size it uses | can it fill? | depends on | suggested change.
