# Skill: Review an outside backtest project (read-only)

Use when the owner or a teammate points to a public project with a backtester.

1. **Do not clone, download, install, or run it.** Read through the web only.
2. **Check the basics:** age, number of changes, authors, license, stars, and open issues.
3. **Look for risks by reading:** hidden code, network calls, install hooks, saved data files that can run code when opened, and settings that open a service to the network.
4. **Check the method:** are entries at the next bar open? Are gaps past a stop handled? What happens if a bar hits both stop and target? Are costs included?
5. **Check the tests:** does it test for look-ahead? Does it cover all settings and paths?
6. **Compare claims with code.** Is "held-out" data really held out?
7. **Answer:** adopt, borrow ideas only, or skip. Name the ideas worth borrowing and how to rebuild them in your own code.
