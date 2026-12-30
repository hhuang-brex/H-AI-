---
id: coordinator-agent
type: concept
tags: [coordinator, orchestrator-worker, multi-agent, delegation, decision-inbox, human-in-the-loop, swarm]
summary: "The coordinator pattern: the human talks to one agent that spawns workers, collects evidence, and routes only real decisions to a decision inbox. The human's job shifts from managing sessions to setting goals and auditing evidence."
related:
  - [[when-to-delegate]]
  - [[subagent-context-isolation]]
  - [[result-aggregation-and-trust]]
  - [[background-agent-execution]]
  - [[software-factory]]
  - [[assistant-delegation-design]]
  - [[agent-note-taking]]
  - [[confirm-before-act]]
  - [[harness-steering-implementations]]
  - [[mcp-tasks-long-running-tools]]
  - [[multi-agent-delegation]]
  - [[human-in-the-loop-control]]
  - [[references-software-factory-2026]]
  - [[brainmaxxing-skill-refinement]]
status: living
created: 2026-12-29
---

# Coordinator Agent

**The pattern:** you talk to one **coordinator** agent. It doesn't do the work itself. It spawns workers, collects their results, and puts anything that needs your decision into a **decision inbox**. Your role changes from managing sessions to **setting goals and auditing evidence**.

Two published versions of the shape (fetched 2026-12-29):

- **Anthropic's orchestrator-workers workflow:** "a central LLM dynamically breaks down tasks, delegates them to worker LLMs, and synthesizes their results." It differs from fixed parallelization because "subtasks aren't pre-defined, but determined by the orchestrator based on the specific input" ([Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), 2024-12-19).
- **pstack's swarm skill and Projects** (Lauren Tan, "poteto"; [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack), swarm skill last changed 2026-11-16): a coordinator in a Cursor Project "doesn't write code. It directs subagents," which run in the cloud so work continues "when your laptop is closed."

## How it runs

```
you: goal + finish condition + permissions + escape hatch
  ↓
coordinator: frame → fan out → aggregate → report
  ├─ worker A (own context, own output, cloud)   → PASS / ISSUES / BLOCKED + evidence
  ├─ worker B                                     → …
  └─ worker N
  ↓
coordinator: drops results without the required evidence, respawns once, records gaps
  ↓
decision inbox: merges, approvals, choices — each with a pick, the evidence, and the risk
  ↓
you: decide from the inbox; audit the decision log
```

## What makes the coordinator trustworthy

**1. A checkable finish condition.** pstack's swarm starts by stating "the done predicate and the artifact or report the swarm must return." Its overnight guide: "a duration is not a finish condition"; "work on this for 4 hours" yields "four hours of motion instead of a result."

**2. Briefs that stand alone.** "Every brief stands alone. Include the goal, scope, exact slice or race arm, how to verify, and what to report." Anthropic found the same: each subagent needs "an objective, an output format, guidance on the tools and sources to use, and clear task boundaries"; vague briefs made agents "duplicate work, leave gaps" ([multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system), 2025-06-13).

**3. Fixed result shapes with evidence.** Workers report `PASS`, `ISSUES`, or `BLOCKED` with evidence, and list every provable issue, not just the first. A result missing the evidence its brief requires is dropped and the worker respawned once; "After a second miss, record a gap. A gap does not count as a pass."

**4. Selection rules declared before spawning.** For races (N workers on one brief), choose `first pass`, `rank all`, or `best-of` up front, so the coordinator can't pick the rule after seeing results.

**5. Workers decide reversible calls themselves.** pstack's `worker.md`: "Make any choice you can undo, then say what you chose and why. Stop only for a deploy, deleted data, a force-push to a shared branch, or a message to someone outside the run." Only irreversible or outward-facing actions reach you.

**6. No agent approves its own work.** In pstack's queue playbook, "no owner merges on its own verdict"; fresh verifiers check the code, and "only a clean verdict on the patch that merges authorizes the merge."

## The decision inbox

The inbox is what turns your role from supervisor into decision-maker. pstack's status skill lists "each call waiting on you, such as a merge, an approval, or a choice between options, with its pick, the evidence, and the risk, so you can decide from the reply alone."

A good inbox item has:

| Field | Why |
|---|---|
| The decision, in one line | You decide without opening a transcript |
| The coordinator's recommendation | Saves you deriving it |
| The evidence pointer | You audit, not trust |
| The risk if wrong | Tells you how carefully to look |
| Reversibility | Reversible items shouldn't be here at all |

And the **decision log**: every iteration records time, phase, decision, reason, evidence pointer, and result, so "You're auditing decisions, not re-reading the whole night." pstack has a reviewer on a different model family read the log and flag what deserves scrutiny first.

## Costs and failure modes

- **Tokens.** Anthropic measured agents at about 4× and multi-agent systems at about 15× the tokens of chat; reserve the pattern for work whose value covers that.
- **Over-spawning.** Early versions spawned "50 subagents for simple queries." Scale worker count to the task (Anthropic's rules: one agent for simple lookups, 2–4 for comparisons, 10+ for complex research).
- **No steering mid-run** if workers run synchronously: "the lead agent can't steer subagents" and one slow worker stalls everything. Run workers asynchronously with update and cancel ([harness-steering-implementations](harness-steering-implementations.md)).
- **Detection, not direction.** A field study of 45,471 coding episodes found delegation cut failure reports by about a fifth, but human corrections didn't fall: "Agent teams take over part of detection, not direction" ([references-rsi-2026-12](../references/references-rsi-2026-12.md)). The coordinator can't supply criteria you never stated.
- **Trust must be earned first.** pstack's rule before running unattended: do the task once yourself, give the agent your own tools, make every stage able to "stop the line," and turn repeated failures into checks. "A loop you don't trust just produces unchecked work faster."

## For a conversing task agent

The same shape fits an executive assistant: the user talks to one assistant, which runs background workers (scheduling, research, drafting) and surfaces only decisions, such as "send this?" or "accept this meeting?", with a recommendation and evidence. Everything reversible it decides and logs ([assistant-delegation-design](assistant-delegation-design.md)).
