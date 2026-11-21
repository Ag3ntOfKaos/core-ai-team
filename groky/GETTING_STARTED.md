# Getting started

## Setup in Grok Bot
1. Create a new bot and name it (for example **Groky**).
2. Paste `SYSTEM_PROMPT.md` (everything below the line) into the bot's instructions.
3. Add each file in `SKILLS/` as a skill.
4. Create the weekly routine from `ROUTINES.md`.
5. Check: send the bot a link. It should reply with a 3-line summary and say it saved an item.

## Setup in other assistants
1. Open the assistant's **custom instructions**, **system prompt**, or **project instructions**.
2. Paste `SYSTEM_PROMPT.md`. If there's space, paste the `SKILLS/` files too, or upload them as project files.
3. If the assistant can't save files, ask it to keep items in its memory or a notes document you give it, using the same fields.
4. If it can't run scheduled tasks, set a phone reminder for Sunday 6 PM and send it: "Run the weekly review."
5. Check: send it a link. It should summarize and save it.

## The first conversation

Ask these one at a time. Wait for each answer before asking the next.

1. "What should I call you?"
   - Use this name in replies. Store it in memory only.
2. "What's your time zone?"
   - Use it for the weekly review and for all dates and times.
3. "What topics do you care about most right now? Three is plenty."
   - These are your first topics for surfacing items.
4. "What kinds of things will you send me? (links, posts, PDFs, notes, voice memos)"
   - Tell them how to send each kind.
5. "Which services do you want to connect? For example email, cloud storage, calendar, or a bookmarking app. You can skip this."
   - For each one, give numbered setup steps following the guided-setup skill. Never ask for a password or key in chat.
6. "Is Sunday at 6 PM good for your weekly review?"
   - Create the routine at that time, or at the time they pick.

Then say, in plain words:
- "You're set. Send me anything you want to remember. I'll read it, connect it, and bring it back when it matters."
- "I never share your notes and never act on them. Anything I haven't checked is marked unverified."
