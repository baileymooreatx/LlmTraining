<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Backpropagation](#backpropagation)
  - [The Problem](#the-problem)
  - [The Tool: The Chain Rule](#the-tool-the-chain-rule)
  - [A Worked Example (2-Layer Network)](#a-worked-example-2-layer-network)
    - [Step 1: Forward pass (compute the output)](#step-1-forward-pass-compute-the-output)
    - [Step 2: Compute the loss](#step-2-compute-the-loss)
    - [Step 3: Backpropagate (compute the gradient for every weight)](#step-3-backpropagate-compute-the-gradient-for-every-weight)
    - [Step 4: Summary of all gradients](#step-4-summary-of-all-gradients)
  - [Why "Backwards"?](#why-backwards)
  - [The "Foggy Valley" Intuition](#the-foggy-valley-intuition)
  - [What Backpropagation Does NOT Do](#what-backpropagation-does-not-do)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Backpropagation

> **File 4 of 15** · [← Back: Loss Functions](LossFunctions.md) 
> · [Next: Gradient Descent And Optimizers →](GradientDescentAndOptimizers.md)

## The Problem

You now have two things:

1. A network that produces a prediction (the forward pass)
2. A loss function that scores how wrong that prediction was (a single number)

But the network has billions of weights. The loss is one number. How do you go
from "the loss was 2.3" to "nudge weight #4,891,203 by −0.0004, nudge weight #12
by +0.0001, nudge weight #999 by −0.000002"?

Backpropagation is the answer. It's a systematic way to compute, for **every
single weight in the network**, the answer to one question:

> "If I wiggle *this* weight a tiny amount, which direction does the loss move?"

That answer is called the **gradient** of the loss with respect to that weight.
It's a single number per weight. Positive gradient means "increasing this weight
makes the loss worse." Negative gradient means "increasing this weight makes the
loss better."

## The Tool: The Chain Rule

Backpropagation is just the **chain rule of calculus** applied repeatedly. If
your math is rusty, here's the version you need:

If `y` depends on `x`, and `x` depends on `t`, then:

```text
dy/dt = (dy/dx) × (dx/dt)
```

"The rate at which y changes with respect to t is the rate at which y changes
with respect to x, times the rate at which x changes with respect to t."

In a [neural network](NeuralNetwork.md), the loss depends on the output, the 
output depends on the last layer's weights, the last layer depends on the 
second-to-last layer's weights, and so on. The chain rule lets you decompose 
"how does the loss change if I wiggle weight #4,891,203 in layer 3?" into a 
product of small, local pieces:

```text
d(loss)/d(w in layer 3) = d(loss)/d(output) × d(output)/d(layer 4) × d(layer 4)/d(layer 3) × d(layer 3)/d(w)
```

Each piece is easy to compute locally. You multiply them together and you have
your answer.

## A Worked Example (2-Layer Network)

Let's do the actual math on a tiny network. Same architecture as the forward
pass example in NeuralNetwork.md:

```text
3 inputs → [2 neurons in layer 1] → [1 neuron in layer 2] → 1 output
```

We'll use MSE loss: `Loss = (output − target)²`

**Given:**

- Inputs: `x₁ = 2`, `x₂ = 1`, `x₃ = -1`
- Target: `y = 4`
- Layer 1, Neuron A: weights `(0.5, -0.3, 1.0)`, bias `0.1`
- Layer 1, Neuron B: weights `(-0.7, 0.4, 0.2)`, bias `-0.5`
- Layer 2, Neuron C: weights `(1.2, -0.6)`, bias `0.3`

### Step 1: Forward pass (compute the output)

```text
Neuron A: (2×0.5) + (1×-0.3) + (-1×1.0) + 0.1 = -0.2
Neuron B: (2×-0.7) + (1×0.4) + (-1×0.2) + (-0.5) = -1.7
Neuron C: (-0.2×1.2) + (-1.7×-0.6) + 0.3 = 1.08
```

Output = 1.08. Target = 4.

### Step 2: Compute the loss

```text
Loss = (1.08 − 4)² = (-2.92)² = 8.5264
```

### Step 3: Backpropagate (compute the gradient for every weight)

We work **backwards**, from the output to the input.

**The output layer first:**

The loss is `(output − target)²`. The gradient of the loss with respect to the
output is:

```text
d(Loss)/d(output) = 2 × (output − target) = 2 × (1.08 − 4) = -5.84
```

This means: "if I increase the output by a tiny amount, the loss decreases by
5.84 × that amount." (Negative because the output is too low, so making it
higher helps.)

Now, the output is `Neuron C's weighted sum`. So for each of Neuron C's weights:

```text
d(Loss)/d(w_C1) = d(Loss)/d(output) × d(output)/d(w_C1)
```

The output is `(h_A × 1.2) + (h_B × -0.6) + 0.3` where `h_A = -0.2` and
`h_B = -1.7`. So:

```text
d(output)/d(w_C1) = h_A = -0.2
d(output)/d(w_C2) = h_B = -1.7
d(output)/d(b_C)  = 1
```

Therefore:

```text
d(Loss)/d(w_C1) = -5.84 × (-0.2) = 1.168
d(Loss)/d(w_C2) = -5.84 × (-1.7) = 9.928
d(Loss)/d(b_C)  = -5.84 × 1      = -5.84
```

Interpretation: "If I increase `w_C1` (the weight connecting Neuron A to Neuron
C) by a tiny amount, the loss goes UP by 1.168 × that amount." So I should
decrease `w_C1`.

**Now propagate into Layer 1:**

Neuron A's output (`h_A = -0.2`) feeds into Neuron C through weight
`w_C1 = 1.2`. So:

```text
d(Loss)/d(h_A) = d(Loss)/d(output) × d(output)/d(h_A)
= -5.84 × 1.2
= -7.008
```

This is the "error signal" arriving at Neuron A. Now,
`h_A = (x₁×0.5) + (x₂×-0.3) + (x₃×1.0) + 0.1`. So:

```text
d(Loss)/d(w_A1) = d(Loss)/d(h_A) × x₁ = -7.008 × 2   = -14.016
d(Loss)/d(w_A2) = d(Loss)/d(h_A) × x₂ = -7.008 × 1   = -7.008
d(Loss)/d(w_A3) = d(Loss)/d(h_A) × x₃ = -7.008 × -1  = 7.008
d(Loss)/d(b_A)  = d(Loss)/d(h_A) × 1  = -7.008
```

Similarly, for Neuron B (error signal = `-5.84 × -0.6 = 3.504`):

```text
d(Loss)/d(w_B1) = 3.504 × 2   = 7.008
d(Loss)/d(w_B2) = 3.504 × 1   = 3.504
d(Loss)/d(w_B3) = 3.504 × -1  = -3.504
d(Loss)/d(b_B)  = 3.504
```

### Step 4: Summary of all gradients

| Weight | Gradient | Meaning                                           |
|--------|----------|---------------------------------------------------|
| `w_A1` | -14.016  | Increase this weight → loss goes down             |
| `w_A2` | -7.008   | Increase this weight → loss goes down             |
| `w_A3` | 7.008    | Increase this weight → loss goes up (decrease it) |
| `w_B1` | 7.008    | Increase this weight → loss goes up (decrease it) |
| `w_B2` | 3.504    | Increase this weight → loss goes up (decrease it) |
| `w_B3` | -3.504   | Increase this weight → loss goes down             |
| `w_C1` | 1.168    | Increase this weight → loss goes up (decrease it) |
| `w_C2` | 9.928    | Increase this weight → loss goes up (decrease it) |

Every weight in the network now has a gradient. That's backpropagation done.

## Why "Backwards"?

You could in principle compute each gradient independently by "wiggling" each
weight and seeing what happens to the loss. But that would require running the
forward pass **once per weight** — billions of forward passes.

The chain rule lets you do it in **one backward sweep**. You compute the error
signal at the output, then propagate it backwards layer by layer. Each layer's
error signal is computed from the next layer's error signal multiplied by the
connecting weights. You get all gradients in one pass that's roughly the same
cost as one forward pass.

That's why it's called *back*propagation: the error signal flows **backwards**
through the network, from output to input.

## The "Foggy Valley" Intuition

Imagine you're standing in a foggy valley. You can't see the bottom, but you can
feel the **slope under your feet** at your current position. That slope is the
gradient.

- If the ground slopes downward to your right, you step right.
- If it slopes downward to your left, you step left.
- If it's flat, you're at the bottom (or on a plateau).

Backpropagation is just the method for **feeling the slope** in a space with
billions of dimensions (one dimension per weight). You can't see the landscape,
but you can compute the slope at your current position, and that's all you need
to take the next step downhill.

## What Backpropagation Does NOT Do

A common misconception: backpropagation doesn't *update* the weights. It only
**computes the gradients** (the slopes). The actual update — "okay, I know the
slope, now I'll step in that direction" — is done by the **optimizer** (Adam,
SGD, etc.). That's the subject
of [GradientDescentAndOptimizers.md](GradientDescentAndOptimizers.md).

The division of labor:

```text
Forward pass     →  produces the prediction
Loss function    →  scores the prediction (one number)
Backpropagation  →  decomposes that number into one gradient per weight
Optimizer        →  uses the gradients to actually nudge the weights
```

## Quick Reference

| Term                          | What it is                                                               |
|-------------------------------|--------------------------------------------------------------------------|
| **Gradient**                  | The slope of the loss with respect to one specific weight                |
| **Backpropagation**           | The algorithm that computes all gradients in one backward sweep          |
| **Chain rule**                | The calculus identity that makes backprop possible                       |
| **Error signal**              | The intermediate value passed backwards from layer to layer              |
| **d(loss)/d(w)**              | "If I increase weight w by a tiny amount, the loss changes by this much" |
| **What backprop does**        | Computes gradients (the "which way is downhill" for every weight)        |
| **What backprop does NOT do** | Update the weights (that's the optimizer's job)                          |

> **Next up:** [Gradient Descent And Optimizers →](GradientDescentAndOptimizers.md)
> How the gradients are actually used to nudge the weights, and why Adam is the
> default choice.
