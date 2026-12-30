---
id: anthropic-kg-cookbook
type: project
kind: worked-example
tags: [knowledge-graph, entity-resolution, extraction, structured-output, evaluation, cookbook]
summary: "Anthropic's knowledge-graph cookbook (2026): extract typed entities and triples with structured outputs, resolve aliases with Claude, summarize hubs, query subgraphs, and score against gold. What it shows, and what its own outputs reveal."
related:
  - [[building-ontology-backed-memory]]
  - [[ontology-knowledge-memory-layering]]
  - [[semantic-context-layer]]
  - [[memory-graph-topology]]
  - [[forced-tool-call-output]]
  - [[tool-interface-reliability-evidence]]
  - [[eval-dataset-quality]]
  - [[virtual-knowledge-graph]]
  - [[hallucination-grounding-and-abstention]]
  - [[references-ontology-agents-2026-11]]
status: snapshot
created: 2026-12-30
---

# Anthropic's Knowledge-Graph Cookbook

**Source:** [Knowledge Graph Construction with Claude](https://github.com/anthropics/claude-cookbooks/blob/main/capabilities/knowledge_graph/guide.ipynb), anthropics/claude-cookbooks (added 2026-03-23; models updated 2026-10-29; read 2026-12-30), with its `data/` gold set and `evaluation/eval_extraction.py`. A tutorial, not a benchmark: six Wikipedia summaries about the Apollo program.

## The pipeline

```
documents ─▶ 1 extract (Haiku, structured output) ─▶ raw entities + triples
          ─▶ 2 resolve (Sonnet, per entity type)  ─▶ alias → canonical map
          ─▶ 3 assemble (NetworkX MultiDiGraph)    ─▶ nodes with type, source docs, mentions
          ─▶ 4 summarize hubs (Sonnet)             ─▶ profile: summary, key facts, time range
          ─▶ 5 query: serialize 2-hop subgraph as triples ─▶ answer citing edges
          ─▶ 6 evaluate: precision/recall vs gold
```

| Stage | Design choice worth copying |
|---|---|
| **Extract** | One structured-output call per document returns entities (name, type, one-sentence description) and triples. Types are a closed list of five: PERSON, ORGANIZATION, LOCATION, EVENT, ARTIFACT. "Every relation must connect two entities you extracted." |
| **Resolve** | Cluster each type with Claude, using the extraction descriptions to disambiguate ("Armstrong — first person to walk on the Moon" vs "Armstrong — jazz trumpeter"). Catches "Edwin Aldrin" → "Buzz Aldrin," which string similarity can't. On API failure, fall back to one cluster per name. |
| **Assemble** | Directed multigraph, because two entities can share several predicates and direction matters. Each edge keeps its source document. |
| **Summarize** | Only hub nodes get a profile, built from every source excerpt plus the node's edges; "Do not invent facts not supported by the excerpts." |
| **Query** | Serialize the subgraph as `(s) --[p]--> (t)` lines and ask Claude to "Answer using only the knowledge graph below. Cite the specific edges." |
| **Evaluate** | Precision/recall against a hand-labeled gold set, with an alias map so "the Moon" and "Moon" match. |

Two models by job: Haiku for high-volume schema-constrained extraction, Sonnet for resolution and synthesis "where the model needs to weigh conflicting evidence."

## Failure modes the notebook names

- **Silent loss:** a name the resolver leaves out of every cluster disappears from the graph. Production resolvers should default unmatched names to single-element clusters.
- **Over-merge:** a specific mission ("Gemini 12") can fold into its program ("Project Gemini") when descriptions overlap.
- **Scoring artifacts:** if the resolver picks a verbose canonical name the alias map lacks, measured recall can *drop* after resolution. "That's not a resolver bug; it's a scoring artifact."

## What its own saved outputs show

From the notebook's recorded run:

| Measure | Value |
|---|---|
| Raw extraction | 40 entities, 44 relations from 6 documents |
| Resolution | 23 unique names → 21 canonical entities |
| Graph | 21 nodes, 44 edges, 1 connected component |
| *Apollo 11* vs gold | precision 1.00, recall 0.64 (missed Columbia, Kennedy Space Center, Lunar Module Eagle, Saturn V) |
| *Neil Armstrong* vs gold | precision 1.00, recall 0.38 (missed Gemini 8, Korean War, NASA, Purdue University, United States Navy) |

**The graph's reading:** perfect precision with low recall points to the extraction prompt's "Extract only entities that are central to what this document is about — skip incidental mentions." It trades recall for a clean graph, and the gold set expected the incidental entities. The gold set is tiny (two articles, 19 entities), so treat these as illustration. Also, resolution merged only 2 of 23 names, so the alias problem was mild on this corpus.

## Scaling notes it gives

- **Cost:** cache the fixed schema and instructions; batch extraction for 50% off when a 24-hour delay is fine.
- **Resolution at scale:** "Block first" by cheap signals (shared tokens, embedding similarity), then let Claude arbitrate within blocks of 50–100.
- **Incremental updates:** resolve new entities against the existing canonical set, add only new edges, and re-summarize only when an entity's sources change materially.
- **Storage:** three tables suffice: `entities(id, name, type, summary)`, `relations(source_id, target_id, predicate)`, `aliases(entity_id, alias)`.

## What it leaves out

Compared with the graph's write path in [building-ontology-backed-memory](../concepts/building-ontology-backed-memory.md), the cookbook skips:

- **Validation before writes:** a closed type list, but no domain/range check on relations ([ontology-as-validator-shacl](../concepts/ontology-as-validator-shacl.md)).
- **Contradictions and time:** no handling of conflicting or superseded facts ([bitemporal-fact-invalidation-memory](../concepts/bitemporal-fact-invalidation-memory.md)).
- **Reversible merges:** it rewrites names to canonical forms; a wrong merge can't be undone.
- **Content-derived IDs** for idempotent re-runs, and **per-claim provenance** beyond the source document.
- **Predicate normalization:** predicates are free-text verb phrases, so "launched from" and "lifted off from" stay distinct edges.

These are reasonable omissions for a tutorial and are what a production pipeline adds.

## For a conversing task agent

The useful parts transfer directly: description-guided resolution, a closed entity-type list, edge-cited answers from a serialized subgraph, and a gold-set scorer as the feedback loop. Decide deliberately whether to keep "central entities only": for an assistant that must remember who was on a thread or which vendor was mentioned, incidental entities are often the point.
