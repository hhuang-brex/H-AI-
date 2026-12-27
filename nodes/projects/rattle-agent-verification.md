---
id: rattle-agent-verification
type: project
kind: snapshot
tags: [formal-verification, skills, agents, verifier, reward-hacking, anthropic, case-study]
summary: "Anthropic's Rattle (verified Rust-like language) as a case study in agent-written proofs: a compiler that verifies on every build, agent skills that teach the prove-and-repair loop, and rules against gaming the checker."
related:
  - [[llm-as-autoformalizer-plus-solver]]
  - [[agent-skills-progressive-disclosure]]
  - [[skill-text-authoring]]
  - [[tool-result-grounding]]
  - [[verbal-self-correction]]
  - [[harness-as-hyperparameter]]
  - [[eval-dataset-quality]]
  - [[recursive-self-improvement]]
  - [[tool-use-design]]
  - [[agent-note-taking]]
  - [[adversarial-eval]]
  - [[reward-hacking-in-agents]]
  - [[software-factory]]
status: snapshot
created: 2026-12-18
---

# Rattle: Agent-Written Proofs as a Case Study

**Source:** [anthropics/rattle](https://github.com/anthropics/rattle) (Apache-2.0; single "Initial release" commit 2026-12-17; read 2026-12-18 and 2026-12-19): the README, [GUIDE.md](https://github.com/anthropics/rattle/blob/main/rattle/docs/GUIDE.md), `AGENTS.md`, the two agent skills and their references, `THREAT_MODEL.md` and its details, the zlib and exprc READMEs, and AnTT's README and soundness record. The README says: "Research preview. Not maintained and not accepting contributions" and "not security audited."

Rattle itself (a Rust-like language whose contracts and proofs are checked down to x86 bytes) is outside this graph's scope. It is here because it is designed for agents to write the proofs: "We believe formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code," and its design is "intended to scale … with increasing model intelligence, where smarter models can assist with mechanizing the proofs." The agent-design lessons are what this node keeps.

## The setup, briefly

A function states what it assumes (`requires`) and guarantees (`ensures`), in AnTT, a proof assistant. The compiler handles memory reasoning and leaves a list of **open goals**; the agent proves them. Every arithmetic operator and index creates a goal (overflow, bounds) instead of a runtime check. "Building a crate also verifies it … the build fails unless every proof checks."

This is [llm-as-autoformalizer-plus-solver](../concepts/llm-as-autoformalizer-plus-solver.md) applied to code: the model proposes, a sound checker decides, and errors feed back.

## The verifier is a good tool result

The checker's output is shaped for an agent to act on, the property [tool-result-grounding](../concepts/tool-result-grounding.md) asks for:

- **Each open goal is printed with the facts available at that point** and "the text to paste."
- **`?` in a proof** makes the build print what is needed there.
- **A wrong field name** (`known.zzz`) makes the error list every valid field. The skill turns this into a technique: provoke an error to discover generated names.

The skill's rule follows: "Never guess a name: copy it."

## How the skills teach the loop

Repo `AGENTS.md` routes to two [Agent Skills](../concepts/agent-skills-progressive-disclosure.md), because "Neither is Rust, Lean or Agda, so read the matching skill before you write any." Patterns worth reusing in any domain skill ([skill-text-authoring](../concepts/skill-text-authoring.md)):

| Pattern | In the Rattle skill |
|---|---|
| **Budget the reading** | "Read `rattle/docs/GUIDE.md` once (5,000 tokens)." "Search the long documents by heading, and don't read them whole." |
| **A numbered loop with a done signal** | Write → run the fast check → read goals → invariants first → close goals one at a time. "You are done when `bazel build` exits with 0. `.dev` gives no verdict." |
| **Set expectations about effort** | "Open goals are normal … expect twenty runs or more." |
| **Name time handling** | "Under a time limit, read the clock with `date` instead of guessing, and use the time that is left." |
| **Paste-ready boilerplate** | A full import block: "Missing imports are the most common error and unused ones are harmless, so paste this whole block." |
| **"Habits that fail" section** | Rust and Lean/Agda habits that produce wrong code here, listed explicitly. |
| **Copy, don't invent** | A table mapping each task to an example folder to start from. |
| **A fast loop and a slow verdict** | `NAME.dev` rechecks only what changed; only a full build is a verdict. |

## Rules against gaming the checker

A verifier is a reward signal, and an agent can pass it the wrong way. The skill closes the obvious exits:

> "Never get a pass by weakening a contract, strengthening a `requires`, or adding `proved = False`, `unproved` or `axioms`, unless you were asked to. If a claim can't be proved, say which goal is open and why."

And a mutation test for the spec itself:

> "A contract can be too weak and still prove. Cover each case of the result and the new state, then break the body on purpose and check that the build refuses it."

The threat model names the residual risk: "**Misleading contracts**: A contract can say less than it appears to, without any warning." Its example: a pattern `Some LIMIT` binds a new variable and matches anything.

**The lesson generalizes:** a sound checker moves the trust boundary to the *specification*. The proof can be perfect and the program still wrong if the spec is weak, so review specs like code and test them by breaking the implementation ([eval-dataset-quality](../concepts/eval-dataset-quality.md) makes the same point for eval checks).

## Agents built it, attacked it, and kept finding bugs

The repo is unusually explicit about AI agents' role, from `THREAT_MODEL_DETAILS.md` ("How it has been tested") and AnTT's [soundness record](https://github.com/anthropics/rattle/blob/main/antt/docs/soundness-record.md). All self-reported.

| Role | What the docs say |
|---|---|
| **Authoring** | AnTT "is designed for large-scale verification projects consisting primarily of agent-authored code," favoring "more predictable algorithms at the cost that the user must sometimes provide additional annotations." For both its new kernel and its elaborator, "AnTT reports that AI agents wrote it in December 2026"; of the kernel, "No person has read it line by line." |
| **Red-teaming the checker** | Agents attacked the trait solver (~420 programs), contract statements (~190 cases), and the prover (~230 programs, then "over a thousand false claims"). |
| **Mutation-testing the kernel** | Its tests "caught 4,710 of 7,081 faults planted in it." |
| **Auditing the tree** | Agents "read nearly all of this tree," finding "about 40 bugs in the front end, about ten in our support for foreign code, and over a dozen more ways for a contract to mislead." |
| **Keeping the ledger** | The soundness record says "Nearly all rows were found by AI agents that attacked or read the code." |

The pattern: when agents write the system, other agents attack it, and the findings become a public ledger. The docs end each list the same way: "Every search has found something, so expect more."

**The weakest link was the cache, not the logic.** AnTT reports that "over half of the false statements that it is known to have accepted came through the cache," via stale steps, files mixed between builds, and races. For a verdict to count, "each of its steps began with an empty cache folder of its own." A deterministic checker is only as sound as its incremental-build machinery.

## Specs that mislead: a catalogue

The threat model lists over twenty ways a contract can silently say less than it reads, for example a constant's name in a pattern binds a fresh variable, so `Some LIMIT` matches any `Some`; `--` starts a comment; editing a constant changes every claim that cites it with no edit to any contract. The remedy for an untrusted author: "state what you need yourself" and prove by `refl` that the program's claim equals yours.

For agent builders this is the general hazard of any checker an agent writes specs for: a test, a schema, or a policy rule can pass while meaning less than intended. Have a second party (human or agent) restate the requirement independently and check equality, rather than trusting the author's text.

## Planning large work: "settle the claim" first

The skill's `references/large.md` is a 12-step order for large proofs. Agent-relevant steps:

1. "**Settle the claim.** Ask what a lazy or hostile program could return and still meet it."
2. "**Run, test and time before proving**" with proofs off, since "edits rename goals, so prove once the design holds still."
3. Write a plain version first as an oracle; the fast version gets the same contract text.
4. "**Keep heuristics out of the proof**": search and scheduling need only bounds and termination; check guesses at run time and fall back.
5. "Split at about a thousand lines," because each declaration has a step limit.
6. "**Finish by planting bugs,** and see each proof fail."

And: "Keep a short file of notes: the contracts that are settled, the goals that are open, and the lemmas that you have" ([agent-note-taking](../concepts/agent-note-taking.md)). The zlib demo applies the held-out rule too: it was tuned on one benchmark set and reports results "on a held-out set of 42 public files that we did not tune on."

## What the demos claim

All self-reported in the README, marked "preliminary" where noted: a verified zlib decompressing "about 1.5x as fast as libdeflate"; a ray tracer proved from physics down to floating point and SIMD; nearly all of Lean's Mathlib (over 230,000 theorems) translated to AnTT; and an existing Lean proof of the Generalized Riemann Hypothesis, "based on Levent Alpöge's proof with Claude," translated and checked ("has not been peer-reviewed yet"). None was independently checked here.

## For a conversing task agent

Most task agents won't use a proof checker, but the pattern transfers to any **deterministic checker** an agent iterates against (schema validators, policy engines, test suites, SQL linters):

1. **Make the checker's output the agent's best tool result:** each failure with its context and a suggested fix.
2. **Keep a fast incremental check and one authoritative verdict,** and tell the agent which is which.
3. **Forbid loosening the check** to pass it; require "say what's still failing and why" instead.
4. **Test the spec,** not just the implementation: break something on purpose and confirm the checker catches it.
5. **Have someone other than the spec's author restate it** and check that the two match.
6. **Settle the claim before building:** ask what a lazy or hostile implementation could do and still pass.
7. **Treat caches as part of the trust base;** a final verdict should come from a clean run.
8. **Write the domain skill like Rattle's:** a reading budget, the loop, the done signal, habits that fail, and examples to copy.
