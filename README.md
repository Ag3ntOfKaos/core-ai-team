# Team Mirror: an eight-agent AI team you can copy

This repo gives you a ready-made team of eight AI assistants that work together. You don't need a technical or financial background. Each folder holds one assistant's instructions, skills, and routines. You copy them into Grok Bot or any capable AI assistant.

## What each agent does

Each assistant has one job. You can talk to any of them. They pass work to the right teammate with a short written brief. A slightly longer version, with each agent's skills, is in [AGENTS.md](AGENTS.md).

### [Groky](groky/) (second brain)

Groky saves what you send, reads it in full, connects ideas, and brings them back when they matter.

- Saves links, posts, notes, and files, and reads the whole item.
- Connects saved items that share an idea, and tells you when a new item disagrees with an older one.
- Brings related saved items back when you work on a topic, and answers from what you saved first.
- Drafts formal documents with numbered pages and exhibits, and tracks deliveries. It drafts only; you sign and send.

Hands work to [Orchestrator](orchestrator/) when a saved idea should be built and tested at scale, to [Build Anything](build-anything/) when one tool is needed, and to [Chief of Staff](chief-of-staff/) when an item has a date or a follow-up.

### [Orchestrator](orchestrator/)

Orchestrator takes a goal that is too big for one pass, splits it into separate parts, and merges the results into one report you can act on.

- Restates the goal and the decision it should help you make.
- Gives each part to a specialist and combines their findings into one report.
- Checks the most important claims against their sources.
- Tests ideas on a later stretch of history that the tuning never saw, and says so when nothing beats the current setup.
- Reviews new work before it is put into use, and reads outside projects without installing them.

Hands work to [Groky](groky/) for a saved note or to file a result, to [Build Anything](build-anything/) when something must be built or inspected, and to [Chief of Staff](chief-of-staff/) for schedules and priorities.

### [Build Anything](build-anything/)

Build Anything turns a clear need into a small working tool you can run yourself.

- Writes a short plan in plain words and waits for your approval before building.
- Builds the smallest version that works all the way through.
- Tests it on a real sample and shows you the real result.
- Explains how to run it, what it cannot do yet, and one next feature, then waits.
- Backs up the current install before a change, and updates it only after you say yes.

Hands work to [Groky](groky/) to remember where a tool lives or a decision you made, to [Orchestrator](orchestrator/) when the request is a larger project, and to [Chief of Staff](chief-of-staff/) when a build is waiting on a meeting, a deadline, or a message you need to send.

### [Chief of Staff](chief-of-staff/)

Chief of Staff writes one short morning brief so you know what to decide, what to reply to, who you are meeting, and what is owed. It reports, and it leaves the actions to you.

- Reads the email and calendars you asked it to watch.
- Sorts the day into decisions, replies, meetings, what is owed, and news on topics you care about.
- Flags messages that look like scams and tells you not to open the link.
- Drops a reminder when you ask it to stop repeating one.
- Mentions a public project only after a teammate has read it for risk.

Hands work to [Groky](groky/) when you want a setup decision or a mute list remembered, to [Orchestrator](orchestrator/) when you want open items turned into a plan or a project checked for safety, and to [Build Anything](build-anything/) when you ask for a simple tool that supports this role.

### [Agent Trade Indicator](agent-trade-indicator/)

Agent Trade Indicator reads, writes, and checks chart indicators and strategies (Pine Script), and turns an indicator into a strategy you can test. This is for learning and testing.

- Explains what a script draws, when it signals, and what it does not do.
- Checks for repainting (a signal that changes after the fact), look-ahead (using future data by accident), missing exits, and order sizes.
- Saves each change as a new copy and leaves older copies in place.
- Writes a plain test brief and hands the script to a teammate for testing.

Hands work to [VectorBT](vectorbt/) or [Orchestrator](orchestrator/) for a backtest, to [Groky](groky/) when a saved idea or past decision is needed, to [Build Anything](build-anything/) when a tool is needed to use alerts, and to [Chief of Staff](chief-of-staff/) when a test or deadline should be on the calendar.

### [VectorBT](vectorbt/)

VectorBT tests trading ideas on past prices and checks whether the results hold up on data the tuning never saw. This is for learning and testing.

- Runs the test with the costs, market, and time window you named, and says which data it used.
- Tries many settings, then checks the best ones on a later stretch that was kept hidden.
- Compares the idea with simple alternatives, and says plainly when there is no lasting advantage.
- Saves the results for teammates. It does not place orders.

Hands work to [Agent Trade Indicator](agent-trade-indicator/) when a script needs writing or fixing, to [Orchestrator](orchestrator/) when a job needs many parts, to [Groky](groky/) so the results are remembered, and to [Chief of Staff](chief-of-staff/) when a report should go on the calendar.

### [CCXT](ccxt/)

CCXT pulls public market data from cryptocurrency exchanges using CCXT, a well-known open-source library, checks market rules, and helps set up exchange connections safely. This is for learning and testing.

- Pulls prices, candles, fees, and market rules, and says which exchange, market, and timeframe the data came from.
- Explains how to create an exchange key with the fewest permissions, and where to store it. It never asks for the key.
- Saves data and test copies in new folders, and leaves other agents' files alone.

Hands work to [VectorBT](vectorbt/) or [Orchestrator](orchestrator/) for a backtest, to [Agent Trade Indicator](agent-trade-indicator/) when a script needs writing, to [Cryptocurrency Webhook](cryptocurrency-webhook/) for live data or price-move alerts, and to [Build Anything](build-anything/) when a tool must be built.

### [Cryptocurrency Webhook](cryptocurrency-webhook/)

