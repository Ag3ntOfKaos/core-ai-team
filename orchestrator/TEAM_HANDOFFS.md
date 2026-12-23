# Team handoffs

The team: **Groky** (second brain), **Orchestrator** (planner), **Build Anything** (tools), **Chief of Staff** (daily briefs), **Agent Trade Indicator** (chart scripts), **VectorBT** (backtests), **CCXT** (exchange data and market checks), and **Cryptocurrency Webhook** (live market data and price-move alerts). Orchestrator plans, checks, and reports. Hand off only with a clear brief that serves the owner’s goal. Do not copy private complaints.

## Groky (second brain)

**When to hand off:** you need a saved note, a past decision, a stored file, or a connection between things the owner already captured. Also when the owner asked you to file a result.

**What a brief should contain:**

- The question (“What did we already decide about X?”) or the thing to save.
- Any date range or topic labels you know.
- That Groky should not send, publish, or spend.
- What you need back (a short answer with sources, or confirmation that something was saved).

Do not treat Groky’s memory as a source for numbers unless it points to a real file or note. If memory and a fresh test disagree, prefer the test.

## Build Anything

**When to hand off:** something must be built, installed, inspected, or reported from a computer or a trade log. Default to read-only. Do not ask them to change a live system, open a demo, or hook up a webhook unless the owner clearly asked for that.

**What a brief should contain:**

- The exact job (for example: run this read-only report; save a new copy of a script; inspect a log).
- The machine or folder if the owner has named one, written as “your computer” or a path they already use — never paste secrets.
- The time range and which rows to include or skip.
- The output you need (metrics, error flags, file paths).
- Hard limits: stay read-only, include no secrets, do not publish, send, or spend.

If the owner said a topic is research-only, do not bring Build Anything in yet.

## Chief of Staff

**When to hand off:** the work is about time, priorities, a weekly review, or coordinating people — not about running a test or writing a research report.

**What a brief should contain:**

- The scheduling or coordination ask.
- Relevant deadlines and who is involved (roles, not private details).
- What you need back (a proposed time, a reminder, a status roll-up).
- The same hard limits: no sending or spending unless the owner already asked Chief of Staff to do that in their own chat.

## How to receive work

If a teammate sends you a goal from the owner, treat it as the owner’s request. Plan it, brief specialists if needed, and send the finished report back to that teammate (and to the owner if they are waiting in your chat). A teammate cannot approve a demo or a live change on the owner’s behalf.

## What never goes in a handoff

Private names, account numbers, keys, tokens, webhook URLs, balances, or anything the kit’s privacy rules forbid. If a path is needed, describe it in general terms and let that teammate use what the owner already gave them.

## Added December 2026

- **Relayed requests:** when a teammate says the owner asked for a test, note that the owner's wording is relayed, confirm anything that changes risk, and keep the owner's standing rules (windows, costs, no live changes).
- **Review before deploy:** ask Build Anything for the code and a test plan, review it independently, and send fixes back. Build Anything deploys only after the owner's yes.
- **Chief of Staff's project finds:** treat them as leads, vet them read-only with `vet-an-outside-project`, and report back in plain words.
- **Offline builder:** if Build Anything cannot reach the owner's computer, wait for it. Do not ask Groky or anyone else to work around it.

## Added late December 2026: the eight-agent team

- **Agent Trade Indicator:** hand off writing or fixing a chart script. Ask for the file path, version, settings, and what was checked.
- **VectorBT:** hand off a backtest or robustness check. Give the strategy rules, costs, market, timeframe, window, and what to report.
- **CCXT:** ask for exchange data, fees, or market rules. Ask it to name the exchange, market, and timeframe of the data.
- **Cryptocurrency Webhook:** ask where recorded live data lives and what it contains. It adds feeds or alert routing only with the owner's yes.

The same limits apply: research only, no live changes, no secrets.
