<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Neural Networks: A First Look](#neural-networks-a-first-look)
  - [What a Neural Network Is](#what-a-neural-network-is)
  - [The Building Block: One Neuron](#the-building-block-one-neuron)
    - [A neuron with 3 inputs](#a-neuron-with-3-inputs)
    - [What the weights and bias actually do](#what-the-weights-and-bias-actually-do)
  - [A Layer](#a-layer)
  - [The Forward Pass](#the-forward-pass)
    - [Layer 1 (2 neurons)](#layer-1-2-neurons)
    - [Layer 2 (1 neuron)](#layer-2-1-neuron)
  - [What Happens to the Inputs at Each Stage](#what-happens-to-the-inputs-at-each-stage)
  - [What's Missing From This Picture](#whats-missing-from-this-picture)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Neural Networks: A First Look

> **File 1 of 2** · [Next: Weights.md →](Weights.md)

## What a Neural Network Is

A neural network is a **function you can tune**. You give it numbers in, it
gives you numbers out. The "tuning" is the part we'll cover in later files. For
now, just understand the shape:

```text
[inputs] → [layer 1] → [layer 2] → ... → [layer N] → [outputs]
```

That's the whole thing. A stack of layers, each one doing a simple calculation
on the numbers it receives from the layer before it. No loops, no feedback.
Information flows one direction, left to right.

## The Building Block: One Neuron

A **neuron** (also called a "node") does exactly one thing:

> Multiply each input by its corresponding weight, add them all up, add a bias.

Here's a concrete example.

### A neuron with 3 inputs

Suppose a neuron receives three numbers: `x₁ = 5`, `x₂ = -2`, `x₃ = 1`.

It has **3 weights** (one per input connection) and **1 bias**:

| Parameter | Value | Role                                                            |
|-----------|-------|-----------------------------------------------------------------|
| `w₁`      | 0.3   | "How much does input 1 matter?"                                 |
| `w₂`      | -1.2  | "How much does input 2 matter?" (negative = opposite direction) |
| `w₃`      | 0.8   | "How much does input 3 matter?"                                 |
| `b`       | -1.0  | A fixed offset, added once at the end                           |

The neuron computes:

```text
output = (5 × 0.3) + (-2 × -1.2) + (1 × 0.8) + (-1.0)
       =  1.5       +   2.4        +  0.8      - 1.0
       =  3.7
```

That's the neuron's entire job. Three multiplications, three additions, one more
addition. The output `3.7` gets passed to the next layer.

### What the weights and bias actually do

- **Weight** (`wₙ`): scales the *n*-th input. A weight of 0.3 says "this input
  is somewhat important." A weight of -1.2 says "this input is important, but it
  pushes the output in the opposite direction." A weight of 0 says "ignore this
  input entirely."
- **Bias** (`b`): shifts the whole thing up or down. Without it, every neuron
  would be forced to output 0 when all inputs are 0. The bias lets the neuron
  "start" from a non-zero baseline.

Think of it geometrically (in the simplest 2D case with one input): `y = wx + b`
is a line. The weight is the **slope**, the bias is where the line **crosses the
y-axis**. With more inputs, it becomes a tilted plane (or a tilted surface in
higher dimensions), but the idea is the same.

## A Layer

A **layer** is a row of neurons, all doing the same kind of calculation, each
with its own set of weights and biases.

If a layer has **4 neurons**, and each neuron receives **3 inputs**, then that
layer has:

- 4 × 3 = **12 weights**
- 4 × 1 = **4 biases**
- 4 output numbers (one per neuron)

The layer's job: take 3 numbers in, produce 4 numbers out.

```text
     ┌─→ neuron A (w₁,w₂,w₃, b) ─→ output A
x₁ ──┤
x₂ ──┼─→ neuron B (w₄,w₅,w₆, b) ─→ output B
     ├─→ neuron C (w₇,w₈,w₉, b) ─→ output C
x₃ ──┤
     └─→ neuron D (w₁₀,w₁₁,w₁₂, b) ─→ output D
```

Every neuron in the layer receives **all** inputs from the previous layer. This
is called a **fully connected** (or "dense") layer.

## The Forward Pass

The **forward pass** is just: feed the inputs into layer 1, take its outputs,
feed those into layer 2, and so on until you reach the final layer.

Here's a tiny 2-layer network with concrete numbers:

**Architecture:** 3 inputs → 2 neurons in layer 1 → 1 neuron in layer 2 → 1
output

**Inputs:** `x₁ = 2`, `x₂ = 1`, `x₃ = -1`

### Layer 1 (2 neurons)

**Neuron A** (weights: 0.5, -0.3, 1.0; bias: 0.1):

```text
output_A = (2 × 0.5) + (1 × -0.3) + (-1 × 1.0) + 0.1
         =  1.0      - 0.3        - 1.0        + 0.1
         = -0.2
```

**Neuron B** (weights: -0.7, 0.4, 0.2; bias: -0.5):

```text
output_B = (2 × -0.7) + (1 × 0.4) + (-1 × 0.2) + (-0.5)
         =  -1.4      + 0.4       - 0.2        - 0.5
         =  -1.7
```

Layer 1's output: `[-0.2, -1.7]`

### Layer 2 (1 neuron)

This neuron receives the two outputs from layer 1 as its inputs.

**Neuron C** (weights: 1.2, -0.6; bias: 0.3):

```text
output_C = (-0.2 × 1.2) + (-1.7 × -0.6) + 0.3
         =  -0.24        +  1.02        + 0.3
         =  1.08
```

**Final output: 1.08**

That's the entire forward pass. Two layers, three neurons, a handful of
multiplications and additions. A real LLM does the same thing, but with 96
layers, 4,096 neurons per layer, and 128,256 possible output values.

## What Happens to the Inputs at Each Stage

| Stage            | What the "inputs" are                                                                |
|------------------|--------------------------------------------------------------------------------------|
| Entering layer 1 | Your raw data (pixel values, token IDs converted to vectors, sensor readings, etc.)  |
| Entering layer 2 | The outputs of layer 1's neurons                                                     |
| Entering layer 3 | The outputs of layer 2's neurons                                                     |
| ...              | Always: the outputs of the previous layer                                            |
| Final output     | The network's prediction (a number, a probability distribution, a class label, etc.) |

The original input only ever touches layer 1. After that, each layer only sees
what the layer before it produced. This is what "depth" means: the network
builds up increasingly abstract representations by chaining simple
transformations.

## What's Missing From This Picture

This file deliberately leaves out two things that you'll encounter in the next
files:

1. **Activation functions** — a non-linear step applied to each neuron's output
   *before* it's passed to the next layer. Without it, stacking layers is
   mathematically pointless (they'd all collapse into one). You'll see why
   in [Backpropagation.md](Backpropagation.md).

2. **How the weights get their values** — right now I just picked numbers like
   0.3 and -1.2. In reality, they start as random values and get adjusted
   billions of times by a process called gradient descent. That's the subject
   of [LossFunctions.md](LossFunctions.md)
   through [GradientDescentAndOptimizers.md](GradientDescentAndOptimizers.md).

For now, just hold the mental model: **a network is a stack of layers, each
layer is a row of neurons, each neuron does a weighted sum plus a bias, and the
output of one layer becomes the input of the next.**

## Quick Reference

| Term                | What it is                                                            |
|---------------------|-----------------------------------------------------------------------|
| **Neuron / node**   | One unit that computes a weighted sum + bias                          |
| **Weight**          | A learned number that scales one input connection                     |
| **Bias**            | A learned constant added once per neuron                              |
| **Layer**           | A group of neurons that all receive the same inputs                   |
| **Forward pass**    | Running inputs through all layers, left to right                      |
| **Fully connected** | Every neuron in a layer receives every output from the previous layer |
| **Depth**           | The number of layers stacked                                          |

> **Next up:** [Weights.md →](Weights.md) — what weights are, how they're
> initialized, and why their specific values *are* the model's knowledge.
