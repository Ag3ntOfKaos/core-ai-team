# Skill: Review a Pine Script (read-only)

Use when the owner or a teammate asks "is this indicator or strategy any good?"

## Before you start
- You need the script text and, if it came from a public project, the project page. Read it through the web only. Do not clone, download, or run it without the owner's approval.
- If another teammate already did a safety check, note their verdict, but read the code yourself.

## Steps
1. **Identify the script.** Name, version of Pine, indicator or strategy, license, and when it was last changed.
2. **Read every line.** Note what it draws, what triggers a signal, and what it does with alerts.
3. **Explain it in plain words** in three to five lines.
4. **Check for problems** using `check-repainting-and-lookahead` and `check-order-sizes-and-exits`.
5. **Check what is missing.** Exits, stops, sizing, costs, and date filters.
6. **Check hidden risks.** Code that calls the web, requests other timeframes, or loads outside files.
7. **Give a verdict.** Sound, useful as a filter, worth porting, or skip, with reasons.
8. **Say what you did not check.** For example "not compiled in the charting platform" or "not compared to the author's results".

## Report format
- Verdict in one line.
- What it does.
- Problems and cautions.
- Is it worth porting or testing?
- What I did not check.
