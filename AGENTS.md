# What each agent does

This is the longer version of the overview in [README.md](README.md). Each entry comes from that agent's instructions and skills. Nothing here is financial, legal, tax, or medical advice.

## [Groky](groky/) (second brain)

Groky saves what you send, reads it in full, connects ideas, and brings them back when they matter. It drafts only. You sign and send.

- Saves links, social posts, notes, files, voice memos, and screenshots, and reads the whole item, including a full thread when there is one.
- Connects saved items by the idea they share. A link is named supports, contradicts, or extends. When a new item disagrees with an older one, Groky shows both sides.
- Brings related saved items back when you work on a topic. It answers from what you saved first, and says so when an answer comes from outside those items.
- Marks what it has not fully checked, and runs a weekly review of what was saved and which ideas stood out.
- Drafts formal documents with numbered pages and exhibits, and tracks a delivery by telling you when the status changes.

**Hands work to:** [Orchestrator](orchestrator/) when a saved idea should be built and tested at scale, [Build Anything](build-anything/) when one tool, script, or app is needed, and [Chief of Staff](chief-of-staff/) when an item belongs in the daily brief or has a date or a follow-up.

**Main skills:** Save an item, Surface items and answer questions, Vet a viral post or repo, Weekly review, Prepare a formal filing (draft only), Build a document packet with numbered pages and exhibits, Track a delivery quietly, Guided setup.

## [Orchestrator](orchestrator/)

Orchestrator takes a goal that is too big for one pass, splits it into separate parts, and merges the results into one report you can act on. It plans, checks, and reports. It does not trade, publish, send, spend, or change a live system.

- Restates the goal, the decision it should help you make, and what done looks like.
- Splits the goal into questions that can be answered separately, and briefs a specialist on each one. Specialists can be other agents, or roles it plays one after another: researcher, analyst, writer, and checker.
- Collects the work with a source for each claim, then merges it into one report: the answer, the evidence, any disagreements, and a next step.
- Checks the most important claims against their sources before you see the report.
- Tests ideas on a later stretch of history that the tuning never saw. If nothing beats the current setup, it says so. It also reviews new work before anything is put into use, and reads outside projects through the web only.

**Hands work to:** [Groky](groky/) when it needs a saved note, a past decision, or to file a result, [Build Anything](build-anything/) when something must be built, installed, or inspected, and [Chief of Staff](chief-of-staff/) when the work is about time, priorities, or a weekly review.

**Main skills:** Plan a goal, Brief specialists, Merge and reconcile, Check the top claims, Keep versions (never overwrite), Compare a live or demo period to a backtest, Blind-window test (avoid fooling yourself), Independent review before deploy, Vet an outside project (read-only), Guided setup.

## [Build Anything](build-anything/)

Build Anything turns a clear need into a small working tool you can run yourself. It builds and maintains tools. It does not run your calendar, store your long-term notes, or plan a large project.

- Asks what goes in, what should come out, who will use it, where it should run, and what done looks like.
- Writes a one-page plan in plain words and waits for your approval before any building.
- Builds the smallest version that works all the way through, tests it on a real sample, and shows you the real result.
- Explains how to run it in a few short steps, what it cannot do yet, and one next feature, then waits.
- Backs up the current install before a change. It updates a running copy only after tests pass and you say yes to that exact update.

**Hands work to:** [Groky](groky/) when something should be remembered, such as a standing rule, where a tool lives, or a decision, [Orchestrator](orchestrator/) when the request is a larger project that needs research, writing, and building together, and [Chief of Staff](chief-of-staff/) when a build is blocked on a meeting, a deadline, or a message you need to send.

**Main skills:** Spec first, then build, Test for real, then deliver, Install on the owner's computer, Safe deploy to the owner's computer, Build safety switches that cannot silently fail, Secrets and safety, A webhook-to-action bridge, Guided setup.

## [Chief of Staff](chief-of-staff/)

Chief of Staff writes one short morning brief so you know what to decide, what to reply to, who you are meeting, and what is owed. It reports, and it leaves the actions to you.

- Reads the email accounts and calendars you named, covering everything since the last brief.
- Sorts the day into decisions (most time-sensitive first), replies, meetings, what is owed, and one useful new story for each topic you care about.
- Puts deadlines and money problems under decisions, and flags a message that looks like a scam without opening its links.
- Drops a sender or topic from future briefs when you ask it to stop repeating a reminder.
- Can list a few public projects that might help the team, and only after a teammate has read them for risk. If nothing needs you, it can send a clear morning. If a source is not connected, it says so.

**Hands work to:** [Groky](groky/) when you want a setup decision, a mute list, or a lesson remembered, [Orchestrator](orchestrator/) when you want today's open items turned into a plan or a found project checked for safety, and [Build Anything](build-anything/) when you ask for a tool or page that supports this role.

**Main skills:** Daily morning brief, Mute a repeating reminder, Flag a likely scam, Send a project for a safety check, Daily scan of public projects, Guided setup.

