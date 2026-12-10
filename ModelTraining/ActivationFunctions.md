<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Activation Functions](#activation-functions)
  - [The Problem: Why You Need One](#the-problem-why-you-need-one)
  - [The Old Defaults: Sigmoid and Tanh](#the-old-defaults-sigmoid-and-tanh)
    - [Sigmoid](#sigmoid)
    - [Tanh](#tanh)
  - [The Vanishing Gradient Problem](#the-vanishing-gradient-problem)
  - [ReLU: The Fix](#relu-the-fix)
    - [The derivative](#the-derivative)
    - [The tradeoff](#the-tradeoff)
    - [Why it was a breakthrough](#why-it-was-a-breakthrough)
  - [What Modern LLMs Actually Use](#what-modern-llms-actually-use)
    - [GELU (Gaussian Error Linear Unit)](#gelu-gaussian-error-linear-unit)
    - [SwiGLU (used in Llama)](#swiglu-used-in-llama)
    - [The practical takeaway](#the-practical-takeaway)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Activation Functions

> **File 3 of 15** · [← Back: Weights and Forward Pass 
> →](WeightsAndForwardPass.md)
> · [Next: Loss Functions →](LossFunctions.md)

## The Problem: Why You Need One

Remember what a neuron does: multiply inputs by weights, sum them, add a bias.
That's a **linear** operation.

Now stack two neurons (two linear operations) on top of each other:

```text
y = w₂ × (w₁ × x + b₁) + b₂
  = (w₂ × w₁) × x + (w₂ × b₁ + b₂)
  = W × x + B
```

Two linear functions composed together are just... one linear function. The
weights multiply together, the biases combine. No matter how many linear layers
you stack, the result is always equivalent to a single linear layer. Depth gives
you nothing.

The **activation function** is a non-linear step applied to each neuron's output
*before* it's passed to the next layer. It breaks the linearity. Now stacking
layers actually builds up complexity, because each layer can do something the
previous one couldn't.

In your fabric analogy: the activation function is the **fold**. Without it,
every sheet is flat, and stacking flat sheets just gives you one flat sheet. The
fold is what gives the fabric its shape.

## The Old Defaults: Sigmoid and Tanh

Before 2010 or so, the standard activation functions were:

### Sigmoid

```text
f(x) = 1 / (1 + e⁻ˣ)
```

Squashes any input into the range (0, 1). Looks like a smooth S-curve.

| Input x | Output f(x) |
|---------|-------------|
| -10     | 0.00005     |
| -5      | 0.007       |
| 0       | 0.5         |
| 5       | 0.993       |
| 10      | 0.99995     |

### Tanh

```text
f(x) = (eˣ − e⁻ˣ) / (eˣ + e⁻ˣ)
```

Same shape as sigmoid, but centered at 0. Range is (-1, 1).

| Input x | Output f(x) |
|---------|-------------|
| -5      | -0.9999     |
| -1      | -0.76       |
| 0       | 0           |
| 1       | 0.76        |
| 5       | 0.9999      |

Both were used in the early days of deep learning. Both have a fatal flaw for
deep networks: **saturation**.

## The Vanishing Gradient Problem

"Saturation" means: for large positive or negative inputs, the output flattens
out and the **derivative** (the slope) approaches zero.

Here's the derivative of sigmoid:

```text
f'(x) = f(x) × (1 - f(x))
```

When x is very positive (say, x = 5), f(x) ≈ 0.993, so f'(x) ≈ 0.993 × 0.007 =
**0.007**. The slope is nearly flat.

Now here's the problem. Remember from Backpropagation.md that gradients are
computed by multiplying local derivatives together (the chain rule). In a
network with 50 layers, the gradient that reaches layer 1 is roughly:

```text
gradient_at_layer_1 ≈ (local_derivative)⁵⁰
```

If each layer's derivative is 0.99 (a "good" case for sigmoid):

```text
0.99⁵⁰  ≈ 0.61     (still okay)
0.99⁵⁰⁰ ≈ 0.007    (essentially zero)
```

In a 96-layer transformer, the gradient reaching the first layer is effectively
**zero**. The first layer's weights never get updated. The first layer never
learns. The network is stuck.

This is the **vanishing gradient problem**, and it's why deep networks were
impractical before 2010. You could build 2–3 layer networks, but beyond that,
the early layers stopped learning.

## ReLU: The Fix

**ReLU** (Rectified Linear Unit), introduced around 2010 and made famous by
AlexNet in 2012:

```text
f(x) = max(0, x)
```

- If x is positive: output = x (pass through unchanged)
- If x is negative: output = 0 (kill it)

### The derivative

```text
f'(x) = 1   if x > 0
f'(x) = 0   if x < 0
```

For positive inputs, the derivative is **exactly 1**. No matter how many layers
you stack, the gradient doesn't shrink:

```text
1 × 1 × 1 × 1 × ... × 1 = 1     (no matter how many layers)
```

The gradient flows through 96 layers without vanishing. That's the entire reason
deep networks became trainable.

### The tradeoff

For negative inputs, the derivative is 0. A neuron with a negative
pre-activation gets **no gradient signal at all** — it's "dead" for that input.
In practice, a small fraction of neurons die during training (a phenomenon
called "dying ReLU"), but the vast majority stay active, and the benefit (no
vanishing gradients) far outweighs the cost.

### Why it was a breakthrough

|                                     | Sigmoid/Tanh    | ReLU                   |
|-------------------------------------|-----------------|------------------------|
| Derivative for large positive input | → 0 (saturates) | = 1 (no saturation)    |
| Gradient through 96 layers          | → 0 (vanishes)  | = 1 (preserved)        |
| Practical depth before 2012         | 2–3 layers      | 5–8 layers (with ReLU) |
| Practical depth after 2012          | —               | 96+ layers             |

The 2012 ImageNet win (AlexNet) wasn't just about GPU compute. It was about ReLU
making 8-layer networks trainable for the first time.

## What Modern LLMs Actually Use

Pure ReLU is still common, but the state of the art in transformer feed-forward
layers uses slightly smoother variants:

### GELU (Gaussian Error Linear Unit)

Used in GPT-2, GPT-3, and many other transformers.

```text
f(x) = x × Φ(x)
```

Where Φ(x) is the cumulative distribution function of the standard normal
distribution. It's a **smooth approximation** of ReLU: for large positive x,
it's ≈ x (like ReLU). For large negative x, it's ≈ 0 (like ReLU). But near zero,
it curves smoothly instead of having a sharp kink.

| Input x | ReLU | GELU   |
|---------|------|--------|
| -2      | 0    | -0.045 |
| -1      | 0    | -0.170 |
| 0       | 0    | 0      |
| 1       | 1    | 0.841  |
| 2       | 2    | 1.955  |

The smoothness helps optimization slightly (no abrupt derivative change at 0),
but the difference from ReLU is small.

### SwiGLU (used in Llama)

A gated variant that's the default in Llama 2, Llama 3, and most modern
open-weight models. It uses two parallel linear projections, one of which is
"gated" by a SiLU activation:

```text
SwiGLU(x) = (xW₁ ⊙ SiLU(xW₂)) × W₃
```

Where ⊙ is element-wise multiplication and SiLU(x) = x × sigmoid(x). The "gate"
(SiLU) controls how much of the first projection passes through. It's more
expressive than plain ReLU or GELU, at the cost of one extra matrix
multiplication.

### The practical takeaway

For your notes, the key insight is: **all modern activations are "ReLU-like"** —
they pass positive values through roughly unchanged and suppress negative
values. The exact shape near zero varies (sharp kink for ReLU, smooth curve for
GELU, gated for SwiGLU), but the core property that makes deep networks
trainable (derivative ≈ 1 for positive inputs) is the same.

## Quick Reference

| Term                      | What it is                                                                       |
|---------------------------|----------------------------------------------------------------------------------|
| **Activation function**   | A non-linear step applied to each neuron's output; the "fold" in the fabric      |
| **Why you need one**      | Without it, N linear layers = 1 linear layer (no depth benefit)                  |
| **Sigmoid**               | Squeezes output into (0, 1); saturates → vanishing gradients                     |
| **Tanh**                  | Squeezes output into (-1, 1); same saturation problem                            |
| **Vanishing gradient**    | Gradients shrink to ~0 through many saturated layers; early layers stop learning |
| **ReLU**                  | `max(0, x)`; derivative is 1 for positive inputs → gradients survive depth       |
| **GELU**                  | Smooth ReLU approximation; used in GPT-family models                             |
| **SwiGLU**                | Gated variant; used in Llama and most modern open-weight models                  |
| **Dying ReLU**            | A neuron stuck at 0 output (no gradient); a small fraction die during training   |
| **The 2012 breakthrough** | ReLU + GPU compute made 8-layer networks trainable (AlexNet)                     |

> **Next up:** [LossFunctions.md →](LossFunctions.md)  
> How we measure how wrong the forward pass was, and why that number drives
> everything else.
