<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [KL-Divergence](#kl-divergence)
  - [The Formula](#the-formula)
  - [A Worked Example](#a-worked-example)
  - [Why It's Asymmetric](#why-its-asymmetric)
  - [Where It's Used in the Pipeline](#where-its-used-in-the-pipeline)
  - [The "Leash" Intuition](#the-leash-intuition)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# KL-Divergence

Kullback-Leibler divergence (KL-divergence) measures **how different two
probability distributions are from each other.** It's a single number: 0 means
the distributions are identical, larger means more different. It's always
non-negative.

In the LLM training pipeline, it answers one question:

> "How far has the current model drifted from the reference model?"

## The Formula

Given two distributions P and Q over the same set of outcomes:

```text
KL(P || Q) = Σ  P(x) × log( P(x) / Q(x) )
```

Summed over all possible outcomes x. Each term says: "for outcome x, I expected
probability P(x), but Q says Q(x). How much does that mismatch cost me, weighted
by how often I actually see x?"

| Value               | Meaning                                              |
|---------------------|------------------------------------------------------|
| KL = 0              | P and Q are identical                                |
| KL small (0.01–0.1) | Distributions are close                              |
| KL large (1.0+)     | Distributions are very different                     |
| KL → ∞              | P assigns probability to something Q assigns zero to |

## A Worked Example

Two models produce probability distributions over 3 possible next tokens:

| Token | P (current policy) | Q (reference model) | P(x) × log(P(x)/Q(x))    |
|-------|--------------------|---------------------|--------------------------|
| "the" | 0.5                | 0.5                 | 0.5 × log(1.0) = 0       |
| "a"   | 0.3                | 0.4                 | 0.3 × log(0.75) = −0.092 |
| "mat" | 0.2                | 0.1                 | 0.2 × log(2.0) = +0.139  |

```text
KL(P || Q) = 0 + (−0.092) + 0.139 = 0.047
```

Small number → the policy hasn't drifted far from the reference.

Now suppose the policy has drifted:

| Token | P (current policy) | Q (reference model) | P(x) × log(P(x)/Q(x))    |
|-------|--------------------|---------------------|--------------------------|
| "the" | 0.1                | 0.5                 | 0.1 × log(0.2) = −0.161  |
| "a"   | 0.1                | 0.4                 | 0.1 × log(0.25) = −0.139 |
| "mat" | 0.8                | 0.1                 | 0.8 × log(8.0) = +1.664  |

```text
KL(P || Q) = −0.161 + (−0.139) + 1.664 = 1.364
```

Much larger → the policy has drifted significantly. It's now assigning 0.8 to
"mat" when the reference only gave it 0.1.

## Why It's Asymmetric

KL(P || Q) ≠ KL(Q || P). The direction matters.

- **KL(P || Q)** asks: "If I was expecting P, how surprised am I by data from
  Q?" This is the direction used in LLM alignment. It penalizes the policy for
  assigning high probability to things the reference considered unlikely.
- **KL(Q || P)** asks the reverse. It penalizes the policy for *ignoring* things
  the reference considered likely.

In practice, KL(policy || reference) is what's used because it says: "you're
allowed to de-emphasize things the reference liked, but you're *not* allowed to
put a lot of mass on things the reference never considered." This makes the
penalty "one-sided" — it punishes exploration of new territory more than it
punishes staying in known territory.

## Where It's Used in the Pipeline

| Step                                                            | How KL appears                                                                                                                 |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| [RLHF](RLHF.md)                                                 | Subtracted from the reward in [PPO](ProximalPolicyOptimization.md): `adjusted_reward = reward − β × KL(policy \|\| reference)` |
| [DirectPreferenceOptimization](DirectPreferenceOptimization.md) | Baked into the loss formula as the β hyperparameter (the "anchor" strength)                                                    |
| [DirectPreferenceOptimization](MidTrainingAndRLVR.md)           | Not used (the verifier is binary; there's no distribution to compare)                                                          |

## The "Leash" Intuition

Think of it this way: the reward signal is a dog pulling forward (toward
higher-scoring responses). The KL penalty is the leash (tethering the dog to the
reference model). β is the leash length:

- **Small β** (short leash... wait, no — small β means *weak* penalty, so *long*
  leash): the model is free to wander far from the reference. More improvement
  possible, but more risk of degradation.
- **Large β** (strong penalty, *short* leash): the model stays tightly anchored
  to the reference. Safer, but less improvement.

The model can pull against the leash, but each unit of movement costs more in
KL, so the reward gain has to be *worth* the drift.

## Quick Reference

| Term                   | What it is                                                          |
|------------------------|---------------------------------------------------------------------|
| **KL-divergence**      | A non-negative number measuring how different two distributions are |
| **KL(P \|\| Q)**       | "How surprised would I be expecting P, but seeing Q?"               |
| **KL = 0**             | The distributions are identical                                     |
| **Asymmetry**          | KL(P\|\|Q) ≠ KL(Q\|\|P); direction matters                          |
| **In RLHF**            | `reward − β × KL(policy \|\| reference)` — a leash on the policy    |
| **In DPO**             | The β in the loss formula controls anchor strength                  |
| **β small (0.01–0.1)** | Weak leash; model can drift far                                     |
| **β large (0.5+)**     | Strong leash; model stays close to reference                        |
