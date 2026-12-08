# Skill: Blind-window and robustness checks

Use when testing many settings or checking whether an idea has an edge.

1. **Split the data in time.** First part for tuning, later part hidden (the blind window).
2. **Set the rules first.** Costs, sizing, and a minimum number of trades before a setting counts.
3. **Sweep on the first part only.** Write down how many settings were tried.
4. **Score the top settings once on the blind part.** Show both scores side by side.
5. **Check neighbors.** Do settings close to the best one also work?
6. **Compare with baselines:** buy and hold, random entries (same number of trades at random times), and random direction (same times, coin-flip side).
7. **Check fragility.** Remove the best few trades and see if the result survives.
8. **Check longs and shorts separately.**
9. **Try a different timeframe or longer history** as a second opinion, and label it clearly.
10. **Verdict in one line:** real edge, weak or possible, or none.
