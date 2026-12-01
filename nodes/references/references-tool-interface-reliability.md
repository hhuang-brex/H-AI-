---
id: references-tool-interface-reliability
type: reference
tags: [tool-use, schema, function-calling, structured-output, benchmarks]
summary: "Verified sources on whether tool interface and schema design affect agent reliability: SWE-agent, Gorilla, ToolLLM, BFCL, τ-bench, tool docs, structured-output studies, and 2026 schema-bias work."
related:
  - [[tool-interface-reliability-evidence]]
  - [[tool-schema-design]]
  - [[references-task-agent-design]]
  - [[references-harness-evaluation]]
status: snapshot
created: 2026-12-01
---

# References: Tool Interface Reliability

Sources for [tool-interface-reliability-evidence](../concepts/tool-interface-reliability-evidence.md). All fetched 2026-12-01; arXiv entries read at the abstract only.

## Foundational (checked against a supplied reading list)

| Source | Verified | Correction to the list |
|---|---|---|
| SWE-agent — Yang, Jimenez, Wettig, Lieret, Yao, Narasimhan, Press. [2405.15793](https://arxiv.org/abs/2405.15793) (2024) | Yes | None |
| Gorilla — Patil, Zhang, Wang, Gonzalez. [2305.15334](https://arxiv.org/abs/2305.15334) (2023) | Yes | None |
| ToolLLM / ToolBench — Qin et al. [2307.16789](https://arxiv.org/abs/2307.16789) (2023) | Yes | The abstract covers API scale and training, not argument invention specifically |
| BFCL — Patil, Mao, Ji, Yan, Suresh, Stoica, Gonzalez, ICML 2025; [leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html), [v1 blog](https://gorilla.cs.berkeley.edu/blogs/8_berkeley_function_calling_leaderboard.html) | Yes | First author is **Patil**, not Yan. The "should not call" category is *function relevance detection* (irrelevance). The leaderboard page gives no paper URL. |
| τ-bench — Yao, Shinn, Razavi, Narasimhan. [2406.12045](https://arxiv.org/abs/2406.12045) (2024) | Yes | None |
| Tool Documentation Enables Zero-Shot Tool-Usage — Hsieh et al. [2308.00675](https://arxiv.org/abs/2308.00675) (2023) | Yes | Shows docs ≥ demonstrations; doesn't test "short" |
| EasyTool — Yuan et al. [2401.06201](https://arxiv.org/abs/2401.06201) (2024) | Yes | "Concise and unified" instructions; doesn't isolate brevity |
| Let Me Speak Freely? — Tam et al. [2408.02442](https://arxiv.org/abs/2408.02442) (2024) | Yes | Contested: see [Say What You Mean](https://blog.dottxt.ai/say-what-you-mean.html) (Will Kurt, .txt, vendor of structured-generation tooling; undated) |
| JSONSchemaBench — Geng et al. [2501.10868](https://arxiv.org/abs/2501.10868) (2025) | Yes | Evaluates constrained-decoding frameworks, not the accuracy cost of constraints |

## 2026 papers

| Paper | Claim |
|---|---|
| [2609.34971](https://arxiv.org/abs/2609.34971) Action-Space Shaping | Equivalent schemas: 0% to 97% success |
| [2610.14334](https://arxiv.org/abs/2610.14334) MCP metadata interventions | Parameter schema shifts selection most |
| [2605.04107](https://arxiv.org/abs/2605.04107) TSCG | Schema compilation, 0% → 84.4% for one 14B model |
| [2610.35981](https://arxiv.org/abs/2610.35981) EffectWorld | Effect-typed tools; refusal templates cut BFCL non-live 88.0 → 31.4 |
| [2610.12056](https://arxiv.org/abs/2610.12056) Structure Tax (AACL 2026) | Reasoning-first field order removes the tax |
| [2608.08254](https://arxiv.org/abs/2608.08254) Schema descriptions as instructions | Reasoning field +15–24 points; schema can override prompt |
| [2605.26128](https://arxiv.org/abs/2605.26128) Constraint Tax | Calendar tool call 91.5% → 48.0% under hard schema |
| [2609.23742](https://arxiv.org/abs/2609.23742) Constrained decoding in small models | Validity to 100%; semantic errors remain |
| [2610.10062](https://arxiv.org/abs/2610.10062) Loud vs quiet failures | Plausible wrong values noticed 58.8% vs errors 91.3% |
| [2610.33182](https://arxiv.org/abs/2610.33182) Tool-description spoofing | Up to 92.13% attack success |
| [2609.09476](https://arxiv.org/abs/2609.09476) Vehicle function calls (NeurIPS 2026 workshop) | Schemas in prompt generalize to unseen functions and refuse better than function tokens |
