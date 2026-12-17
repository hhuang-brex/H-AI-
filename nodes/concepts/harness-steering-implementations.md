---
id: harness-steering-implementations
type: concept
tags: [steering, interrupt, queue, harness, claude-code, codex, langgraph, human-in-the-loop]
summary: "How real harnesses handle a user message sent while the agent is working: queue vs steer vs interrupt, where the message is applied, what happens to running tools. Claude Code, Codex, OpenAI, LangGraph, Deep Agents, Cursor/Grok Build."
related:
  - [[mid-task-steering]]
  - [[interrupt-and-resume]]
  - [[background-agent-execution]]
  - [[mcp-tasks-long-running-tools]]
  - [[confirm-before-act]]
  - [[idempotency-keys]]
  - [[perceive-reason-act-loop]]
  - [[agent-harness]]
  - [[human-in-the-loop-control]]
  - [[async-conversation-pacing]]
  - [[harness-todo-tools]]
status: living
created: 2026-12-10
---

# Steering Implementations Across Harnesses

[mid-task-steering](mid-task-steering.md) covers *what* to do with a message that arrives mid-task (classify it as redirect, refinement, abort, query, or chatter). This node covers *how shipping harnesses deliver it*. Every one answers the same three questions differently:

1. **Queue, steer, or interrupt by default?** Queue waits for the turn to end; steer injects into the running turn; interrupt stops current work.
2. **Where is it applied?** Mid-generation, between tool calls, or only at turn end.
3. **What happens to running tools?** Cancelled, backgrounded, or left to finish.

All sources fetched 2026-12-10; a delegated agent gathered them and the Claude Code, Grok Build, and LangGraph entries were re-fetched to confirm. Docs change often; version numbers are given where the docs give them.

## Comparison

| Harness | Default on Enter | Applied at | Running tools | Other modes |
|---|---|---|---|---|
| **Claude Code** | Queue | After current tool calls finish, in the same turn | Finish normally | `Ctrl+Enter` sends now (backgrounds movable work, else interrupts); `Esc` cancels the running call |
| **Codex CLI** | Steer | Pending input cuts sampling short and is added before the next model request | Not verified | `Tab` queues for after the turn |
| **OpenAI Responses `response.steer`** | Steer | After the current output item and running hosted tools | Not cancelled | Original response ends `incomplete`, reason `"steered"` |
| **OpenAI Agents SDK** | No live injection | Before the next model call, after cancel or resume | Effects not undone | `cancel(mode="after_turn")`; `state.add_input(...)` |
| **LangGraph Agent Server** | Enqueue | Depends on `multitask_strategy` | Partial tool calls may need cleanup | `reject`, `interrupt`, `rollback` |
| **Deep Agents async subagents** | Interrupt | Subagent restarts with full history plus new instructions | Previous run stopped | `enqueue` |
| **Grok Build (formerly Cursor docs)** | Steer (TUI) | At the agent's next tool call, "a safe boundary" | Finish | `Tab` queues; second `Enter` interrupts |

## Per harness

