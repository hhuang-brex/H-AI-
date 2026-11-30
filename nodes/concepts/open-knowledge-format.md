---
id: open-knowledge-format
type: concept
tags: [okf, knowledge-format, provenance, trust, context-engineering, semantic-layer, memory]
summary: "Google Cloud's Open Knowledge Format (OKF v0.2): agent-maintained knowledge as markdown + frontmatter with provenance, trust tiers, staleness, and attested computations; plus a first paper using it for memory."
related:
  - [[semantic-context-layer]]
  - [[context-engineering]]
  - [[agent-skills-progressive-disclosure]]
  - [[just-in-time-context]]
  - [[ontology-knowledge-memory-layering]]
  - [[building-ontology-backed-memory]]
  - [[bitemporal-fact-invalidation-memory]]
  - [[skill-lifecycle-and-drift]]
  - [[text-to-sql-retrieval]]
  - [[tool-result-grounding]]
  - [[conversation-memory]]
  - [[memory-retrieval]]
  - [[episode-boundary-detection]]
  - [[system-one-decision-models]]
  - [[references-ontology-agents-2026-11]]
  - [[assistant-delegation-design]]
status: living
created: 2026-11-29
---

# Open Knowledge Format (OKF)

**Open Knowledge Format** is a file format for the knowledge that surrounds data and systems — what a table means, how a metric is computed, which playbook to follow — written for both people and agents. It is published by Google Cloud in the [knowledge-catalog repo](https://github.com/GoogleCloudPlatform/knowledge-catalog/blob/main/okf/SPEC.md) (Apache-2.0; the repo README says it is "not an official Google product"). This node describes **v0.2**, introduced 2026-07-24 and last edited 2026-08-21 (fetched 2026-11-29).

It is context engineering at the storage layer: it standardizes how a [semantic-context-layer](semantic-context-layer.md) is written so any agent can load it lazily and judge how far to trust it.

## The format

A **bundle** is a directory of markdown files with YAML frontmatter, best shipped as a git repo. "If you can `cat` a file, you can read OKF." Each file is a **concept**: a table, an API, a metric, a playbook. Its ID is its path.

| Part | Rule |
|---|---|
| `type` | The only required field, free text (`BigQuery Table`, `Metric`, `Playbook`) |
| `title`, `description`, `resource`, `tags` | Recommended; `resource` is the asset's canonical URI |
| `index.md` | Optional per-directory listing "to support progressive disclosure" |
| `log.md` | Optional dated change history, newest first |
| Links | Plain markdown links; untyped edges; broken links are allowed ("not-yet-written knowledge") |
| Conformance | Every file has frontmatter with a non-empty `type`. Consumers must not reject unknown types, unknown keys, or broken links. |

## What v0.2 adds: trust for agent-written knowledge

The motivation: a corpus "is **continuously written and maintained by agents**," so a reader needs to know where each fact came from and whether it still holds.

| Field | Meaning |
|---|---|
| `sources` | What the concept was derived from, each with a stable `id`, plus credibility signals: `author`, `usage_count` (over a `usage_window`), `last_modified`. OKF stores signals, not a score, because a score "goes stale." |
| Footnotes | Per-claim attribution keyed by source `id`, not position, because "agents constantly rewrite these documents" |
| `generated` | Who wrote the current content and when: `{ by, at }` |
| `verified` | A list of independent checks. Trust tier: none → **unverified**; non-human only → **machine-confirmed**; any `human:` actor → **human-reviewed**. Tiers are "advisory signals, not access control." |
| `status` | `draft`, `stable` (default), or `deprecated` |
| `stale_after` | An absolute instant, so staleness is a plain comparison |

Actors use one convention: `agent/version`, `human:<id>`, or `process:<id>`.

## Attested computations

The most agent-specific part. An **Attested Computation** concept carries the sanctioned way to compute a value, so a reader can check that the agent ran it rather than improvising its own SQL.

```
contract (frontmatter): runtime, parameters [{name,type,required}], executor {resource, receipt}, attester {resource}
agent:     supplies parameter values only; "MUST NOT author or edit the computation"
executor:  runs the bound computation, returns a receipt (e.g. job_id, executed_sql, result)
attester:  deterministic, no-LLM code; compares what ran with the sanctioned computation, re-reads the value by job id
consumer:  refuses to show a failing attestation; warns or refuses when stale
```

`verified` says the *definition* still matches policy; attestation says a *single run* followed it. Both are needed. The receipt and verdict wire formats are deferred to a later version.

## First use as agent memory

LinkedIn authors (by email domain) used OKF to index episodic memory for a multi-session hiring assistant ([2611.34576](https://arxiv.org/abs/2611.34576), submitted 2026-11-25; simulated data; author-reported):

- **Layout.** `index.md` for navigation, `events.md` for event records, `lineage.md` for `follows` links between events. The paper uses none of v0.2's trust or staleness fields.
- **Retrieval.** The navigator reads only the index and lineage, about seven times smaller than the events, picks event IDs, expands up to 10 hops along `follows` links, filters by recruiter and time cutoff, and replays in time order.
- **Results.** Low-priority preference F1 of 0.93–0.95, beating full history and conversation search with 69% fewer context tokens. On PersonaMem-v2, 50.2% vs 48.6% for full history and 29.0% for no memory, using 90.5% fewer reader tokens.
- **Procedure Memory.** Learned decision procedures (5–10 JSON steps) cut conversation turns by up to 39%.
- **Failure mode.** Most errors were *selection* misses: the evidence was in the index but not picked (90.5% of errors with a small decision model as navigator, 42.1% with an LLM). That fits [system-one-decision-models](system-one-decision-models.md): a fast classifier is cheaper but misses temporal evidence more.

## Why it matters for a builder

The graph's synthesis:

1. **It matches what already works.** Markdown + frontmatter + an index is the same shape as [agent-skills-progressive-disclosure](agent-skills-progressive-disclosure.md), and this graph itself. Agents can read it with `cat` and `grep` and no SDK ([just-in-time-context](just-in-time-context.md)).
2. **Trust and freshness live in metadata.** A retriever can prefer human-reviewed, unexpired concepts and flag the rest, rather than treating all text as equally true. This covers the drift problem in [skill-lifecycle-and-drift](skill-lifecycle-and-drift.md).
3. **Attestation keeps numbers honest.** For a task agent that reports figures (spend, revenue), "parameters only, never the query" turns "did it compute this correctly" into a mechanical check ([tool-result-grounding](tool-result-grounding.md)).
4. **The index has to be good.** The memory paper's main error was a correct fact the navigator didn't pick, so measure selection recall, not only answer accuracy.

## Limits

- **v0.2 and young.** No receipt format, no attester sandboxing, and no semantic-layer (dbt, Looker) attestation yet.
- **Links are untyped.** Relationship kinds live in prose, so it is not an ontology; pair it with typed structure where you need reasoning ([ontology-grounded-agent](ontology-grounded-agent.md)).
- **Trust is self-declared.** A `human:` tag is a string. Nothing in the format proves who verified a concept.
- **One paper so far,** on simulated hiring data, using only the structural part of the format.
