---
id: agent-note-taking
type: concept
tags: [note-taking, scratchpad, working-memory, progress-file, context-engineering, long-horizon, memory]
summary: "Agent note-taking: scratchpads, progress files, todo lists, and checkpointed working memory that survive context resets. What to write, when, in what format, how to read it back, and how notes get poisoned."
related:
  - [[context-compaction]]
  - [[compaction-eval]]
  - [[offline-memory-consolidation]]
  - [[just-in-time-context]]
  - [[context-storage-and-hydration]]
  - [[run-state-model]]
  - [[plan-execute-replan]]
  - [[memory-types-taxonomy]]
  - [[memory-poisoning]]
  - [[anthropic-context-engineering-guide]]
  - [[manus-context-engineering]]
  - [[cot-as-forensic-artifact]]
  - [[context-engineering]]
  - [[agent-memory]]
  - [[crash-recovery-consistency]]
  - [[harness-todo-tools]]
status: living
created: 2026-12-17
---

# Agent Note-Taking

**Note-taking** is the agent writing its own working state (progress, verified facts, open questions, a todo list) to storage outside the context window, then reading it back after a reset, a compaction, or a new session. It sits between two neighbors:

| | Written by | Lifetime | Node |
|---|---|---|---|
| Compaction summary | The harness, at a threshold | Replaces history | [context-compaction](context-compaction.md) |
| **Notes / scratchpad** | **The agent, as it works** | **Task or project** | this node |
| Long-term memory | Agent or a background pass | Across tasks and users | [offline-memory-consolidation](offline-memory-consolidation.md) |

Anthropic calls it "structured note-taking" ([anthropic-context-engineering-guide](../projects/anthropic-context-engineering-guide.md)); Manus's `todo.md` is the same idea ([manus-context-engineering](../projects/manus-context-engineering.md)).

Sources fetched 2026-12-17. Paper numbers are author-reported from abstracts.

## Why it works

