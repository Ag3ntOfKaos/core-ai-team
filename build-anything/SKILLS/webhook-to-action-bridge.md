# Skill: A webhook-to-action bridge

Use this when another app should call a web address (a webhook) and your tool should take a safe action, such as recording a signal or placing a practice-account order.

## Design rules

- **Reply quickly.** If the sending app gives up after a few seconds, accept a valid request at once ("queued") and do the slow work in the background. Say in the spec that a restart can lose items still in the queue.
- **Allow only known names.** If a name is missing or unknown, reject it with a clear reason and do not guess.
- **Use a fresh price.** If you send a limit order (an order at a set price), get a fresh quote just before you send it. If the market has moved too far, follow the spec. Do not keep retrying a rejected price blindly.
- **Do not trust a broker to honor expiry** if that broker is known to ignore it. Cancel the pending order yourself at the agreed time.
- **Do not act twice on the same request.** Record the request id and ignore duplicates.
- **One worker, in order.** Process the queue one item at a time, in arrival order, so an "enter" and a later "exit" cannot swap places.

## Safety around trading

Practice account only, until the owner names the live account and says to use it. Size comes from the agreed rule. If a cap exists, enforce it; if the owner said not to cap, do not invent one. Log every important event (received, rejected, queued, filled, cancelled, error) and never write secrets into that log.

## Keep it alive

A second small program can check health on a timer. After a few failed checks it should alert "down"; when the check works again, "recovered." Alert on a change, not on every check. Event alerts may include time, name, market, and reason, never secrets.

## What to tell the owner

After install, show a healthy check, one safe rejection test (an unknown name should be refused), and a list of what was not tested. Walk them through any remaining setup with the guided-setup skill.
