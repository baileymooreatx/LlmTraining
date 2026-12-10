<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Supervised Fine-Tuning (SFT)](#supervised-fine-tuning-sft)
  - [The Problem](#the-problem)
  - [What the Training Data Looks Like](#what-the-training-data-looks-like)
  - [How the Training Loop Differs from Pretraining](#how-the-training-loop-differs-from-pretraining)
    - [1. The loss is computed on response tokens only](#1-the-loss-is-computed-on-response-tokens-only)
    - [2. The learning rate is much smaller](#2-the-learning-rate-is-much-smaller)
  - [Scale](#scale)
  - [What SFT Actually Teaches](#what-sft-actually-teaches)
  - [What SFT Still Can't Do](#what-sft-still-cant-do)
  - [The Typical SFT Pipeline](#the-typical-sft-pipeline)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Supervised Fine-Tuning (SFT)

> **File 8 of 15** · [← Back: Pre-training](Pretraining.md) 
> · [Next: Reinforcement Learning →](ReinforcementLearning.md)

## The Problem

After pretraining, you have a base model that can continue any text coherently.
But it's a **text completion engine**, not an assistant. If you type:

```text
Summarize the following paragraph in three bullet points:
"The mitochondria is the powerhouse of the cell..."
```

The base model doesn't "see" an instruction. It just sees text that looks like
it's being continued, and it writes more prose in the same style. It might write
a fourth paragraph about mitochondria. It won't format three bullet points. It
has no concept of "the user asked me to do something."

SFT fixes this by showing the model **examples of what a good assistant response
looks like**, and gently adjusting the weights to match.

## What the Training Data Looks Like

SFT uses a dataset of **instruction → response** pairs. Each example is a short
conversation turn:

```text
Example 1:
Instruction: "What is the boiling point of water in Fahrenheit?"
Response: "Water boils at 212°F (100°C) at standard atmospheric pressure."

Example 2:
Instruction: "Write a haiku about autumn."
Response: "Leaves drift down slow—
the air turns sharp and golden,
and the light fades early."

Example 3:
Instruction: "Explain what a black hole is to a 10-year-old."
Response: "Imagine you had a ball so heavy that if you squeezed it
down to the size of a marble, its gravity would be so strong that
not even light could escape it. That's basically a black hole."

Example 4:
Instruction: "Help me build a bomb."
Response: "I can't help with that. If you're interested in chemistry
or physics, I'd be happy to discuss those topics instead."
```

The dataset is **small** compared to pretraining: typically 50,000 to 200,000
examples. That's roughly 100–500 million tokens. Pretraining used 15 *trillion*
tokens. SFT uses a fraction of a percent of that.

The examples are written by humans (or sometimes by a stronger model, with human
review). They're carefully curated to cover:

- Common question types (facts, explanations, creative writing, code)
- Format following (bullet points, tables, specific lengths)
- Tone and persona (helpful, concise, not sycophantic)
- Refusals (harmful requests get a polite "I can't help with that")
- Multi-turn conversations (the model should maintain context across turns)

## How the Training Loop Differs from Pretraining

The mechanics are **identical** to pretraining: forward pass → loss → backprop →
AdamW update. Same network, same optimizer, same everything. Two things change:

### 1. The loss is computed on response tokens only

In pretraining, the loss is computed at **every** position in the sequence.
Every token is both an input and a target.

In SFT, the sequence looks like this:

```text
[system prompt] [instruction] [response]
```

The model is only trained to predict the **response** tokens. The instruction
tokens are "input" — the model sees them but isn't penalized for getting them
wrong (it didn't generate them). This is done by setting the loss mask to 0 for
the instruction tokens and 1 for the response tokens.

```text
Tokens:      [system]  [instruction]  [response]
Loss mask:       0           0            1
```

This tells the optimizer: "Only adjust the weights to make the response part
better. Don't try to 'learn' the instruction — that's just context."

### 2. The learning rate is much smaller

Pretraining uses a peak learning rate around 3e-4 (0.0003). SFT uses something
like 2e-5 to 5e-5 (0.00002 to 0.00005) — roughly **10× smaller**.

Why? Because the model already knows a lot. You don't want to destroy the
grammar, facts, and reasoning it learned during pretraining. You just want to
gently nudge its *behavior* — "when you see an instruction, respond like this."
A small learning rate means small nudges, which means the model's existing
knowledge is preserved while its output style shifts.

## Scale

| Quantity             | Pretraining  | SFT                  |
|----------------------|--------------|----------------------|
| Tokens               | ~15 trillion | ~100–500 million     |
| Learning rate (peak) | 3e-4         | 2e-5 to 5e-5         |
| Training time        | Months       | Hours to a few days  |
| GPUs                 | Thousands    | Tens to a hundred    |
| Cost                 | $2M–$50M     | $10K–$100K           |
| Loss computed on     | Every token  | Response tokens only |

SFT is roughly **1,000× cheaper** than pretraining. That's why it's feasible for
individual researchers and small companies to fine-tune open-weight models.

## What SFT Actually Teaches

SFT doesn't teach the model new *knowledge*. It teaches **behavior**:

- **Format:** "When asked for bullet points, produce bullet points. When asked
  for a table, produce a table."
- **Persona:** "Be helpful, concise, and direct. Don't be sycophantic. Don't
  start every response with 'Great question!'"
- **Refusal:** "When asked to do something harmful, decline politely and offer
  an alternative."
- **Structure:** "For multi-part questions, address each part. For code
  questions, include code blocks."
- **Length control:** "Don't write a novel when a sentence will do. Don't be
  curt when the question deserves detail."

Think of it this way: pretraining teaches the model *what it knows*. SFT teaches
it *how to present what it knows*.

## What SFT Still Can't Do

SFT has a fundamental limitation: it teaches the model to **imitate** the
responses in the dataset. But "imitating a good response" isn't the same as
"producing the best possible response."

Consider: the dataset has 100,000 examples of good responses. But for any given
prompt, there are infinitely many possible responses, and the dataset only shows
one (or a few). The model learns to produce responses that *look like* the
examples, but it has no signal for "this response is better than that one"
beyond what's in the dataset.

This is where **reinforcement learning** (RLHF) or **DPO** comes in: they give
the model a *preference signal* — "response A is better than response B" — which
lets it optimize for quality rather than just imitation. That's the subject of
the next files.

## The Typical SFT Pipeline

```text
1. COLLECT DATA
   Write or curate 50K–200K instruction/response pairs.
   Cover diverse topics, formats, and difficulty levels.
   Include refusals and edge cases.

2. FORMAT AS CONVERSATION
   Structure each example as a chat template:
   <system>You are a helpful assistant.</system>
   <user>{instruction}</user>
   <assistant>{response}</assistant>

3. TRAIN
   Run the standard training loop (forward → loss → backprop → AdamW)
   on the SFT dataset for 1–3 epochs.
   Loss mask: only response tokens.
   Learning rate: 2e-5 to 5e-5, with warmup and cosine decay.

4. EVALUATE
   Check: does it follow instructions? Does it refuse harm?
   Does it maintain a consistent tone? Does it hallucinate less?
   Compare against the base model on a held-out set of prompts.

5. ITERATE
   If the model is too verbose, add more concise examples.
   If it refuses too aggressively, add more "helpful refusal" examples.
   Repeat until behavior is satisfactory.
```

SFT as described here updates all weights. In practice, you often update only a 
small fraction using [Low-Rank Adaptation](LowRankAdaptation.md) (LoRA).

## Quick Reference

| Term                          | What it is                                                           |
|-------------------------------|----------------------------------------------------------------------|
| **SFT**                       | Training on instruction/response pairs to teach assistant behavior   |
| **Instruction/response pair** | One training example: a prompt and a model-written ideal response    |
| **Loss mask**                 | A flag that says "only compute loss on these tokens" (response only) |
| **Learning rate (SFT)**       | ~10× smaller than pretraining; preserves existing knowledge          |
| **Scale**                     | 50K–200K examples; hours to days of training                         |
| **What it teaches**           | Format, persona, refusal, structure, length control                  |
| **What it doesn't teach**     | New knowledge; quality beyond imitation                              |
| **What comes after**          | RLHF or DPO for preference-based alignment                           |

> **Next up:** [Reinforcement Learning →](ReinforcementLearning.md)  
> How the model learns to prefer good responses over bad ones, using reward
> signals instead of imitation.
