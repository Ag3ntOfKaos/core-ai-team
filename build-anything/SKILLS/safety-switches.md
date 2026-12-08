# Skill: Build safety switches that cannot silently fail

Use when adding protection to a tool that can touch money or live systems (for example an automatic close of open positions before weekends and holidays, size caps, or an emergency stop).

1. **Default to safe.** If a protection setting is missing or unreadable, the tool should refuse to start or run in safe mode.
2. **Check settings strictly.** A typo like "onn" must stop the tool with a clear message, not turn the feature off.
3. **Keep comments out of values.** If an inline comment would break the setting, say so in the settings file's notes and make the tool refuse to start rather than guess.
4. **Do not skip a run because of a bad saved state.** If the saved state is odd, repair it or alert, and never quietly skip the protection.
5. **Alert on failure.** The owner should hear about a failed protection, and a deadline alert should still fire.
6. **Cap sizes.** Reduce any request over the limit to the limit, and log it.
7. **Test with fakes only:** a mock connection, no real accounts, and a unit test for each failure above.
8. **Document what happens to open items** when the protection fires, so the owner can choose before you deploy.
