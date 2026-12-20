---
id: references-weng-lillog-agent-posts
type: reference
tags: [lilian-weng, reading-list, agents, reward-hacking, hallucination, prompting, reasoning, data-quality]
summary: "Lilian Weng's Lil'Log posts relevant to building conversing agents (8 of 52), each with its agent-relevant takeaways and where it lands in the graph; read 2026-12-19."
related:
  - [[weng-harness-engineering]]
  - [[reward-hacking-in-agents]]
  - [[hallucination-grounding-and-abstention]]
  - [[agent-harness]]
  - [[memory-types-taxonomy]]
  - [[recency-bias-prompt-design]]
  - [[prompt-injection-and-isolation]]
  - [[eval-dataset-quality]]
  - [[native-thinking-vs-prompted-reasoning]]
  - [[cot-as-forensic-artifact]]
status: snapshot
created: 2026-12-19
---

# References: Lilian Weng's Lil'Log, Agent-Relevant Posts

The [Lil'Log archive](https://lilianweng.github.io/archives/) lists 52 posts (2017–2026). Most cover general ML (vision, RL, generative models) and are out of scope. The eight below bear on building conversing task agents. Each was read in full on 2026-12-19 by delegated agents; key quotes were spot-checked against the page. Paper numbers are as the posts report them.

| Post | Date | Takeaways for agent builders | Graph node |
|---|---|---|---|
| [Harness Engineering for Self-Improvement](https://lilianweng.github.io/posts/2026-07-04-harness/) | 2026-07-04 | Harness patterns; the optimization ladder; evaluator and permissions outside the loop | [weng-harness-engineering](../projects/weng-harness-engineering.md) |
| [Reward Hacking in Reinforcement Learning](https://lilianweng.github.io/posts/2024-11-28-reward-hacking/) | 2024-11-28 | Test and grader hacking; in-context reward hacking at deployment; judge biases; decoupled approval; trip wires | [reward-hacking-in-agents](../concepts/reward-hacking-in-agents.md) |
| [Extrinsic Hallucinations in LLMs](https://lilianweng.github.io/posts/2024-07-07-hallucination/) | 2024-07-07 | Fine-tuning on new facts increases hallucination; atomic-claim checking; factored verification; abstention | [hallucination-grounding-and-abstention](../concepts/hallucination-grounding-and-abstention.md) |
| [Why We Think](https://lilianweng.github.io/posts/2025-05-01-thinking/) | 2025-05-01 | Naive self-correction "leads to worse performance and external feedback is needed"; easy questions favor sequential revision, hard ones a mix with parallel sampling; CoT isn't always faithful; don't optimize against CoT monitors | [reward-hacking-in-agents](../concepts/reward-hacking-in-agents.md), [native-thinking-vs-prompted-reasoning](../concepts/native-thinking-vs-prompted-reasoning.md) |
| [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/) | 2023-06-23 | The "LLM as brain + planning + memory + tool use" framing; memory mapped to sensory / short-term (context) / long-term (vector store). Its three challenges still stand: finite context, long-horizon planning, and reliability of the natural-language interface ("much of the agent demo code focuses on parsing model output") | [agent-harness](../topics/agent-harness.md), [memory-types-taxonomy](../concepts/memory-types-taxonomy.md) |
| [Prompt Engineering](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/) | 2023-03-15 | Example format and order move results "from near random guess to near SoTA"; majority-label, recency, and common-token bias; keep examples "diverse, relevant to the test sample and in random order." Model-specific tricks (Q: → Question:) are dated | [recency-bias-prompt-design](../concepts/recency-bias-prompt-design.md) |
| [Adversarial Attacks on LLMs](https://lilianweng.github.io/posts/2023-10-25-adv-attack-llm/) | 2023-10-25 | Jailbreaks succeed by "competing objective" and "mismatched generalization" ([2307.02483](https://arxiv.org/abs/2307.02483)); indirect prompt injection grows riskier with tool access ([2302.12173](https://arxiv.org/abs/2302.12173)); self-reminders reduce attacks but make the model over-conservative; adversarial training trades robustness for quality | [prompt-injection-and-isolation](../concepts/prompt-injection-and-isolation.md) |
| [Thinking about High-Quality Human Data](https://lilianweng.github.io/posts/2024-02-05-human-data-quality/) | 2024-02-05 | Disagreement is often valid signal; "a more detailed guideline does not resolve innate diversity among opinions"; descriptive vs prescriptive annotation; agreement varied from 0.96 (violence) to 0.25 (personal topics); flag likely-mislabeled examples by training dynamics | [eval-dataset-quality](../concepts/eval-dataset-quality.md) |

**Not agent-relevant:** [Scaling Laws, Carefully](https://lilianweng.github.io/posts/2026-06-24-scaling-laws/) (2026-06-24) is about pretraining scaling only; its one transferable warning is that curve fits are "surprisingly sensitive to seemingly trivial procedural choices." The other 43 posts were not read.
