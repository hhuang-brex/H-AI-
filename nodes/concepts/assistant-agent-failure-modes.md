---
id: assistant-agent-failure-modes
type: concept
tags: [assistant, proactive, personal-agent, memory, authorization, email, evaluation]
summary: "Where executive- and personal-assistant agents fail, per 2026 benchmarks: dropped follow-through, over-proactivity, treating proposals as permission, stale preferences, and injection through content."
related:
  - [[turn-taking-and-proactivity]]
  - [[proactive-memory-intervention]]
  - [[confirm-before-act]]
  - [[action-authority]]
  - [[conversation-memory]]
  - [[memory-consolidation-and-forgetting]]
  - [[bitemporal-fact-invalidation-memory]]
  - [[prompt-injection-and-isolation]]
  - [[repair-and-clarification]]
  - [[run-state-model]]
  - [[background-agent-execution]]
  - [[mcp-tasks-long-running-tools]]
  - [[system-one-decision-models]]
  - [[recursive-self-improvement]]
  - [[task-agent-pattern]]
  - [[human-in-the-loop-control]]
  - [[references-assistant-agents-2026-11]]
  - [[assistant-delegation-design]]
  - [[references-agents-2026-12-late]]
status: living
created: 2026-11-29
---

# Assistant-Agent Failure Modes

An executive- or personal-assistant agent differs from a chatbot in three ways. It **carries commitments across days**, it **acts without being asked**, and it **acts on someone else's authority**. 2026 benchmarks are now precise about where each of those breaks. This node collects them. All numbers are author-reported from arXiv abstracts, read 2026-11-29, and most come from simulated users or worlds.

## 1. Follow-through, not knowledge, is the bottleneck

