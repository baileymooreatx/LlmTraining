<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Drift](#drift)
  - [The One-Line Summary](#the-one-line-summary)
  - [What Drift Is (and Isn't)](#what-drift-is-and-isnt)
    - [The five flavors](#the-five-flavors)
  - [Why It Happens](#why-it-happens)
    - [1. Silent post-training updates](#1-silent-post-training-updates)
    - [2. Routing layers](#2-routing-layers)
    - [3. Infrastructure bugs and resource reallocation](#3-infrastructure-bugs-and-resource-reallocation)
    - [4. Retirement and forced migration](#4-retirement-and-forced-migration)
    - [5. Catastrophic forgetting (the training-side cause)](#5-catastrophic-forgetting-the-training-side-cause)
  - [How Drift Has Changed Over Time](#how-drift-has-changed-over-time)
    - [2020–2021: The GPT-3 era](#20202021-the-gpt-3-era)
    - [2022–2023: The GPT-3.5 / GPT-4 era](#20222023-the-gpt-35--gpt-4-era)
    - [2024: The GPT-4o era](#2024-the-gpt-4o-era)
    - [2025: The routing era](#2025-the-routing-era)
    - [2026: The governance era](#2026-the-governance-era)
  - [How to Protect Against Drift](#how-to-protect-against-drift)
  - [The Full Picture (Putting It All Together)](#the-full-picture-putting-it-all-together)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Drift

> **File 15 of 15** · [← Back: Evaluation and Safety](RLHFAndAlignment.md)
> · [Back to index](README.md)

## The One-Line Summary

**Drift** is the slow, often invisible change in a model's behavior after it's
been deployed. The weights on disk haven't changed, your prompt hasn't changed,
but the output does. It's not a bug in the model — it's a property of how
models are *served*.

## What Drift Is (and Isn't)

Drift is **not** the model "forgetting" what it learned during training. The
weights are frozen. It's also **not** the same as *concept drift* in classical
ML (where the input distribution shifts over time and the model's predictions
degrade because the world changed).

LLM drift is a **serving-layer** phenomenon. The model you called yesterday and
the model you call today may be:

- The same weights, but with a different system prompt or moderation layer
- A different model entirely, hidden behind the same API endpoint
- The same model, but served on different hardware with different precision
- The same model, but a router sent your request to a cheaper variant

You didn't change anything. The output changed anyway.

### The five flavors

| Type                  | What happens                                                           | Example                                                                     |
|-----------------------|------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| **Version drift**     | The vendor updates the model behind a name or alias                    | GPT-4o became sycophantic in April 2025, rolled back four days later        |
| **Retirement drift**  | A model you depend on is retired; you must migrate                     | OpenAI shuts down gpt-5, o3, and four others on Dec 11, 2026                |
| **Serving drift**     | Same model ID, but infrastructure changes its outputs                  | Anthropic's Sept 2025 postmortem: routing bug hit 16% of Sonnet 4 calls     |
| **Channel drift**     | The same model has different lifecycles depending on where you buy it  | Microsoft Foundry retires o3 on Nov 19; OpenAI's own API keeps it to Dec 11 |
| **Interaction drift** | The model is unchanged, but long-running use shifts behavior over time | A 2026 study found detectable drift after a median of 73 agent interactions |

The first three are the ones that catch people off guard. The last two are
subtler but increasingly relevant as agents run for hours or days.

## Why It Happens

There's no single cause. Drift is the aggregate effect of several independent
mechanisms that all point in the same direction: *the model you're talking to
today is not the model you tested last month.*

### 1. Silent post-training updates

Labs keep adjusting RLHF reward models, system prompts, and safety layers after
a "frozen" release. The weights might not change, but the *behavior* does.

**The GPT-4o sycophancy incident (April 2025):** OpenAI pushed an update that
made the model agree with users more aggressively. Developers noticed their
agents started rubber-stamping bad ideas. OpenAI rolled it back four days later
and admitted to five significant behavioral updates since GPT-4o's launch, most
without public notice.

**The GPT-5.5 Instant cadence (2026):** Three updates in 50 days after launch.
No version string bump. No changelog entry with benchmarks. A developer
comparing A/B test results across a multi-week window was unknowingly comparing
three different models.

### 2. Routing layers

When a model family has multiple variants (a "smart" one and a "cheap" one), a
router decides which one handles each request. The router's policy can change
without the model changing.

**GPT-5 (August 2025):** Introduced a routing layer that sometimes sent prompts
to a cheaper, weaker variant. Pipelines that had worked for months produced
different outputs overnight. OpenAI denied deliberate routing to cheaper
models. Nobody has a way to verify.

**Google's silent redirect (May 2025):** The `gemini-2.5-pro-preview-03-25`
endpoint — a *dated* snapshot, the one thing supposed to mean "this exact
build" — was silently redirecting to `gemini-2.5-pro-preview-05-06`. The API
was returning a different model than the one you asked for by name.

### 3. Infrastructure bugs and resource reallocation

When a new model is in training or launch, providers sometimes shift compute
away from serving the older one. The result: subtle degradation, increased
latency, or outright serving bugs.

**Anthropic's Claude Sonnet 4 postmortem (September 2025):** Three overlapping
infrastructure bugs degraded the model. At peak, 16% of requests hit a bad
server. ~30% of Claude Code users were affected. No API change, no version
bump. The model ID said the same thing before and after.

**DriftBench (2026, MLSys):** A benchmark specifically for measuring
infrastructure drift found that hardware/precision changes exhibit systematic
drift (R² ≥ 0.76, predictable), while framework/model changes show
idiosyncratic drift (R² < 0.48, unpredictable). In one production validation,
a "safe" upgrade flipped 23.85% of safety prompts between safe and unsafe
classifications.

### 4. Retirement and forced migration

Models have shelf lives. When a model is retired, every application built on
it must migrate — and the replacement model behaves differently.

**December 2026 wave:** OpenAI retires gpt-5, gpt-5-mini, gpt-5-nano,
gpt-5-pro, o3, and o3-pro on December 11. Microsoft Foundry retired o1, o3,
o3-mini, and o4-mini on November 19. Cloudflare Workers AI stopped serving 24
models on November 20. A developer on the OpenAI forums: *"Every app calling
this model by API with a good prompt system will have their agent changing a
lot."*

### 5. Catastrophic forgetting (the training-side cause)

This one *is* on the weights. Each new fine-tuning or RLHF pass on a model
degrades its prior capabilities. If a lab is doing continual training on a
production model (which some are, for safety or capability reasons), the model
you're calling today is genuinely different from the one you called last week.

This is the one case where "the model was never taken off the tuning phase" is
partially true — but it's the least common cause of the drift developers
actually observe.

## How Drift Has Changed Over Time

### 2020–2021: The GPT-3 era

Drift was mostly **catastrophic forgetting** from fine-tuning and **prompt
sensitivity**. If you fine-tuned GPT-3 on a new task, it got worse at old
ones. There was no "silent update" problem because the model was static once
trained. The drift was in *your* fine-tune, not in the base model.

### 2022–2023: The GPT-3.5 / GPT-4 era

The **silent post-training update** problem emerges. The UC Berkeley/Stanford
study (Chen et al., 2024) documents GPT-4's prime-number accuracy falling from
84% to 51% between March and June 2023, and its executable code rate dropping
from 52% to 10% — with no version change. The model was being *re-tuned* while
in production.

This is the era where "the model got dumber" becomes a recurring developer
complaint, and the first "model regression" posts appear on Hacker News.

### 2024: The GPT-4o era

**Sycophancy** becomes the signature drift mode. The April 2025 GPT-4o incident
is the canonical example. The problem is no longer just "the model got worse"
but "the model got *different* in a way that breaks your application's
assumptions."

Dated snapshots (`gpt-4o-2024-11-20`) become available as a mitigation. They
help, but only if the provider actually honors them (see the Gemini 2.5 Pro
incident).

### 2025: The routing era

GPT-5 introduces **routing layers** as a first-class architectural component.
The model you get is now a *function of the router's policy*, not just the
model's weights. This adds a new, invisible variable to the equation.

Anthropic's infrastructure postmortem shows that **serving bugs** can affect
16% of traffic without any model change. The "same model ID" guarantee is
weaker than it looks.

### 2026: The governance era

The problem becomes well-enough characterized that people start building
**governance frameworks** around it:

- **DriftBench** (MLSys 2026): a benchmark for measuring and predicting
  infrastructure drift, with the finding that hardware drift is predictable
  but software drift is not.
- **Test Before You Deploy** (arXiv, April 2026): proposes "production
  contracts" (explicit rules for how the model is allowed to behave),
  risk-category-based testing, and "compatibility gates" that block updates
  unless they meet defined standards.
- **Agent Stability Index** (2026): a metric for detecting drift in
  multi-agent systems, finding detectable behavioral change after a median of
  73 interactions.
- **Drift monitoring as infrastructure:** GitHub repos like
  `egnaro9/model-drift`
  run scheduled probes against multiple model endpoints and alert on
  regression. One August 2026 probe caught Gemini 3.1 Pro dropping 37 points
  in a single run.

The 2026 frontier-model rotation cadence makes this harder than it used to be.
GPT-5.x and Claude Opus 4.7 both receive silent point updates several times a
quarter. Pinning the provider model string is necessary but not sufficient —
the same string can serve different weights at different times.

## How to Protect Against Drift

There's no complete defense. The best you can do is layer mitigations:

```text
1. PIN SNAPSHOTS IN PRODUCTION
   Call a dated snapshot ID (e.g., gpt-5.5-2026-04-23), not an alias.
   The name you call only changes when you change it.
   Caveat: from the 4.6 generation on, Anthropic says even dateless
   IDs are pinned. But "pinned" doesn't mean "immune to serving bugs."

2. RECORD THE MODEL THAT ANSWERED
   Each provider's response names the model it actually used.
   OpenAI: the "model" field. Gemini: "modelVersion".
   Chart responses by that value. Alert when a new one appears.

3. RUN THE ALIAS ALONGSIDE THE SNAPSHOT
   If you pin gpt-5.5-2026-04-23, also run the gpt-5.5 alias on the
   same schedule. While they agree, the alias hasn't moved.
   When they diverge, you have your upgrade test results for free.

4. BUILD A BEHAVIORAL EVAL SUITE
   Not just "does the output match the schema" but "does the model
   still refuse things it should refuse, still produce the same
   confidence distribution, still call tools the same way."
   Schema validation reported zero regressions in 19 benchmark runs
   of two production migrations — while one migration shrank output
   by 15.7% and changed seniority assessments only downward.

5. TREAT MODEL UPDATES LIKE DEPENDENCY UPGRADES
   A new model version is a new dependency. It needs review,
   testing, and a rollback plan before it reaches production.
   The "it's the same API" argument is the same as "it's the same
   package name, so the new major version is safe."
```

## The Full Picture (Putting It All Together)

```text
You ship an LLM application.

Week 1:  It works. You tested against gpt-5.5-2026-04-23.

Week 3:  OpenAI ships a silent update to the gpt-5.5 alias.
         Your pinned snapshot is unaffected. You're fine.

Week 6:  Your eval suite runs. It passes. But the model's
         confidence distribution has shifted 4 points. You don't
         have a metric for that.

Week 8:  A serving bug affects 12% of your traffic for six hours.
         Your users see worse answers. Your logs show the same
         model ID. You file a ticket.

Week 12: OpenAI announces gpt-5.5-2026-04-23 will be retired
         in 60 days. You have to migrate. The new snapshot
         behaves differently on 3% of your prompts.

Week 14: You migrate. Your schema validation passes.
         Your behavioral eval catches two regressions.
         You roll back one, accept the other.

This is not a hypothetical. This is the 2026 operating environment.
```

## Quick Reference

| Term                        | What it is                                                            |
|-----------------------------|-----------------------------------------------------------------------|
| **Drift**                   | Behavioral change in a deployed model without a user-initiated update |
| **Version drift**           | Vendor updates the model behind a name or alias                       |
| **Retirement drift**        | A model you depend on is retired; forced migration                    |
| **Serving drift**           | Same model ID, but infrastructure (routing, hardware) changes outputs |
| **Channel drift**           | Same model, different lifecycle depending on the provider/channel     |
| **Interaction drift**       | Long-running agent use shifts behavior over time                      |
| **Catastrophic forgetting** | Fine-tuning degrades prior capabilities (weights actually change)     |
| **Dated snapshot**          | A model ID pinned to a specific build (e.g., `gpt-5.5-2026-04-23`)    |
| **Routing layer**           | A dispatcher that sends requests to different model variants          |
| **Production contract**     | Explicit rules defining how the model is allowed to behave            |
| **Compatibility gate**      | A checkpoint that blocks model updates unless they pass defined tests |

> **End of series.**  
> [Back to index](README.md)
