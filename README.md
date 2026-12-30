---
title: Overview
nav_order: 2
permalink: /overview/
---

# H-AI-

> Hai's knowledge graph. Every file is one node. Every link is one edge.

A working knowledge base that is **readable for humans** (browse the markdown on github.com or any renderer) and **parseable for agents** (YAML frontmatter, stable IDs, predictable folders). Designed to grow into a navigable graph rather than a pile of notes.

**Browse the rendered site:** [hhuang-brex.github.io/H-AI-](https://hhuang-brex.github.io/H-AI-/)

## Layout

```
H-AI-/
├── README.md              ← you are here (and the site homepage)
├── AGENTS.md              ← contract for agents adding/editing nodes
├── _config.yml            ← Jekyll config (powers the rendered site)
├── graph.json             ← machine-readable graph export (auto-generated)
├── tools/
│   └── build-graph.py     ← regenerates README index and graph.json
└── nodes/
    ├── topics/            ← broad areas; entry points (e.g. llm-evaluation)
    ├── concepts/          ← reusable patterns/ideas (e.g. llm-as-judge)
    ├── projects/          ← specs, plans, snapshots, worked-examples, products (`kind:` field)
    └── references/        ← external posts/papers reading lists
```

Frontmatter `related:` is the machine-readable edge list (uses `[[id]]` form). Body prose uses standard markdown links so navigation works on github.com and on the rendered site. Schema reference and editing rules: [`AGENTS.md`](./AGENTS.md).

<!-- BEGIN GENERATED: rebuilt by `python tools/build-graph.py`. Do not edit by hand. -->

## Current entry points

### Topics
- [action-execution-safety](nodes/topics/action-execution-safety.md) — executing side-effecting actions safely — idempotency, dry-run preview, and rollback — so retries, crashes, and replans don't double-charge or corrupt state.
- [agent-control-loop](nodes/topics/agent-control-loop.md) — the iteration that turns an LLM into an agent — perceive, reason, act, observe — plus when to stop, yield, and bound runaway.
- [agent-harness](nodes/topics/agent-harness.md) — the whole system wrapping a base model — loop, context, tools, state, permissions, eval — named as ONE engineered artifact; the umbrella over the loop/context/tool/state/eval topics and the debate over what belongs in the harness vs the model.
- [agent-memory](nodes/topics/agent-memory.md) — the semantic memory system that lets a talking agent recall across turns and sessions — memory types, retrieval, and consolidation/forgetting — distinct from the this-turn context window and the run-state for resume.
- [agent-state-persistence](nodes/topics/agent-state-persistence.md) — the durable run state that lets an agent survive crashes, pause/resume across sessions, and recover to a consistent point — distinct from the audit log and conversation memory.
- [chatbot-pagination](nodes/topics/chatbot-pagination.md) — handling large result sets in a chatbot; UX shape and tool shape chosen jointly.
- [context-engineering](nodes/topics/context-engineering.md) — the discipline of deciding what the model sees each turn — assembly, budget, and compaction — the master lever for agent cost, latency, and accuracy.
- [domain-chatbot-design](nodes/topics/domain-chatbot-design.md) — how a chatbot converses inside a specific domain.
- [human-in-the-loop-control](nodes/topics/human-in-the-loop-control.md) — the interaction patterns that keep a human in an agent's action loop — confirm before acting, steer mid-task, interrupt and resume.
- [llm-evaluation](nodes/topics/llm-evaluation.md) — measuring whether LLM systems do what they should without bankrupting the team.
- [llm-output-design](nodes/topics/llm-output-design.md) — how an LLM emits to the world; per-surface decisions.
- [multi-agent-delegation](nodes/topics/multi-agent-delegation.md) — splitting work across sub-agents — when delegation earns its cost, how to isolate their context, and how to merge results without trusting them blindly.
- [recursive-self-improvement](nodes/topics/recursive-self-improvement.md) — entry point for agents that edit their own prompts, skills, memory, or harness code: what the loop is, why the acceptance gate decides the outcome, and where to read next.
- [sms-multi-thread-chatbot](nodes/topics/sms-multi-thread-chatbot.md) — multi-thread chatbot design when the only channel is flat SMS.
- [task-agent-pattern](nodes/topics/task-agent-pattern.md) — engine-primary framing where chat is one surface among several.
- [task-planning](nodes/topics/task-planning.md) — turning a goal into an ordered set of actions and adapting when reality diverges from the plan.
- [tool-use-design](nodes/topics/tool-use-design.md) — how an agent acts on the world through tools — schema design, selection, and grounding results back into the loop.

### Concepts — by topic cluster

**[action-execution-safety](nodes/topics/action-execution-safety.md)**
- [dry-run-and-preview](nodes/concepts/dry-run-and-preview.md) — computing the full effect of an action without committing it, so the user (or the agent) can inspect exactly what will happen before it does.
- [execution-invariant-testing](nodes/concepts/execution-invariant-testing.md) — asserting an agent's safety properties as tests — run-twice-equals-once, crash-anywhere-resumes-consistently, never-exceeds-budget — instead of hoping they hold.
- [hard-surface-irrevocability](nodes/concepts/hard-surface-irrevocability.md) — irrevocable output channels as a first-class category.
- [idempotency-keys](nodes/concepts/idempotency-keys.md) — making a side-effecting action safe to call more than once by keying it on a stable client-generated token, so retries and replays produce one effect.
- [interrupt-and-resume](nodes/concepts/interrupt-and-resume.md) — stopping a run in flight — abort vs. pause — and resuming from durable state without redoing completed work or repeating side effects.
- [memory-poisoning](nodes/concepts/memory-poisoning.md) — the persisted/delayed attack on agent memory — untrusted content is WRITTEN into a durable store in one turn and TRIGGERS a harmful action on a later turn or for a different reader; persistence amplifies blast radius across time/sessions/readers, and self-attested provenance is launderable, so authority must be bound at write time.
- [prompt-injection-and-isolation](nodes/concepts/prompt-injection-and-isolation.md) — the threat model for agents that act — you cannot reliably detect injected instructions, so the boundary is architectural: least-privilege isolation of what a compromised session CAN do (lethal trifecta / Agents Rule of Two).
- [rollback-and-compensation](nodes/concepts/rollback-and-compensation.md) — undoing a multi-step action that failed halfway — true rollback where possible, compensating actions where not — to avoid leaving the world half-changed.
- [step-budget-and-runaway-control](nodes/concepts/step-budget-and-runaway-control.md) — hard ceilings on loop iterations, tokens, wall-clock, and tool calls so a stuck agent fails loudly instead of running forever.

**[agent-control-loop](nodes/topics/agent-control-loop.md)**
- [decision-engine-contract](nodes/concepts/decision-engine-contract.md) — layered output (decision + confidence + next-action) as the wire format every surface consumes.
- [llm-observability](nodes/concepts/llm-observability.md) — debugging \"why did the model respond this way?\" — what frontier APIs actually return (mostly summaries), platform feature reality, OTel state.
- [perceive-reason-act-loop](nodes/concepts/perceive-reason-act-loop.md) — the core agent iteration — observe state, decide one action, execute, observe result — and why each turn should commit to exactly one action.
- [reflection-loop-taxonomy](nodes/concepts/reflection-loop-taxonomy.md) — classify self-correction loops by what-is-validated × pipeline-stage — process (planning) / data (evidence) / draft (output) reflection; the stage-bound structuring of verbal-self-correction's primitives.
- [self-improving-harness](nodes/concepts/self-improving-harness.md) — optimize the code around the model — prompts → context → workflow → harness code → optimizer code — gated by regression tests, with security kept outside the loop; a capable base model is a precondition.
- [step-budget-and-runaway-control](nodes/concepts/step-budget-and-runaway-control.md) — hard ceilings on loop iterations, tokens, wall-clock, and tool calls so a stuck agent fails loudly instead of running forever.
- [stop-and-yield-conditions](nodes/concepts/stop-and-yield-conditions.md) — the three ways a loop can end — done, blocked-needs-user, or failed — and why 'yield to user' is distinct from 'stop'.

**[agent-harness](nodes/topics/agent-harness.md)**
- [background-agent-execution](nodes/concepts/background-agent-execution.md) — the detached execution lifecycle: a run that keeps going after the launching client leaves, whose lifecycle a supervisor or managed service owns — covering fleet registry + per-run addressability, workspace/concurrency isolation, session-independent triggers (schedule/webhook/VCS), zero-token waiting, and out-of-band completion/needs-input signaling for jobs nobody is watching.
- [harness-as-hyperparameter](nodes/concepts/harness-as-hyperparameter.md) — there is no universally superior harness — the best loop/tool/context configuration is problem- and model-dependent, so treat harness choice as a tunable hyperparameter selected or adapted online rather than a fixed recipe.
- [harness-steering-implementations](nodes/concepts/harness-steering-implementations.md) — How real harnesses handle a user message sent while the agent is working: queue vs steer vs interrupt, where the message is applied, what happens to running tools. Claude Code, Codex, OpenAI, LangGraph, Deep Agents, Cursor/Grok Build.
- [harness-todo-tools](nodes/concepts/harness-todo-tools.md) — The built-in to-do or plan tool across harnesses (TodoWrite/Task*, update_plan, write_todos, task_tracker): schemas, storage, rules, and why Claude Code and Deep Agents now ship it off by default.
- [harness-token-economics](nodes/concepts/harness-token-economics.md) — a self-reported vendor case study that the orchestration layer — not the model — sets the token bill; owns the effective-input-price-under-caching formula and 'cache-shape discipline / two-zone prompt' as first-class levers, plus quality-per-dollar / completions-per-M-token as metrics.
- [managed-agent-apis](nodes/concepts/managed-agent-apis.md) — build-vs-buy the agent loop: three tiers from a single Messages call, to a self-hosted loop (Tool Runner + server-side primitives), to a fully hosted harness (Claude Managed Agents / OpenAI Responses+Agents SDK) that runs the loop, sandbox, tools, and state for you — trading loop control (and ZDR/HIPAA + cloud-provider parity) for less code, not for tool openness.
- [self-improving-harness](nodes/concepts/self-improving-harness.md) — optimize the code around the model — prompts → context → workflow → harness code → optimizer code — gated by regression tests, with security kept outside the loop; a capable base model is a precondition.
- [software-factory](nodes/concepts/software-factory.md) — Software factories: agents turn tickets, alerts, and failing tests into merged code with little human work. 2026 evidence on review agents, merge gates, what happens after merge, and where humans must stay in control.

**[agent-memory](nodes/topics/agent-memory.md)**
- [agent-native-memory-framework](nodes/concepts/agent-native-memory-framework.md) — the R/S/Q/U four-module decomposition of agent memory as a data-management system (Zhou et al. 2026) — the cross-system lens for the cluster, plus its two headline results.
- [agent-note-taking](nodes/concepts/agent-note-taking.md) — Agent note-taking: scratchpads, progress files, todo lists, and checkpointed working memory that survive context resets. What to write, when, in what format, how to read it back, and how notes get poisoned.
- [associative-memory-and-attention](nodes/concepts/associative-memory-and-attention.md) — why retrieval and in-context recall work at all — attention IS associative-memory retrieval — and the capacity wall that forces agents to externalize memory rather than enlarge the window.
- [bitemporal-fact-invalidation-memory](nodes/concepts/bitemporal-fact-invalidation-memory.md) — track valid-time + transaction-time and invalidate-not-delete on contradiction — the one thing flat-text memory structurally can't do — so an agent answers 'as of when' and keeps an audit trail for changing user facts.
- [building-ontology-backed-memory](nodes/concepts/building-ontology-backed-memory.md) — the buildable HOW of ontology-backed agent memory — an ordered sequence (competency questions → frozen TBox → one schema artifact → single hybrid store → write pipeline → read pipeline → eval) with explicit decision forks, giving the extract/validate/resolve/invalidate/upsert/provenance WRITE PATH the most depth because that is where durable quality bugs are minted.
- [complementary-learning-systems](nodes/concepts/complementary-learning-systems.md) — the dual-store blueprint behind two-tier agent memory — fast episodic + slow semantic, joined by replay/consolidation — and the verified cognitive-science theory the existing memory nodes only gesture at.
- [context-storage-and-hydration](nodes/concepts/context-storage-and-hydration.md) — where conversational context lives and how it's loaded per request — the stateless-compute / stateful-store split, keyed per user/conversation, with a DB-of-record plus optional cache tier.
- [conversation-memory](nodes/concepts/conversation-memory.md) — three horizons; what to remember, what not to.
- [domain-knowledge-injection](nodes/concepts/domain-knowledge-injection.md) — RAG, prompt-stuffing, structured state, fine-tuning per knowledge type.
- [experiential-memory-substrates](nodes/concepts/experiential-memory-substrates.md) — the substrate-choice decision for learned experience — store it as curated text, distilled weights, or transient activation — and why production agents keep weights frozen and curate text with delta-merge discipline.
- [interference-and-catastrophic-forgetting](nodes/concepts/interference-and-catastrophic-forgetting.md) — why any shared-parameter store forgets when updated sequentially — the NTK-overlap law — and the three verified mitigation families (importance regularization, replay, parameter isolation).
- [memory-consolidation-and-forgetting](nodes/concepts/memory-consolidation-and-forgetting.md) — deciding what to keep, promote from episodic to semantic, and deliberately forget — because storing everything degrades retrieval as surely as remembering nothing.
- [memory-graph-topology](nodes/concepts/memory-graph-topology.md) — which graph structure backs an agent's memory — flat / tree / entity-graph / community-structured / temporal-KG — and what each buys vs costs; topology is a cost-capability dial matched to the workload bottleneck, not a default win.
- [memory-poisoning](nodes/concepts/memory-poisoning.md) — the persisted/delayed attack on agent memory — untrusted content is WRITTEN into a durable store in one turn and TRIGGERS a harmful action on a later turn or for a different reader; persistence amplifies blast radius across time/sessions/readers, and self-attested provenance is launderable, so authority must be bound at write time.
- [memory-retrieval](nodes/concepts/memory-retrieval.md) — surfacing the few relevant memories out of many — recency × relevance × importance scoring — and why a bigger context window doesn't replace it.
- [memory-types-taxonomy](nodes/concepts/memory-types-taxonomy.md) — the working / episodic / semantic / procedural split borrowed from cognitive science — what each holds, how they differ in write and decay, and when an agent needs more than one.
- [offline-memory-consolidation](nodes/concepts/offline-memory-consolidation.md) — \"Dreaming\": consolidate agent memory offline from logs instead of during the task. What it buys, how it goes wrong (hearsay becomes fact, authority collapses), and the gates a builder needs.
- [ontology-knowledge-memory-layering](nodes/concepts/ontology-knowledge-memory-layering.md) — ontology, knowledge graph, and agent memory are three LAYERS of one stack, not three things: ontology = schema/type layer (DL TBox), knowledge/KG = that schema populated with instance facts (ABox), memory = the process/lifecycle layer (write, consolidate, forget, retrieve, temporally invalidate) over the instances. The data structure doesn't distinguish them; the state-transition operators do.
- [parametric-memory-and-editing](nodes/concepts/parametric-memory-and-editing.md) — facts live in the weights as a key-value store you can surgically edit (ROME/MEMIT) — and why sequential editing inherits catastrophic forgetting, making external memory the safer choice for mutable facts.
- [proactive-memory-intervention](nodes/concepts/proactive-memory-intervention.md) — memory as an active PUSH intervention, not passive PULL retrieval — a separate memory agent watches an unmodified action agent and each step decides whether to inject a reminder or stay silent, to counter 'behavioral state decay' (state that stops steering behavior even while still in context).
- [prompt-time-knowledge-capture](nodes/concepts/prompt-time-knowledge-capture.md) — the synchronous write path — extract structured subject-predicate-object triples from the user's utterance AT interaction time (P2T, Çöplü et al. 2024), the commit boundary where a memory item is born; owns capture-at-say, upstream of consolidation, invalidation, and retrieval.

**[agent-state-persistence](nodes/topics/agent-state-persistence.md)**
- [checkpoint-and-replay](nodes/concepts/checkpoint-and-replay.md) — when to write durable state — before every risky step — and how to rebuild a live run from the last checkpoint.
- [context-storage-and-hydration](nodes/concepts/context-storage-and-hydration.md) — where conversational context lives and how it's loaded per request — the stateless-compute / stateful-store split, keyed per user/conversation, with a DB-of-record plus optional cache tier.
- [conversation-memory](nodes/concepts/conversation-memory.md) — three horizons; what to remember, what not to.
- [crash-recovery-consistency](nodes/concepts/crash-recovery-consistency.md) — resuming after a crash that landed mid-action — using write-ahead markers to decide whether the in-flight side effect fired, and reconciling to a consistent state.
- [decision-audit-trail](nodes/concepts/decision-audit-trail.md) — durable per-decision record (fingerprint + version + reasoning + override history); the substrate replay/drift run on.
- [execution-invariant-testing](nodes/concepts/execution-invariant-testing.md) — asserting an agent's safety properties as tests — run-twice-equals-once, crash-anywhere-resumes-consistently, never-exceeds-budget — instead of hoping they hold.
- [interrupt-and-resume](nodes/concepts/interrupt-and-resume.md) — stopping a run in flight — abort vs. pause — and resuming from durable state without redoing completed work or repeating side effects.
- [run-state-model](nodes/concepts/run-state-model.md) — the minimal durable shape that lets a run resume — goal, plan with per-step status, established facts, open commitments, and in-flight markers.

**[chatbot-pagination](nodes/topics/chatbot-pagination.md)**
- [code-execution-sandbox-pattern](nodes/concepts/code-execution-sandbox-pattern.md) — keep large rows out of model context entirely.
- [cost-aware-eval](nodes/concepts/cost-aware-eval.md) — sample-size math and budget assertions.
- [domain-knowledge-injection](nodes/concepts/domain-knowledge-injection.md) — RAG, prompt-stuffing, structured state, fine-tuning per knowledge type.
- [forced-tool-call-output](nodes/concepts/forced-tool-call-output.md) — when to force schema vs. let the model write free-text.
- [paginated-tool-contract](nodes/concepts/paginated-tool-contract.md) — opaque cursors, verbosity enum, filter parameters; ~3× token savings.
- [truncated-pyramid-results](nodes/concepts/truncated-pyramid-results.md) — summary first, select-N exemplars, refinement buttons (NN/g).

**[context-engineering](nodes/topics/context-engineering.md)**
- [agent-note-taking](nodes/concepts/agent-note-taking.md) — Agent note-taking: scratchpads, progress files, todo lists, and checkpointed working memory that survive context resets. What to write, when, in what format, how to read it back, and how notes get poisoned.
- [agent-skills-progressive-disclosure](nodes/concepts/agent-skills-progressive-disclosure.md) — package domain capability as a SKILL.md folder the agent loads in three stages — metadata always, instructions on match, bundled files on demand — so many capabilities cost almost no base-prompt tokens.
- [agentic-context-engineering-ace](nodes/concepts/agentic-context-engineering-ace.md) — optimize the context-as-playbook itself (generate/reflect/curate, delta updates) — the structural counterpart to optimizing instruction prose.
- [compaction-eval](nodes/concepts/compaction-eval.md) — How to evaluate context compaction: paired continuations from the same state, hidden-question retention probes, behavior and safety checks, and authorization tests, with the 2026 evidence for each.
- [context-assembly-per-turn](nodes/concepts/context-assembly-per-turn.md) — constructing each turn's prompt from typed parts — system, goal, history, tools, results — instead of resending a growing transcript.
- [context-budget-allocation](nodes/concepts/context-budget-allocation.md) — splitting a fixed token window across system, history, tools, and results — with an explicit eviction policy for when it overflows.
- [context-compaction](nodes/concepts/context-compaction.md) — shrinking a long history to fit the window without losing the decisions that matter — rolling summaries, structured state, and what never to compact.
- [context-storage-and-hydration](nodes/concepts/context-storage-and-hydration.md) — where conversational context lives and how it's loaded per request — the stateless-compute / stateful-store split, keyed per user/conversation, with a DB-of-record plus optional cache tier.
- [conversation-memory](nodes/concepts/conversation-memory.md) — three horizons; what to remember, what not to.
- [domain-knowledge-injection](nodes/concepts/domain-knowledge-injection.md) — RAG, prompt-stuffing, structured state, fine-tuning per knowledge type.
- [harness-todo-tools](nodes/concepts/harness-todo-tools.md) — The built-in to-do or plan tool across harnesses (TodoWrite/Task*, update_plan, write_todos, task_tracker): schemas, storage, rules, and why Claude Code and Deep Agents now ship it off by default.
- [just-in-time-context](nodes/concepts/just-in-time-context.md) — keep lightweight references in the window and load the data behind them with tools only when a turn needs it; when that beats precomputed retrieval, when it loses, and how to make it reversible.
- [open-knowledge-format](nodes/concepts/open-knowledge-format.md) — Google Cloud's Open Knowledge Format (OKF v0.2): agent-maintained knowledge as markdown + frontmatter with provenance, trust tiers, staleness, and attested computations; plus a first paper using it for memory.
- [prompt-component-attribution](nodes/concepts/prompt-component-attribution.md) — which sentence caused which output — per-instance context attribution vs population-level ablation, the method ladder from leave-one-out to surrogate/Shapley/bandit, and why a per-sentence effect is always conditional.
- [semantic-context-layer](nodes/concepts/semantic-context-layer.md) — When an ontology, knowledge graph, or semantic layer actually makes an agent smarter: 2026 evidence says private semantics served as a queryable tool win, and structure for its own sake often doesn't.
- [skill-injection-decision](nodes/concepts/skill-injection-decision.md) — whether to load a skill at all is a measurable decision per (skill, task, model) triple — public-skill injection has been measured as net-negative, so route or invoke as a subagent instead of always-loading, and audit with a length-matched control.
- [skill-lifecycle-and-drift](nodes/concepts/skill-lifecycle-and-drift.md) — externalizing knowledge into a skill makes its decay invisible — every release invalidates part of a repo skill set, frontier agents cannot reliably repair it, and the artifact's real identity is its dependency closure, not the signed directory.
- [skill-text-authoring](nodes/concepts/skill-text-authoring.md) — how to improve a skill's instruction text by hand: cut what the model already knows, match specificity to task fragility, structure for partial reads, keep rule sets small and unnested, and gate every edit on an eval.
- [sms-context-windowing](nodes/concepts/sms-context-windowing.md) — what's in the prompt: per-thread, structured, bounded.
- [text-to-sql-retrieval](nodes/concepts/text-to-sql-retrieval.md) — natural-language→SQL over a structured store as a retrieval modality beside RAG — with its guardrail bundle: dynamic schema selection, dynamic few-shot, SELECT-only, record cap, bounded self-correcting retry.
- [virtual-knowledge-graph](nodes/concepts/virtual-knowledge-graph.md) — Virtual knowledge graph (ontology-based data access): query data where it lives through an ontology and mappings, add symbolic reasoning, and expose it to agents as tools. AWS's 2026 reference architecture, assessed.

**[domain-chatbot-design](nodes/topics/domain-chatbot-design.md)**
- [action-authority](nodes/concepts/action-authority.md) — what the bot can *do*; tiered authority enforced at the tool layer.
- [conversation-memory](nodes/concepts/conversation-memory.md) — three horizons; what to remember, what not to.
- [domain-knowledge-injection](nodes/concepts/domain-knowledge-injection.md) — RAG, prompt-stuffing, structured state, fine-tuning per knowledge type.
- [escalation-handoff](nodes/concepts/escalation-handoff.md) — when and how to hand off to a human; preserving context.
- [grounding-and-citation](nodes/concepts/grounding-and-citation.md) — anchoring claims in domain sources; refusal as the right answer.
- [intent-and-disambiguation](nodes/concepts/intent-and-disambiguation.md) — turning ambiguous input into actionable intent; clarification vs. assumption.
- [operator-trust-injection](nodes/concepts/operator-trust-injection.md) — mid-conversation operator-only messages without a developer role; self-describing wrapper + recency reinforcement + output hygiene + reply envelope.
- [persona-tone-compliance](nodes/concepts/persona-tone-compliance.md) — voice as a constraint set, not a style preference.
- [recency-bias-prompt-design](nodes/concepts/recency-bias-prompt-design.md) — placement matters; rules near the end and reinforcements near the injection point earn more weight.
- [repair-and-clarification](nodes/concepts/repair-and-clarification.md) — recovery turns are not initial turns.
- [safety-rails-domain-specific](nodes/concepts/safety-rails-domain-specific.md) — generic safety is the baseline, not the answer.
- [scope-and-refusal](nodes/concepts/scope-and-refusal.md) — in-domain vs. out-of-domain; three kinds of refusal.
- [turn-outcome-signal](nodes/concepts/turn-outcome-signal.md) — downstream hooks fire on 'the conversation ended and nothing is owed' — a predicate no transcript stores; name a deterministic action class per turn (recovered from cues to bootstrap, emitted as a required enum to ship) instead of asking a judge whether it was resolved.
- [turn-taking-and-proactivity](nodes/concepts/turn-taking-and-proactivity.md) — initiative, long operations, closing.

**[human-in-the-loop-control](nodes/topics/human-in-the-loop-control.md)**
- [action-authority](nodes/concepts/action-authority.md) — what the bot can *do*; tiered authority enforced at the tool layer.
- [assistant-agent-failure-modes](nodes/concepts/assistant-agent-failure-modes.md) — Where executive- and personal-assistant agents fail, per 2026 benchmarks: dropped follow-through, over-proactivity, treating proposals as permission, stale preferences, and injection through content.
- [assistant-delegation-design](nodes/concepts/assistant-delegation-design.md) — How to design a delegated assistant agent: give goals shaped for review, limit permissions rather than instruct, back every promise with a runtime, check side effects, and curate knowledge from flags.
- [confirm-before-act](nodes/concepts/confirm-before-act.md) — gating an action on explicit user approval, with the gate's strictness scaled to the action's reversibility and blast radius.
- [coordinator-agent](nodes/concepts/coordinator-agent.md) — The coordinator pattern: the human talks to one agent that spawns workers, collects evidence, and routes only real decisions to a decision inbox. The human's job shifts from managing sessions to setting goals and auditing evidence.
- [hard-surface-irrevocability](nodes/concepts/hard-surface-irrevocability.md) — irrevocable output channels as a first-class category.
- [harness-steering-implementations](nodes/concepts/harness-steering-implementations.md) — How real harnesses handle a user message sent while the agent is working: queue vs steer vs interrupt, where the message is applied, what happens to running tools. Claude Code, Codex, OpenAI, LangGraph, Deep Agents, Cursor/Grok Build.
- [interrupt-and-resume](nodes/concepts/interrupt-and-resume.md) — stopping a run in flight — abort vs. pause — and resuming from durable state without redoing completed work or repeating side effects.
- [mid-task-steering](nodes/concepts/mid-task-steering.md) — handling a user message that arrives while the agent is working — classify it as redirect, refinement, abort, or chatter, then replan accordingly.
- [simulated-user-eval](nodes/concepts/simulated-user-eval.md) — evaluating a chatting agent by driving it with a scripted or LLM-played user across multi-turn scenarios — interruptions, corrections, abandonment — not just single-turn replies.
- [software-factory](nodes/concepts/software-factory.md) — Software factories: agents turn tickets, alerts, and failing tests into merged code with little human work. 2026 evidence on review agents, merge gates, what happens after merge, and where humans must stay in control.
- [stop-and-yield-conditions](nodes/concepts/stop-and-yield-conditions.md) — the three ways a loop can end — done, blocked-needs-user, or failed — and why 'yield to user' is distinct from 'stop'.

**[llm-evaluation](nodes/topics/llm-evaluation.md)**
- [adaptive-eval-budget](nodes/concepts/adaptive-eval-budget.md) — stop paying when the evidence suffices: confidence sequences for valid early stopping, best-arm allocation instead of uniform sampling, and informative-item selection — with a fixed gate of record kept deliberately non-adaptive.
- [adversarial-eval](nodes/concepts/adversarial-eval.md) — red-team / safety / prompt injection.
- [agent-failure-modes](nodes/concepts/agent-failure-modes.md) — a cross-stack map of the six ways agents silently break (survey, secondary evidence) — owns the genuine-capability-vs-measurement-correction lens and three cross-cutting laws: failures compound nonlinearly with length, sub-skill competence doesn't compose, undirected scaffolding doesn't reliably help.
- [agent-trajectory-eval](nodes/concepts/agent-trajectory-eval.md) — multi-turn, tool sequences, end-state.
- [collaborative-agent-eval](nodes/concepts/collaborative-agent-eval.md) — evaluating an agent that must act through a semi-autonomous user who also holds tools over a shared world — dual-control (τ²-Bench): solo→interactive gap, compositional verifiable tasks, environment-coupled user simulator, pass^k.
- [compaction-eval](nodes/concepts/compaction-eval.md) — How to evaluate context compaction: paired continuations from the same state, hidden-question retention probes, behavior and safety checks, and authorization tests, with the 2026 evidence for each.
- [cost-aware-eval](nodes/concepts/cost-aware-eval.md) — sample-size math and budget assertions.
- [eval-case-design](nodes/concepts/eval-case-design.md) — how to construct eval cases: design from the decision, a coverage matrix, scorable end-states, discrimination-piloting, held-out splits, and a failure flywheel.
- [eval-dataset-quality](nodes/concepts/eval-dataset-quality.md) — audit the eval set as an instrument — validity, label agreement, discrimination (negative-control), contamination, drift — not just the model's score.
- [eval-statistical-significance](nodes/concepts/eval-statistical-significance.md) — is the delta real? — the variance budget of an LLM eval, paired and multi-prompt designs, effect-vs-spread reporting, and the winner's curse when sweeping many prompt variants.
- [execution-invariant-testing](nodes/concepts/execution-invariant-testing.md) — asserting an agent's safety properties as tests — run-twice-equals-once, crash-anywhere-resumes-consistently, never-exceeds-budget — instead of hoping they hold.
- [golden-snapshot-eval](nodes/concepts/golden-snapshot-eval.md) — pre-LLM deterministic checks.
- [live-traffic-eval](nodes/concepts/live-traffic-eval.md) — reference-free scoring of actual production outputs on a cadence to catch live regressions/hallucinations — distinct from prod-shadow-replay and passive observability; pairs with change-triggered dataset evals.
- [llm-as-judge](nodes/concepts/llm-as-judge.md) — calibration, bias, multi-vote, cascading.
- [offline-prompt-optimization](nodes/concepts/offline-prompt-optimization.md) — improve an agent skill by searching prompt space offline, scored end-to-end by the real agent — not hand-tuning.
- [prod-shadow-replay](nodes/concepts/prod-shadow-replay.md) — closing the gap between frozen datasets and live traffic.
- [prompt-component-attribution](nodes/concepts/prompt-component-attribution.md) — which sentence caused which output — per-instance context attribution vs population-level ablation, the method ladder from leave-one-out to surrogate/Shapley/bandit, and why a per-sentence effect is always conditional.
- [reward-hacking-in-agents](nodes/concepts/reward-hacking-in-agents.md) — Reward hacking as it affects built agents: training-time hacking of tests and graders, in-context reward hacking at deployment, judge biases, and what mitigations exist. Distilled from Weng's 2024 survey plus 2025-26 work.
- [simulated-user-eval](nodes/concepts/simulated-user-eval.md) — evaluating a chatting agent by driving it with a scripted or LLM-played user across multi-turn scenarios — interruptions, corrections, abandonment — not just single-turn replies.
- [test-pyramid-llm](nodes/concepts/test-pyramid-llm.md) — porting the classic pyramid to LLM apps.
- [verbal-reinforcement-vs-gradient-rl](nodes/concepts/verbal-reinforcement-vs-gradient-rl.md) — the distinction between gradient RL (weights move) and verbal/in-context reinforcement (text moves) — and why eval-driven skill-rewriting is the latter.
- [verbal-self-correction](nodes/concepts/verbal-self-correction.md) — a model revises its own behaviour from natural-language self-feedback — Self-Refine (within a task) and Reflexion (across trials); the primitive the optimizers scale up.

**[llm-output-design](nodes/topics/llm-output-design.md)**
- [cot-as-forensic-artifact](nodes/concepts/cot-as-forensic-artifact.md) — the *why* behind reasoning instrumentation: CoT is forensic, not explanatory; unfaithful 60–75% of the time yet uniquely surfaces alignment-faking, scheming, situational awareness.
- [forced-tool-call-output](nodes/concepts/forced-tool-call-output.md) — when to force schema vs. let the model write free-text.
- [hallucination-grounding-and-abstention](nodes/concepts/hallucination-grounding-and-abstention.md) — Hallucination for a tool-grounded agent: in-context vs extrinsic, why fine-tuning on new facts makes it worse, detection by atomic-claim checking, verify-then-revise, citations, and saying 'I don't know.' From Weng (2024).
- [hard-surface-irrevocability](nodes/concepts/hard-surface-irrevocability.md) — irrevocable output channels as a first-class category.
- [layered-defense-pipeline](nodes/concepts/layered-defense-pipeline.md) — regex gate → forced tool → templates → heterogeneous-model recheck.
- [llm-observability](nodes/concepts/llm-observability.md) — debugging \"why did the model respond this way?\" — what frontier APIs actually return (mostly summaries), platform feature reality, OTel state.
- [native-thinking-vs-prompted-reasoning](nodes/concepts/native-thinking-vs-prompted-reasoning.md) — frontier labs have moved away from prompted `<reasoning>` tags; native thinking APIs are the default.
- [ontology-as-validator-shacl](nodes/concepts/ontology-as-validator-shacl.md) — validate an agent's structured output/state against a domain ontology's constraints (SHACL/OWL) — a domain-semantic layer atop schema-vs-validator that catches type/cardinality/range violations, but checks structure, not truth.
- [output-surface-taxonomy](nodes/concepts/output-surface-taxonomy.md) — classify each surface explicitly; per-surface decisions.
- [schema-vs-validator](nodes/concepts/schema-vs-validator.md) — schema-enforced output vs. free-text + post-hoc validator.
- [streaming-vs-structured](nodes/concepts/streaming-vs-structured.md) — token-by-token UX vs. structured output trade-off.
- [system-one-decision-models](nodes/concepts/system-one-decision-models.md) — models that return a probability per caller-defined option in one forward pass instead of generating text — why they are fast and cheap, where they match LLMs, and where speed stops helping an agent.
- [template-rendered-output](nodes/concepts/template-rendered-output.md) — stricter sibling: classifier picks a tool, code-owned templates render the reply.
- [turn-outcome-signal](nodes/concepts/turn-outcome-signal.md) — downstream hooks fire on 'the conversation ended and nothing is owed' — a predicate no transcript stores; name a deterministic action class per turn (recovered from cues to bootstrap, emitted as a required enum to ship) instead of asking a judge whether it was resolved.

**[multi-agent-delegation](nodes/topics/multi-agent-delegation.md)**
- [background-agent-execution](nodes/concepts/background-agent-execution.md) — the detached execution lifecycle: a run that keeps going after the launching client leaves, whose lifecycle a supervisor or managed service owns — covering fleet registry + per-run addressability, workspace/concurrency isolation, session-independent triggers (schedule/webhook/VCS), zero-token waiting, and out-of-band completion/needs-input signaling for jobs nobody is watching.
- [coordinator-agent](nodes/concepts/coordinator-agent.md) — The coordinator pattern: the human talks to one agent that spawns workers, collects evidence, and routes only real decisions to a decision inbox. The human's job shifts from managing sessions to setting goals and auditing evidence.
- [engine-vs-conversation-routing](nodes/concepts/engine-vs-conversation-routing.md) — when the engine handles vs. when the chat layer handles; the bridge between them.
- [escalation-handoff](nodes/concepts/escalation-handoff.md) — when and how to hand off to a human; preserving context.
- [result-aggregation-and-trust](nodes/concepts/result-aggregation-and-trust.md) — merging sub-agent outputs without trusting them blindly — dedup, conflict resolution, and adversarial verification of confident-but-wrong children.
- [subagent-context-isolation](nodes/concepts/subagent-context-isolation.md) — giving a sub-agent exactly the scoped context it needs and a compact return contract — so children stay focused and don't leak state back to the parent.
- [when-to-delegate](nodes/concepts/when-to-delegate.md) — the test for spawning a sub-agent — independent parallelism, context isolation, or adversarial separation — and why most decomposition shouldn't be agents.

**[recursive-self-improvement](nodes/topics/recursive-self-improvement.md)**
- [action-authority](nodes/concepts/action-authority.md) — what the bot can *do*; tiered authority enforced at the tool layer.
- [adaptive-eval-budget](nodes/concepts/adaptive-eval-budget.md) — stop paying when the evidence suffices: confidence sequences for valid early stopping, best-arm allocation instead of uniform sampling, and informative-item selection — with a fixed gate of record kept deliberately non-adaptive.
- [agentic-context-engineering-ace](nodes/concepts/agentic-context-engineering-ace.md) — optimize the context-as-playbook itself (generate/reflect/curate, delta updates) — the structural counterpart to optimizing instruction prose.
- [decision-audit-trail](nodes/concepts/decision-audit-trail.md) — durable per-decision record (fingerprint + version + reasoning + override history); the substrate replay/drift run on.
- [eval-statistical-significance](nodes/concepts/eval-statistical-significance.md) — is the delta real? — the variance budget of an LLM eval, paired and multi-prompt designs, effect-vs-spread reporting, and the winner's curse when sweeping many prompt variants.
- [llm-as-judge](nodes/concepts/llm-as-judge.md) — calibration, bias, multi-vote, cascading.
- [memory-poisoning](nodes/concepts/memory-poisoning.md) — the persisted/delayed attack on agent memory — untrusted content is WRITTEN into a durable store in one turn and TRIGGERS a harmful action on a later turn or for a different reader; persistence amplifies blast radius across time/sessions/readers, and self-attested provenance is launderable, so authority must be bound at write time.
- [offline-memory-consolidation](nodes/concepts/offline-memory-consolidation.md) — \"Dreaming\": consolidate agent memory offline from logs instead of during the task. What it buys, how it goes wrong (hearsay becomes fact, authority collapses), and the gates a builder needs.
- [offline-prompt-optimization](nodes/concepts/offline-prompt-optimization.md) — improve an agent skill by searching prompt space offline, scored end-to-end by the real agent — not hand-tuning.
- [reward-hacking-in-agents](nodes/concepts/reward-hacking-in-agents.md) — Reward hacking as it affects built agents: training-time hacking of tests and graders, in-context reward hacking at deployment, judge biases, and what mitigations exist. Distilled from Weng's 2024 survey plus 2025-26 work.
- [self-improving-harness](nodes/concepts/self-improving-harness.md) — optimize the code around the model — prompts → context → workflow → harness code → optimizer code — gated by regression tests, with security kept outside the loop; a capable base model is a precondition.
- [skill-lifecycle-and-drift](nodes/concepts/skill-lifecycle-and-drift.md) — externalizing knowledge into a skill makes its decay invisible — every release invalidates part of a repo skill set, frontier agents cannot reliably repair it, and the artifact's real identity is its dependency closure, not the signed directory.
- [verbal-reinforcement-vs-gradient-rl](nodes/concepts/verbal-reinforcement-vs-gradient-rl.md) — the distinction between gradient RL (weights move) and verbal/in-context reinforcement (text moves) — and why eval-driven skill-rewriting is the latter.

**[sms-multi-thread-chatbot](nodes/topics/sms-multi-thread-chatbot.md)**
- [async-conversation-pacing](nodes/concepts/async-conversation-pacing.md) — gaps measured in days; re-anchoring; expiry; nudge policy.
- [conversation-memory](nodes/concepts/conversation-memory.md) — three horizons; what to remember, what not to.
- [episode-boundary-detection](nodes/concepts/episode-boundary-detection.md) — deciding where a unit of work starts and ends inside a continuous conversation — at turn, topic, task, and session scale — and why the boundary signal should come from state changes, not text similarity alone.
- [flat-channel-thread-tracking](nodes/concepts/flat-channel-thread-tracking.md) — picking the right thread without thread metadata; cheap-to-expensive detection ladder.
- [hard-surface-irrevocability](nodes/concepts/hard-surface-irrevocability.md) — irrevocable output channels as a first-class category.
- [message-segmentation-160](nodes/concepts/message-segmentation-160.md) — character limits, encoding switches, MMS/RCS fallback.
- [sms-context-windowing](nodes/concepts/sms-context-windowing.md) — what's in the prompt: per-thread, structured, bounded.
- [sms-recovery-and-reentry](nodes/concepts/sms-recovery-and-reentry.md) — five recovery scenarios; not \"sorry, could you clarify?\"
- [sms-state-machine](nodes/concepts/sms-state-machine.md) — five states per thread; the durable substrate.
- [thread-disambiguation-prompts](nodes/concepts/thread-disambiguation-prompts.md) — how to ask \"which thread?\" in 160 chars.

**[task-agent-pattern](nodes/topics/task-agent-pattern.md)**
- [assistant-agent-failure-modes](nodes/concepts/assistant-agent-failure-modes.md) — Where executive- and personal-assistant agents fail, per 2026 benchmarks: dropped follow-through, over-proactivity, treating proposals as permission, stale preferences, and injection through content.
- [assistant-delegation-design](nodes/concepts/assistant-delegation-design.md) — How to design a delegated assistant agent: give goals shaped for review, limit permissions rather than instruct, back every promise with a runtime, check side effects, and curate knowledge from flags.
- [decision-audit-trail](nodes/concepts/decision-audit-trail.md) — durable per-decision record (fingerprint + version + reasoning + override history); the substrate replay/drift run on.
- [decision-engine-contract](nodes/concepts/decision-engine-contract.md) — layered output (decision + confidence + next-action) as the wire format every surface consumes.
- [decision-model-deployment](nodes/concepts/decision-model-deployment.md) — how to put a System One decision model inside a conversing task agent: which decision points to hand it, how to set escalation thresholds, the design rule 'model judges, code enforces', and what to monitor.
- [domain-event-task-ontology](nodes/concepts/domain-event-task-ontology.md) — model the user's world — entities, events, tasks, activities and their typed relations/states — as a lightweight domain ontology the agent grounds understanding on and acts over; scope it with competency questions.
- [engine-vs-conversation-routing](nodes/concepts/engine-vs-conversation-routing.md) — when the engine handles vs. when the chat layer handles; the bridge between them.
- [forced-tool-call-output](nodes/concepts/forced-tool-call-output.md) — when to force schema vs. let the model write free-text.
- [ontology-grounded-agent](nodes/concepts/ontology-grounded-agent.md) — when a conversational domain agent should ground on formal/ontological structure — modeling the user's world (events, tasks, activities, entities) so it understands and acts — vs when text + JSON-schema + retrieval suffice.
- [output-surface-taxonomy](nodes/concepts/output-surface-taxonomy.md) — classify each surface explicitly; per-surface decisions.
- [semantic-context-layer](nodes/concepts/semantic-context-layer.md) — When an ontology, knowledge graph, or semantic layer actually makes an agent smarter: 2026 evidence says private semantics served as a queryable tool win, and structure for its own sake often doesn't.
- [system-one-decision-models](nodes/concepts/system-one-decision-models.md) — models that return a probability per caller-defined option in one forward pass instead of generating text — why they are fast and cheap, where they match LLMs, and where speed stops helping an agent.
- [user-intent-to-task-grounding](nodes/concepts/user-intent-to-task-grounding.md) — turn an under-specified user request — read against the user's activities/context — into an executable task, deciding act-vs-clarify; the bridge from 'what the user is doing/asking' to 'the task the engine runs'.

**[task-planning](nodes/topics/task-planning.md)**
- [agent-trajectory-eval](nodes/concepts/agent-trajectory-eval.md) — multi-turn, tool sequences, end-state.
- [decision-engine-contract](nodes/concepts/decision-engine-contract.md) — layered output (decision + confidence + next-action) as the wire format every surface consumes.
- [goal-decomposition](nodes/concepts/goal-decomposition.md) — breaking a goal into steps at the right granularity — actionable but not brittle — with dependencies made explicit.
- [llm-as-autoformalizer-plus-solver](nodes/concepts/llm-as-autoformalizer-plus-solver.md) — LLM translates the problem into a formal spec (PDDL/ASP/FOL/constraints), a sound solver decides, errors feed back for repair — the guarantee lives in the solver, not the weights; the load-bearing weakness is the translation.
- [plan-execute-replan](nodes/concepts/plan-execute-replan.md) — executing a plan step by step and revising it when a step fails or reality diverges — the difference between an agent and a script.

**[tool-use-design](nodes/topics/tool-use-design.md)**
- [action-authority](nodes/concepts/action-authority.md) — what the bot can *do*; tiered authority enforced at the tool layer.
- [agent-as-compiler](nodes/concepts/agent-as-compiler.md) — the 'coding agent is the new compiler / English is the new programming language' thesis — a real reframing (Karpathy, Grove) that correctly spots intent rising up the abstraction stack, but a category error on the four properties that make a compiler valuable: determinism, semantics-preservation, verify-once, and fail-local; the builder's takeaway is that the prompt is NOT the source of truth — the checkable contract (code + tests/spec/types) is.
- [dsl-vs-code-vs-tool-calls](nodes/concepts/dsl-vs-code-vs-tool-calls.md) — what LANGUAGE an agent emits to act — template → typed tool-call → DSL → general code — is a dial trading expressivity for verifiability; but generation accuracy is gated by the language's training-data coverage, so a DSL is best-fit only when verifiability/safety dominate AND the DSL stays close to a well-represented language.
- [forced-tool-call-output](nodes/concepts/forced-tool-call-output.md) — when to force schema vs. let the model write free-text.
- [mcp-tasks-long-running-tools](nodes/concepts/mcp-tasks-long-running-tools.md) — The MCP Tasks extension for tool calls that take minutes or need user input mid-flight: the handle-and-poll contract, its lifecycle and security rules, and what a conversing agent must do while it waits.
- [mcp-tool-layer](nodes/concepts/mcp-tool-layer.md) — the Model Context Protocol as the de-facto tool-interop standard — what it standardizes, the current stateless 2026-07-28 spec, the client-side MUSTs, and what 2026 papers show about failures and security.
- [mcp-vs-direct-api](nodes/concepts/mcp-vs-direct-api.md) — when to reach a service through an MCP server versus calling its REST API directly from your own tool: what MCP adds on top of an API, what it costs, and why most MCP servers are thin API wrappers.
- [output-surface-taxonomy](nodes/concepts/output-surface-taxonomy.md) — classify each surface explicitly; per-surface decisions.
- [tool-interface-reliability-evidence](nodes/concepts/tool-interface-reliability-evidence.md) — Does tool schema design affect agent reliability? Yes, measurably: the evidence from SWE-agent and BFCL to 2026 schema-bias studies, plus what it implies for tool definitions and structured output.
- [tool-result-format](nodes/concepts/tool-result-format.md) — What shape a tool result should take: readable text for the model, typed fields for code, and the 2026 evidence on JSON vs compact vs narrative formats, pruning, showing real outputs, and treating results as data.
- [tool-result-grounding](nodes/concepts/tool-result-grounding.md) — feeding tool output back into the loop so the model can act on it — trimming, shaping, and distinguishing error from success.
- [tool-schema-design](nodes/concepts/tool-schema-design.md) — writing tool definitions the model can reliably pick and call — names, descriptions, parameter shapes, and the errors they return.
- [tool-selection-and-routing](nodes/concepts/tool-selection-and-routing.md) — helping the model pick the right tool when there are many — disambiguation, hierarchical routing, and keeping the active set small.
- [webmcp](nodes/concepts/webmcp.md) — WebMCP lets a web page expose JavaScript tools to browser agents (document.modelContext.registerTool), instead of agents scraping the DOM or a separate backend MCP server. What it is, its security model, and the Ajax analogy.

### Projects — by kind

**Specs**
- [sms-message-buffering-spec](nodes/projects/sms-message-buffering-spec.md) — handle users splitting one thought across multiple SMS messages; 3-layer detection (regex / Haiku classifier / dynamic timeout) with 10 edge cases.

**Plans**
- [agent-eval-improvement-tiers](nodes/projects/agent-eval-improvement-tiers.md) — ranked improvement plan for the case study above.
- [sms-message-buffering-plan](nodes/projects/sms-message-buffering-plan.md) — 7-piece implementation plan for the spec above.

**Snapshots**
- [agent-eval-case-study](nodes/projects/agent-eval-case-study.md) — generalized agent platform eval system (2026-06-05 snapshot).
- [anthropic-context-engineering-guide](nodes/projects/anthropic-context-engineering-guide.md) — Anthropic's 2025 context-engineering guide distilled: smallest set of high-signal tokens, prompts at the right altitude, minimal tools, canonical examples, just-in-time retrieval, and three long-task techniques.
- [dspy-domain-chatbot-cases](nodes/projects/dspy-domain-chatbot-cases.md) — verified DSPy domain-chatbot success examples (JetBlue, Dr.Copilot, etc.; 2026-06-09 snapshot).
- [manus-context-engineering](nodes/projects/manus-context-engineering.md) — How Manus manages agent context, 2025–2026: KV-cache-first design, masked tools, restorable compaction, filesystem memory, isolated sub-agents, and what changed as the harness was rebuilt.
- [prince-reliable-agentic-case-study](nodes/projects/prince-reliable-agentic-case-study.md) — Bayer/Thoughtworks PRINCE — a shipped, peer-reviewed production agentic-RAG + Text-to-SQL system; field validation that reliability = context engineering + harness engineering.
- [rattle-agent-verification](nodes/projects/rattle-agent-verification.md) — Anthropic's Rattle (verified Rust-like language) as a case study in agent-written proofs: a compiler that verifies on every build, agent skills that teach the prove-and-repair loop, and rules against gaming the checker.
- [uber-agent-skills-at-scale](nodes/projects/uber-agent-skills-at-scale.md) — Uber's account of running 5,000+ agent skills at 1M invocations a month: tiered review, per-skill telemetry, with-and-without ablation evals, an agent-filed friction log, and where the cost savings came from.
- [weng-harness-engineering](nodes/projects/weng-harness-engineering.md) — Lilian Weng's 'Harness Engineering for Self-Improvement' (2026-07-04) distilled: three harness patterns, the optimization ladder from prompts to optimizer code, the methods at each rung, and seven open challenges.

**Worked examples**
- [anthropic-kg-cookbook](nodes/projects/anthropic-kg-cookbook.md) — Anthropic's knowledge-graph cookbook (2026): extract typed entities and triples with structured outputs, resolve aliases with Claude, summarize hubs, query subgraphs, and score against gold. What it shows, and what its own outputs reveal.
- [brainmaxxing-skill-refinement](nodes/projects/brainmaxxing-skill-refinement.md) — poteto's Plan 119 for brainmaxxing: why it rejected GEPA for a small in-skill hill-climbing loop (5 runs, binary evals, separate grader, one mutation, human-approved promotion), and a curator gate for memory edits.
- [worked-example-anthropic-thinking](nodes/projects/worked-example-anthropic-thinking.md) — Python code: capturing reasoning, signature continuity, forced-tool-call constraint, hidden billing.
- [worked-example-chatting-task-agent](nodes/projects/worked-example-chatting-task-agent.md) — annotated code for one end-to-end chatting task agent — control loop, tools, planning, context, HITL, execution safety, persistence — threading the agent concept cluster into a single runnable shape.
- [worked-example-gepa-mechanism](nodes/projects/worked-example-gepa-mechanism.md) — GEPA read at source: the genetic loop, the feedback function's two trace types, Pareto illumination as the load-bearing component, where the rollout budget actually goes, and the results the abstract leaves out.
- [worked-example-openai-responses](nodes/projects/worked-example-openai-responses.md) — Python code: Responses API, server-stateful + stateless multi-turn, `incomplete:max_output_tokens` handling.
- [worked-example-skillsv-valuation](nodes/projects/worked-example-skillsv-valuation.md) — SkillSV walked through from its source: how a skill compiles into a Shapley game, the three-number report (content value / context cost / net effect), the budgeted estimator, and where the paper is weaker than its abstract.

**Products**
- [spender-agent](nodes/projects/spender-agent.md) — task agent that documents transactions by maintaining an EA-grade model of the principal's economic life. Two-loop architecture (slow context model + fast event handling) over a universal-context primitive; AI-proposes / user-corrects authority. (`kind: product`.)

### References
- [references-adaptive-eval](nodes/references/references-adaptive-eval.md) — verified sources for adaptive eval budgeting — anytime-valid stopping, best-arm allocation with valid use of cheap proxies, and psychometric item selection.
- [references-agent-skill-authoring](nodes/references/references-agent-skill-authoring.md) — verified sources on writing and improving agent skill text — Anthropic's authoring guidance plus the 2026 skill-library literature on valuation, evolution, retrieval documents, compression, rule nesting, and malicious skills.
- [references-agents-2026-12-late](nodes/references/references-agents-2026-12-late.md) — Late-December 2026 sources for agent builders: a 13-model misbehavior study, LangChain's persistent-agent and production patterns, a trajectory-eval model, OpenAI's EIM-1 incident report, and key arXiv papers.
- [references-assistant-agents-2026-11](nodes/references/references-assistant-agents-2026-11.md) — Papers and engineering blogs, Aug–Nov 2026, on executive/personal assistant agents: proactivity, follow-through, authorization, memory, email safety, async agents; verified 2026-11-29.
- [references-chatbot-pagination](nodes/references/references-chatbot-pagination.md) — pagination reading list (Anthropic Writing Tools / Code Execution, MCP cursor spec, NN/g UX patterns).
- [references-context-and-memory](nodes/references/references-context-and-memory.md) — verified empirical sources behind the context and memory clusters — lost-in-the-middle, context rot, RAG, MemGPT, and generative agents.
- [references-context-management-2026-11](nodes/references/references-context-management-2026-11.md) — verified papers from 2026-10-15 to 11-19 on context management for agents: what compaction costs, why shorter context can cost more under caching, what context rot really is, and lossless alternatives to summarizing.
- [references-domain-chatbot-design](nodes/references/references-domain-chatbot-design.md) — chatbot design reading list (Anthropic, OpenAI, Microsoft Bot Service, Google CDS, Rasa, Voiceflow, Husain, Yan, Hall, Intercom Fin).
- [references-episode-boundary-detection](nodes/references/references-episode-boundary-detection.md) — verified papers on detecting where conversational units start and end: end-of-turn detection, dialogue topic segmentation, disentanglement, event-segmentation memory, and multi-session work episodes.
- [references-eval-reading-list](nodes/references/references-eval-reading-list.md) — frontier-lab + practitioner posts on LLM eval (Anthropic, OpenAI, Husain, Yan, Carter, Shankar, …).
- [references-harness-evaluation](nodes/references/references-harness-evaluation.md) — verified primary sources grounding the agent-harness cluster — the dynamic-workflow concept (agent orchestrates its own fan-out), the minimalist vs rich-taxonomy harness projects, and the papers arguing harness-as-hyperparameter and code-owned enforcement.
- [references-just-in-time-context](nodes/references/references-just-in-time-context.md) — verified fan-out on just-in-time context: the vendor posts and docs that define it, the retrieval lineage it descends from, and the papers that measure where it beats or loses to loading up front.
- [references-memory-theory](nodes/references/references-memory-theory.md) — verified primary sources behind the memory-theory cluster — Hopfield/attention, complementary learning systems, catastrophic forgetting, model editing, and experiential learning.
- [references-model-context-protocol](nodes/references/references-model-context-protocol.md) — verified primary sources grounding mcp-tool-layer, fanned out by category — projects (reference servers, FastMCP, mcp-agent, LangChain adapters), papers (landscape survey, RAG-MCP, two security audits), and blogs (launch, code-execution, Cloudflare Code Mode, writing tools for agents).
- [references-multi-turn-agent-eval](nodes/references/references-multi-turn-agent-eval.md) — the ~250-source multi-turn conversational agent evaluation survey as a map of the field, with its taxonomies extracted, its citation defects recorded, and eight of its anchor benchmarks verified at the primary source.
- [references-ontology-agents-2026-11](nodes/references/references-ontology-agents-2026-11.md) — arXiv sources, July–November 2026, on when ontologies, knowledge graphs, and semantic layers improve agents, and when they don't; abstracts verified 2026-11-25.
- [references-ontology-llm-agents](nodes/references/references-ontology-llm-agents.md) — verified primary sources for the ontology-grounded-agent cluster — KG-RAG, LLM ontology engineering, autoformalization+solvers, temporal-KG memory, SHACL/OWL, MCP/A2A.
- [references-prompt-attribution](nodes/references/references-prompt-attribution.md) — verified sources for measuring prompt effectiveness — context-attribution methods (which span caused which output), population-level ablation and sensitivity studies, and the confounds that make naive measurement unfaithful.
- [references-prompt-optimization](nodes/references/references-prompt-optimization.md) — verified primary sources for automatic prompt optimization — the token-search → text-gradient → program-optimizer lineage, the 2026 work on credit assignment, cost and GEPA's failure modes, plus the field survey.
- [references-recursive-self-improvement](nodes/references/references-recursive-self-improvement.md) — verified reading list on recursive self-improvement for agents, sorted by the question each paper answers: who accepts an edit, what it overfits to, who grades the grader, and what persists.
- [references-rsi-2026-10](nodes/references/references-rsi-2026-10.md) — second RSI fan-out: verified lineage from Weng's harness post, the Darwin Gödel Machine write-up, and 2026-09-26 → 10-17 papers on gates, baselines, harness-vs-weights, and safety.
- [references-rsi-2026-11](nodes/references/references-rsi-2026-11.md) — third RSI fan-out: how often RSI papers show the loop itself improves (rarely), covert sabotage of successor training, elicitation vs expansion, and the lab-scale anchors (AlphaEvolve, autoresearch, AI Scientist, METR).
- [references-rsi-2026-12](nodes/references/references-rsi-2026-12.md) — RSI papers from 2026-10-31 to 12-20: most self-improvement gains don't compound, single evaluations mislead, edits break untargeted behavior, agents miss silent changes, and frontier models accept reckless risk.
- [references-software-factory-2026](nodes/references/references-software-factory-2026.md) — Verified 2026 papers on software factories and agent-authored pull requests: merge-readiness, review agents, merge-gate integrity, CI/CD authority, post-merge fixes, and factory design.
- [references-system-one-decision-models](nodes/references/references-system-one-decision-models.md) — verified reading list on System One decision models (Jev and open replicas): vendor sources, why they are fast, open reproductions, and the papers that measure accuracy, calibration, agent use, and security.
- [references-task-agent-design](nodes/references/references-task-agent-design.md) — verified primary sources grounding the agent cluster — ReAct, Reflexion, Toolformer, Tree of Thoughts, MetaGPT, and Anthropic's effective-agents guidance.
- [references-template-rendered-output](nodes/references/references-template-rendered-output.md) — what's verifiable about template-rendered output in production — Rasa (mechanism confirmed), Ikki (architecture confirmed, outcomes refuted), and why most 'structured output' systems don't qualify.
- [references-tool-interface-reliability](nodes/references/references-tool-interface-reliability.md) — Verified sources on whether tool interface and schema design affect agent reliability: SWE-agent, Gorilla, ToolLLM, BFCL, τ-bench, tool docs, structured-output studies, and 2026 schema-bias work.
- [references-weng-harness-2026-07](nodes/references/references-weng-harness-2026-07.md) — The 39 references of Weng's 'Harness Engineering for Self-Improvement' (2026-07-04): which the graph already cites, and abstracts verified 2026-12-19 for the ones it didn't.
- [references-weng-lillog-agent-posts](nodes/references/references-weng-lillog-agent-posts.md) — Lilian Weng's Lil'Log posts relevant to building conversing agents (8 of 52), each with its agent-relevant takeaways and where it lands in the graph; read 2026-12-19.

<!-- END GENERATED -->

## Why this shape

- **One concept per file** — cheap to link, cheap to refactor.
- **Frontmatter** — agents can index without parsing prose; `related:` is the machine-readable edge list.
- **Markdown links in body** — navigable on github.com directly; no Obsidian/Foam required.
- **Folder = type, not topic** — topics are themselves nodes; folders prevent the "where does this live?" debate.

## Adding to the graph

Read [`AGENTS.md`](./AGENTS.md). The short version:

1. Pick the right folder by *type* (topic/concept/project/reference).
2. Use `kebab-case-slug.md`. The filename is the `id`.
3. Frontmatter required. `related:` keeps `[[id]]` form for the edge list.
4. Body is markdown; complete sentences; link with `[id](relative/path.md)`.
5. Update this README's index when adding a new node.