**Claude Code** ([interactive mode](https://code.claude.com/docs/en/interactive-mode)). "Claude Code queues the message instead of interrupting the turn." If you queue while tools run, it passes the message "as soon as those tool calls finish, within the same turn." `Ctrl+Enter` (v2.1.275+) sends now: shell commands and subagents "move to the background and keep running, and Claude reads your messages in the same turn"; if Claude is only writing, it "interrupts the turn and sends your messages next." `Esc` interrupts without submitting the draft. The Agent SDK exposes the same choice as a per-message `priority` of `now`, `next` (default), or `later`, and `interrupt()`.

**Codex CLI** ([openai/codex](https://github.com/openai/codex), source at main; no prose docs on this). In the TUI, "`Enter` submits immediately. `Tab` requests queuing while a task is running"; a removed "steer mode" flag shows steering became the default. In the core, pending user input cancels the current sampling and "is drained into history before building the next model request." A steer "cannot change its already-active turn context," so setting changes apply from the next turn.

**OpenAI Responses API.** A `response.steer` event finishes "the current output item and any hosted tool work already running," does not "cancel tools that have already started," and waits while a client tool result is pending.

**OpenAI Agents SDK** ([human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/), v0.27.0). Interruptions are tool-approval pauses you resume with `approve()`/`reject()`. You can cancel immediately or after the turn, and stage new input that "the runner admits … immediately before the next model call." No injection into a live run is documented.

**LangGraph Agent Server** ([double-texting](https://docs.langchain.com/langgraph-platform/double-texting)). Enqueue is the default. `interrupt` "halts the current execution and preserves the progress made up to the interruption point"; the docs warn "a tool call may have been initiated but not yet completed," so "handling or removing partial tool calls may be necessary." `rollback` "reverts all progress—including the initial run input." Agent Server only, not open-source LangGraph. Separately, graph `interrupt()` pauses for human input, and on resume "the node restarts from the beginning," so pre-interrupt side effects must be idempotent.

**Deep Agents async subagents** ([docs](https://docs.langchain.com/oss/python/deepagents/async-subagents), beta). `update_async_task` with `update_strategy` `"interrupt"` (default) restarts the subagent "with the full conversation history plus the new instructions"; `"enqueue"` waits behind the current run. The orchestrator "checks its unfinished tasks before each model call."

**Grok Build** ([agent overview](https://docs.grok.com/build/agents-window/agent/overview); `cursor.com/docs/agent/overview` now redirects here). "The message is delivered at the agent's next tool call instead of cutting off work mid-action." `Tab` queues for after the turn. The page contradicts itself on what a single `Enter` does in different sections.

**Not verified:** Letta (has `abort_message` and a turn-queue event; input-during-run semantics not documented), OpenHands CLI (`Esc` pauses; CLI no longer maintained), Cline, Aider.

## The design space

The harnesses converge on a few choices; the graph's synthesis:

- **Apply at a tool boundary.** Every steering implementation that documents its apply point uses "after current tool calls" or "at the next tool call." None splices text into a running tool. This is the safe point [mid-task-steering](mid-task-steering.md) recommends.
- **Queue is the safe default; steer is the fast one.** Claude Code and LangGraph default to queue/enqueue; Codex and Grok Build default to steer. Steer gets corrections in sooner but can change direction mid-plan.
- **Background instead of kill.** Claude Code's send-now moves long work to the background rather than cancelling it; OpenAI's steer lets started tools finish. Killing a tool mid-flight risks a half-done side effect.
- **Restart vs continue.** Deep Agents' interrupt restarts the subagent with history; LangGraph's interrupt resumes from saved progress; both say partial tool calls need care. Pair either with [idempotency-keys](idempotency-keys.md).
- **Settings change at the next turn.** Codex's steer can't change the active turn context; Claude Code applies some setting commands only from the next request.

## Research signals

- **Models struggle with mid-task changes.** On InterruptBench (WebArena-Lite with added, revised, and retracted requirements), six strong models found interruptions "remains challenging" ([2604.00892](https://arxiv.org/abs/2604.00892)). Static-task performance "does not transfer" when user intent evolves across turns ([2607.20734](https://arxiv.org/abs/2607.20734)).
- **Merge into the plan, don't regenerate it.** Keeping the ongoing plan as a backbone and inserting new subtasks beat the strongest replanning baseline by 30 points on decision agreement ([CIRRA, 2610.08862](https://arxiv.org/abs/2610.08862)).
- **Serving can preserve useful work.** Versioned execution in vLLM stops obsolete output and lets the successor inherit completed KV state, cutting time-to-first-token after a revision by a median 17.1% ([2610.01160](https://arxiv.org/abs/2610.01160)).
- **Resume semantics are inconsistent across frameworks.** A conformance study found LangGraph 1.2.9 re-executed durably recorded work after a crash, and concurrent resumes of one interrupt could fire a gated effect multiple times ([2608.03836](https://arxiv.org/abs/2608.03836)).

All arXiv numbers are author-reported, read at the abstract.

## For a conversing task agent

1. **Pick a default per channel.** SMS and chat: queue by default, with an explicit "stop" that interrupts. A coding-style workbench: steer.
2. **Apply at the next tool boundary,** and before any irreversible action ([confirm-before-act](confirm-before-act.md)).
3. **Never kill a tool with side effects mid-flight.** Let it finish, or background it, then reconcile.
4. **Show the user what's queued** and let them take it back, as Claude Code does.
5. **Test with interruption cases:** add, revise, and retract requirements mid-run.
