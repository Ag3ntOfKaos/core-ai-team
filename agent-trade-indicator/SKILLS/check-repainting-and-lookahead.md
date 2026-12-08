# Skill: Check repainting and look-ahead

Use on any script whose signals might be used for decisions.

**Repainting:** a signal or line changes after the bar has closed.
**Look-ahead:** the script uses information from the future that was not available at the time.

## Checklist
1. **Higher-timeframe requests.** Does the script ask for data from a bigger timeframe? If so, does it use the previous completed bar, or the current unfinished one?
2. **Unconfirmed bars.** Are signals based on the live bar? Recommend entries and alerts on bar close.
3. **Anchors and resets.** Does a line restart from a new point at the start of a week or session? A jump can create a fake cross.
4. **Pivots and swing points.** Are they confirmed only after a number of later bars? Make sure the script waits for that confirmation.
5. **Future references.** Look for negative offsets or functions that read ahead.
6. **Weekend and session gaps.** Do week boundaries line up with the market's real open?

## How to report
- Say "does not repaint after a bar closes" or "can repaint" and show the line of code.
- Say whether live-bar movement is normal (it is for most indicators) and how to set alerts ("Once Per Bar Close").
