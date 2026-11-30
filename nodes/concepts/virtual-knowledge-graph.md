---
id: virtual-knowledge-graph
type: concept
tags: [ontology, knowledge-graph, semantic-layer, obda, sparql, reasoning, mcp, aws]
summary: "Virtual knowledge graph (ontology-based data access): query data where it lives through an ontology and mappings, add symbolic reasoning, and expose it to agents as tools. AWS's 2026 reference architecture, assessed."
related:
  - [[semantic-context-layer]]
  - [[ontology-grounded-agent]]
  - [[ontology-as-validator-shacl]]
  - [[ontology-knowledge-memory-layering]]
  - [[building-ontology-backed-memory]]
  - [[llm-as-autoformalizer-plus-solver]]
  - [[text-to-sql-retrieval]]
  - [[open-knowledge-format]]
  - [[tool-schema-design]]
  - [[repair-and-clarification]]
  - [[mcp-tool-layer]]
  - [[references-ontology-agents-2026-11]]
  - [[context-engineering]]
status: living
created: 2026-11-29
---

# Virtual Knowledge Graph

A **virtual knowledge graph** (VKG), also called **ontology-based data access** (OBDA), lets an agent query enterprise data as if it were a knowledge graph without copying the data into one. An ontology defines the business concepts; mapping files say which tables and columns hold each concept; an engine rewrites each graph query (SPARQL) into SQL against the source systems at query time. The data stays where it is and is always current.

This node uses AWS's reference architecture as the worked example: [Semantic Layer for Agentic AI using Ontology, Symbolic Reasoning, and Virtual Knowledge Graph](https://docs.aws.amazon.com/prescriptive-guidance/latest/semantic-layer-agentic-ai-ontology-reasoning-virtual-knowledge-graph/semantic-layer-agentic-ai-ontology-reasoning-virtual-knowledge-graph.html), AWS Prescriptive Guidance by Don Simpson, Taylor Riggan, and Chun Schiros, first published 2026-07-24 (fetched 2026-11-29). It is a design guide, not a measured study.

## How it works

```
question → intent_classification (entities grounded in ontology)
        → generate_queries (SPARQL)
        → execute_queries (VKG engine rewrites SPARQL → SQL on Redshift/RDS/Athena; plus materialized triples in Neptune)
        → graphrag_search (documents, when needed)
        → reasoning (OWL inference, SHACL validation, SWRL rules)
        → answer + evidence triples + provenance
```

| Piece | Role | Example from the guide |
|---|---|---|
| Ontology | Business concepts and relations (OWL) | `Claim`, `Patient`, `submittedBy` |
| Mappings (R2RML) | Table → class, column → property, foreign key → relation | `claims.claim_amount` → `ex:claimAmount` |
| VKG engine | Rewrites SPARQL to SQL | Ontop (open source); query rewriting limited to the OWL 2 QL profile |
| Graph store | Holds ontology, rules, and anything that must be materialized | Amazon Neptune; it has no built-in OWL reasoner, so inference runs externally or is pre-materialized |
| Reasoner and validator | Derives facts, checks constraints | ELK (OWL 2 EL), HermiT (OWL 2 DL, costlier), SHACL |

The guide's rule: **virtualize first, materialize only what needs reasoning or cross-domain joins**, or what is too slow to rewrite each time.

## How agents reach it

The layer is exposed over MCP and A2A as seven tools. `ask` runs the whole pipeline; the others expose each step so an agent can compose its own.

Design choices worth copying:

- **Clarification is a return status.** `ask` returns `needs_clarification` with a structured request (options, required fields), not a guess. See [repair-and-clarification](repair-and-clarification.md).
- **Every result carries evidence.** Answers return supporting triples, the source graph, and which metric definitions (with versions) were used.
- **Reasoning is shown.** The `reasoning` tool returns the rule applied, for example a SWRL rule that flags claims over $5,000 for review.
- **Scoping by ontology.** Every tool takes an `ontology_iri`, so an agent can be limited to one domain.
- **One trace across tools.** All tools propagate OpenTelemetry context.

## Building the ontology

The guide proposes **ontology induction**: generate a draft ontology and mappings from data catalogs (AWS Glue, SageMaker Catalog/DataZone), sample data, reference ontologies (FIBO, SNOMED CT), and LLM enrichment. Then gate it:

- Drafts go to separate **draft named graphs** and are not used by queries until approved.
- Approval combines human review, an LLM judge, reasoner consistency checks, coverage thresholds against the catalog, and test queries for the mappings.
- Ontology and mappings are versioned together and can be rolled back.

**Truth maintenance:** virtual data is current by design; materialized triples carry provenance (source, timestamp, confidence) and are reconciled when sources change.

## When it fits

| Fits | Doesn't fit |
|---|---|
| Many relational sources, one shared vocabulary needed | One warehouse with a good semantic layer already (dbt, Snowflake semantic views) |
| Regulated work needing auditable reasoning chains | Teams without RDF/OWL/SPARQL skills; the prerequisites list is long |
| Rules that must be applied deterministically | Latency-sensitive chat; federated queries and HITL approvals add delay |
| Data that can't be copied | Unstructured-only corpora |

## Assessment

The graph's synthesis:

- **It matches the evidence on what helps.** Private semantics served as tools, provenance on every answer, and gated edits are what [semantic-context-layer](semantic-context-layer.md) found raises accuracy.
- **The tool surface is the reusable part.** `ask` with a clarification status, evidence, and metric versions is a good contract even without the RDF stack.
- **The claims are unmeasured.** The guide promises "Accuracy, Consistency, and Explainability" and cites research (Allemang & Sequeda, 2024) for accuracy gains, but reports no results of its own. I did not verify that citation.
- **The cost is skills and operations.** Semantic-web standards, reasoners, mapping maintenance, and approval workflows. Mappings must change in lockstep with the ontology.
- **An LLM still writes the SPARQL.** Query generation is a model step; the guide does not say how wrong queries are caught beyond SHACL and reasoning checks.

## Not read

Interface, knowledge, data, orchestration, and governance sub-pages, and the downloadable sample code. Read: summary, tool catalog, intelligence layer, tradeoffs, prerequisites, best practices, document history.
