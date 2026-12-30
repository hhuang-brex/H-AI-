---
id: offline-memory-consolidation
type: concept
tags: [memory, consolidation, dreaming, sleep-time-compute, background, agent, provenance]
summary: "\"Dreaming\": consolidate agent memory offline from logs instead of during the task. What it buys, how it goes wrong (hearsay becomes fact, authority collapses), and the gates a builder needs."
related:
  - [[memory-consolidation-and-forgetting]]
  - [[conversation-memory]]
  - [[agent-memory]]
  - [[assistant-delegation-design]]
  - [[assistant-agent-failure-modes]]
  - [[background-agent-execution]]
  - [[memory-poisoning]]
  - [[bitemporal-fact-invalidation-memory]]
  - [[skill-lifecycle-and-drift]]
  - [[open-knowledge-format]]
  - [[context-compaction]]
  - [[recursive-self-improvement]]
  - [[references-assistant-agents-2026-11]]
  - [[agent-note-taking]]
  - [[brainmaxxing-skill-refinement]]
status: living
created: 2026-11-29
---

# Offline Memory Consolidation ("Dreaming")

**Offline consolidation** means updating an agent's memory in a separate background pass over its logs, not during the task. Practitioners now call it "dreaming." Anthropic, LangChain, and Letta all describe it in late-2026 posts. It splits memory into two speeds: a fast online write that captures what happened, and a slow offline pass that merges, abstracts, corrects, and prunes across sessions.

[memory-consolidation-and-forgetting](memory-consolidation-and-forgetting.md) covers *what* to keep and forget. This node covers *when and where* consolidation runs, and the failures specific to rewriting memory in bulk.

## Why run it offline

| Benefit | Evidence |
|---|---|
| **Moves compute out of the user's wait.** "Thinking" about a context before the question arrives cut test-time compute about 5× at equal accuracy. Amortized over related queries, cost per query fell 2.5×. It works best when the question is predictable. | Sleep-time Compute, Letta/UC Berkeley [2504.13171](https://arxiv.org/abs/2504.13171) (2025) |
| **Sees across sessions.** A learned offline consolidator beat online memory baselines by 7 points on ScienceWorld with a memory bank 12× smaller, and kept the lead on ALFWorld and WebArena without retraining. | Auto-Dreamer [2605.20616](https://arxiv.org/abs/2605.20616) |
| **Fixes memory before a user hits the gap.** Self-probing "dream cycles" that test and repair the memory graph added 4.5 F1 on LoCoMo and 9.1 points on MemoryAgentBench. | MemDream [2609.34545](https://arxiv.org/abs/2609.34545) |
| **Keeps the online path cheap.** A small classifier decides what to save online and defers reconciliation to an offline pass. Accuracy stayed close to the generative baseline (56.8% vs 59.3%) with 92–99% fewer LLM tokens. | SLICE-Mem [2610.33015](https://arxiv.org/abs/2610.33015) |
| **Corrects wrong notes.** Anthropic reports a dreaming pass that checked a wrong note against the transcript and unblocked progress in a game agent. | [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), 2026-11-06 (self-report) |

All numbers are author-reported from abstracts or posts, fetched 2026-11-29.

## How it goes wrong

Rewriting memory in bulk changes *how claims read*, not just what is kept. Four measured failures:

| Failure | What happens | Source |
|---|---|---|
| **Hearsay becomes fact** | A hedged remark is rewritten as a confident, dated fact, and the agent then grants requests on it. Agents obey confident phrasing regardless of source; a passive "unverified" tag is ignored. | [2606.29279](https://arxiv.org/abs/2606.29279) |
| **Authority collapses** | Consolidation keeps a claim but drops who said it and what it may be used for. Seen in 48 of 49 configurations; collapsed memories led to unauthorized actions 50.3% of the time. Persisted authority labels cut end-to-end unauthorized actions from 16.9% to 0.0%. | AuthMem-Bench [2608.01679](https://arxiv.org/abs/2608.01679) |
| **Time cues vanish** | "I am working at X" becomes "The user works at X." All 11 models and mem0, Graphiti, and Letta did this. One reader model acted without asking on 64% of "works" notes vs 40% of "is working." | LAPSE [2609.36457](https://arxiv.org/abs/2609.36457) |
| **Updates corrupt memory** | Write, revise, and delete operations can omit, corrupt, or invent content. A transition verifier cut omission 40.1%, corruption 79.1%, and hallucination 50.0%. | TrustMem [2606.25161](https://arxiv.org/abs/2606.25161) |

One finding pushes the other way: when 40% of a transcript's details were replaced with plausible wrong values before a nightly rewrite, the agent stored them as fact and recall fell from 76% to 60%. Obvious junk text was recognized and dropped ([2611.21648](https://arxiv.org/abs/2611.21648), single author). Consolidation filters noise but not plausible errors.

## When to consolidate vs keep raw

Neither always wins. Under a tight context budget, consolidation raised LongMemEval accuracy by up to 48%. Under a loose budget, keeping raw records was better. When compressing, merging or abstracting across notes beat rewriting single notes ([2607.17545](https://arxiv.org/abs/2607.17545)).

**Rule of thumb:** keep raw transcripts as the ground truth and consolidate into a *separate*, smaller layer. Don't overwrite the source.

## Gates a builder needs

The graph's synthesis from the above:

1. **Keep the user's words.** Store the original phrasing (hedges, tense, speaker) alongside any summary. This addresses the hearsay, authority, and time-cue failures at once.
2. **Carry source and authority through.** Each consolidated item keeps who asserted it and what it may be used for (fact, preference, or instruction). An instruction from a forwarded email is not an instruction from the user.
3. **Check before compressing.** Test that answer-relevant evidence survives a merge. One judge-gated merge procedure saw 0 losses in 100 audited merges ([2611.07631](https://arxiv.org/abs/2611.07631)).
4. **Verify the transition, not just the result.** Compare old and new memory for omissions and invented content.
5. **Don't let one memory decide alone.** A single load-bearing memory is the hazard; one redundant source restored correct decisions ([2606.29279](https://arxiv.org/abs/2606.29279)).
6. **Run it on a schedule, off the critical path.** LangChain runs it before the next scheduled run; Anthropic suggests aiming it at information likely to change.
7. **Re-run safety evals after each cycle.** Consolidation is a form of self-modification ([recursive-self-improvement](../topics/recursive-self-improvement.md)).

## Not verified here

Anthropic's and LangChain's dreaming descriptions are posts about their own systems, with no independent measurement. The governance paper on consolidation decisions ([2609.33013](https://arxiv.org/abs/2609.33013)) reports that its quality score did not predict real transfer accuracy; I did not use its other numbers.
