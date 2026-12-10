<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Weights](#weights)
  - [What a weight actually is](#what-a-weight-actually-is)
  - [What a layer is](#what-a-layer-is)
  - [What a forward pass is](#what-a-forward-pass-is)
  - [Why the activation function matters](#why-the-activation-function-matters)
  - [Why depth gives you power](#why-depth-gives-you-power)
  - [The one thing to remember](#the-one-thing-to-remember)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Weights

> **File 2 of 2** · [← Back: Neural Network](NeuralNetwork.md)  

In a neural network, **weights** are the numerical parameters that determine how
strongly one neuron's output affects the next. They are the model's learned
"knowledge" — every capability (grammar, reasoning, factual associations) is
encoded in the specific values of billions of these numbers.

**How they work:**

Each neuron multiplies its inputs by corresponding weights, sums them, adds a
bias, and passes the result through an activation function:

```text
output = (x₁ × w₁) + (x₂ × w₂) + ... + bias
```

- A **large positive** weight amplifies that input's influence
- A **negative** weight inverts it
- A weight **near zero** effectively ignores that input

**How they're learned:**

1. Weights start as small random values (predictions are noise)
2. The model makes a prediction → a loss function scores how wrong it was
3. **Backpropagation** computes how much each weight contributed to the error
4. An optimizer (e.g., Adam) nudges every weight slightly to reduce the error
5. Repeat millions/billions of times

**Key distinctions:**

| Term               | Meaning                                                                        |
|--------------------|--------------------------------------------------------------------------------|
| **Weight**         | A parameter that *multiplies* a signal                                         |
| **Bias**           | A parameter that *adds* an offset                                              |
| **Parameter**      | Umbrella term for all learned numbers (weights + biases + normalization stats) |
| **Hyperparameter** | Set *before* training (learning rate, batch size); not learned                 |

**Practical scale:** A 7-billion-parameter model stored at 16-bit precision
needs ~14 GB just to hold its weights. That's why "open-weight" models like
Llama publish multi-gigabyte files — those files *are* the model. The weights
are not a compressed or lossy representation of something more readable
underneath; they are the model itself.

> I visualize it like a fabric because for each neuron y = wx + B, which is the 
> equation for a line. I imagine the mesh formed by the neurons with each 
> neuron having its own slope.

## What a weight actually is

A weight is just a number. That's it. It's a multiplier.

Imagine a neuron (one "unit" in the network) that receives 3 inputs: `x₁ = 5`,
`x₂ = -2`, `x₃ = 1`. It has 3 corresponding weights: `w₁ = 0.3`, `w₂ = -1.2`,
`w₃ = 0.8`.

The neuron multiplies each input by its weight and adds them up:

```text
(5 × 0.3) + (-2 × -1.2) + (1 × 0.8) = 1.5 + 2.4 + 0.8 = 4.7
```

Then it adds a **bias** (another learned number, say `b = -1`):

```text
4.7 + (-1) = 3.7
```

Then it runs that through an **activation function** (a rule like "if the number
is positive, keep it; if negative, make it zero"). That's the neuron's output,
which gets passed to the next layer.

So a weight's entire job is: **how much does this input matter?** A weight of
0.3 says "this input is somewhat important." A weight of -1.2 says "this input
is important, but it pushes the output in the opposite direction." A weight of 0
says "ignore this input entirely."

## What a layer is

A **layer** is just a bunch of neurons that all do the same kind of calculation,
each with their own set of weights. If a layer has 4,096 neurons and each one
receives 4,096 inputs, that layer has about 16 million weights.

A network is just layers stacked on top of each other. Layer 1's outputs become
Layer 2's inputs, and so on.

## What a forward pass is

A **forward pass** is just: "run the input through all the layers, one after
another, and get an answer out the other side."

For an LLM specifically:

1. You type "The cat sat on the" → that gets converted into a sequence of token
   numbers
2. Those numbers go into Layer 1 → out the other side
3. The result goes into Layer 2 → out the other side
4. ...repeat for all 96 layers...
5. The final layer spits out **128,256 numbers** (one for every word in the
   model's vocabulary)

Those 128,256 numbers are called **logits**. They're raw scores — "how likely is
each word to come next?" You then normalize them (divide by their sum) to get
actual probabilities: maybe "the" gets 0.42, "a" gets 0.15, "mat" gets 0.03,
etc.

That's the entire forward pass. One direction. No feedback. In and out.

## Why the activation function matters

Here's a subtle but critical point: if every layer just did "multiply and add"
with no activation function in between, then stacking 96 layers would be
mathematically identical to stacking 1. You'd never get more power from more
depth.

The activation function (like ReLU: "keep positives, zero out negatives")
**breaks the linearity**. It's what makes each layer able to learn something
genuinely new rather than just re-scaling what the previous layer already
computed.

## Why depth gives you power

Think of it like a factory assembly line:

- Layer 1 learns to detect simple patterns (edges in an image, syllables in
  text)
- Layer 2 combines those into slightly more complex patterns (corners, words)
- Layer 3 combines *those* (shapes, phrases)
- ...
- Layer 96 is dealing with very abstract, high-level representations (sentiment,
  logic, factual associations)

No single layer can do all that. You need many layers, each building on the
previous one. That's why "deep" networks are powerful — it's the *composition*
of many simple transformations.

## The one thing to remember

The forward pass is **dumb**. It just multiplies and adds. It has no idea if
it's right or wrong. It's just a function: in → out. The "intelligence" comes
from the *specific values* of the weights, which were shaped by billions of
gradient descent steps (that's what the next files cover). The forward pass is
just "using" the model. Training is "building" it.