| Finding | Source |
|---|---|
| In 35.5% of failed long-term tasks, **the key facts were in the model's last input before the deadline**. Top failures: not combining facts, not acting on available openings, and inventing restrictions the task didn't have. | OptionWorld [2610.28491](https://arxiv.org/abs/2610.28491) |
| On always-on workplace agents, weak models fail at **finding** tasks in mail and chat, mid-tier models find them but **stop short**, and the strongest fail during **execution** in business systems. | AutoBuddy [2611.12393](https://arxiv.org/abs/2611.12393) |
| The best email agent passed only **33.5%** of 206 scenarios while 99.7% of its tool calls succeeded. | EmailBench [2609.31906](https://arxiv.org/abs/2609.31906) |
| Keeping intentions ("do X when Y happens") separate from deciding *when* to act improves proactive tasks and cuts needless interventions. | Pro-Memory [2611.05731](https://arxiv.org/abs/2611.05731) |

**Implication.** Treat open commitments as explicit state, each with a trigger, a deadline, and supporting evidence ([run-state-model](run-state-model.md)). Don't rely on the model to notice them in context. A successful tool call is not task success.

## 2. Over-proactivity is the main proactive failure

| Finding | Source |
|---|---|
| Human experts rejected responses mostly for **premature timing or excessive intensity: 61.2%** of rejections. The best model reached 72.88% acceptability. | HALO [2610.39086](https://arxiv.org/abs/2610.39086) |
| A small temporal-graph model decides when to trigger in 11 ms and raised F1 by 16.7 points across 14 downstream LLMs, so **the "when" decision doesn't need an LLM**. | [2605.30152](https://arxiv.org/abs/2605.30152) |
| A timer that never watched the video beat every published proactive model on one benchmark, so check that your proactive eval rewards evidence, not timing. | [2611.30895](https://arxiv.org/abs/2611.30895) |
| Fewer than 11% of underspecified queries made models ask a follow-up; RL training raised it to over 88% without over-asking. | VagueBench [2611.01878](https://arxiv.org/abs/2611.01878), EMNLP 2026 |

**Implication.** Gate interruptions with a cheap decision model ([system-one-decision-models](system-one-decision-models.md)). Score both missed chances and noise. LangChain's production advice agrees: "proactive without being annoying," and track "the share of its check-ins you actually act on" ([blog, 2026-11-17](https://www.langchain.com/blog/what-weve-learned-building-proactive-agents)).

## 3. A remembered proposal is not permission

| Finding | Source |
|---|---|
| Agents executed **proposals the user never accepted**. More complete user information and persistent memory made this *worse*. A training-free layer that tracks whether each arrangement was accepted, unacknowledged, revised, or scoped fixed much of it. | Grounding Awareness [2610.18684](https://arxiv.org/abs/2610.18684) |
| Models commit to purchases even when fit is low and their own evidence flag says information is missing. A per-person learner on 30–40 labels predicted each user's auto-buy line at 0.79, beating every prompted model; the boundary did not transfer across domains. | [2610.29216](https://arxiv.org/abs/2610.29216) |
| Even strong models scored under 60% on knowing when to comply, warn, clarify, or refuse given a user's constraints. | P-ContextBench [2610.40959](https://arxiv.org/abs/2610.40959) |

**Implication.** Store *authorization state* separately from preferences: what the user said yes to, and for what scope. Learn autonomy per user and per domain ([action-authority](action-authority.md), [confirm-before-act](confirm-before-act.md)).

## 4. Memory remembers facts but not how to behave

| Finding | Source |
|---|---|
| On interaction preferences (when to confirm, when to ask), Mem0, MemOS, and simple RAG **did not beat no memory**. File memory helped but applied preferences too broadly. | MemPABench [2610.30485](https://arxiv.org/abs/2610.30485) |
| Agents know a preference changed and **still plan around the old value**. Auditing from stored state to draft (old→new transitions checked by code) gave +5.0 points. | StateAuditor [2608.01619](https://arxiv.org/abs/2608.01619) |
| With the future question hidden during compression, an allergy mentioned once survived KV-cache eviction **0–1%** of the time vs 97% with full memory. | [2609.05767](https://arxiv.org/abs/2609.05767) |
| Personal and procedural memory must be maintained together; completion fell from 84.6% to 77.9% when tasks depended on both. | PraxisMemBench [2610.20022](https://arxiv.org/abs/2610.20022) |

**Implication.** Safety-critical facts (allergies, hard constraints) go in an explicit, auditable store, never only in compressed context. Re-check drafts against what changed ([bitemporal-fact-invalidation-memory](bitemporal-fact-invalidation-memory.md)).

## 5. Content the agent reads can steer it

| Finding | Source |
|---|---|
| A provider controlling only its own content redirected proactive agents, raising target authorization by up to 77.4 points, without touching the user's data. | [2610.05266](https://arxiv.org/abs/2610.05266) |
| Four of nine email agents detected under 10% of adapted phishing and complied with over 45% of malicious requests. | AgentPhishing [2610.31404](https://arxiv.org/abs/2610.31404) |
| Learning from user feedback **raised** injection success by 14.0–48.8 points (skill evolution). | [2610.39122](https://arxiv.org/abs/2610.39122) |
| A gated prompt-update procedure for a health assistant rejected 20 of 21 risky updates. | Safe Personal RSI [2611.23651](https://arxiv.org/abs/2611.23651) |
| An outgoing-email rewriter with an explicit release contract cut leakage from 11.41% to 4.03%. | [2610.18007](https://arxiv.org/abs/2610.18007) |

**Implication.** Every email, invite, and web page is untrusted input ([prompt-injection-and-isolation](prompt-injection-and-isolation.md)). Re-run injection tests after any self-improvement step, and check outgoing messages for disclosure before sending.

## A checklist for an assistant agent

The graph's synthesis:

1. **Commitments as state.** Each open item has an owner, trigger, deadline, evidence, and status.
2. **A cheap "should I speak" gate,** measured on both noise and misses.
3. **Authorization separate from memory.** Accepted ≠ proposed ≠ preferred.
4. **Per-user autonomy,** learned from that user's edits and approvals, per domain.
5. **Hard facts in an auditable store,** not compressed context.
6. **All inbound content untrusted; outbound content checked.**
7. **Eval on outcomes,** not tool-call success: completed before deadline, check-ins acted on, drafts sent unedited.

The design side (goals shaped for review, permissions over instructions, promises backed by a runtime, side-effect checks, curated knowledge) is [assistant-delegation-design](assistant-delegation-design.md).

## References

Sources and production blogs (Anthropic, LangChain) are in [references-assistant-agents-2026-11](../references/references-assistant-agents-2026-11.md).
