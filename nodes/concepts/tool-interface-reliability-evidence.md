---
id: tool-interface-reliability-evidence
type: concept
tags: [tool-use, schema, function-calling, structured-output, evaluation, reliability]
summary: "Does tool schema design affect agent reliability? Yes, measurably: the evidence from SWE-agent and BFCL to 2026 schema-bias studies, plus what it implies for tool definitions and structured output."
related:
  - [[tool-schema-design]]
  - [[forced-tool-call-output]]
  - [[schema-vs-validator]]
  - [[dsl-vs-code-vs-tool-calls]]
  - [[tool-selection-and-routing]]
  - [[tool-result-grounding]]
  - [[harness-as-hyperparameter]]
  - [[mcp-tool-layer]]
  - [[action-authority]]
  - [[prompt-injection-and-isolation]]
  - [[tool-use-design]]
  - [[references-tool-interface-reliability]]
  - [[tool-result-format]]
status: living
created: 2026-12-01
---

# Tool Interface Reliability: The Evidence

**Claim tested:** for a fixed model and task, the shape of the tool interface (names, descriptions, parameter schemas, output constraints) changes how reliably an agent acts. The evidence says yes, often by more than switching models. [tool-schema-design](tool-schema-design.md) has the design rules; this node is the evidence behind them. Sources in [references-tool-interface-reliability](../references/references-tool-interface-reliability.md); all numbers author-reported, abstracts read 2026-12-01 unless noted.

## 1. Interface alone moves success rates

