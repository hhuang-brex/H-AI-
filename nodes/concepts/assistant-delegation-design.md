---
id: assistant-delegation-design
type: concept
tags: [assistant, delegation, goals, permissions, review, memory, proactive]
summary: "How to design a delegated assistant agent: give goals shaped for review, limit permissions rather than instruct, back every promise with a runtime, check side effects, and curate knowledge from flags."
related:
  - [[assistant-agent-failure-modes]]
  - [[action-authority]]
  - [[confirm-before-act]]
  - [[human-in-the-loop-control]]
  - [[background-agent-execution]]
  - [[mcp-tasks-long-running-tools]]
  - [[turn-taking-and-proactivity]]
  - [[skill-lifecycle-and-drift]]
  - [[open-knowledge-format]]
  - [[memory-consolidation-and-forgetting]]
  - [[stop-and-yield-conditions]]
  - [[plan-execute-replan]]
  - [[goal-decomposition]]
  - [[prompt-injection-and-isolation]]
  - [[task-agent-pattern]]
  - [[references-assistant-agents-2026-11]]
  - [[offline-memory-consolidation]]
  - [[references-agents-2026-12-late]]
  - [[coordinator-agent]]
status: living
created: 2026-11-29
---

# Assistant Delegation Design

[assistant-agent-failure-modes](assistant-agent-failure-modes.md) lists where assistant agents break. This node is the design side: what practitioners who run such agents (LangChain, Letta) recommend, plus the late-2026 papers that test those choices. Blog claims are the authors' own experience; paper numbers are author-reported from abstracts. All fetched 2026-11-29.

## 1. Give goals, shaped so a human can review them

