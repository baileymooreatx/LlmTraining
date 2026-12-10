<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Direct Preference Optimization (DPO)](#direct-preference-optimization-dpo)
  - [The Problem RLHF Solves (and the Cost of Solving It)](#the-problem-rlhf-solves-and-the-cost-of-solving-it)
  - [What You Need: Preference Pairs](#what-you-need-preference-pairs)
  - [The Training Loop](#the-training-loop)
  - [The Loss Function (Intuitively)](#the-loss-function-intuitively)
  - [The One New Hyperparameter: β (beta)](#the-one-new-hyperparameter-%CE%B2-beta)
  - [Why It's Simpler Than RLHF](#why-its-simpler-than-rlhf)
  - [What DPO Can't Do That RLHF Can](#what-dpo-cant-do-that-rlhf-can)
  - [The Typical DPO Pipeline](#the-typical-dpo-pipeline)
  - [Where DPO Sits in the Full Pipeline](#where-dpo-sits-in-the-full-pipeline)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Direct Preference Optimization (DPO)

> **File 11 of 15** · [← Back: Reinforcement Learning from Human 
> Feedback](RLHF.md) 
> · [Next: Mid-Training and RLVR →](MidTrainingAndRLVR.md)

## The Problem RLHF Solves (and the Cost of Solving It)

RLHF gives the model a preference signal: "response A is better than response
B." That's valuable. But the machinery is heavy:

- You need to train a separate **reward model**
- You need to run a full **RL loop** (PPO) with online sampling
- You need **four models in GPU memory** simultaneously
- The training is **fragile** — many hyperparameters, prone to divergence
- It's roughly **2 times the compute** of SFT

DPO (2023, Rafailov et al.) achieves the same goal — "make the model prefer good
responses over bad ones" — using **ordinary supervised learning** on a fixed
dataset. No RL. No reward model. No sampling loop. No four-models-in-memory
problem.

## What You Need: Preference Pairs

The training data is a dataset of **preference pairs**. Each row has a prompt, a
"chosen" response (the better one), and a "rejected" response (the worse one):

```text
Prompt: "Explain gravity to a 10-year-old."

Chosen: "Gravity is like an invisible rubber band pulling everything
         toward the center of the Earth. That's why things fall down
         when you drop them, and why you stay on the ground."

Rejected: "Gravity is a fundamental force described by general
          relativity as the curvature of spacetime caused by mass
          and energy."
```

The "chosen" response isn't necessarily *perfect* — it just needs to be *better
than* the "rejected" one for that specific prompt. The model learns the
*relative* preference, not an absolute standard.

These pairs can come from:

- Human annotators ranking multiple responses (same data as RLHF Phase 1)
- A stronger model generating candidates, a weaker model or human picking the
  best
- Synthetic generation: the model generates multiple responses, and a reward
  model (or another model) ranks them

## The Training Loop

The mechanics are **identical** to SFT: forward pass → loss → backprop → AdamW
update. Same optimizer, same everything. The only new thing is the **loss
function**.

Here's what happens in one iteration:

```text
1. Take a batch of preference pairs (prompt, chosen, rejected)

2. FORWARD PASS (4 total):
   a. Feed (prompt + chosen) through the POLICY model → log-probability of chosen
   b. Feed (prompt + rejected) through the POLICY model → log-probability of rejected
   c. Feed (prompt + chosen) through the REFERENCE model → log-probability of chosen
   d. Feed (prompt + rejected) through the REFERENCE model → log-probability of rejected

3. COMPUTE LOSS:
   The loss asks: "Is the policy model ranking the chosen response
   higher than the rejected one, relative to the reference model?"

   If yes (policy prefers chosen more than reference did) → small loss
   If no (policy prefers rejected, or hasn't shifted enough) → big loss

4. BACKPROP: compute gradient for every weight in the POLICY model

5. UPDATE (AdamW): nudge the policy model's weights
   (The reference model is FROZEN — never updated.)

6. REPEAT
```

## The Loss Function (Intuitively)

You don't need the full math, but here's what the loss is doing in plain
language:

```text
For each preference pair, compute:

  policy_gap    = log P_policy(chosen) - log P_policy(rejected)
  reference_gap = log P_ref(chosen)    - log P_ref(rejected)

  margin = policy_gap - reference_gap

Loss = -log(sigmoid(margin))
```

- `policy_gap`: "How much more does the policy model like the chosen response
  compared to the rejected one?"
- `reference_gap`: "How much more did the *original* SFT model like the chosen
  response?"
- `margin`: "Has the policy model shifted *beyond* where the reference model
  was?"

If the margin is large and positive, the sigmoid is close to 1, and the loss is
close to 0. Training is "done" for that pair. If the margin is negative (the
policy model actually *dislikes* the chosen response more than the reference
did), the sigmoid is close to 0, and the loss is large — the weights get a
strong nudge to fix it.

The reference model acts as an **anchor**: it says "start from here, and move
toward preferring the chosen response, but don't go so far that you become a
different model entirely."

## The One New Hyperparameter: β (beta)

| β value                    | Effect                                                                                                                     |
|----------------------------|----------------------------------------------------------------------------------------------------------------------------|
| Small (0.05–0.1)           | The anchor is weak. The model is free to move far from the reference. Stronger preference signal, but risk of degradation. |
| Large (0.5–1.0)            | The anchor is tight. The model stays very close to the reference. Safer, but less improvement.                             |
| **Typical starting point** | **0.1**                                                                                                                    |

This is the same β concept as the [KL penalty](KL-Divergence.md) in RLHF. In 
DPO, it's baked directly into the loss formula rather than being a separate 
term.  

## Why It's Simpler Than RLHF

|                               | [RLHF](RLHF.md) ([PPO](ProximalPolicyOptimization.md))                                | DPO                                                    |
|-------------------------------|---------------------------------------------------------------------------------------|--------------------------------------------------------|
| **Models in memory**          | 4 (policy, reference, reward, critic)                                                 | 2 (policy + frozen reference)                          |
| **Training data**             | Generated online (model samples new responses every step)                             | Fixed offline dataset (pre-collected preference pairs) |
| **Sampling during training**  | Yes (expensive; the model must generate responses at every step)                      | No (just forward passes on fixed data)                 |
| **Stability**                 | Fragile; many hyperparameters (clip range, KL coefficient, value model learning rate) | Stable; works like normal fine-tuning                  |
| **Compute**                   | ~2× SFT                                                                               | ~1× SFT                                                |
| **Implementation complexity** | High (custom RL loop, reward model serving, etc.)                                     | Low (a modified SFT training script)                   |

The key simplification: RLHF is an **online** method (the model generates new
data during training, which gets scored, which updates the model, which
generates new data...). DPO is an **offline** method (all the data is collected
in advance; training is just a supervised pass over it). This eliminates the
feedback loop that makes RL unstable.

## What DPO Can't Do That RLHF Can

DPO is simpler, but it has a limitation: it can only learn from the preference
pairs you give it. If your dataset doesn't cover a certain type of prompt, the
model won't improve on that type. RLHF, being online, can explore new regions of
the prompt space during training and get reward signals for them.

In practice, this means:

- If your preference dataset is **broad and high-quality**, DPO works as well as
  or better than RLHF (and is much cheaper)
- If you need the model to **discover** new behaviors it hasn't been shown, RLHF
  has an edge
- For most open-weight model releases (Llama, Mistral, Qwen), DPO is sufficient
  and is the default

## The Typical DPO Pipeline

```text
1. START WITH AN SFT MODEL
   (Same as RLHF — you need the SFT model as your starting point)

2. COLLECT PREFERENCE PAIRS
   For 10,000–100,000 prompts:
     - Generate 2–4 responses using the SFT model
     - Have humans (or a reward model) pick the best and worst
     - Store as (prompt, chosen, rejected)

3. TRAIN
   Run the DPO training loop:
   - Policy model: the SFT model (updated)
   - Reference model: a frozen copy of the SFT model (never updated)
   - Loss: the margin-based loss described above
   - Learning rate: 5e-7 to 5e-6 (even smaller than SFT)
   - Epochs: 1–4
   - β: 0.1 (start here, tune if needed)

4. EVALUATE
   Compare against the SFT model on a held-out set of prompts.
   Check: does it produce responses that humans prefer?
   Check: has it degraded on tasks like math or coding?
   (The "alignment tax" can still happen with DPO, though usually less than RLHF.)

5. ITERATE
   If the model is too conservative (barely changed), lower β.
   If it's degrading capability, raise β or reduce epochs.
   If a specific behavior is missing, add more preference pairs for that type.
```

## Where DPO Sits in the Full Pipeline

```text
1. PRETRAIN     → base model
2. SFT          → instruction-following model
3. DPO          → preference-aligned model (the "chat" model)
```

DPO as described here updates all weights. In practice, you often update only a
small fraction using [Low-Rank Adaptation](LowRankAdaptation.md) (LoRA).  
  
That's the entire pipeline for most modern open-weight models. No 
[RLHF](RLHF.md), no reward model, no [PPO](ProximalPolicyOptimization.md). Just 
three stages of supervised learning with different data and different loss 
functions.

## Quick Reference

| Term                | What it is                                                                            |
|---------------------|---------------------------------------------------------------------------------------|
| **DPO**             | Direct Preference Optimization: alignment via supervised learning on preference pairs |
| **Preference pair** | (prompt, chosen response, rejected response) — one training example                   |
| **Policy model**    | The model being trained (starts as the SFT model)                                     |
| **Reference model** | A frozen copy of the SFT model; acts as an anchor; never updated                      |
| **β (beta)**        | Strength of the anchor; higher = more conservative; typical 0.1                       |
| **Margin**          | How much more the policy prefers "chosen" over "rejected," relative to the reference  |
| **Offline**         | All data is pre-collected; no sampling during training                                |
| **vs. RLHF**        | Same goal, no RL loop, no reward model, 2 models instead of 4, much simpler           |
| **Limitation**      | Can only learn from the preference pairs provided; can't explore new behaviors        |

> **Next up:** [Mid-Training and RLVR →](MidTrainingAndRLVR.md)  
> Newer training stages that sharpen specific capabilities (math, code,
> reasoning) after pre-training but before alignment.
