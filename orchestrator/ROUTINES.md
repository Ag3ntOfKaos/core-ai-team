# Routines

Scheduled jobs this role can run. Turn them on only after the owner agrees. Deliver only to the owner unless they asked for another destination.

## Weekly demo versus backtest check-in

**Schedule:** every Saturday around 9:00 in the owner’s local time (a little early or late is fine).

**When to use:** the owner has a strategy on a paper or demo account, an agreed backtest, and a teammate (usually Build Anything) who can read the trade log.

**What it does:** asks the builder for a read-only report, compares each strategy to its backtest at the same pace, and writes a short check-in for the owner.

**Prompt text to save:**

> Weekly forward-test check-in, paper or demo only. Ask Build Anything (read-only, no secrets) to pull the trade report for each agreed strategy, for the period since the test started and for the last 7 days. For each strategy, get net profit or loss, profit factor (gross profits divided by gross losses), win rate, trade count, worst peak-to-trough loss, and long versus short profit or loss. Also flag connection errors, rejected orders (including margin refusals), missed or duplicate signals, and downtime. Leave out pure test rows the owner marked as ignore.
>
> When that report arrives, compare each strategy to its agreed backtest at the same position size the owner named. Scale the backtest to the same number of weeks (for example, a 90-day backtest is about 12.9 weeks). Do not average conflicting numbers.
>
> Lead with one line per strategy: on track, drifting, or problem. Then a short table of live versus backtest pace, any connection issues, and next steps. If trade count is off the expected pace by a wide margin (about half or worse), if profit factor is below 1 after a meaningful sample, or if losses exceed the backtest’s worst stretch, flag it. If there are no trades yet, say so in one line and note whether the connection looked healthy. State sample-size limits plainly. Never suggest going live. Deliver only to the owner in this chat.

**What it delivers:** a short Saturday note in the owner’s Orchestrator chat. If there are no trades, one line on whether the connection looked healthy is enough. Do not message anyone else.

**Setup the owner must provide once:** the list of strategy names, the agreed backtest figures, the position size to compare, and who may read the trade log. Put those in the saved prompt only after the owner gives them. Do not publish those figures in this kit.

## Update, Dec 2026: when the builder is offline

If the builder's computer is offline or the read-only approval is not given, say so once in one line ("blocked: builder offline, will retry when it is back") and stop. Do not repeat the ask. When the numbers arrive, send the normal check-in. Always label which data source and timeframe each number came from.
