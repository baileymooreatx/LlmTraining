<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Weights and the Forward Pass](#weights-and-the-forward-pass)
  - [What a Neural Network Actually Is](#what-a-neural-network-actually-is)
  - [The Building Block: One Neuron](#the-building-block-one-neuron)
  - [Weights vs. Biases vs. Parameters](#weights-vs-biases-vs-parameters)
  - [Layers and the Forward Pass](#layers-and-the-forward-pass)
  - [Activation Functions](#activation-functions)
    - [ReLU (Rectified Linear Unit)](#relu-rectified-linear-unit)
    - [Other common activations](#other-common-activations)
  - [Why Depth Matters](#why-depth-matters)
  - [What the Forward Pass Produces (for an LLM)](#what-the-forward-pass-produces-for-an-llm)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Weights and the Forward Pass

> **File 2 of 15** · [← Back to Model Training](ModelTraining.md) 
> · [Next: Activation Functions →](ActivationFunctions.md)

## What a Neural Network Actually Is

A [neural network](NeuralNetwork.md) is a **function made of numbers**. You feed 
in numbers (tokens, pixels, etc.), and it spits out numbers (a probability 
distribution over the next token, a class label, etc.). The "brain" of the 
function is a set of **parameters** — the weights and biases.

There is no logic, no if/else, no rules. Just arithmetic: multiply, add, clamp.
Everything the model "knows" is encoded in the specific values of those numbers.

## The Building Block: One Neuron

A single neuron does three things:

```
output = activation( (x₁ × w₁) + (x₂ × w₂) + ... + (xₙ × wₙ) + b )
```

| Component         | What it is                         | Role                                                                     |
|-------------------|------------------------------------|--------------------------------------------------------------------------|
| `x₁...xₙ`         | Inputs from the previous layer     | The signals arriving at this neuron                                      |
| `w₁...wₙ`         | **Weights**                        | How much each input matters (can be negative)                            |
| `b`               | **Bias**                           | A fixed offset added after the sum                                       |
| `activation(...)` | A non-linear function (e.g., ReLU) | Prevents the whole network from collapsing into a single linear function |

**Key point:** the weights are the *learned* parameters. The architecture (how
many neurons, how they're connected) is fixed before training starts. Training
only changes the numbers.

## Weights vs. Biases vs. Parameters

| Term               | What it does                                                | Learned? |
|--------------------|-------------------------------------------------------------|----------|
| **Weight**         | Multiplies an input signal                                  | Yes      |
| **Bias**           | Adds a constant offset                                      | Yes      |
| **Parameter**      | Umbrella term: all weights + biases + normalization stats   | Yes      |
| **Hyperparameter** | Set *before* training (learning rate, batch size, # layers) | No       |

A "7B parameter" model has ~7 billion of these numbers. At 16-bit precision,
that's ~14 GB of data. The model *is* those numbers.

## Layers and the Forward Pass

A network is a stack of **layers**. Each layer takes the outputs of the previous
layer as its inputs.

```
Input → [Layer 1]  →   [Layer 2] → ... → [Layer N] → Output
      4096 neurons   4096 neurons                    128,256 logits
```

The **forward pass** is just: feed the input into layer 1, take its output, feed
it into layer 2, and so on until you reach the final output. No feedback, no
loops. It's a one-way pipeline.

For an LLM specifically:

1. **Input:** a sequence of token IDs (e.g., `[50256, 279, 1212, ...]`)
2. **Embedding layer:** converts each token ID into a dense vector (e.g., a
   4096-dimensional list of numbers)
3. **N transformer blocks** (96 in Llama 3 70B): each block does attention + a
   feed-forward network, both using learned weights
4. **Output layer:** projects the final hidden state onto the vocabulary →
   128,256 raw scores called **logits**
5. **Softmax:** converts logits into probabilities that sum to 1

That's the entire forward pass. One direction, no backtracking.

## Activation Functions

Without a non-linear activation, stacking layers is mathematically pointless. N
layers of linear transforms collapse into a single linear transform. The
[activation function](ActivationFunctions.md) breaks that linearity.

### ReLU (Rectified Linear Unit)

```
f(x) = max(0, x)
```

- Passes positive values through unchanged
- Zeros out everything negative
- Derivative is 1 for x > 0, 0 for x < 0 (no saturation → gradients flow)

This is what made deep networks trainable in 2012 (AlexNet). Before ReLU,
sigmoid/tanh activations saturated and gradients vanished through many layers.

### Other common activations

| Function         | Formula                   | Where you'll see it           |
|------------------|---------------------------|-------------------------------|
| **GELU**         | `x · Φ(x)` (smooth ReLU)  | Transformers (GPT, Llama)     |
| **SiLU / Swish** | `x · sigmoid(x)`          | Some newer architectures      |
| **Tanh**         | `(eˣ − e⁻ˣ) / (eˣ + e⁻ˣ)` | Older RNNs, output layers     |
| **Sigmoid**      | `1 / (1 + e⁻ˣ)`           | Binary classification outputs |

Modern LLMs use **GELU** (or the faster approximation **SwiGLU**) in their
feed-forward sublayers, and **softmax** at the final output.

## Why Depth Matters

Each layer can learn to represent features at a different level of abstraction:

```
Layer 1:  "I see an edge here"
Layer 2:  "I see a corner"
Layer 3:  "I see an eye"
...
Layer 96: "This is a cat"
```

More layers = more compositional steps = more complex patterns the network can
represent. But depth only helps if gradients can flow back through all those
layers during training (which is what ReLU and other non-saturating activations
enable. This is discussed in [Backpropagation](Backpropagation.md)).

## What the Forward Pass Produces (for an LLM)

Given the input tokens, the forward pass produces:

- **Hidden states:** a vector at every position in the sequence (these are what
  attention and the feed-forward layers operate on)
- **Logits:** one vector of size `vocab_size` at the final position (raw scores
  for each possible next token)
- **Probabilities:** the softmax of those logits (e.g., "next token is 'the'
  with 0.42, 'a' with 0.15, ...")

That probability distribution is what the **loss function** will compare against
the actual next token. See the next topic, [LossFunctions.md](LossFunctions.md).

## Quick Reference

| Concept      | One-line summary                                              |
|--------------|---------------------------------------------------------------|
| Weight       | A learned number that scales an input signal                  |
| Bias         | A learned constant added after the weighted sum               |
| Layer        | A group of neurons that all share the same connection pattern |
| Forward pass | Input → layer 1 → layer 2 → ... → output (one direction)      |
| Activation   | A non-linear function that prevents layers from collapsing    |
| Logits       | The raw output scores before normalization                    |
| Depth        | Number of layers; more = more complex representations         |

> **Next up:** [Loss Functions →](LossFunctions.md)  
> How we measure how wrong the forward pass was.
