---
id: brainmaxxing-skill-refinement
type: project
kind: worked-example
tags: [skill-refinement, prompt-optimization, gepa, self-improvement, memory, curator, design-decision]
summary: "poteto's Plan 119 for brainmaxxing: why it rejected GEPA for a small in-skill hill-climbing loop (5 runs, binary evals, separate grader, one mutation, human-approved promotion), and a curator gate for memory edits."
related:
  - [[worked-example-gepa-mechanism]]
  - [[offline-prompt-optimization]]
  - [[skill-lifecycle-and-drift]]
  - [[skill-text-authoring]]
  - [[self-improving-harness]]
  - [[offline-memory-consolidation]]
  - [[reward-hacking-in-agents]]
  - [[llm-as-judge]]
  - [[coordinator-agent]]
  - [[references-rsi-2026-12]]
status: snapshot
created: 2026-12-29
---

# brainmaxxing: Skill Refinement Without GEPA

**Source:** [Plan 119: Brainmaxxing Autoresearch Improvements](https://github.com/poteto/noodle/blob/main/brain/plans/119-brainmaxxing-autoresearch/overview.md) and its [phase 1](https://github.com/poteto/noodle/blob/main/brain/plans/119-brainmaxxing-autoresearch/phase-1-curator-gate.md), in [poteto/noodle](https://github.com/poteto/noodle) (MIT; plan last changed 2026-03-19; read 2026-12-29). The target is [brainmaxxing](https://github.com/poteto/brainmaxxing), "stupid simple persistent memory and skill improvement," by the author of pstack ([coordinator-agent](../concepts/coordinator-agent.md)). This is a design plan, not a measured result.

## The problem the plan states

brainmaxxing already had a learning loop (reflect → meditate → ruminate) that records what happened and consolidates patterns into a "brain" of notes and skills. The gap: it "never measures whether its edits actually improved outcomes. Meditate can silently degrade the brain." It had "the loop … but lacks the evaluator and the search."

## Why not GEPA

The first rejected alternative:

> "**A. Use GEPA directly via `optimize_anything()`.** Write a 20-line Python evaluator that shells out to `claude` CLI. Rejected: adds Python dependency, GEPA needs 100-500 evals per run (expensive), and brainmaxxing's value prop is zero-dependency skill pack."

**Checked against the GEPA paper** ([worked-example-gepa-mechanism](worked-example-gepa-mechanism.md)): GEPA reached its best results in **79–737 train rollouts**, and "the majority of GEPA's rollout budget is spent on validation." So a few hundred evaluations per run is the right order of magnitude, and each evaluation here is a full agent run through the `claude` CLI. The rejection is about **cost per evaluation and packaging**, not about GEPA's quality.

Three other rejections show the same bias toward small, structural changes:

- **A separate `optimize` skill:** "adds a new top-level concept to discover and trigger for no structural reason"; the loop goes inside the existing skill-review step instead.
- **Sidecar findings files:** rejected "after adversarial review" because stale sidecars "create false-positive routing."
- **Multi-agent teams** (Competitor, Analyst, Coach, Curator, Skeptic): "too heavy."

## What they built instead: a small hill-climbing loop

Inside `meditate`, run only when a reviewer flagged a skill **and** eval criteria exist:

```
1 Isolate   copy the skill; record manifest_hash; only SKILL.md is mutable
2 Baseline  run test prompts ×5; one grading subagent per batch
3 Analyze   read failed traces; pick the single most common failure
4 Mutate    one targeted change; prefer removing or clarifying over adding
5 Score     re-run ×5; accept only if pass rate improves ≥5% relative
6 Log       changelog: mutation, rationale, score delta, verdict, failure trace
7 Repeat    stop at 5 experiments, 95%+ twice in a row, or 2 with no gain
8 Promote   show changelog + diff; re-check manifest_hash; user approves
```

**Key constraints**, each a defense against a known failure:

| Constraint | Defends against |
|---|---|
| One mutation per experiment | Not knowing which change helped |
| Accept only ≥5% relative gain | Admitting noise as improvement ([references-rsi-2026-12](../references/references-rsi-2026-12.md): at least half of accepted single-step gains in one study were noise) |
| Evals fixed before the loop | Moving the goalposts |
| Grader separate from the mutator, never sees the rationale | The grader being persuaded ([llm-as-judge](../concepts/llm-as-judge.md)) |
| Original untouched until promotion, with a hash check | Silent corruption; concurrent edits |
| Human approves promotion | Unreviewed self-modification ([self-improving-harness](../concepts/self-improving-harness.md)) |

**Eval rules** (the plan's `eval-guide.md`): binary pass/fail, "never scales"; graders must agree; "not gameable without genuine improvement"; **3–6 evals** ("more causes teaching-to-the-test"); no overlap.

Compared with GEPA, this loop keeps one candidate instead of a Pareto frontier and caps cost at about 30 runs per skill (5 runs × up to 6 states). It gives up GEPA's search breadth for a budget small enough to run inside a normal maintenance pass.

## The curator gate for memory edits

The plan's other half hardens memory updates ([offline-memory-consolidation](../concepts/offline-memory-consolidation.md)):

- Agents return **typed edit proposals** (file, action, content, `base_hash`), not prose, because "identical verdicts can produce different edits across runs."
- **Risk is computed centrally** from action and confidence, "not emitted by agents." Adding links auto-applies; deleting, merging, creating, editing principles, and editing skills always go to a curator.
- `base_hash` catches edits made against a stale file; overlapping proposals go to the curator as a group.
- Thresholded, not universal, following its principle "never block on the human."

## Lessons for agent builders

1. **Match the optimizer to the cost per evaluation.** When each eval is a full agent run, a 5-run, one-mutation hill climb may be the affordable choice; GEPA pays off when evals are cheap or the prompt's value is high.
2. **Most of the rigor is in the acceptance rule,** not the search: fixed binary evals, a separate blind grader, a noise threshold, and human promotion.
3. **Prefer removing text** when mutating a skill ([skill-text-authoring](../concepts/skill-text-authoring.md)).
4. **Let policy live in code, not agent output:** agents propose typed edits; the shell decides risk.
5. **Scope honestly.** The plan says skill refinement is "a stepping stone"; measuring whether memory edits improve downstream outcomes "requires longitudinal tracking and is future work."
