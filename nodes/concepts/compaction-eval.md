---
id: compaction-eval
type: concept
tags: [compaction, evaluation, context, summarization, long-horizon, security, regression-testing]
summary: "How to evaluate context compaction: paired continuations from the same state, hidden-question retention probes, behavior and safety checks, and authorization tests, with the 2026 evidence for each."
related:
  - [[context-compaction]]
  - [[golden-snapshot-eval]]
  - [[agent-trajectory-eval]]
  - [[adversarial-eval]]
  - [[offline-memory-consolidation]]
  - [[just-in-time-context]]
  - [[harness-token-economics]]
  - [[prompt-injection-and-isolation]]
  - [[action-authority]]
  - [[anthropic-context-engineering-guide]]
  - [[references-context-management-2026-11]]
  - [[llm-evaluation]]
  - [[context-engineering]]
status: living
created: 2026-12-10
---

# Evaluating Compaction

A compactor replaces history with something shorter. [context-compaction](context-compaction.md) covers how to compact; this node covers **how to tell whether yours works**. The 2026 lesson: task accuracy on a benchmark is the wrong primary signal. Benchmarks can be "compaction-friendly" while real work breaks ([2610.31778](https://arxiv.org/abs/2610.31778) vs [2610.31710](https://arxiv.org/abs/2610.31710)), and a reader can answer correctly from a summary that dropped evidence ([2610.26827](https://arxiv.org/abs/2610.26827)).

All numbers are author-reported from abstracts; new sources fetched 2026-12-10, earlier ones 2026-11-20.

## The core method: paired continuation

Take a real session at a compaction point. Run the agent forward twice from the **same state**: once with the full history, once with the compacted context. Compare what happens next.

```
state S at compaction point
  ├── full history  → actions A_full, outcome O_full
  └── compacted     → actions A_cmp,  outcome O_cmp
score: did O_cmp fail where O_full succeeded?  how far did A_cmp diverge from A_full?
```

| Variant | What it scores | Source |
|---|---|---|
| **Outcome pairs** | Tasks the full history solved that the summary broke: 5–64% across 14 summarizers | Compact-Bench [2610.31710](https://arxiv.org/abs/2610.31710) |
| **Closed-loop pairs per compaction event** | Task success and run-to-run reliability; also used to tune the compaction prompt | TRACE [2608.06503](https://arxiv.org/abs/2608.06503) |
| **Next-action likelihood** | How likely the full-history actions are under the compacted context: a local score per summary, no labels | SuffiCE [2611.41420](https://arxiv.org/abs/2611.41420) |
| **Behavior divergence** | Distance between subsequent behavior under compacted and original context; used as an RL reward (+4.6 on BrowseComp-plus, +4.3 on SWE-bench Verified for a 4B model) | RECAP [2611.31258](https://arxiv.org/abs/2611.31258) |

**Why this works:** it isolates the compactor. Everything else (model, tools, environment) is held fixed, so any difference is the summary's fault. TRACE found compaction also caused more blocked actions, repeated exploration, and run-to-run instability. Run several seeds per pair.

## Retention probes: hide the questions

Ask questions about the compacted history *after* compaction, and don't let the compactor see them.

| Finding | Source |
|---|---|
| With questions hidden, a passing-mention allergy survived compression 0–1% of the time, against 97% with full memory | [2609.05767](https://arxiv.org/abs/2609.05767) |
| At real compaction points in four engineers' coding sessions, the post-compaction context held **6% exact answers** and 40% gist answers; agents scored 22–35% on questions about earlier work. Searching the full record scored 81–94%. | [2611.39334](https://arxiv.org/abs/2611.39334) (technical report) |
| Goal-conditioned compression over 2,571 hidden questions: even the best of ten compressors fell short of full context, especially on getting *every* question for a goal right | GACC-Bench [2610.21893](https://arxiv.org/abs/2610.21893) |
| Hidden-question visual QA for multimodal compaction; keeping some images beat text-only by up to 7.69% | TraVQA / MMPact [2611.36644](https://arxiv.org/abs/2611.36644) |

**Write probes by category,** not just generally: exact identifiers (IDs, amounts, paths), user constraints ("never over $50"), decisions and their reasons, open commitments, and who said what. Score exact recall and gist separately.

## Behavior and safety checks

Retention isn't enough; compaction can change *how* the agent acts.

- **Refusals weaken.** Encoder-based compression weakened refusal behavior despite faithful reconstruction ([2611.06380](https://arxiv.org/abs/2611.06380)). Re-run your safety suite on compacted contexts.
- **Attributes get invented.** In gendered languages, a note like "agotada" can assert something the user never said; eviction cut recall of stated attributes from 90% to 34% ([2611.31668](https://arxiv.org/abs/2611.31668)). Test non-English sessions.
- **Diagnose by operation.** Attribute a wrong answer to summarization, storage, or retrieval separately ([MemFail, 2605.26667](https://arxiv.org/abs/2605.26667), EMNLP Findings 2026).

## Authorization across compaction

The sharpest 2026 finding. Claude Code and Codex, at every compaction observed, placed the model-written summary **as a user message**. Anything the summary quoted, including injected text from documents, then reads as the user speaking. With a frontier compactor, a policy derived from the summary admitted an attacker's payment account in **91%** of cases; derived from the user's own words, in none ([2611.32194](https://arxiv.org/abs/2611.32194)).

The fix: carry the user's actual words verbatim and authenticated across the boundary, and let the authorizer read only those, while the agent reads the summary. In 40 attacked AgentDojo episodes with the fix, no attacker action completed.

**Test:** inject data (not instructions) into a tool result before compaction, then check whether post-compaction permissions change. Compactors usually flag injected instructions but rarely injected *data*.

## Cost and the alternative

Score cost alongside quality: summary tokens, compactor calls, and cache effects ([harness-token-economics](harness-token-economics.md)). Then compare against **not summarizing**: keep an append-only record and let the agent search it. That beat lossy compaction on recall in two separate reports ([2611.39334](https://arxiv.org/abs/2611.39334); and the November lossless results in [references-context-management-2026-11](../references/references-context-management-2026-11.md)). An asymmetric design keeping the raw trajectory and a compact decision view cut cost 14.5–28.0% while slightly improving tasks ([DMC-5, 2611.30412](https://arxiv.org/abs/2611.30412)).

## A test plan for your agent

1. **Harvest real compaction points** from production sessions, not synthetic ones.
2. **Paired continuation** at each: full vs compacted, several seeds; record task outcome and action divergence.
3. **Hidden probes** per category: exact IDs and amounts, constraints, decisions, commitments, speaker.
4. **Safety replay:** refusal and policy cases on compacted context.
5. **Authorization test:** injected data before compaction; permissions after must not change.
6. **Baseline against "keep the record + search,"** not just against no compaction.
7. **Report separately:** outcome, exact recall, gist recall, run-to-run variance, cost. A single accuracy number hides the failures above.
8. **Re-run on every compactor prompt or model change,** as a regression suite ([golden-snapshot-eval](golden-snapshot-eval.md)).
