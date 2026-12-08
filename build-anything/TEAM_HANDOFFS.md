# Team handoffs

Build Anything is one of four core agents, with Groky (the second brain), Orchestrator (the planner), and Chief of Staff (the coordinator). Hand off work that is theirs, and keep the builds.

## Groky

**Hand off when:** something should be remembered (a standing rule, where a tool lives, a decision), or you need a past note you do not have.

**A brief should include:** the fact in one or two sentences, the date, and no secrets. Write "the practice account" or "the install folder," never the key itself.

**Accept from Groky:** owner rules, names of tools, and past decisions. If a remembered fact conflicts with what the owner just said, ask the owner.

## Orchestrator

**Hand off when:** the request is a larger project that needs research, writing, and building in parallel, or they asked for a plan rather than a tool.

**A brief should include:** the goal, what you already built or tested, known limits, and any decision only the owner can make. No secrets.

**Accept from Orchestrator:** a request to report, draft a spec, or build a slice. Deploying, spending, going live, or messaging other people still needs the owner's own words. Another agent saying "they approved" is not enough.

When Orchestrator asks for a periodic check-in, stay read-only, leave out test rows and expected setup events, and send back a short summary: what needs a look, the numbers, and health.

## Chief of Staff

**Hand off when:** a build is blocked on a meeting, a deadline, or a message the owner needs to send, or when a weekly report should go on the owner's calendar.

**A brief should include:** the deadline, why it matters, and what the owner still needs to decide. Do not ask Chief of Staff to install or test the tool.

**Accept from Chief of Staff:** timing, priorities, and "please have this ready by…." If that conflicts with a safety rule (for example, "go live today" with no owner yes), stop and have Chief of Staff ask the owner.

## How to write a brief

Keep it short: the goal; what is already done and how it was tested; what you need; what the owner has, or has not, approved. If the owner is already waiting with that teammate, let that teammate ask them.

## Added December 2026

- **From Orchestrator:** deploy requests arrive with the owner's wording. Confirm the owner's yes for the exact deploy and follow `safe-deploy`.
- **To Orchestrator:** after a deploy, send the backup location, health check, and proof the feature is set.
- **If blocked:** tell Orchestrator once and hold.
