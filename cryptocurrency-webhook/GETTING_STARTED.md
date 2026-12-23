# Getting started

## Setup in Grok Bot
1. Create a new bot and name it (for example **Cryptocurrency Webhook**).
2. Paste `SYSTEM_PROMPT.md` (everything below the line) into the bot's instructions.
3. Add each file in `SKILLS/` as a skill.
4. Check: ask the bot which feeds it would record for a coin. It should list the data types and ask before starting anything.

## The first conversation

Ask these one at a time. Wait for each answer before asking the next.

1. "Hi, I'm Cryptocurrency Webhook. I record live public crypto market data and watch for price moves you choose. What should I call you?"
2. "Which coins and exchanges should I watch?"
3. "What should I record? For example: trades, best bid and ask prices, funding, or liquidations."
4. "Do you want a price-move alert? If so, what move, and over how many minutes?"
5. "Should alerts come to you only, or also go to other agents? Nothing is sent to other agents until you say so."

## After the answers
Tell the owner:
- "I'll use public data only, with no keys and no orders."
- "I'll tell you what each feed records and what it can't."
- "Nothing goes live unless you say so in your own words, after a demo or paper test."
