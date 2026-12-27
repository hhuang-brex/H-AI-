---
id: references-assistant-agents-2026-11
type: reference
tags: [assistant, proactive, personal-agent, memory, email, async, evaluation]
summary: "Papers and engineering blogs, Aug–Nov 2026, on executive/personal assistant agents: proactivity, follow-through, authorization, memory, email safety, async agents; verified 2026-11-29."
related:
  - [[assistant-agent-failure-modes]]
  - [[turn-taking-and-proactivity]]
  - [[background-agent-execution]]
  - [[conversation-memory]]
  - [[references-task-agent-design]]
  - [[assistant-delegation-design]]
  - [[offline-memory-consolidation]]
  - [[references-agents-2026-12-late]]
status: snapshot
created: 2026-11-29
---

# References: Assistant Agents, 2026-11

Sources for [assistant-agent-failure-modes](../concepts/assistant-agent-failure-modes.md).

**Method.** arXiv searches for 2026-08-01 to 2026-11-26 on personal assistant (12 results), proactive + assistant (69), personal agent (122), email + LLM agent (5), and multi-session assistant benchmarks (5). The broad "executive assistant" abstract search returned 508, mostly unrelated. I read 25 abstracts. All fetched 2026-11-29; abstracts only; numbers author-reported.

## Papers