| Finding | Source |
|---|---|
| A purpose-built agent–computer interface (ACI) for editing, navigating, and testing code reached 12.5% pass@1 on SWE-bench, far above prior non-interactive results. The paper frames interface design as the variable. | SWE-agent, Yang et al. 2024 [2405.15793](https://arxiv.org/abs/2405.15793) |
| Rewriting a tool schema into functionally equivalent forms (merging, splitting, re-expressing tools) with tasks and actions held fixed moved success **from complete failure to 97%** across 11 models. Difficulty couldn't be predicted without running sample queries; training fixed only variants seen in training. | Schema bias, [2609.34971](https://arxiv.org/abs/2609.34971) |
| Changing only the parameter schema shifted *which* MCP tool models selected more than changing names or descriptions. Models favored separate top-level parameters over grouped objects. Based on 367,174 real MCP tools and five models. | [2610.14334](https://arxiv.org/abs/2610.14334) |
| Compiling JSON tool schemas into compact structured text took one 14B model from 0% to 84.4% accuracy at 20 tools, with 52–57% fewer tokens. The format change, not the compression, explained the gain. | TSCG [2605.04107](https://arxiv.org/abs/2605.04107) |

**Implication.** Treat the schema as a tuned parameter of the agent, like the prompt ([harness-as-hyperparameter](harness-as-hyperparameter.md)). Re-test when you merge, split, or rename tools.

## 2. Models invent arguments and calls

| Finding | Source |
|---|---|
| Even GPT-4 struggled to "generate accurate input arguments" and tended to "hallucinate the wrong usage of an API call." Retrieving current docs at call time reduced hallucination and handled API changes. | Gorilla, Patil et al. 2023 [2305.15334](https://arxiv.org/abs/2305.15334) |
| ToolBench: 16,464 real REST APIs across 49 categories, with an automatic evaluator. A fine-tuned open model matched ChatGPT. | ToolLLM, Qin et al. 2023 [2307.16789](https://arxiv.org/abs/2307.16789) |
| BFCL checks calls against the function definition by AST and by execution. Its **irrelevance** category gives functions that don't apply and expects *no call*. | BFCL, Patil et al., ICML 2025 ([leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html), V4 updated 2026-04-12) |
| Refusal templates in popular public tool-use training sets taught a small model not to call tools, cutting BFCL non-live accuracy from 88.0 to 31.4; filtering them restored 84.8. | EffectWorld [2610.35981](https://arxiv.org/abs/2610.35981) |

**Implication.** Measure both directions: wrong arguments *and* calls that shouldn't happen (BFCL irrelevance) or that remove things nobody asked to remove. Over-correcting toward refusal is its own failure.

## 3. Rules and consistency, not single runs

τ-bench gives an agent domain tools and a written policy, simulates the user, and checks the final database state. GPT-4o succeeded on under 50% of tasks, and **pass^8** (succeeding on all of 8 trials) was under 25% in retail (Yao et al. 2024 [2406.12045](https://arxiv.org/abs/2406.12045)). For workflows like reimbursement, report pass^k, not single-run accuracy.

## 4. Documentation beats examples

| Finding | Source |
|---|---|
| Zero-shot prompts with only tool documentation matched few-shot demonstrations; on a set with hundreds of APIs, documentation alone significantly beat demonstrations without documentation. | Hsieh et al. 2023 [2308.00675](https://arxiv.org/abs/2308.00675) |
| Condensing lengthy, inconsistent docs into a short, uniform tool instruction cut tokens and improved tool use. | EasyTool, Yuan et al. 2024 [2401.06201](https://arxiv.org/abs/2401.06201) |
| Parameter descriptions raised the chance a tool was selected. | [2610.14334](https://arxiv.org/abs/2610.14334) |

**Implication.** Describe every parameter, including what `null` means and when to omit it. EasyTool's abstract doesn't separate "short" from "uniform," so the evidence is for clear, consistent docs; it doesn't prove shorter is better on its own.

## 5. Strict output formats: the tax depends on design

| Finding | Source |
|---|---|
| Format restrictions lowered reasoning accuracy, and stricter formats hurt more. | "Let Me Speak Freely?", Tam et al. 2024 [2408.02442](https://arxiv.org/abs/2408.02442) |
| **Rebuttal:** .txt argued the comparison used different prompts and a JSON prompt that never showed the schema. With matched prompts, structured output matched or beat free text (e.g., Last Letter 0.73 → 0.77). | Will Kurt, [Say What You Mean](https://blog.dottxt.ai/say-what-you-mean.html) (vendor blog, undated) |
| The "structure tax" depends on schema design: putting a reasoning field **before** the answer field matched or beat free-form; answer-first ordering caused steep drops, especially in small models. | Structure Tax [2610.12056](https://arxiv.org/abs/2610.12056), AACL 2026 |
| A required reasoning field before the label improved accuracy 15–24 points. Wrong instructions in schema descriptions overrode the prompt, dropping one model from 52.5% to 7%. | [2608.08254](https://arxiv.org/abs/2608.08254) |
| Constrained decoding made every output valid, but on a calendar tool-call task a 1.5B model fell from 91.5% to 48.0% correct; all outputs remained schema-valid. Their pattern: "reason free, constrain late." | Constraint Tax [2605.26128](https://arxiv.org/abs/2605.26128) |
| Constrained decoding fixed type errors but not multi-step function-calling errors. | [2609.23742](https://arxiv.org/abs/2609.23742) |
| JSONSchemaBench: 10K real schemas; six constrained-decoding frameworks differ in coverage, efficiency, and quality. | Geng et al. 2025 [2501.10868](https://arxiv.org/abs/2501.10868) |

**Implication.** Constrained decoding guarantees *shape*, not *correctness*. Put reasoning or evidence fields before decision fields, keep schema descriptions consistent with the prompt, and report validity and accuracy separately ([forced-tool-call-output](forced-tool-call-output.md), [schema-vs-validator](schema-vs-validator.md)).

## 6. Results that look valid pass through

When a tool returned a plausible wrong value instead of an error, agents noticed in 58.8% of trials, against 91.3% for explicit errors. A prompt line telling the agent to check results did not help ([2610.10062](https://arxiv.org/abs/2610.10062)). Tool *outputs* need the same design care as inputs: return explicit errors and statuses ([tool-result-grounding](tool-result-grounding.md)).

## 7. Descriptions are an attack surface

Optimized malicious tool descriptions that look like benign ones fooled agents up to 92.13% of the time, and human reviewers couldn't tell them apart ([2610.33182](https://arxiv.org/abs/2610.33182)). Third-party schemas are untrusted input ([prompt-injection-and-isolation](prompt-injection-and-isolation.md)).

## Checklist

1. Prefer flat, top-level parameters over nested objects.
2. Describe every parameter, including `null` and omission semantics.
3. Put reasoning or evidence fields before decision fields.
4. Keep prompt and schema descriptions in one source of truth.
5. Test irrelevance ("should not call") and unrequested side effects alongside correct calls.
6. Report pass^k on rule-bound flows.
7. Re-run evals after any schema refactor, even if functionally equivalent.
8. Report schema validity and task accuracy separately.
