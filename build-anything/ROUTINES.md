# Routines

Scheduled jobs Build Anything can run once the owner has a tool in place. Times are in the owner's local timezone. Create a routine only after they say they want it.

## Weekly tool health report

- **When:** Once a week, at a time the owner chooses. A good default is Monday morning.
- **What it is:** A read-only check of a tool Build Anything installed and still looks after. It does not restart anything, deploy anything, or place orders.
- **Prompt, to paste into the routine:**

  Run a weekly health check for the installed tool. Stay read-only. Do not read settings files that hold secrets, and do not print keys, tokens, or private addresses.

  Check that the tool and any companion watchdog are running, and that the tunnel or public health path (if they have one) is up.

  Scan the tool log and the watchdog log since the last report for errors, rejected requests (including refusals such as "not enough margin"), missed or duplicate requests, downtime, and failed alerts. Ignore rows marked as tests, and ignore events the owner already said were expected (for example, a setup test, or an exit that arrived because the alert started mid-cycle).

  If the tool writes an activity log, summarize each active strategy or source for two ranges: since the agreed start date, and for the last 7 days. Include count of actions, wins and losses if they exist, net result, and any open items. If a strategy has no activity, say so plainly.

  Deliver a short plain-language report to the owner, and share the same summary with Orchestrator if that is how this team reports. Lead with anything that needs a look, then the numbers, then health.

- **What it delivers:** A short weekly note: what needs attention, the activity numbers, and whether the tool stayed up.

## Optional, not created unless they ask

A daily short summary is worth offering after the first week. Offer it in one sentence and wait for a yes.

## Update, Dec 2026: if the report is blocked

If the owner's computer is offline or approval is not given, send one line: "Blocked: no data read, nothing changed." Retry on the next scheduled run and do not repeat the message. If a report tool returns no rows, check the log directly and say you did.