| Theme | Papers |
|---|---|
| Follow-through | OptionWorld [2610.28491](https://arxiv.org/abs/2610.28491); AutoBuddy [2611.12393](https://arxiv.org/abs/2611.12393); EmailBench [2609.31906](https://arxiv.org/abs/2609.31906); Pro-Memory [2611.05731](https://arxiv.org/abs/2611.05731) |
| Proactivity | HALO [2610.39086](https://arxiv.org/abs/2610.39086); TGL trigger controller [2605.30152](https://arxiv.org/abs/2605.30152); video-blind frontier [2611.30895](https://arxiv.org/abs/2611.30895); VagueBench [2611.01878](https://arxiv.org/abs/2611.01878) (EMNLP 2026 oral) |
| Authorization | Grounding Awareness [2610.18684](https://arxiv.org/abs/2610.18684); auto-purchase line [2610.29216](https://arxiv.org/abs/2610.29216); P-ContextBench [2610.40959](https://arxiv.org/abs/2610.40959) |
| Memory | MemPABench [2610.30485](https://arxiv.org/abs/2610.30485); StateAuditor [2608.01619](https://arxiv.org/abs/2608.01619); compressed-memory allergy test [2609.05767](https://arxiv.org/abs/2609.05767) (ACM HumanSys 2026); PraxisMemBench [2610.20022](https://arxiv.org/abs/2610.20022); HoMe memory-harness optimization [2611.34624](https://arxiv.org/abs/2611.34624) |
| Security | Provider-side injection [2610.05266](https://arxiv.org/abs/2610.05266); AgentPhishing [2610.31404](https://arxiv.org/abs/2610.31404); self-evolution vs injection [2610.39122](https://arxiv.org/abs/2610.39122); Safe Personal RSI [2611.23651](https://arxiv.org/abs/2611.23651); email privacy rewriting [2610.18007](https://arxiv.org/abs/2610.18007) |
| Training and scope | Terrarium app worlds, +18.34 points on τ²-bench [2610.14860](https://arxiv.org/abs/2610.14860); Org-Agent multi-user constraints [2609.34392](https://arxiv.org/abs/2609.34392); LifeVal consumer tasks [2611.06687](https://arxiv.org/abs/2611.06687) (no results in abstract) |

PraxisMemBench reports 40.78% session success vs 20.60% for "Claude Code's native memory"; a benchmark from the method's own authors.

## Engineering blogs (fetched 2026-11-29)

| Post | Takeaways |
|---|---|
| [What We've Learned Building Proactive Agents](https://www.langchain.com/blog/what-weve-learned-building-proactive-agents), Sydney Runkle, LangChain, 2026-11-17 | "More than 70% of runs now come from schedules rather than an ad hoc human prompt" (self-report). Outcomes: useful action, useful silence, noise, missed opportunity. Memory signals: seed, feedback, outcomes; problems: salience, expiry, duplication. "Every check-in should be fast to review." |
| [Agents Are Going Async](https://www.langchain.com/blog/agents-are-going-async), Runkle and Bengre, LangChain, 2026-11-05 | An orchestrator stays with the user and starts background subagents with start, check, update, cancel, list tools; unfinished tasks are listed in the system prompt; follow-ups either interrupt or enqueue. Pairs with [mcp-tasks-long-running-tools](../concepts/mcp-tasks-long-running-tools.md). |
| [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory), Lance Martin, Anthropic, 2026-11-06 | Memory as layers: transcripts, notes, wikis, injected context. Telling models to "record only failures" hurt. "Dreaming" (offline review of logs) fixed a wrong note that had blocked progress. A wiki plus search beat search alone on a large corpus (61% vs 53%). Self-reported. |

## Second pass (fetched 2026-11-29)

For [assistant-delegation-design](../concepts/assistant-delegation-design.md).

| Source | Note |
|---|---|
| [From tasks to goals](https://www.langchain.com/blog/from-tasks-to-goals), Harrison Chase, 2026-11-16 | Goals vs tasks; triggers; stop rules; no numbers |
| [Goal Engineering](https://www.langchain.com/blog/goal-engineering), Chase with Actively AI, 2026-11-14 | Scope agents by "motion" so feedback transfers |
| [How to build a knowledge factory](https://www.langchain.com/blog/knowledge-factory), Chase, 2026-11-21 | Task agents flag, a curator agent updates; no numbers |
| [Building Draft](https://www.letta.com/blog/building-draft), Sarah Wooders, Letta, 2026-03-19 | Draft-only email, read-only keys, deliberately not proactive; one user's experience |
| Papers | Empty commitments [2610.01045](https://arxiv.org/abs/2610.01045); SABench [2610.34167](https://arxiv.org/abs/2610.34167) (NeurIPS 2026); BARC-Bench [2610.32024](https://arxiv.org/abs/2610.32024); delegated-scope violations [2611.04086](https://arxiv.org/abs/2611.04086); revocation [2609.21284](https://arxiv.org/abs/2609.21284); ResidualAuth [2609.08062](https://arxiv.org/abs/2609.08062); delegation survey [2611.09730](https://arxiv.org/abs/2611.09730); MANDATE taxonomy [2610.34748](https://arxiv.org/abs/2610.34748); OpenClaw values [2609.22067](https://arxiv.org/abs/2609.22067); CASK [2610.09008](https://arxiv.org/abs/2610.09008); EGMemory [2609.23465](https://arxiv.org/abs/2609.23465); plan-commitment threshold [2611.19663](https://arxiv.org/abs/2611.19663) |

Searches on scheduling and calendar agents returned mostly LLM-serving schedulers, not calendar assistants. OpenAI's engineering blog had no assistant-agent posts in range.

## Offline consolidation (fetched 2026-11-29)

For [offline-memory-consolidation](../concepts/offline-memory-consolidation.md): Sleep-time Compute [2504.13171](https://arxiv.org/abs/2504.13171); Auto-Dreamer [2605.20616](https://arxiv.org/abs/2605.20616); MemDream [2609.34545](https://arxiv.org/abs/2609.34545); SLICE-Mem [2610.33015](https://arxiv.org/abs/2610.33015); Manufactured Confidence [2606.29279](https://arxiv.org/abs/2606.29279); AuthMem-Bench [2608.01679](https://arxiv.org/abs/2608.01679); LAPSE [2609.36457](https://arxiv.org/abs/2609.36457); TrustMem [2606.25161](https://arxiv.org/abs/2606.25161); "Can an LLM dream?" [2611.21648](https://arxiv.org/abs/2611.21648); Retain or Consolidate [2607.17545](https://arxiv.org/abs/2607.17545); MEMOIR [2611.07631](https://arxiv.org/abs/2611.07631); consolidation epistemics [2609.33013](https://arxiv.org/abs/2609.33013). Read but not used: Skill Dreaming [2610.36188](https://arxiv.org/abs/2610.36188) (no numbers in abstract), sleep-like fast weights [2605.26099](https://arxiv.org/abs/2605.26099) (model-internal), dual-layer memory [2608.22215](https://arxiv.org/abs/2608.22215). arXiv searches for "dreaming" and "sleep-time compute" mostly returned world-model RL and sleep-medicine papers.

## Not followed up

Many domain-specific personal-agent papers (health, robots, video) were seen but not read.
