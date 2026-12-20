---
id: hallucination-grounding-and-abstention
type: concept
tags: [hallucination, grounding, citation, abstention, factuality, rag, verification]
summary: "Hallucination for a tool-grounded agent: in-context vs extrinsic, why fine-tuning on new facts makes it worse, detection by atomic-claim checking, verify-then-revise, citations, and saying 'I don't know.' From Weng (2024)."
related:
  - [[grounding-and-citation]]
  - [[tool-result-grounding]]
  - [[tool-result-format]]
  - [[domain-knowledge-injection]]
  - [[verbal-self-correction]]
  - [[llm-as-judge]]
  - [[scope-and-refusal]]
  - [[reward-hacking-in-agents]]
  - [[references-weng-lillog-agent-posts]]
  - [[llm-output-design]]
status: living
created: 2026-12-19
---

# Hallucination: Grounding and Abstention

From Weng, [Extrinsic Hallucinations in LLMs](https://lilianweng.github.io/posts/2024-07-07-hallucination/) (2024-07-07), fetched 2026-12-19. Paper numbers are as Weng reports them.

## Two kinds

- **In-context hallucination:** "The model output should be consistent with the source content in context." For an agent answering from tool results and documents, this is the main risk.
- **Extrinsic hallucination:** the output should be "factual and verifiable by external world knowledge. Equally importantly, when the model does not know about a fact, it should say so."

"To avoid hallucination, LLMs need to be (1) factual and (2) acknowledge not knowing the answer when applicable." Weng's post covers the extrinsic kind; most of its methods apply to grounding answers in retrieved evidence.

## Don't teach new facts by fine-tuning

LLMs "learn fine-tuning examples with new knowledge slower," and once learned, "they increase the model's tendency to hallucinate." Best results came when the model fit most *known* examples and few *unknown* ones (Gekhman et al. 2024, [2405.05904](https://arxiv.org/abs/2405.05904)). Weng: this shows "the risk of using supervised fine-tuning for updating LLMs' knowledge."

**For an agent:** put domain facts in retrieval, tools, or the context ([domain-knowledge-injection](domain-knowledge-injection.md)), not in fine-tuning data.

## Detect by checking atomic claims

| Method | How | Reported |
|---|---|---|
| **FActScore** | Split output into atomic facts; check each against a knowledge source | Retrieval-backed checking is "consistent better"; errors rise for rarer entities and for facts later in the output |
| **SAFE** | An agent searches the web for each atomic fact | "20x cheaper," 72% agreement with humans, 76% win rate where they disagree ([2403.18802](https://arxiv.org/abs/2403.18802)) |
| **FacTool** | Extract claims → generate queries → query tools → verify ([2307.13528](https://arxiv.org/abs/2307.13528)) | — |
| **SelfCheckGPT** | Consistency across sampled answers, no knowledge base | Prompting variant works best |
| **Indirect query** | Ask about a generated reference (e.g. its authors) across samples | Beats asking directly whether it exists ([2305.18248](https://arxiv.org/abs/2305.18248)) |

**Pattern:** break a response into claims, then verify each against the tool result or source. One-shot "is this answer correct?" judging is weaker.

## Reduce it: verify, then revise

- **Chain-of-Verification:** draft, plan verification questions, answer them, revise ([2309.11495](https://arxiv.org/abs/2309.11495)). The factored version answers verification questions *without* the draft in context, because "the initial hallucinated response is still in the context and can be attended to." "Short-form verification questions are more accurately answered."
- **Retrieve, then edit minimally with an attribution report** (RARR); **retrieval with relevance and support tags** (Self-RAG: "fully supported, partially supported, no support").
- "Instruction-tuning and CoT do not reduce hallucinations" (per the CoVe results Weng reports).
- "RLHF makes factuality worse, because human feedback often prefers longer, more detailed answers" (FLAME, [2405.01525](https://arxiv.org/abs/2405.01525)).

## Cite, and let users check

"Assigning attribution in the model outputs when generating conditions on search results is a good way to reduce hallucination." WebGPT records "page title, domain name and extract"; its point is "to use references to assist humans to judge factual correctness." See [grounding-and-citation](grounding-and-citation.md).

A later caution: citing a real ID is not the same as citing a relevant one. Closed-book models cited existing PubMed IDs 327 of 335 times, but only 3 were relevant ([tool-result-format](tool-result-format.md)).

## Say "I don't know"

- For unanswerable questions, "The model should refuse or give related information."
- GopherCite declines with "I don't know" when a reward-model score falls below a threshold: selective prediction.
- Calibration: on TruthfulQA the best model scored "58%" against humans' "94%"; "RLHF fine-tuning makes the model poorly calibrated," while "verbalized probability generalizes well."

**For an agent:** give it an explicit "not found in records" outcome, and make abstention cheaper than guessing in your evals ([scope-and-refusal](scope-and-refusal.md)).

## Checklist

1. Answer only from tool results and documents for facts the user will act on.
2. Verify claim by claim, with the draft *out* of the verifier's context.
3. Attach a source to every factual claim; check relevance, not just existence.
4. Keep domain knowledge in retrieval, not fine-tuning.
5. Reward "not found" over a confident guess.
