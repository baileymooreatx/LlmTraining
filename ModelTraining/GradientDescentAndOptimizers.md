<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Gradient Descent and Optimizers](#gradient-descent-and-optimizers)
  - [The One-Line Summary](#the-one-line-summary)
  - [The Basic Update Rule](#the-basic-update-rule)
    - [What the learning rate does](#what-the-learning-rate-does)
  - [The Problem with Plain Gradient Descent](#the-problem-with-plain-gradient-descent)
  - [SGD with Momentum](#sgd-with-momentum)
  - [Adam (Adaptive Moment Estimation)](#adam-adaptive-moment-estimation)
    - [What the division by √v does](#what-the-division-by-%E2%88%9Av-does)
    - [The "moments" name](#the-moments-name)
  - [AdamW (the actual default)](#adamw-the-actual-default)
  - [Learning Rate Schedules](#learning-rate-schedules)
  - [The Full Training Loop (Putting It All Together)](#the-full-training-loop-putting-it-all-together)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Gradient Descent and Optimizers

> **File 5 of 15** · [← Back: Backpropagation](Backpropagation.md) 
> · [Next: Tokenization and Data →](TokenizationAndData.md)

## The One-Line Summary

Backpropagation tells you the slope at every weight. Gradient descent is the
rule for **taking a step** in the downhill direction. An **optimizer** is a
smarter version of that rule.

## The Basic Update Rule

Given a weight `w` and its gradient `g` (computed by backpropagation), the
simplest possible update is:

```text
w_new = w_old - learning_rate × g
```

That's it. One line. The learning rate is a small positive number you choose
(e.g., 0.001). The gradient tells you the direction; the learning rate controls
the step size.

### What the learning rate does

| Learning rate        | What happens                                                                  |
|----------------------|-------------------------------------------------------------------------------|
| Too small (0.000001) | Training is painfully slow. You take a million tiny steps.                    |
| Just right (0.001)   | Steady progress toward the minimum.                                           |
| Too large (10.0)     | You overshoot the bottom, swing to the other side, overshoot again. Diverges. |

The learning rate is the single most important hyperparameter in training. It's
set before training begins and is not learned.

## The Problem with Plain Gradient Descent

The basic rule has two weaknesses:

1. **It forgets.** Each step only looks at the current gradient. If the
   gradients are noisy (which they are, because you compute them on a *batch* of
   1,024 examples, not the full dataset), the path zigzags wildly.

2. **One step size for everything.** Some weights need big steps (they're in a
   shallow, wide valley) and some need tiny steps (they're in a narrow ravine).
   A single learning rate can't serve both.

Optimizers fix these problems.

## SGD with Momentum

The first and most common fix: **momentum**.

Instead of using the current gradient directly, you keep a running average of
past gradients (a "velocity" vector) and use *that* to determine your step:

```text
velocity = decay × velocity + gradient        (e.g., decay = 0.9)
w_new = w_old - learning_rate × velocity
```

**Intuition:** imagine a ball rolling downhill. Without momentum, you nudge it a
tiny bit each step. With momentum, it builds up speed in consistent directions
and slows down when the direction keeps flipping (zigzagging). It's like the
ball has inertia.

**Practical effect:** smoother path, faster convergence in ravines, less
sensitivity to noisy gradients.

## Adam (Adaptive Moment Estimation)

Adam (2014, Kingma & Ba) adds a second improvement on top of momentum:
**per-weight adaptive step sizes**.

It tracks two running averages for every weight:

```text
m = β₁ × m + (1 - β₁) × gradient          (first moment: "which direction?")
v = β₂ × v + (1 - β₂) × gradient²         (second moment: "how big are my gradients?")
```

Typical values: `β₁ = 0.9`, `β₂ = 0.999`.

The update:

```text
w_new = w_old - learning_rate × m / (√v + ε)
```

Where `ε = 1e-8` (a tiny number to prevent division by zero).

### What the division by √v does

- If a weight has been getting **large** gradients → `v` is big → `√v` is big →
  step is **small**
- If a weight has been getting **small** gradients → `v` is small → `√v` is
  small → step is **large**

Each weight effectively gets its own learning rate, automatically adjusted based
on its recent history. You no longer have to worry as much about picking the
"perfect" global learning rate.

### The "moments" name

The terms "first moment" and "second moment" come from **statistics**, not
calculus. In statistics, the n-th moment of a distribution is the average of
`xⁿ`:

- 1st moment = mean (center)
- 2nd moment = related to spread

Adam is just applying that idea to a *sequence of gradient values over time*
instead of a probability distribution. The "first moment" is a smoothed average
of recent gradients. The "second moment" is a smoothed average of recent squared
gradients. They have nothing to do with derivatives (which is what the gradients
themselves are).

## AdamW (the actual default)

The original Adam had a subtle bug: when you add **weight decay** (a
regularization term that gently pushes all weights toward zero to prevent
overfitting), it interacts badly with the adaptive scaling. **AdamW** (2019,
Loshchilov & Hutter) fixes this by applying weight decay directly to the weights
instead of adding it to the gradient:

```text
w_new = w_old - learning_rate × (m / (√v + ε) + weight_decay × w_old)
```

The difference is tiny mathematically but matters in practice. **AdamW is what's
used to train Llama, GPT, DeepSeek, Mistral, and essentially every modern LLM.**

## Learning Rate Schedules

You rarely use a single fixed learning rate for the entire training run. The
standard pattern:

```text
Phase 1: Warmup (first 1–5% of training)
         Learning rate ramps up linearly from 0 to the peak value.
         Why: early in training, the weights are random and gradients are
         noisy. Taking big steps immediately would destroy the structure
         that's just starting to form.

Phase 2: Cosine decay (remaining 95–99%)
         Learning rate follows a cosine curve from the peak down to near 0.
         Why: as the model gets closer to a good solution, you want
         smaller and smaller steps to "settle in" rather than oscillate.
```

A typical LLM training schedule:

```text
Peak learning rate:    3e-4  (0.0003)
Warmup steps:          2,000
Total steps:           200,000
Final learning rate:   ~0 (cosine decay)
Weight decay:          0.1
```

## The Full Training Loop (Putting It All Together)

Here's the complete picture, combining everything from files 1–4:

```text
REPEAT for millions of steps:

    1. Take a batch of text (e.g., 1,024 sequences)
    2. FORWARD PASS: feed through all layers → get predictions
    3. LOSS: compare predictions to actual next tokens → one number
    4. BACKPROP: compute gradient for every weight (one backward sweep)
    5. UPDATE (AdamW):
         m ← 0.9 × m + 0.1 × gradient
         v ← 0.999 × v + 0.001 × gradient²
         w ← w - lr × m / (√v + 1e-8)
    6. Go to step 1
```

That loop, running for months on thousands of GPUs, is pre-training.

## Quick Reference

| Term                  | What it is                                                       |
|-----------------------|------------------------------------------------------------------|
| **Gradient descent**  | The general idea: step downhill on the loss surface              |
| **Learning rate**     | Step size; the most important hyperparameter                     |
| **SGD**               | Plain gradient descent: `w -= lr × gradient`                     |
| **Momentum**          | Smooths the gradient with a running average (inertia)            |
| **Adam**              | Momentum + per-weight adaptive step sizes                        |
| **AdamW**             | Adam with a fix for weight decay; the LLM default                |
| **First moment (m)**  | Running average of gradients (direction)                         |
| **Second moment (v)** | Running average of squared gradients (magnitude)                 |
| **Warmup**            | Ramp learning rate up from 0 over the first few thousand steps   |
| **Cosine decay**      | Ramp learning rate down following a cosine curve                 |
| **Weight decay**      | Gentle pressure pushing all weights toward zero (regularization) |

> **Next up:** [Tokenization and Data →](TokenizationAndData.md)  
> How text becomes the numbers that get fed into the network in the first place.
