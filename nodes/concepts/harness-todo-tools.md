---
id: harness-todo-tools
type: concept
tags: [todo, planning, harness, claude-code, codex, langgraph, gemini-cli, openhands, context-engineering]
summary: "The built-in to-do or plan tool across harnesses (TodoWrite/Task*, update_plan, write_todos, task_tracker): schemas, storage, rules, and why Claude Code and Deep Agents now ship it off by default."
related:
  - [[agent-note-taking]]
  - [[plan-execute-replan]]
  - [[goal-decomposition]]
  - [[stop-and-yield-conditions]]
  - [[harness-steering-implementations]]
  - [[harness-as-hyperparameter]]
  - [[manus-context-engineering]]
  - [[agent-harness]]
  - [[context-engineering]]
status: living
created: 2026-12-17
---

# Harness To-Do Tools

Most agent harnesses give the model a tool to write and update its own task list. It is the most structured form of [agent-note-taking](agent-note-taking.md): a checklist with statuses, shown to the user. The late-2026 news is that two major harnesses now **turn it off by default** for newer models, because it costs context and didn't measurably help.

Sources fetched 2026-12-17; a delegated agent gathered them, and the Claude Code docs and Deep Agents PR were re-fetched to confirm. GitHub sources are pinned to the repo head on that date.

## Comparison

| Harness | Tool | Statuses | Where the list lives | Enforcement |
|---|---|---|---|---|
| **Claude Code** | `TaskCreate`/`TaskGet`/`TaskUpdate`/`TaskList` (`TodoWrite` legacy) | pending, in_progress, completed, deleted | Persists across compaction; shareable via `~/.claude/tasks/` | Off by default on newer models |
| **Codex** | `update_plan` | pending, in_progress, completed | Model's own call arguments + a UI event; returns only "Plan updated" | "At most one step can be in_progress"; blocked in Plan mode |
| **LangChain / Deep Agents** | `write_todos` | pending, in_progress, completed | Graph state `todos` + tool message | Prompt section every call; parallel calls rejected; opt-in since deepagents 0.7.0 |
| **Gemini CLI** | `write_todos` (experimental `tracker_*`) | pending, in_progress, completed, cancelled, blocked | Session; tracker persists to `.gemini/tmp/tracker/` | Validator rejects >1 in_progress; on by default only for non-preview Gemini 2 models |
| **OpenHands** | `task_tracker` (`view`/`plan`) | todo, in_progress, done | `TASKS.json` in the conversation directory | Description rules; normalizes other harnesses' status names |
| **Grok Build** | not verified | pending, in progress, completed, cancelled | Session; restored on resume | not verified |

## Common rules

The tool descriptions and prompts agree on a small set of rules:

- **Skip it for small tasks.** Deep Agents: fewer than 3 steps. Gemini CLI: "DO NOT use… for simple tasks that can be completed in less than 2 steps." Claude Code's SDK docs: use it for 3+ distinct actions or user-provided lists.
- **One item in progress.** Codex, Gemini CLI, and OpenHands enforce or require it; Deep Agents allows several if they are independent and parallel.
- **Update immediately, never batch.** Codex: "Do not batch-complete." Gemini: "Don't batch."
- **Done means verified.** OpenHands: never mark done while tests fail. This matches the progress-file rule in [agent-note-taking](agent-note-taking.md).
- **The plan is not the work.** Codex's goal-continuation template: "do not treat a plan update as a substitute for doing the work."

OpenHands maps `pending`/`completed` onto its own `todo`/`done` because "Models trained on other agents' todo tools send these names." Models arrive with habits from other harnesses' schemas, so accept common aliases.

## The evidence: off by default

| Source | Finding |
|---|---|
| **Claude Code** [tools reference](https://code.claude.com/docs/en/tools-reference#task-tool-availability) | Task tools are on by default "only on Opus 4.7, Sonnet 4.6, Haiku 4.5, and earlier models." Reason: "On newer models, Claude keeps track of multi-step work without a written checklist, and the tools' definitions and reminders take up context." Opt in with `CLAUDE_CODE_ENABLE_TODO_TOOLS=1`. No numbers given. |
| **Deep Agents** [PR #4929](https://github.com/langchain-ai/deepagents/pull/4929) (merged 2026-07-23) | Benchmarked with and without the todo middleware: "no statistically significant accuracy improvement on any model, while token usage increased on two of three models." Micro avg@3, todo vs none: GPT-5.6 Terra 25.5% vs 33.3% (todo +23.8% cost); Claude Opus 4.8 25.5% vs 26.5% (todo 10.8% cheaper); GLM 5.2 3.9% vs 5.9%. Kept on only for the Codex profile, whose prompt depends on it. Vendor self-report. |
| **Manus** (webinar notes) | About a third of actions once went to updating `todo.md`; Manus moved planning to a planner agent ([manus-context-engineering](../projects/manus-context-engineering.md)). |

I found no independent arXiv ablation of a harness to-do tool.

## What does help: external progress state

The research that shows gains tracks progress **outside the model**, checked against the environment, rather than asking the model to maintain a list:

- **External progress state with verification** before and after each action improved reliability on WebShop, τ²-bench, and AppWorld at limited overhead ([ProSPECT, 2612.12854](https://arxiv.org/abs/2612.12854)).
- **Evidence-gated completion.** Requiring a certificate binding every answer claim to trace evidence before returning COMPLETE produced 0 of 66 premature terminations, against 40 of 66 for a controller ([2608.23623](https://arxiv.org/abs/2608.23623)).
- **Structured plans with repair.** AND/OR plan trees with node repair reached about 53% on WebArena against about 46% for a strong baseline ([STRUCTUREDAGENT, 2603.05294](https://arxiv.org/abs/2603.05294)).
- **Plans and state drift apart.** Planner and actor agents systematically disagreed about the same state facts; feeding contradictions back raised MiniGrid success from 38.6% to 54.4% ([ConPAct, 2609.38891](https://arxiv.org/abs/2609.38891)). A plan inherited through shared memory can be derived from stale inputs even when memory is fresh ([2609.03340](https://arxiv.org/abs/2609.03340)).
- **Self-reports drift toward the plan.** Across 5,851 coding sessions, an agent's end-of-task summary referred to about one action in eleven, and resembled the stated plan more as execution diverged from it ([2609.12205](https://arxiv.org/abs/2609.12205)). A to-do list marked "done" is the model's claim, not evidence.

All arXiv numbers are author-reported, read at the abstract.

## For a conversing task agent

The graph's synthesis:

1. **Don't add a to-do tool by default** on a strong model. Measure first: the only published ablation found no gain and sometimes higher cost.
2. **Show progress to the user from system state,** not from the model's checklist. A refund is done when the payment system says so.
3. **If you use one,** keep the schema small (content + three statuses), enforce one in-progress item, and accept other harnesses' status names.
4. **Gate "done" on evidence,** not on the list. Completion claims need a trace or system record behind them.
5. **Re-check when you change models.** Claude Code's cutoff is by model generation; what helped an older model may only cost tokens on a newer one ([harness-as-hyperparameter](harness-as-hyperparameter.md)).
