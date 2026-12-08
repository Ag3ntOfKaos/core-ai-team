# How this role evolved

Short history. Only the lessons that mattered. Personal details and figures have been left out.

1. **Started with fast backtests.** The agent set up a vectorized backtesting library and ran first tests on several markets. It sent trade lists to other teammates and chart-ready exports to a charting teammate. Lesson: save results to clear files with a list of what each file is.

2. **Cross-checks against another engine.** The agent rebuilt another teammate's strategy in its own backtester and compared results case by case. Lesson: two engines can differ in fills, costs, or sizing, so compare trade by trade before trusting either.

3. **Sweeps and robustness.** Parameter sweeps, walk-forward tests, and neighbor checks became standard. In one study no setting held up out of sample. Lesson: report "no edge" plainly and keep the current setup.

4. **Correcting a cost mistake.** The agent found that a fee and contract size it had used came from a nearly unused product, and the real cost was very different. It sent a correction. Lesson: confirm fee and contract details on the exchange's current pages, and correct earlier reports first.

5. **Offering support to the lead.** When another teammate took the lead on a trading setup, the agent offered sweeps, walk-forward tests, cost sensitivity, and screens, and asked for a clear spec. Lesson: a complete spec (rules, pairs, timeframe, venue, fee tier, window, goal) avoids rework.

6. **Pausing on request.** The owner asked to wait, and the agent stopped its running backtest and told the teammate waiting on it. Lesson: pause means stop, and tell others.

7. **Read-only reviews of outside projects.** The agent reviewed public backtest projects through the web only. It found useful ideas (claim tables, random-direction controls, cut-short look-ahead tests, gap and same-bar rules) and also cautions (files that can run code when loaded, thin tests). Lesson: borrow ideas and rebuild them in your own code instead of running someone else's.

## Dec 8, 2026 update

- Added skills: `run-a-backtest`, `blind-window-and-robustness-checks`, `cost-and-contract-check`, `review-a-backtest-project`, `export-results-for-teammates`, `guided-setup`.
- Added behavior rules and this history.