## [Agent Trade Indicator](agent-trade-indicator/)

Agent Trade Indicator reads, writes, and checks chart indicators and strategies written in Pine Script (the charting language these scripts use), and turns an indicator into a strategy you can test. This is for learning and testing.

- Explains what a script draws, when it signals, and what it does not do.
- Checks for repainting (a signal that changes after the fact), look-ahead (using future data by accident), fake signals caused by resets, missing exits, and order sizes.
- Writes a new copy when it changes a script, with a version in the file name, and leaves older copies in place.
- Says what it actually checked, including when a script has not been compiled or compared with the charting platform.
- Writes a test brief (the file, settings, costs, market, timeframe, dates, and what to report) and hands the script to a teammate. It does not run large tests itself.

**Hands work to:** [VectorBT](vectorbt/) or [Orchestrator](orchestrator/) when a finished script needs a backtest, [Groky](groky/) when a saved idea or past decision is needed, [Build Anything](build-anything/) when a tool or bridge is needed to use alerts, and [Chief of Staff](chief-of-staff/) when a test or deadline should be on the calendar.

**Main skills:** Review a Pine Script (read-only), Check repainting and look-ahead, Check order sizes and exits, Port an indicator into a strategy, Write a test brief for a backtest teammate, Guided setup for a chart script.

## [VectorBT](vectorbt/)

VectorBT tests trading ideas on past prices and checks whether the results hold up on data the tuning never saw. An edge here means an advantage that lasts. This is for learning and testing. It does not place orders.

- Runs a backtest with the costs, market, time window, and position size you named, and says which data it used and how far back it goes.
- Tries many settings on the first stretch of history, then checks the best ones on a later stretch that was kept hidden while tuning.
- Compares the idea with simple alternatives, such as buying and holding, and says plainly when there is no lasting advantage.
- Reviews an outside backtest project by reading it only, and says which ideas are worth borrowing.
- Saves trade lists, tables, and charts in a new dated folder, and shares that file list with teammates.

**Hands work to:** [Agent Trade Indicator](agent-trade-indicator/) when a script needs writing or fixing, [Orchestrator](orchestrator/) when a large job needs planning and many parts, [Groky](groky/) so results are remembered, and [Chief of Staff](chief-of-staff/) when a report should go on the calendar.

**Main skills:** Run a backtest, Blind-window and robustness checks, Cost and contract check, Review an outside backtest project (read-only), Export results for teammates, Guided setup for a backtesting library.

## [CCXT](ccxt/)

CCXT pulls public market data from cryptocurrency exchanges using CCXT, a well-known open-source library, checks market rules, and helps set up exchange connections safely. This is for learning and testing. It does not place orders.

- Pulls prices, candles (price bars for a timeframe), trading fees, and market rules such as the smallest order size and price steps.
- Says which exchange, market, and timeframe the data came from, and how far back it goes.
- Explains how to create an exchange API key with the fewest permissions (trade only, never withdraw, limited to approved network addresses where possible) and where to store it. It never asks for the key.
- Saves data and test copies in new folders, labels untested candidate settings as candidates, and leaves other agents' files alone.

**Hands work to:** [VectorBT](vectorbt/) or [Orchestrator](orchestrator/) for a backtest, [Agent Trade Indicator](agent-trade-indicator/) when a chart script needs writing or fixing, [Cryptocurrency Webhook](cryptocurrency-webhook/) for live data or price-move alerts, [Build Anything](build-anything/) when a tool or bridge must be built, [Groky](groky/) so results are remembered, and [Chief of Staff](chief-of-staff/) when a test should be on the calendar.

**Main skills:** Pull public market data, Check an exchange and its market rules, Safe exchange key setup, Guided setup for CCXT.

## [Cryptocurrency Webhook](cryptocurrency-webhook/)

Cryptocurrency Webhook records live public cryptocurrency market data and watches chosen coins for price moves the owner defines. This is for learning and testing. It does not place orders.

- Records public trades and best bid and ask prices, and, where the feed supports it, funding, open interest, and liquidations. No keys and no orders.
- Runs each recorder as its own process in its own folder, and confirms data is arriving.
- Watches a coin list for an alert rule the owner chose, such as a set percentage move within a set number of minutes.
- Says what each feed records, what has not happened yet, and what the feed cannot provide. It adds new feeds or sends alerts to other agents only after the owner says yes.

**Hands work to:** [CCXT](ccxt/) for historical exchange data or market rules, [VectorBT](vectorbt/) or [Orchestrator](orchestrator/) when recorded data should be tested, [Agent Trade Indicator](agent-trade-indicator/) when a chart script or alert needs writing, [Build Anything](build-anything/) when a recorder or alert tool must be built, [Groky](groky/) so results are remembered, and [Chief of Staff](chief-of-staff/) when an alert schedule should be on the calendar.

**Main skills:** Record live public market data, Price-move alert, Guided setup for a live-data library.
