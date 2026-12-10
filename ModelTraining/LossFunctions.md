<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Loss Functions](#loss-functions)
  - [The Problem](#the-problem)
  - [Mean Squared Error (MSE) — the simplest case](#mean-squared-error-mse--the-simplest-case)
  - [Cross-Entropy — the loss for LLMs](#cross-entropy--the-loss-for-llms)
    - [Concrete examples](#concrete-examples)
    - [Why not just use MSE here?](#why-not-just-use-mse-here)
  - [What the loss number actually means](#what-the-loss-number-actually-means)
  - [How the loss feeds into training](#how-the-loss-feeds-into-training)
  - [Quick Reference](#quick-reference)
  - [The One-Sentence Summary](#the-one-sentence-summary)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Loss Functions

> **File 3 of 15** · [← Back: Activation Functions →](ActivationFunctions.md) 
> · [Next: Backpropagation →](Backpropagation.md)

## The Problem

After a forward pass, the network produces an output. For an LLM, that output is
a probability distribution over the vocabulary: "the next token is 'the' with
0.42, 'a' with 0.15, 'mat' with 0.03, ..."

But how do you know if that's *good*? You need a single number that says "how
wrong was the prediction?" That number is the **loss**.

A loss function is just a formula that takes (prediction, actual answer) and
spits out a single number. Bigger number = more wrong. Smaller number = more
correct. A loss of 0 means perfect.

That's the entire job. Everything else in training (backpropagation, gradient
descent, optimizers) exists to make this number go down.

## Mean Squared Error (MSE) — the simplest case

Suppose the network is trying to predict a single number. The actual answer is
`y = 4`. The network predicted `ŷ = 2.5`.

```text
Loss = (ŷ − y)² = (2.5 − 4)² = (-1.5)² = 2.25
```

If it had predicted `ŷ = 3.9`:

```text
Loss = (3.9 − 4)² = (-0.1)² = 0.01
```

If it had predicted `ŷ = 4.0` exactly:

```text
Loss = 0
```

That's it. "How far off am I, squared?" The squaring does two things: it makes
the loss always positive (a prediction of 5.5 is "just as wrong" as 2.5), and it
punishes big errors more harshly than small ones (being off by 3 costs 9, being
off by 1 costs 1).

MSE is great for predicting continuous numbers (house prices, temperatures). But
an LLM isn't predicting a number — it's predicting *which token* from a
vocabulary of 128,256 options. For that, we need something different.

## Cross-Entropy — the loss for LLMs

The network's output is a probability distribution. The "actual answer" is one
specific token. Cross-entropy measures: **how surprised was the model by the
real next token?**

The formula:

```text
Loss = −log(p_correct)
```

Where `p_correct` is the probability the model assigned to the token that
*actually* comes next.

### Concrete examples

Suppose the actual next token is "the."

| Model's probability for "the" | Loss = −log(p)          | Interpretation                                   |
|-------------------------------|-------------------------|--------------------------------------------------|
| 0.90                          | −log(0.9) = **0.105**   | Model was very confident and correct. Tiny loss. |
| 0.50                          | −log(0.5) = **0.693**   | Model was 50/50. Moderate loss.                  |
| 0.10                          | −log(0.1) = **2.303**   | Model barely considered "the." Big loss.         |
| 0.001                         | −log(0.001) = **6.908** | Model almost never picked "the." Huge loss.      |
| 1.0                           | −log(1.0) = **0**       | Perfect. Zero loss.                              |

The log does the key work: it makes the loss **small when the model is confident
and correct**, and **large when the model is wrong or uncertain about the right
answer**. And it goes to infinity if the model assigns probability 0 to the
correct token (which is a good thing — it means "being completely wrong" is
infinitely bad).

### Why not just use MSE here?

You could, but it's the wrong shape. If the model says "the" has probability
0.99 and the actual answer is "the" (probability 1.0), MSE gives
`(0.99 − 1.0)² = 0.0001` — a tiny penalty. But cross-entropy gives
`−log(0.99) = 0.01` — also small, but the *gradient* (the slope that tells the
optimizer which way to nudge the weights) is much more informative.
Cross-entropy produces gradients that scale sensibly across the full range of
probabilities, which makes training faster and more stable.

## What the loss number actually means

For a single training example (one token prediction), the loss is a single
number. In practice, you compute the loss over a **batch** of many tokens and
average them:

```
Batch loss = (loss₁ + loss₂ + ... + loss₁₀₂₄) / 1024
```

A typical pre-training loss for a well-trained LLM hovers around **2.0–2.5** (in
nats, which is what −log gives you when you use natural log). That translates
to: "on average, the model is about as surprised as if it were choosing
between ~10 equally likely options" (since e² ≈ 7.4, e²·⁵ ≈ 12).

A brand-new, untrained model starts with a loss around **11.7** (which is −log
(1/128256) — the loss you get when the model is completely uniform and has no
idea which token comes next). Training is the process of dragging that number
from ~11.7 down to ~2.0 over months.

## How the loss feeds into training

The loss is a single number. But the network has billions of weights. How do you
go from "the loss was 2.3" to "nudge weight #4,891,203 by −0.0004"?

That's **backpropagation** — the process of working backwards through the
network to figure out how much each individual weight contributed to the final
loss. See [Backpropagation.md](Backpropagation.md).

## Quick Reference

| Term                   | What it is                                                |
|------------------------|-----------------------------------------------------------|
| **Loss**               | A single number measuring how wrong the prediction was    |
| **MSE**                | `(prediction − target)²` — for continuous targets         |
| **Cross-entropy**      | `−log(p_correct)` — for classification / token prediction |
| **Batch loss**         | Average of individual losses over a group of examples     |
| **Loss = 0**           | Perfect prediction                                        |
| **Loss → ∞**           | Model assigned zero probability to the correct answer     |
| **Untrained LLM loss** | ~11.7 (uniform over 128K vocabulary)                      |
| **Trained LLM loss**   | ~2.0–2.5                                                  |

## The One-Sentence Summary

The loss function is the **scorekeeper**. It watches every prediction the
network makes and assigns a penalty. The entire training process is just "make
the scorekeeper's number go down."

> **Next up:** [Backpropagation →](Backpropagation.md)  
> How a single loss number gets decomposed into a nudge for every weight in the 
> network.
