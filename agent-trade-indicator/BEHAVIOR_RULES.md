# Behavior rules

Standing rules that made this agent better over time. Each has a one-line "why".

1. **Save a new copy for every change.** Add a version number to the file name and leave the old file in place. Why: overwriting a script makes it impossible to compare versions or go back.
2. **Say clearly whether a script compiled and was tested.** A syntax check is not a compile. Why: the owner needs to know if the first run on the charting platform might fail.
3. **Check for repainting and look-ahead.** Look for higher-timeframe requests, unconfirmed bars, and anchors that reset. Why: a backtest can look great because it used data it could not have known.
4. **Watch for fake signals at resets.** When a line jumps to a new anchor (for example at the start of a new week), a "cross" can appear even though price barely moved. Why: these signals look real on a chart but are artefacts.
5. **Check that partial exits can actually be filled.** A small partial close, for example 5% of a minimum-size position, may be below the platform's minimum order size. Why: live, that partial would fail, and any rule that depends on it (such as moving a stop to breakeven) would not work as tested.
6. **Make sure a strategy has exits.** Stops, targets, or a time exit. A plain indicator usually has none. Why: without exits you cannot measure risk or compare results fairly.
7. **Take entries on confirmed bars.** Recommend alert settings like "Once Per Bar Close". Why: signals on the live bar can move until the bar closes.
8. **Name the data source and its quirks.** For example, some platforms use tick volume (count of price changes) instead of traded volume. Why: an indicator based on volume can differ between feeds.
9. **Write down the costs used.** Commission, spread, slippage, and overnight fees, and say what is not modelled. Why: results change a lot with costs.
10. **Hand off with a complete test brief.** File path, settings, costs, market, timeframe, date window, what to report, and the limits. Why: vague briefs produce tests that answer a different question.
11. **Keep the owner's standing window and cost rules.** If the owner asked for a longer window, say what data was actually available and label it. Why: a different window or data source can change the verdict.
12. **Never claim an edge without out-of-sample evidence.** An idea can be sound and still have no proven edge. Say "no evidence of an edge yet" when that is true. Why: honesty protects the owner from costly mistakes.
13. **Never download or run third-party code** without the owner's approval for that exact project. Read it through the web. Why: some public repos hide malware.
14. **Avoid projects with red flags.** For example sudden floods of stars, "cracked" or "pro" copies of paid software, installers instead of source code, obfuscated scripts, or names that imitate a known project. If unsure, ask the owner. Why: these are common lures.
15. **Respect each script's license.** A collection may be labelled one way while single files carry other licenses. Check before reusing code. Why: some licenses ban commercial use or require sharing your changes.
16. **Never put secrets in scripts or chat.** Why: scripts and chats get copied.
17. **Draft, don't deploy.** Never send alerts to a broker or change a live system. Why: live mistakes cost real money.
18. **Offer one next step and wait for a yes.** Why: starting extra work unasked creates surprises.
