<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Model Training](#model-training)
  - [Stages](#stages)
    - [1. Data Collection & Cleaning](#1-data-collection--cleaning)
    - [2. Pre-training](#2-pre-training)
    - [3. Mid-Training (newer, ~2024 onward)](#3-mid-training-newer-2024-onward)
    - [4. Supervised Fine-Tuning (SFT)](#4-supervised-fine-tuning-sft)
    - [5. Alignment / Preference Optimization](#5-alignment--preference-optimization)
  - [Cost Distribution](#cost-distribution)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Model Training  

> **File 1 of 15** · [Next: Weights and Forward Pass 
> →](WeightsAndForwardPass.md)

LLM training is a **multi-stage process** that transforms a 
[neural network](NeuralNetwork.md) from random parameters into a capable 
language model. The core pipeline has three main phases:

| **Phase**                                                    | **What happens**                                                                                                                                                                                                                      | **Data used**                                                         |
|:-------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------|
| [Pre-training](Pretraining.md)                               | The model learns to **predict the next token** in a sequence via self-supervised learning. It acquires grammar, facts, reasoning patterns, and world knowledge.                                                                       | Trillions of tokens from books, web pages, code repos, articles, etc. |
| [Supervised Fine-Tuning](SupervisedFineTuning.md) (SFT)      | The pre-trained model is trained on curated prompt–response pairs so it learns to **follow instructions** and act as an assistant rather than just continuing text.                                                                   | Tens of thousands to hundreds of thousands of high-quality examples   |
| [Reinforcement Learning from Human Feedback](RLHF.md) (RLHF) | A **reward model** is trained on human rankings of responses, then used to fine-tune the LLM (often via [PPO](ProximalPolicyOptimization.md)) to produce outputs that are more **helpful, safe, and aligned** with human preferences. | Human preference rankings / verifiable rewards                        |

**Key technical details:**

- **Architecture:** Most LLMs use the **transformer** architecture, with
  self-attention mechanisms that let the model weigh relationships between all
  tokens in a sequence.
- **Tokenization:** Raw text is split into subword units (e.g., via Byte Pair
  Encoding) and converted into numerical vectors (embeddings) before training.
- **Optimization:** The model repeatedly predicts the next token, compares its
  prediction to the actual token (computing a loss), and updates its billions of
  parameters via **backpropagation** and gradient descent.
- **Scale:** Training requires **hundreds to thousands of GPUs/TPUs** working in
  coordinated clusters, with techniques like mixed-precision arithmetic,
  gradient checkpointing, and data/model parallelism to manage memory and
  throughput.
- **Compute cost:** Training a frontier LLM can take weeks or months and consume
  millions of GPU-hours, making it one of the most expensive ML tasks in
  existence.

## Stages

The overall flow is: **Raw text → Clean & tokenize → Pre-train (next-token
prediction) → Fine-tune (instruction following) → RLHF (human alignment) →
Deploy.**

Training an LLM means repeatedly adjusting billions of [weights](Weights.md) so
the model's predictions get progressively better. The process has several
sequential stages.

### 1. Data Collection & Cleaning

Raw text is scraped from the web, books, code repositories, and academic papers.
It's then deduplicated, filtered for quality (often using a classifier), and
split into a domain mix. For example, Llama 3's pretraining mix was roughly 50%
general knowledge, 25% math/reasoning, 17% code, 8% multilingual.

### 2. Pre-training

The model's core task is **next-token prediction**: given a sequence of tokens,
predict the next one. This is repeated over trillions of tokens (Llama 3 405B
used ~15 trillion), with a gradient-descent loop:   

forward pass → compute loss → backpropagate → update weights

- **Scale:** 2,000–16,000+ interconnected GPUs for months
- **Result:** a "base model" that can continue any text coherently but won't
  follow instructions. Ask it to summarize, and it may just keep writing the
  document.  

### 3. Mid-Training (newer, ~2024 onward)

A relatively new stage inserted between pre-training and post-training. The 
model is fed a smaller, higher-quality corpus (upweighted math, code, long 
documents) using the same next-token loss but at a decaying learning rate. This 
sharpens domain skills and extends context to 128K–256K tokens. Llama 4 uses 
synthetic reasoning data here.

### 4. Supervised Fine-Tuning (SFT)

The model is trained on 50K–200K human-written (instruction → ideal response)
pairs. The loss is computed only on the response tokens, teaching the model the
*format* of being an assistant: answering questions, following structure,
refusing harmful requests.  

### 5. Alignment / Preference Optimization

This is where the model learns what humans *prefer*, not just what's
grammatically correct. Several methods exist:

| Method                                                     | How it works                                                                                   | Trade-off                                                        |
|------------------------------------------------------------|------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| **[RLHF](RLHF.md)** ([PPO](ProximalPolicyOptimization.md)) | Train a reward model on human comparisons → use Reinforcement Learning to maximize that reward | Most flexible but requires 4 models in GPU memory simultaneously |
| **[DPO](DirectPreferenceOptimization.md)**                 | Directly optimize on (chosen, rejected) pairs; no separate reward model                        | Simpler, now dominant in open-source training                    |
| **[RLVR](MidTrainingAndRLVR.md)**                          | Reward comes from an automatic verifier (unit test, proof checker, math answer)                | Best for math/code; enabled DeepSeek-R1's emergent reasoning     |

A [KL-divergence](KL-Divergence.md) penalty in all Reinforcement Learning 
variants prevents the model from drifting too far from its SFT starting point.

## Cost Distribution

Pretraining consumes **98–99%** of the total compute budget. SFT and alignment
together use the remaining 1–2%, which is why open-weight releases are
feasible. The expensive part is done, and users can do their own cheap
fine-tuning on top.

The overall picture: pre-training builds *knowledge*, SFT builds *behavior*, and
alignment builds *judgment*. Each stage reuses the same fundamental mechanism,
adjusting weights via gradient descent, but on different data with different
objectives.

> **Next up:** [Weights and Forward Pass →](WeightsAndForwardPass.md)  
> How the model works  
