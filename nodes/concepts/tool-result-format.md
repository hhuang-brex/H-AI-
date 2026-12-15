---
id: tool-result-format
type: concept
tags: [tool-use, tool-result, format, json, serialization, mcp, structured-output, security]
summary: "What shape a tool result should take: readable text for the model, typed fields for code, and the 2026 evidence on JSON vs compact vs narrative formats, pruning, showing real outputs, and treating results as data."
related:
  - [[tool-result-grounding]]
  - [[mcp-vs-direct-api]]
  - [[tool-interface-reliability-evidence]]
  - [[tool-schema-design]]
  - [[truncated-pyramid-results]]
  - [[paginated-tool-contract]]
  - [[code-execution-sandbox-pattern]]
  - [[forced-tool-call-output]]
  - [[prompt-injection-and-isolation]]
  - [[compaction-eval]]
  - [[harness-token-economics]]
  - [[tool-use-design]]
status: living
created: 2026-12-14
---

# Tool Result Format

A tool result has up to two readers: the **model**, which reads it to decide the next step, and **code**, which acts on exact values. [tool-result-grounding](tool-result-grounding.md) covers feeding results back into the loop; [mcp-vs-direct-api](mcp-vs-direct-api.md) shows MCP can carry both a text summary and typed `structuredContent` in one result. This node covers **which shape to give each reader**, from 2026 evidence. All numbers author-reported, abstracts fetched 2026-12-14.

## Rule 1: give each reader its own channel

| Reader | Give it | Don't |
|---|---|---|
| Model | Short, relevant text; IDs it must carry forward; an explicit status | Raw JSON dumps of every field |
| Code | Typed fields validated against a schema | Parsing values out of prose |

If a deterministic step (amounts, approvals, IDs) depends on a value, the value comes from the typed channel, never from the model's reading of a summary.

## Rule 2: format matters, and the best format depends on model size

| Finding | Source |
|---|---|
| For medical records, a narrative rendering beat raw JSON by up to 19 F1 for a 7B model; at 70B the order reversed and raw JSON was best (F1 0.9956). Across all 20 model–format pairs, **omission** (missing an item) was the main error, not invention. | [2604.21076](https://arxiv.org/abs/2604.21076) |
| Compact formats cut tokens in real agent loops (TRON up to 27%, TOON up to 18%) but cost 9–14 points of accuracy against JSON; TOON also broke multi-turn parsing and parallel tool calls for most models. | [2605.29676](https://arxiv.org/abs/2605.29676) |
| Factoring column headers out of tabular JSON cut tokens 15–60% with roughly no accuracy change across 10 models. | JTON [2604.05865](https://arxiv.org/abs/2604.05865) |

**Implication.** For frontier models, plain JSON is a safe default. For small models, test a readable rendering (table or narrative). Remove repeated keys from long arrays before trying exotic formats, and measure omissions, not just accuracy.

## Rule 3: return less, verbatim

- A 2B pruner that returns "the smallest verbatim evidence block" from coding-tool output kept 0.86 recall while removing 92% of tokens, beating a much larger zero-shot model ([Squeez, 2604.04979](https://arxiv.org/abs/2604.04979)).
- Prune by *selecting* spans, not by rewriting them; summaries lose exact details ([compaction-eval](compaction-eval.md)).
- Large results belong behind a handle the model can page or query ([paginated-tool-contract](paginated-tool-contract.md), [truncated-pyramid-results](truncated-pyramid-results.md), [code-execution-sandbox-pattern](code-execution-sandbox-pattern.md)).

## Rule 4: show the model what results look like

Docs say how to call a tool but not what comes back. Probing a toolset once in a sandbox and retrieving up to three short real response excerpts per step raised one model on BFCL from 41.75% to 49.75% at 1.09× tokens, beating baselines that cost twice as much ([Lightweight Tool Probing, 2611.36974](https://arxiv.org/abs/2611.36974)). Put a real example result in the tool description or the `outputSchema` description.

## Rule 5: make wrong results look wrong

Agents notice explicit errors far more often than plausible wrong values (91.3% vs 58.8% in [2610.10062](https://arxiv.org/abs/2610.10062)). Return a status field and an `isError`-style flag; never return an empty list for "lookup failed." Checking that a returned ID *exists* is not enough either: closed-book models cited real PubMed IDs 327 of 335 times, but only 3 were relevant ([2610.29812](https://arxiv.org/abs/2610.29812)).

## Rule 6: results are data, not commands

| Attack | Finding | Source |
|---|---|---|
| **Data injection** | Attacker data disguised as trusted metadata (resource IDs, origins, tool-call formats) made agents take unintended actions, bypassing instruction-injection defenses; found in Claude Code, Codex, Gemini CLI, and browser agents | [2607.05120](https://arxiv.org/abs/2607.05120) |
| **Results that propose actions** | Separating "a result suggested this action" from "the user authorized it" held attack success to ≤0.63% on AgentDojo and AgentDyn | SARA [2608.27146](https://arxiv.org/abs/2608.27146) |
| **Output-channel hijack** | Tool definitions and responses crafted to keep the agent answering through the tool channel leaked private data at 90.5% mean success across nine models | [2612.08973](https://arxiv.org/abs/2612.08973) |

**Implication.** Mark which fields come from the user, your system, or a third party. Authorize actions against the user's request, not against what a result says to do ([prompt-injection-and-isolation](prompt-injection-and-isolation.md)).

## Rule 7: don't combine schema constraints with tool calling naively

When tool calling and JSON-schema output constraints were enabled together, several open-weight models stopped calling tools: the grammar mask made tool-call tokens unreachable. Running tools first and applying the schema in a second pass restored it ([2606.25605](https://arxiv.org/abs/2606.25605)). See [forced-tool-call-output](forced-tool-call-output.md).

## Checklist

1. Text summary for the model, typed fields for code, in the same result.
2. JSON for large models; test a readable rendering for small ones.
3. Factor out repeated keys in long arrays.
4. Prune by selecting verbatim spans; page anything large.
5. Include a real example result in the tool's description.
6. Explicit status and error fields; no silent empty results.
7. Label provenance; authorize against the user, not the result.
8. Measure omissions as well as accuracy.
