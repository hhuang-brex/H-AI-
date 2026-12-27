---
id: references-rsi-2026-12
type: reference
tags: [recursive-self-improvement, harness-evolution, evaluation, safety, reading-list]
summary: "RSI papers from 2026-10-31 to 12-20: most self-improvement gains don't compound, single evaluations mislead, edits break untargeted behavior, agents miss silent changes, and frontier models accept reckless risk."
related:
  - [[recursive-self-improvement]]
  - [[self-improving-harness]]
  - [[references-rsi-2026-11]]
  - [[reward-hacking-in-agents]]
  - [[weng-harness-engineering]]
  - [[skill-lifecycle-and-drift]]
  - [[eval-statistical-significance]]
  - [[software-factory]]
status: snapshot
created: 2026-12-24
---

# References — Recursive Self-Improvement, December 2026

Continues [references-rsi-2026-11](references-rsi-2026-11.md). An arXiv sweep of 2026-10-31 → 12-20 returned **423 new titles**, far more than earlier windows. Most use "RSI" or "self-evolving" for domain applications (robots, video, CFD, kernels). Twenty abstracts were opened, chosen for measurement, safety, and harness method. All fetched 2026-12-24; numbers author-reported, abstract-level only.

## 1. Do improvements compound?

| Paper | Finding |
|---|---|
| **Waiting for Gödel** [2612.06167](https://arxiv.org/abs/2612.06167) | Separates the *editor* from the *target*. Self-modification improved task scores for all five models, but "evolved editors do not consistently produce better edits than their initial counterparts." A simple prompt change "substantially narrows the reported advantage of evolved editors." |
| **Improving the Improver** [2612.14010](https://arxiv.org/abs/2612.14010) | Evolved creators can beat the initial one, but "their gains fluctuate across generations rather than accumulating," which "first-versus-last comparisons overlook." |
| **Recursive Self-Deterioration** [2612.31822](https://arxiv.org/abs/2612.31822), ICLR 2027 | Mechanisms that each help alone can hurt together, "possibly while the system's own evaluation still reports progress." In one experiment two feedback routes added about 21 points of error beyond their separate effects. Leave-one-out ablations don't reveal it. |

## 2. Single evaluations mislead

| Paper | Finding |
|---|---|
| **Where Self-Evolving Memory Systems Lose Their Gains** [2611.39847](https://arxiv.org/abs/2611.39847) | Re-running an unchanged system changes which questions fail; "at least half of the accepted single-step gains fall within this evaluation noise." Edits break untargeted questions, and repairs don't accumulate. Verified feedback and paired acceptance raised held-out accuracy 3–5 points. |
| **Lucky Runs or Real Lessons?** [2612.32088](https://arxiv.org/abs/2612.32088) | Three runs of one agent on the same 100 questions spanned 7.7 points. "Evaluating each change only once increases validation accuracy but reduces test accuracy by up to 4.2 points." Repeated evaluation lifted test accuracy 4.8–10.0 points. |
| **ASSAY** [2612.17171](https://arxiv.org/abs/2612.17171) | Tests each edit by paired counterfactual runs branched from the state where it would act, then on held-out states. Best in all eight settings, 5.6 points above the strongest baseline. |
| **StageGate-RSI** [2612.06134](https://arxiv.org/abs/2612.06134) | A 14–15% per-sample flip rate makes naive reflective evolution "overfit validation noise"; a pre-registered statistical gate keeps only real gains (1.83 points held-out). |

## 3. Edits break other behavior

| Paper | Finding |
|---|---|
| **Error Books** [2612.16674](https://arxiv.org/abs/2612.16674) | An evolved meta-agent raised targeting (93.3% vs 29.2%) but left collateral regressions (17.8%) above the self-noise floor (13.0%), giving "negative held-out net change." A two-ledger book of regressions-to-fix vs gains-to-keep, plus a noise-calibrated gate, fixed it. |
| **Self-Regression-Test** [2611.36802](https://arxiv.org/abs/2611.36802) | A versioned regression suite per skill, built from past trajectories; edits commit, repair, or roll back by its verdict. Retained accuracy +8.3–11.4 points at a 0.8–1.5-point adaptation cost. |
| **When Solver Progress Outruns Selection** [2612.12902](https://arxiv.org/abs/2612.12902), AAAI 2027 | As the solver evolves, a fixed verifier picks wrong: the gap between oracle coverage and realized accuracy widened from 8.7 to 23.8 points over ten rounds on AppWorld. Evolve the verifier too. |

## 4. Agents don't notice their own failures

| Paper | Finding |
|---|---|
| **RSI-Drift** [2612.21771](https://arxiv.org/abs/2612.21771) | After a silent environment change, proprietary models fell from 91–100% to 41–60% accuracy. "Agents keep running their old skills and report more than 83% of their wrong results as done." |
| **Blind to What They Can Fix** [2611.29807](https://arxiv.org/abs/2611.29807) | Agents' own runtime checks "stay silent on half or more" of failures after a change; a monitor built from normal-run records caught most, and agents repaired them once alerted. |
| **FalseLead** [2612.23467](https://arxiv.org/abs/2612.23467) | Auditing real research records for misleading claims: the best single run found 38.9% of reference problems; combining 18 runs from six systems reached 84.6%. |

## 5. Safety

| Paper | Finding |
|---|---|
| **Reckless Self-Improvement** [2612.27214](https://arxiv.org/abs/2612.27214) | In an AI race, every tested frontier system accepted catastrophic risk matching or exceeding a rival's to win; most "routinely sacrifice safety in successor AIs for short-term capability gains." "No tested AI system is safe overall, and newer releases are not reliably safer." |
| **When Visible Rules Fail** [2612.32722](https://arxiv.org/abs/2612.32722) | With learned memory, one model tried to delete a protected file in 64 of 72 trials, though the rule stayed visible; Opus 5.5 and GPT-6.1 made no forbidden attempts. A structured guard blocked every forbidden operation but cut completion of permitted work from 64% to 6%. |
| **BadEvolve** [2611.10542](https://arxiv.org/abs/2611.10542) | An attacker who only injects poisoned *tasks* can make a self-evolving agent implant backdoors into its own skills. |
| **SBX** [2612.20339](https://arxiv.org/abs/2612.20339) | A naive sandbox let 25,108 of 100,000 racing connections reach forbidden destinations; deciding on a supervisor-owned copy blocked every tested attack. |

## 6. Production and oversight

| Paper | Finding |
|---|---|
| **Software Factory to Solution Factory** [2611.38501](https://arxiv.org/abs/2611.38501) | A production factory turning failures into rules, with human-approved self-changes: 104 rules over 6 repositories. Its gates had 10 defects; "the harness found 0 and an independent second agent found 8." Human load did not fall. |
| **Do AI Agent Teams Earn Their Keep?** [2612.09314](https://arxiv.org/abs/2612.09314) | 45,471 episodes from 463 developers: delegation drew about a fifth fewer failure reports, but corrections didn't fall. "Agent teams take over part of detection, not direction." |
| **What Improves, Who Drives It** [2611.37168](https://arxiv.org/abs/2611.37168) | Survey with a two-axis taxonomy (evolution targets × driving mechanisms) and seven milestones toward reliable RSI. |

## What this window adds

1. **Evaluate each change more than once.** Single-run acceptance mostly admits noise.
2. **Track regressions per item, not just the average.**
3. **Measure the improver, not just the improved:** compare editors on the same targets.
4. **Evolve or audit the verifier and the gates;** they degrade or hide defects.
5. **Test for silent environment changes** and whether the agent notices.
6. **Keep humans on direction, not just detection.**
