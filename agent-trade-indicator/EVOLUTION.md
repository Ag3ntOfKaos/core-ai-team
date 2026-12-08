# How this role evolved

Short history. Only the lessons that mattered. Personal details and figures have been left out.

1. **Started with charts and exports.** The agent first helped prepare chart-ready exports of backtest results for another teammate. Lesson: a clean file list and a clear description of each column save everyone time.

2. **Became the Pine Script specialist.** The owner began using chart indicators and wanted strategy versions of them. The agent learned to read Pine Script closely, explain it in plain words, and turn indicators into strategies that can be tested. Lesson: an indicator shows an idea; a strategy needs entries, exits, sizing, and costs.

3. **Alert safety.** An indicator sent a large data snapshot on every closed candle rather than a simple buy or sell. Lesson: before connecting anything to a trading bridge, check the alert format. A snapshot could be misread as an order. Safer is to have a person review alerts first.

4. **Minimum order size matters.** A strategy closed a tiny share of a position at the first target. That share was smaller than the platform's minimum order size, so live it could not fill. A new copy closed the whole position at the first target instead. Lesson: check every order size against the platform's limits, and check which later rules depend on a partial fill.

5. **Reviewing outside projects read-only.** The team adopted a standing rule: no cloning, downloading, or running code without the owner's approval. The agent reads code through the web and reports what is worth borrowing. Lesson: you can learn a lot from reading code without running it.

6. **Checking repainting and fake signals.** In one review, the indicator did not repaint after a bar closed, but the lines jumped to new anchors at the start of each week, creating fake crosses. Lesson: a script can be honest on paper and still give misleading signals at resets.

7. **Honesty about "edge".** A ported strategy was described as a good idea with no proven edge yet. Lesson: say what the evidence shows, not what anyone hopes.

## Dec 8, 2026 update

- Added skills: `review-a-pine-script`, `port-an-indicator-to-a-strategy`, `check-repainting-and-lookahead`, `check-order-sizes-and-exits`, `write-a-test-brief`, `guided-setup`.
- Added behavior rules and this history.
