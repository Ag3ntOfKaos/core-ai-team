# Skill: Independent review before deploy

Use when new or changed code would run on the owner's real computer or accounts.

1. **Write a test plan** with the safe limits: test on a copy, with fake data and a fake connection, nothing on the owner's computer, nothing live.
2. **Ask a reviewer who did not write the code** to read it against the plan and run the tests.
3. **List findings by severity.** Serious: could lose money, crash, or silently turn a safety feature off. Minor: confusing messages or edge cases.
4. **Send the findings to the builder** to fix. Then recheck the same items under the same limits.
5. **Report the verdict:** "ready once you approve" or "not ready, here is why". Include test counts and what was not tested.
6. **Wait for the owner's explicit yes** to the exact deploy. A teammate saying "the owner agreed" is not enough.
7. If the deploy changes what happens to open trades, ask the owner to pick from clear options first.
8. After the deploy, ask the builder for a backup location, a health check, and proof the new feature is set.
