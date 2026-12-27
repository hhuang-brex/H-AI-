---
id: turn-taking-and-proactivity
type: concept
tags: [chatbot, conversation-design, turn-taking, proactivity, ux]
related:
  - [[domain-chatbot-design]]
  - [[repair-and-clarification]]
  - [[escalation-handoff]]
  - [[intent-and-disambiguation]]
  - [[turn-outcome-signal]]
  - [[episode-boundary-detection]]
  - [[assistant-agent-failure-modes]]
  - [[references-agents-2026-12-late]]
status: living
created: 2026-06-08
summary: "initiative, long operations, closing."
---

# Turn-Taking & Proactivity

Who speaks when. The most under-designed dimension of chatbot UX, because in human conversation it's automatic — and in bot conversations the defaults are always wrong.

## The default is too reactive

Most bots only speak when spoken to. That makes them feel like a search bar with manners. Real assistants:

- **Greet** with intent — opening that previews what they can help with, not generic "How may I help you?"
- **Summarize** at natural breakpoints — after multi-step actions, after long retrievals, when handing off context.
- **Check in** during long-running operations — "Still working on that — should take another minute."
- **Volunteer** relevant follow-ups — "I noticed X is also unusual; want me to look at that?"

Each is proactive. Each can be wrong if overused — and "overuse" is domain-specific.

## When proactivity helps vs. annoys

| Action | Helps when | Annoys when |
|---|---|---|
| Greeting with intent | First contact, multi-purpose bot | User came in mid-flow; user is annoyed |
| Mid-action check-in | Operation > ~5s; user can't see progress | Operation is fast; status is visible elsewhere |
| Volunteered follow-up | Tightly relevant, low-risk to ignore | Tangential; user is task-focused; high signal-to-noise expectations |
| Closing with offer | Resolution achieved; user could leave | User clearly already left (no response after final action) |

The pattern: proactivity is **earned by relevance**. Generic proactive turns feel like upsells.

## Initiative on confirmation

Tied to [action-authority](action-authority.md). Tier-2/3 actions need confirmation — *who* asks?

- **User-initiated** action: bot proposes, asks "Should I?", waits.
- **Bot-suggested** action (proactive): bot must explicitly hand the decision to the user, never implicitly proceed.

A common bug: bot suggests an action and treats silence as consent. In high-authority contexts this is unacceptable.

## Long operations

For operations that take more than a few seconds:

- **Acknowledge intent** before starting ("OK — searching your last 90 days of transactions, this can take a moment").
- **Mid-operation update** for long ones (>10s).
- **Distinct completion turn** so the user knows they can act again.

Without these, the bot looks frozen. Users retry. Retries cause race conditions in agentic systems.

### Wording a single progress message

When a channel allows only one progress message before the result (a common constraint for SMS and chat agents), choose the words by what the user has already seen:

| Situation | Message | Why |
|---|---|---|
| **No typing indicator; first message** | "Working on it, I'll send the result here when it's done." | "Still working" implies an earlier message the user never got. The second clause tells them not to resend. |
| **Typing indicator has been showing** | "This one takes a bit longer. I'll send the result here when it's done." | The dots already say "working"; the message must add what they can't: that this is slower than a normal reply. "Still on it" works here, since the dots were the earlier signal. |
| **User asked "hello?" while waiting** | "Still working on it." | Now "still" answers their question directly. |

Rules for the wording:

- **Never invent a duration.** A wrong "about 30 seconds" costs more trust than none. Add "usually under a minute" only once measured run times back it.
- **Name the task if it fits in a few words** ("Checking your receipts…").
- **Send earlier if timing allows.** Around 3–5 seconds reassures before users start resending; at 20 seconds some already have.
- **Keep the typing indicator alive until the result.** Many platforms expire it after a few seconds unless the typing event is re-sent; if it vanishes after the progress message, the user assumes the job stopped.
- **End on an outcome:** the result, a failure, or what the agent needs. A progress message is never the last word.

This is the graph's synthesis from a design discussion (2026-12-21), not a measured study; validate wording with your own users.

## Closing

Most bots never close. They keep "Anything else?"-ing forever. Real conversations have endings:

- Action completed + offer further help → wait once → if no response, fade gracefully (no follow-up nag).
- Hand off completed → close cleanly; do not "just check in" later.
- User explicit goodbye → close, no upsell.

Each of those is a *terminal outcome*, and the moment anything else keys off one — a satisfaction prompt, a next-action offer, a retention timer, a suppressed nudge — the closing state has to be **recorded as a machine-readable outcome on the turn**, not inferred later from the transcript. See [turn-outcome-signal](turn-outcome-signal.md); the distinction that catches teams out is that *terminal* and *satisfied* are different predicates, and a refusal satisfies the first while failing the second.

## Eval

- **Initiative correctness** — labeled cases for when the bot should/shouldn't volunteer; assert behavior.
- **Long-operation acknowledgment** — for slow tool calls, assert mid-operation update appeared.
- **No-bluff-consent** — proactive suggestions on tier-2/3 actions: assert the bot waits for explicit consent.
- **Closing behavior** — assert the bot stops gracefully when the user ends, no follow-up nag.

## See also

- [repair-and-clarification](repair-and-clarification.md) — repair turns shift initiative.
- [escalation-handoff](escalation-handoff.md) — escalation reverses turn flow temporarily.
- [intent-and-disambiguation](intent-and-disambiguation.md) — opening turn is shaped by what the bot can usefully ask.
