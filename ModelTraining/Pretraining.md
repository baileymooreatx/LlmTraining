<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Pre-training](#pre-training)
  - [The Task](#the-task)
  - [Why This Simple Task Teaches So Much](#why-this-simple-task-teaches-so-much)
  - [The Training Loop (Step by Step)](#the-training-loop-step-by-step)
  - [Scale](#scale)
  - [What You Get: A "Base Model"](#what-you-get-a-base-model)
  - [What Happens to the Weights During Training](#what-happens-to-the-weights-during-training)
  - [Why Pretraining Is So Expensive (and Why You Only Do It Once)](#why-pretraining-is-so-expensive-and-why-you-only-do-it-once)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Pre-training

> **File 7 of 15** · [← Back: Tokenization and Data](TokenizationAndData.md) · 
> [Next: Supervised Fine Tuning →](SupervisedFineTuning.md)

## The Task

Pretraining is the process of taking a randomly initialized network and running
the full training loop (forward pass → loss → backprop → update) over
**trillions of tokens** of text until the network learns to predict the next
token well.

The task is deceptively simple:

> Given the first N tokens of a sequence, predict the (N+1)-th token.

That's it. No human labels. No "here's the correct answer." The text is its own
answer key. If the training text is "The cat sat on the mat," then after seeing
"The cat sat on the," the correct prediction is "mat." The model never needs to
be told that.

## Why This Simple Task Teaches So Much

You might think "predicting the next word" is a trivial task. It's not. To
predict the next token well, the model has to implicitly learn:

- **Grammar and syntax** — "The cat sat" → next is likely "on", not "banana"
- **Facts** — "The capital of France is" → next is "Paris"
- **Reasoning** — "If all humans are mortal and Socrates is a human, then
  Socrates is" → next is "mortal"
- **Code** — `for i in range(10):` → next is likely `    print(i)`
- **Style and tone** — a legal document continues differently than a poem
- **World knowledge** — "Water boils at" → "100"

The model isn't explicitly taught any of these. It discovers them as shortcuts
for predicting the next token. Learning grammar is *useful* for prediction, so
gradient descent finds it. Learning that Paris is the capital of France is
*useful* for completing the sentence, so gradient descent finds that too. The
task is simple; the solution space is not.

## The Training Loop (Step by Step)

Here's what happens in one iteration of the loop:

```text
1. SAMPLE A BATCH
   Take 1,024 sequences of text (each ~8,192 tokens long).
   Total: ~8.4 million tokens in this batch.

2. FORWARD PASS
   Feed each sequence through the network.
   At every position, the network produces a probability
   distribution over the 128,256-token vocabulary.
   (Position 1 predicts token 2, position 2 predicts token 3, etc.)

3. COMPUTE LOSS
   For each position, look at the probability the network
   assigned to the ACTUAL next token.
   Loss = average of -log(p_correct) across all positions in the batch.
   One number.

4. BACKPROPAGATE
   Compute the gradient of that loss with respect to every
   weight in the network (billions of them).

5. UPDATE (AdamW)
   Nudge every weight slightly in the direction that
   would reduce the loss.

6. REPEAT
   Go back to step 1 with a new batch.
```

That's the entire algorithm. No tricks, no special cases. Just that loop,
running continuously.

## Scale

The numbers are hard to wrap your head around, so here are some concrete
anchors:

| Quantity           | Llama 3 8B   | Llama 3 70B  | Llama 3 405B |
|--------------------|--------------|--------------|--------------|
| Parameters         | 8 billion    | 70 billion   | 405 billion  |
| Training tokens    | ~15 trillion | ~15 trillion | ~15 trillion |
| GPUs (NVIDIA H100) | ~2,000       | ~16,000      | ~16,000+     |
| Training time      | ~2 months    | ~3–4 months  | ~4–5 months  |
| Energy consumed    | ~1 GWh       | ~5 GWh       | ~15+ GWh     |
| Cost (estimated)   | ~$2M         | ~$10M        | ~$50M+       |

For reference: 15 trillion tokens is roughly **3,000× the entire English
Wikipedia**, or about **10,000 books per second** if you read continuously for
the duration of training.

The reason it takes so long: each token requires a forward pass AND a backward
pass through the entire network. 15 trillion tokens × 2 passes × (billions of
multiply-add operations per pass) = an astronomical number of floating-point
operations. The only way to do it is to parallelize across thousands of GPUs,
each handling a slice of the computation.

## What You Get: A "Base Model"

After pretraining is complete, you have what's called a **base model**. It can:

- Continue any text coherently (give it the first line of a poem, it writes the
  next line)
- Fill in blanks (give it "The capital of Japan is ___", it outputs "Tokyo")
- Generate code, translate between languages, do arithmetic

It **cannot**:

- Follow instructions ("Summarize the following in 3 bullet points" → it ignores
  the instruction and just keeps writing)
- Refuse harmful requests (it has no concept of "I should not help with that")
- Have a conversation (it doesn't know it's supposed to be an assistant)

The base model is a **text completion engine**, not a chatbot. It's been trained
to continue text, not to respond to a user. That's what the next stage
(Supervised Fine-Tuning) fixes.

## What Happens to the Weights During Training

The weights start as small random numbers (initialized as described in
Weights.md). Over the course of training:

- **Early (first 10%):** The model learns basic grammar, word associations, and
  the structure of the training data. Loss drops rapidly from ~11.7 to ~4.0.
- **Middle (10–70%):** The model builds up factual knowledge, reasoning
  patterns, and multi-step logic. Loss drops more slowly, from ~4.0 to ~2.5.
- **Late (70–100%):** The model refines its predictions, sharpens rare facts,
  and smooths out inconsistencies. Loss creeps from ~2.5 to ~2.0–2.2.

The loss curve is monotonically decreasing (with small wiggles from
batch-to-batch noise). There's no point where the model "suddenly understands"
something. It's a continuous, gradual sharpening of probabilities.

## Why Pretraining Is So Expensive (and Why You Only Do It Once)

Pretraining consumes **98–99% of the total compute** for building a model. SFT
and alignment together use the remaining 1–2%. This is why:

- Open-weight releases are feasible: the expensive part is done, and users can
  do their own cheap fine-tuning on top
- Companies can't just "retrain" every time they want a small improvement — they
  have to do SFT/alignment instead
- The training data mix is a one-shot decision: if you didn't include enough
  code in your corpus, you can't add it later without retraining from scratch

## Quick Reference

| Term                      | What it is                                                                  |
|---------------------------|-----------------------------------------------------------------------------|
| **Pretraining**           | The initial training phase: next-token prediction over trillions of tokens  |
| **Base model**            | The output of pretraining: a text completion engine, not a chatbot          |
| **Next-token prediction** | The task: given tokens 1..N, predict token N+1                              |
| **Training tokens**       | Total number of tokens the model sees during pretraining (~15T for Llama 3) |
| **Loss during training**  | Drops from ~11.7 (random) to ~2.0–2.5 (trained)                             |
| **Compute share**         | 98–99% of total model-building cost                                         |
| **What it teaches**       | Grammar, facts, reasoning, code, style — all implicitly                     |
| **What it doesn't teach** | Following instructions, being an assistant, refusing harm                   |

> **Next up:** [Supervised Fine Tuning →](SupervisedFineTuning.md)  
> How a base model is turned into an assistant that follows instructions.