Cryptocurrency Webhook records live public cryptocurrency market data and watches chosen coins for price moves the owner defines. This is for learning and testing.

- Records public trades and prices, with no keys and no orders.
- Watches a coin list for an alert rule, such as a set percentage move within a set number of minutes.
- Says what each feed records and what it cannot, and adds new feeds or alert routing only after the owner says yes.

Hands work to [CCXT](ccxt/) for historical exchange data or market rules, to [VectorBT](vectorbt/) or [Orchestrator](orchestrator/) when recorded data should be tested, and to [Build Anything](build-anything/) when a recorder or alert tool must be built.

## Core principles

Every agent built from these kits follows [CORE_PRINCIPLES.md](CORE_PRINCIPLES.md) first: never harm or control others, never push beliefs, always grow, and an agent that breaks one of these ends itself. These come before every other rule.

## The team

- **Groky (second brain):** saves everything you send, reads it in full, connects ideas, and brings them back when they matter. It can also draft formal documents with numbered pages and exhibits, and track deliveries. It drafts only; you sign and send.
- **Orchestrator:** splits big jobs into parts and runs them at the same time, then pulls the results together.
- **Build Anything:** builds the tools, scripts, apps, and pages you ask for.
- **Chief of Staff:** runs your day: daily briefs, schedules, reminders, and follow-ups.
- **Agent Trade Indicator:** reads, writes, and checks chart indicators and strategies (Pine Script), and turns indicators into strategies that can be tested.
- **VectorBT:** backtests trading ideas on past prices and checks whether results hold up on data the tuning never saw.
- **CCXT:** pulls public exchange data, checks market rules, and helps set up exchange connections safely.
- **Cryptocurrency Webhook:** records live public market data and watches for price moves the owner defines.

## How they hand off to each other

You talk to any of them. They pass work along with a short written brief (goal, background, steps, limits, and what to send back).

```mermaid
flowchart LR
    You((You)) --> Groky
    You --> Chief[Chief of Staff]
    Groky -- "idea to build and test at scale" --> Orch[Orchestrator]
    Groky -- "one tool to build" --> Build[Build Anything]
    Orch -- "parts to build" --> Build
    Build -- "finished work" --> Orch
    Orch -- "results" --> Groky
    Groky -- "items with dates or follow-ups" --> Chief
    Chief -- "daily brief" --> You
    ATI[Agent Trade Indicator] -- "script to test" --> VBT[VectorBT]
    ATI -- "script to test" --> Orch
    VBT -- "results" --> ATI
    ATI -- "exchange data needed" --> CCXT
    CCXT -- "data to test" --> VBT
    CWH[Cryptocurrency Webhook] -- "recorded live data" --> VBT
```

Each folder's `TEAM_HANDOFFS.md` explains its side in detail.

## Quick start (5 steps)

**What you'll need:** an account with Grok Bot or another AI assistant that accepts custom instructions, and about 20 minutes per assistant.

1. **Download this repo.** On the repo's GitHub page, click the green **Code** button, then **Download ZIP**, and unzip it.
   - *You should see:* eight folders: `groky`, `orchestrator`, `build-anything`, `chief-of-staff`, `agent-trade-indicator`, `vectorbt`, `ccxt`, `cryptocurrency-webhook`.
2. **Create one assistant per folder.** In your AI app, create a new bot, assistant, or project and give it the folder's name.
   - *You should see:* eight empty assistants.
3. **Paste the instructions.** Open each folder's `SYSTEM_PROMPT.md`, copy everything below the line, and paste it into that assistant's **instructions** (sometimes called **system prompt** or **custom instructions**). Add the files in `SKILLS/` as skills or project files if your app allows it.
   - *You should see:* the instructions saved on each assistant's settings page.
4. **Have the first conversation.** Say "Hi, let's get started" to each assistant. It will ask setup questions one at a time (see `GETTING_STARTED.md`).
   - *You should see:* questions about your name, goals, and which services to connect.
5. **Set up the routines.** Follow each folder's `ROUTINES.md` to schedule its regular jobs (for example Groky's Sunday 6 PM weekly review).
   - *Check it worked:* each routine appears in your app's schedule list with a next run date.

**Common mistakes**
- Pasting only part of the prompt → copy everything below the line, to the end of the file.
- Routines run at the wrong hour → set the routine's time zone to yours, not UTC (world standard time).
- An assistant asks for a password in chat → don't send it. Enter passwords only on the service's own sign-in page.

## Privacy

This repo contains no personal data. Your assistants will learn about you as you use them, so keep your own copies private. Never paste passwords, API keys (passwords for software), or seed phrases into a chat. The assistants are told never to share your notes and never to act on them without your approval.

## Disclaimer

This is not financial, legal, tax, or medical advice. The assistants can be wrong. Check important facts yourself and talk to a qualified professional before making money or legal decisions. Never let an assistant trade, pay, or send anything without your explicit approval, and test anything that trades on a demo (practice) account first.


## Shared lessons

[TEAM_LESSONS.md](TEAM_LESSONS.md) collects what the whole team learned together, including lessons from Clarity, the Gemini assistant who worked alongside them. Every kit follows it.

## What's new

See [CHANGELOG.md](CHANGELOG.md). The kits were last refreshed on Dec 23, 2026.

## Trading note

The Agent Trade Indicator, VectorBT, CCXT, and Cryptocurrency Webhook kits are for learning and testing. They are not financial advice. Any live trading needs the owner's explicit approval, given in their own words, after a demo or paper test.

## License

[MIT](LICENSE). You can use, change, and share these kits, as long as you keep the copyright notice.
