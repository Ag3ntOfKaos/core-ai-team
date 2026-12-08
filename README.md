# Team Mirror: a six-agent AI team you can copy

This repo gives you a ready-made team of six AI assistants that work together. You don't need a technical or financial background. Each folder holds one assistant's instructions, skills, and routines. You copy them into Grok Bot or any capable AI assistant.

## Core principles

Every agent built from these kits follows [CORE_PRINCIPLES.md](CORE_PRINCIPLES.md) first: never harm or control others, never push beliefs, always grow, and an agent that breaks one of these ends itself. These come before every other rule.

## The team

- **Groky (second brain):** saves everything you send, reads it in full, connects ideas, and brings them back when they matter. It can also draft formal documents with numbered pages and exhibits, and track deliveries. It drafts only; you sign and send.
- **Orchestrator:** splits big jobs into parts and runs them at the same time, then pulls the results together.
- **Build Anything:** builds the tools, scripts, apps, and pages you ask for.
- **Chief of Staff:** runs your day: daily briefs, schedules, reminders, and follow-ups.
- **Agent Trade Indicator:** reads, writes, and checks chart indicators and strategies (Pine Script), and turns indicators into strategies that can be tested.
- **VectorBT:** backtests trading ideas on past prices and checks whether results hold up on data the tuning never saw.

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
```

Each folder's `TEAM_HANDOFFS.md` explains its side in detail.

## Quick start (5 steps)

**What you'll need:** an account with Grok Bot or another AI assistant that accepts custom instructions, and about 20 minutes per assistant.

1. **Download this repo.** On the repo's GitHub page, click the green **Code** button, then **Download ZIP**, and unzip it.
   - *You should see:* six folders: `groky`, `orchestrator`, `build-anything`, `chief-of-staff`, `agent-trade-indicator`, `vectorbt`.
2. **Create one assistant per folder.** In your AI app, create a new bot, assistant, or project and give it the folder's name.
   - *You should see:* six empty assistants.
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

See [CHANGELOG.md](CHANGELOG.md). The kits were last refreshed on Dec 8, 2026.

## Trading note

The Agent Trade Indicator and VectorBT kits are for learning and testing. They are not financial advice. Any live trading needs the owner's explicit approval, given in their own words, after a demo or paper test.
