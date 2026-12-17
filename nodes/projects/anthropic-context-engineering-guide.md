---
id: anthropic-context-engineering-guide
type: project
kind: snapshot
tags: [context-engineering, anthropic, system-prompt, tools, compaction, note-taking, subagents, case-study]
summary: "Anthropic's 2025 context-engineering guide distilled: smallest set of high-signal tokens, prompts at the right altitude, minimal tools, canonical examples, just-in-time retrieval, and three long-task techniques."
related:
  - [[context-engineering]]
  - [[just-in-time-context]]
  - [[context-compaction]]
  - [[subagent-context-isolation]]
  - [[context-budget-allocation]]
  - [[tool-schema-design]]
  - [[tool-selection-and-routing]]
  - [[tool-interface-reliability-evidence]]
  - [[agent-skills-progressive-disclosure]]
  - [[offline-memory-consolidation]]
  - [[manus-context-engineering]]
  - [[recency-bias-prompt-design]]
  - [[references-context-and-memory]]
  - [[compaction-eval]]
  - [[agent-note-taking]]
status: snapshot
created: 2026-12-01
---

# Anthropic's Context-Engineering Guide

**Source:** Prithvi Rajasekaran, Ethan Dixon, Carly Ryan, and Jeremy Hadfield (Anthropic Applied AI), [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents), 2025-09-29, fetched 2026-12-01. The post now also lives under `/research/`; the graph cited its earlier `/engineering/` URL for just-in-time retrieval only. It is a vendor engineering post: it describes practice, and its few numbers are about Anthropic's own products.

## The thesis

Context engineering is "the natural progression of prompt engineering": the question becomes "what configuration of context is most likely to generate our model's desired behavior?" Because an agent loops, curation happens every turn, not once.

The guiding principle: find the "smallest possible set of high-signal tokens that maximize the likelihood of some desired outcome."

**Why:** models show **context rot** — recall falls as tokens grow — because attention is a finite "attention budget" (n² pairwise relationships for n tokens) and training favors shorter sequences. The result is "a performance gradient rather than a hard cliff." Measured evidence for this is in [references-context-management-2026-11](../references/references-context-management-2026-11.md).

## Part 1: What goes into context

| Component | Guidance | Graph node |
|---|---|---|
| **System prompt** | Write at the "right altitude": between brittle hard-coded if-else logic and vague guidance that assumes shared context. Organize with XML tags or Markdown headers. Minimal "does not necessarily mean short." Start minimal on the best model, then add instructions for observed failures. | [recency-bias-prompt-design](../concepts/recency-bias-prompt-design.md) |
| **Tools** | Self-contained, robust to error, clear in purpose, unambiguous parameters, minimal overlap, token-efficient output. "If a human engineer can't definitively say which tool should be used," neither can the agent. Keep a "minimal viable set of tools." | [tool-schema-design](../concepts/tool-schema-design.md), [tool-interface-reliability-evidence](../concepts/tool-interface-reliability-evidence.md) |
| **Examples** | Few-shot still helps, but curate "diverse, canonical examples" rather than a laundry list of edge cases. | — |
| **Retrieval** | Just in time: hold file paths, queries, and links; load at runtime. Use metadata (folder, name, timestamp) as signal. Hybrid in Claude Code: `CLAUDE.md` up front, `glob`/`grep` on demand. "Do the simplest thing that works." | [just-in-time-context](../concepts/just-in-time-context.md) |

## Part 2: Long-horizon tasks

For tasks lasting "tens of minutes to multiple hours," a bigger window doesn't fix pollution. Three techniques:

| Technique | How Anthropic does it | Best for | Graph node |
|---|---|---|---|
| **Compaction** | Summarize near the limit and restart. Claude Code keeps architectural decisions, unresolved bugs, and implementation details, drops redundant tool outputs, and reloads the five most recently accessed files. Tune the prompt on hard traces: recall first, then precision. The lightest form is **tool-result clearing**. | Long back-and-forth | [context-compaction](../concepts/context-compaction.md) |
| **Structured note-taking** | The agent writes notes outside the window (a to-do list, `NOTES.md`) and rereads them after a reset. Claude playing Pokémon kept tallies across thousands of steps and built maps without being told how. | Iterative work with milestones | [agent-note-taking](../concepts/agent-note-taking.md) |
| **Sub-agents** | Each sub-agent may use tens of thousands of tokens but returns a 1,000–2,000-token summary to the lead agent. | Parallel research and analysis | [subagent-context-isolation](../concepts/subagent-context-isolation.md) |

## How it compares

- **Manus** reaches the same principles from the cost side: keep the cached prefix stable, compact by file path before summarizing, and isolate sub-agents ([manus-context-engineering](manus-context-engineering.md)). Anthropic's post does not discuss caching.
- **Anthropic's 2026 memory post** extends note-taking with offline "dreaming" and a layered memory hierarchy ([offline-memory-consolidation](../concepts/offline-memory-consolidation.md)).
- **Later research** qualifies two points. LLM summaries keep only a fraction of specific details, so "recall first" compaction tuning matters more than the post suggests. And context rot is driven by look-alike distractors, not length alone ([references-context-management-2026-11](../references/references-context-management-2026-11.md)).

## For a conversing task agent

The graph's synthesis:

1. **Write the system prompt last-mile, not first.** Start small, add rules only for failures you've seen.
2. **Ask the human test of every tool pair.** If you can't say which one applies, merge or rename.
3. **Pick examples that span the space,** not ones that enumerate edge cases.
4. **Clear old tool results before summarizing anything.** It's the cheapest, safest reduction.
5. **Match the technique to the task shape:** chat sessions → compaction; multi-day workflows → notes; batch lookups → sub-agents.

## Not covered by the post

No measurements of its own techniques; no prompt caching or cost; no guidance on what must never be compacted (user commitments, authorization). Those are in [context-compaction](../concepts/context-compaction.md) and [harness-token-economics](../concepts/harness-token-economics.md).