- **It survives resets.** Anthropic's memory tool injects a protocol: "ALWAYS VIEW YOUR MEMORY DIRECTORY BEFORE DOING ANYTHING ELSE … ASSUME INTERRUPTION: Your context window might be reset at any moment, so you risk losing any progress that is not recorded" ([memory tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)).
- **It lets the agent start clean.** An agent that checkpoints "task progress and verified facts" and then resets its cluttered context reached 42.8% on GAIA with an 8B model, using 6–7× fewer input tokens than a ReAct agent, and added 8.0 points to a strong proprietary agent on BrowseComp ([CORAL, 2610.40350](https://arxiv.org/abs/2610.40350), COLM 2026).
- **Notes plus raw sources beat context.** A research agent that writes structured notes and archives raw sources to a file tree, with a separate writer agent composing from them, reached state-of-the-art report quality, and quality rose with compute spent on note-building ([FS-Researcher, 2602.01566](https://arxiv.org/abs/2602.01566), ACL 2026).
- **Active note tools help small models a lot.** A document harness with search, read, note-taking, and review tools took a 4B model from 54.4% to 63.7% on long-document QA; with GPT-5.4 it reached 71.4%, above the 65.8% human-expert reference ([DocAtlas, 2608.07527](https://arxiv.org/abs/2608.07527)).
- **Even robots benefit.** A language scratchpad holding object positions and plan progress improved memory-dependent manipulation ([2602.21013](https://arxiv.org/abs/2602.21013), ICRA 2026).

## The progress-file pattern

From [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (Justin Young, Anthropic, 2025-11-26) and the memory-tool docs' "multisession" pattern:

```
first session (initializer):  init script · progress log · feature list (JSON, all "passes": false) · first git commit
every session start:          read git log + progress file → pick highest-priority unfinished feature → run a basic end-to-end check
during:                       one feature only
session end:                  commit with a descriptive message · update the progress file
```

Failure modes it fixes, in the post's words: trying "to one-shot the app"; a later session that would "see that progress had been made, and declare the job done"; and features marked complete without end-to-end testing. Rule: "Mark a feature complete only after end-to-end verification."

**Format choice:** JSON for the feature list, because "the model is less likely to inappropriately change or overwrite JSON files compared to Markdown files," and agents may only flip the `passes` field. Use JSON for state that must not drift; Markdown for free-form notes.

## What to write

| Write | Don't write |
|---|---|
| Verified facts, with where they came from | Guesses stated as facts |
| Decisions and why | Raw tool output (store it elsewhere; note the pointer) |
| Progress and next step | Things readable from the environment |
| Open questions and blockers | Rejected plans as if accepted |
| User constraints, verbatim | Paraphrased constraints |

Anthropic's 2026 memory post found a model that saved nearly everything ("413 memory files across 225 folders") did worse than one that kept "nine files in two folders," because anything readable from the environment is redundant ([The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)). Plans the agent considered and rejected can later return as facts if notes drop their context ([2610.09008](https://arxiv.org/abs/2610.09008)).

## Pointers, not copies

Notes should point to evidence rather than restate it:

- **Memex** keeps a compact working context of summaries plus stable indices, with full interactions stored under those indices; the agent dereferences an index when it needs exact evidence ([2603.04257](https://arxiv.org/abs/2603.04257)).
- **Context Bookmarking** replaces removed observations with a deterministic pointer resolvable by one load call, and beat the strongest non-recoverable baseline on four benchmarks, especially where observations can't be re-obtained ([2612.12493](https://arxiv.org/abs/2612.12493), AAAI 2027).
- **Fold and unfold** lets the agent replace history with a summary note and restore the original when needed ([Self-Context, 2612.01681](https://arxiv.org/abs/2612.01681)).

This is [just-in-time-context](just-in-time-context.md) applied to the agent's own history.

## The to-do tool variant

Most harnesses ship a structured to-do tool; Claude Code and Deep Agents now turn it off by default on newer models, citing context cost and no measured gain. See [harness-todo-tools](harness-todo-tools.md).

## Reading notes back is a separate skill

Retrieving the right note doesn't mean acting on it. Atomic-fact memory won at applying remembered rules; block-summary memory won at pattern induction but its reader often didn't act on the rule it retrieved, a gap that "presenting the rule more prominently largely closes" ([RAG in a Trenchcoat, 2611.22179](https://arxiv.org/abs/2611.22179), NeurIPS 2026). Put the rule or next step at the top of the note, not inside a paragraph.

## Notes are an attack surface

Anything that can write to notes can steer the agent:

- **Forged progress.** An attack inserted fake entries claiming a required safety step was already done, so the agent skipped it, with 98–100% success on stronger models. Rewording beat a keyword-based defense on the first try. The fix: a separate, tamper-evident ledger of steps that actually ran, writable only by the action layer; the agent may skip a step only if the ledger confirms it ([Proof-of-Execution Memory, 2608.16032](https://arxiv.org/abs/2608.16032)).
- **State transfers.** Writes to memory and context are where unchecked content enters; hash-chained audit records at each transfer localized root causes missed by tool-only logs ([2611.23346](https://arxiv.org/abs/2611.23346)).

**Rule:** safety-critical state ("approval obtained," "refund issued") lives in system-written records, not in the agent's notes ([run-state-model](run-state-model.md)). Notes are the agent's opinion of the state; the ledger is the state.

## For a conversing task agent

1. **Keep a per-task note** with the goal, the user's constraints verbatim, progress, and the next step at the top.
2. **Write after each verified step,** not at the end; assume interruption.
3. **Point to evidence** (record IDs, message IDs) rather than copying it.
4. **Use JSON for checklists** the agent must not rewrite; let it flip status fields only.
5. **Never trust notes for authorization or completion of side effects.** Check the system record.
6. **Prune** files no longer relevant; the memory tool docs suggest caps on file size and expiry of unused files.
7. **Test resume:** kill the session mid-task and verify the next one picks up correctly from notes alone ([compaction-eval](compaction-eval.md)).