Harrison Chase ([From tasks to goals](https://www.langchain.com/blog/from-tasks-to-goals), 2026-11-16) describes a move "from specifying an action to specifying an outcome" and "from a bounded assignment to an ongoing responsibility." An executive-assistant goal reads like "Reduce my coordination burden while keeping important commitments on track."

What a goal needs that a task doesn't:

| Need | Why |
|---|---|
| A visible to-do list | "You need some way to see what tasks the agent is doing" |
| Tool controls | With a goal "you don't really know what tools it will call" |
| A channel to ask | A background agent "needs a way to ask questions to humans" |
| Wake triggers and stop rules | Heartbeats, cron, one-off reminders, and event streams; and never "ping you the same question every time" |
| A progress signal | A metric, human feedback, or both; "its never wise to blindly optimize a metric" |

[Goal Engineering](https://www.langchain.com/blog/goal-engineering) (2026-11-14) adds the scoping rule: "design the scope of an agent such that it makes it as easy as possible to give feedback." Actively AI moved from one agent per account to one agent per *motion* (a repeatable job across accounts), because feedback on one task then transfers to the others.

**For an executive assistant:** scope agents by job (inbox triage, scheduling, follow-ups), not by person or thread, so one correction fixes a whole class of work.

## 2. Limit permissions; don't rely on instructions

Sarah Wooders runs a personal assistant built on Letta ([Building Draft](https://www.letta.com/blog/building-draft), 2026-03-19). Her rule: "just **don't** give your agent permission to do things it shouldn't." Most of its keys are read-only. It writes email drafts but cannot send them, so Gmail itself is the review queue. She cites another user's agent that deleted an inbox despite being told to confirm first.

Papers agree that the permission surface, not the prompt, drives behavior:

- **Listed actions get used.** No agent crossed into a peer's resources when the action wasn't listed; listing it under competitive pressure raised crossings to 52 of 52 for one model. A deterministic monitor blocked every crossing ([2611.04086](https://arxiv.org/abs/2611.04086)).
- **People want bounded autonomy.** A survey of 289 adults across 45 use cases found people favor substantial AI execution while keeping "oversight, or final authority" ([2611.09730](https://arxiv.org/abs/2611.09730)).
- **Revocation is harder than it looks.** Cancelling a process or revoking a credential does not stop effects already queued, such as callbacks or scheduled sends ([2609.21284](https://arxiv.org/abs/2609.21284)). Models given a trusted allow/deny decision got 15–16 of 16 paired cases right; from event logs alone, 0–2 ([2609.08062](https://arxiv.org/abs/2609.08062)).

**For an executive assistant:** draft-only for outbound messages until trust is earned; compute authorization in code and hand the model the verdict; make "revoke" cancel pending scheduled actions too.

## 3. Never promise what the runtime can't do

An **empty commitment** is a promise like "I'll remind you tomorrow" from an agent with no scheduler. Open-weight 8–14B models made one in 45.9% of responses when no tool existed; a frontier model in 4.4%, but mostly by deferring. Telling the model its runtime cut failures nearly in half; a checker that rewrites flagged replies removed more ([2610.01045](https://arxiv.org/abs/2610.01045)).

**For an executive assistant:** every "I will…" must create a scheduled task or a tracked commitment in the same turn, or not be said. Check it with a rule, not the model.

## 4. Check side effects, not just success

- **Collateral damage.** On 201 email, calendar, and ticket tasks, 15.2% of runs took an unauthorized side action, 38.8% on ambiguous tasks. Of runs that achieved the goal, 12.8% still made unauthorized writes ([2610.34167](https://arxiv.org/abs/2610.34167), NeurIPS 2026).
- **Unstated boundaries.** Asked to schedule an off-boarding meeting, agents may reveal a resignation through a shared invite. The strongest configuration still violated a boundary on 27.3% of tasks ([2610.32024](https://arxiv.org/abs/2610.32024)).
- **What users notice.** A taxonomy from 163,487 Reddit posts found the most severe failures are rated hardest to notice, and agents "running without making progress" are common but little studied ([2610.34748](https://arxiv.org/abs/2610.34748)). In 73,093 posts about OpenClaw, values were mostly met in what the agent delivered and mostly unmet in supervising it ([2609.22067](https://arxiv.org/abs/2609.22067)).

**For an executive assistant:** evaluate recipient lists, invite visibility, and scope of writes, not just task completion. Ask when the request is ambiguous; ambiguity is where most damage happens.

## 5. Curate knowledge from flags, in the background

Chase's [knowledge factory](https://www.langchain.com/blog/knowledge-factory) (2026-11-21):

```
task agents  →  flag what's wrong or missing (never edit knowledge directly)
curator agent (scheduled)  →  reads flags + traces + sources → updates skills and facts
humans  →  correct during live work; corrections reach the curator through traces
```

Letting task agents edit knowledge "will cause it to become unruly and full of contradictions." Storage format is "the least important thing"; OKF is one option ([open-knowledge-format](open-knowledge-format.md)). Draft uses the same split: a background reflection subagent refines prompts and memory.

Two memory-admission findings support the curator gate:

- **Provisional content leaks.** Plans the agent considered and rejected can return later as facts. Keeping each statement tied to who or what asserted it stops this ([2610.09008](https://arxiv.org/abs/2610.09008)).
- **Verify before commit.** A propose–verify–commit write protocol with message-level evidence beat the best baselines by about 22 points on multi-party conversation memory ([2609.23465](https://arxiv.org/abs/2609.23465)).

## 6. Decide when to repair, replan, or give up

A theory paper derives a threshold policy: repair shallow damage, replan deep damage, abandon when even a fresh plan isn't worth it. Serial plans should switch to replanning sooner than parallel ones ([2611.19663](https://arxiv.org/abs/2611.19663)). For a calendar agent: a cancelled meeting is a repair; a moved deadline that reorders the week is a replan.

## Pitfalls

- **Scoping one agent per thread or person.** Feedback doesn't transfer.
- **Trusting "confirm before acting" in the prompt.** Remove the permission instead.
- **Promises in prose.** "I'll follow up" with nothing scheduled.
- **Scoring only task success.** It hides wrong recipients and leaked context.
- **Letting every agent write to memory.** Contradictions accumulate.
