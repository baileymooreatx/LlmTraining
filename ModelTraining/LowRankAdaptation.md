<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Low-Rank Adaptation (LoRA)](#low-rank-adaptation-lora)
  - [The Problem: Full Fine-Tuning Is Expensive](#the-problem-full-fine-tuning-is-expensive)
  - [The Core Idea](#the-core-idea)
    - [Why this works](#why-this-works)
    - [Concrete numbers](#concrete-numbers)
  - [What "Frozen Base + Adapter" Means Mechanically](#what-frozen-base--adapter-means-mechanically)
  - [The Hyperparameters](#the-hyperparameters)
    - [Choosing the rank](#choosing-the-rank)
  - [QLoRA: LoRA on a Quantized Base](#qlora-lora-on-a-quantized-base)
    - [Why this matters](#why-this-matters)
    - [How 4-bit quantization works (briefly)](#how-4-bit-quantization-works-briefly)
    - [The training loop (identical to LoRA)](#the-training-loop-identical-to-lora)
  - [LoRA vs. QLoRA: When to Use Which](#lora-vs-qlora-when-to-use-which)
  - [What LoRA Does NOT Change](#what-lora-does-not-change)
  - [Merging Adapters for Deployment](#merging-adapters-for-deployment)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Low-Rank Adaptation (LoRA)  

## The Problem: Full Fine-Tuning Is Expensive

Remember from [Supervised Fine Tuning](SupervisedFineTuning.md) that SFT 
updates **every weight** in the network using AdamW. For a 70B model, that 
means:

- 70B weights to store (140 GB at FP16)
- 70B gradients to store (another 140 GB)
- 70B × 2 optimizer states for AdamW (m and v, another 280 GB)
- Activations during the forward/backward pass (hundreds of GB more)

Total GPU memory for full fine-tuning of a 70B model: **~1–2 TB**. That's a
multi-node cluster.

But SFT only needs to change the model's *behavior* (format, tone,
domain-specific phrasing), not its fundamental knowledge. You don't need to move
all 70B parameters. You need to move a small *delta* on top of the existing
weights.

LoRA is the technique that makes that possible.

## The Core Idea

Instead of learning a full update matrix ΔW (same shape as the original weight
matrix W), LoRA learns a **low-rank approximation** of that update:

```text
Full fine-tuning:   W_new = W + ΔW       (ΔW is the same size as W: 4096 × 4096)

LoRA:               W_new = W + A × B    (A is 4096 × r, B is r × 4096, where r << 4096)
```

Where `r` (the **rank**) is a small number, typically 8, 16, or 32.

### Why this works

The key insight: the *change* a fine-tuning task needs is **low-rank**. You're
not reshaping the model's entire knowledge. You're nudging it in a specific
direction (e.g., "respond in a more concise format"). That direction lives in a
small subspace, so a rank-16 approximation captures most of it.

### Concrete numbers

For a weight matrix of shape 4096 × 4096 (one layer in Llama 70B):

| Method           | Parameters stored/updated     | Memory for one layer |
|------------------|-------------------------------|----------------------|
| Full fine-tuning | 4096 × 4096 = **16,777,216**  | 32 MB (FP16)         |
| LoRA, rank 16    | 2 × (4096 × 16) = **131,072** | 0.25 MB (FP16)       |

That's a **128× reduction** in trainable parameters per layer. Across the full
70B model:

|                                          | Full fine-tuning   | LoRA (rank 16)       |
|------------------------------------------|--------------------|----------------------|
| Trainable parameters                     | 70B                | ~0.5B (roughly 0.7%) |
| GPU memory (weights + grads + optimizer) | ~1–2 TB            | ~80–120 GB           |
| Feasible on                              | Multi-node cluster | Single 8×A100 node   |

## What "Frozen Base + Adapter" Means Mechanically

During a LoRA forward pass, the computation at each target layer is:

```text
output = x × W_frozen + x × A × B
         ───────────     ──────────
         original         LoRA "branch"
         (never updated)  (the only thing that trains)
```

- **W_frozen:** the pre-trained weight matrix. Loaded once, never modified. Its
  gradient is set to zero.
- **A and B:** small matrices (the "adapter"). These are the only parameters
  that receive gradients and get updated by AdamW.

At inference time, you have two choices:

1. **Keep them separate:** load W_frozen + A + B at every forward pass. Slight
   overhead (one extra small matrix multiply per layer), but you can swap
   adapters in/out without reloading the base.
2. **Merge them:** compute W_merged = W_frozen + A × B once, then use W_merged
   as a normal weight matrix. Zero inference overhead. This is what most
   production deployments do.

## The Hyperparameters

| Parameter          | Typical value                                                                    | What it does                                                                                                                                 |
|--------------------|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| **Rank (r)**       | 8, 16, or 32                                                                     | Width of the low-rank approximation. Higher = more expressive, more memory. 16 is the sweet spot for most tasks.                             |
| **Alpha**          | 16 or 32                                                                         | Scales the LoRA branch's contribution. The effective learning rate for the adapter is `lr × (alpha / r)`. Typically alpha = r or alpha = 2r. |
| **Dropout**        | 0.05–0.1                                                                         | Applied to the input before multiplying by A. Prevents overfitting on small datasets.                                                        |
| **Target modules** | q_proj, v_proj (minimum); + k_proj, o_proj, gate_proj, up_proj, down_proj (more) | Which weight matrices get LoRA adapters. More modules = more expressive but more parameters.                                                 |

### Choosing the rank

| Rank | Use when                                                                             |
|------|--------------------------------------------------------------------------------------|
| 8    | Very small dataset (< 500 examples), narrow task (e.g., just changing output format) |
| 16   | General purpose; the default starting point                                          |
| 32   | Larger dataset, more complex behavioral change, or the rank-16 model is underfitting |
| 64+  | Rarely needed; at this point you're approaching full fine-tuning in expressiveness   |

## QLoRA: LoRA on a Quantized Base

**QLoRA** (2023, Dettmers et al.) adds one more trick: the frozen base model is
stored in **4-bit quantized** format (NF4) instead of FP16. The LoRA adapters (A
and B) are still trained in FP16/BF16.

### Why this matters

|                                 | LoRA (FP16 base)     | QLoRA (4-bit base)       |
|---------------------------------|----------------------|--------------------------|
| Base model in memory            | 140 GB (70B at FP16) | **35 GB** (70B at 4-bit) |
| Adapter + gradients + optimizer | ~20 GB               | ~20 GB (unchanged)       |
| **Total**                       | **~160 GB**          | **~55 GB**               |
| Feasible on                     | 2× A100-80GB         | **1× A100-80GB**         |

That's the headline: QLoRA lets you fine-tune a 70B model on a **single** 80 GB
GPU. Without QLoRA, you'd need at least 2.

### How 4-bit quantization works (briefly)

The base weights are compressed from 16-bit to 4-bit using **NormalFloat4 (
NF4)**: a data type designed specifically for normally-distributed weight
values. It allocates more precision near zero (where most weights live) and less
precision in the tails. The quality loss is small (typically < 1% degradation on
downstream tasks) because the base model is only used for *inference* during
training — it's never updated, so small quantization errors don't compound.

### The training loop (identical to LoRA)

```text
1. Load base model in 4-bit (frozen, never updated)
2. Initialize LoRA adapters (A, B) in FP16/BF16
3. FORWARD PASS: x → dequantize(W) × x + x × A × B → output
4. LOSS: same as SFT (cross-entropy on response tokens)
5. BACKPROP: gradients flow only to A and B (W is frozen)
6. UPDATE (AdamW): update only A and B
7. REPEAT
```

The only difference from standard LoRA is that step 3 dequantizes W on the fly
(4-bit → FP16) before the matrix multiply. This adds a small compute overhead (~
10–15% slower) but a massive memory saving.

## LoRA vs. QLoRA: When to Use Which

|                          | LoRA                                                  | QLoRA                                                          |
|--------------------------|-------------------------------------------------------|----------------------------------------------------------------|
| **Base model precision** | FP16 or BF16                                          | 4-bit (NF4)                                                    |
| **Memory**               | Higher (base at full precision)                       | ~4× less for the base model                                    |
| **Speed**                | Faster (no dequantization step)                       | ~10–15% slower                                                 |
| **Quality**              | Marginally better (no quantization error in the base) | Negligible difference in practice (< 1%)                       |
| **Hardware requirement** | Multi-GPU for large models                            | Single GPU for models up to ~70B                               |
| **Use when**             | You have the VRAM and want maximum fidelity           | You're memory-constrained or want to fine-tune on a single GPU |

**Rule of thumb:** if you can fit the FP16 base + adapters in your GPU memory,
use LoRA. If you can't, use QLoRA. The quality difference is so small that
memory constraints should drive the decision, not quality.

## What LoRA Does NOT Change

- The **architecture** (same number of layers, same dimensions)
- The **base model's knowledge** (the frozen weights are untouched)
- The **training loop** (same forward → loss → backprop → AdamW; you just update
  fewer parameters)
- The **inference cost** (after merging, it's identical to the original model)

## Merging Adapters for Deployment

After training, you typically merge the adapter into the base:

```text
W_merged = W_frozen + (A × B) × (alpha / r)
```

This produces a standard model checkpoint (same format as the original) with
zero additional inference cost. You can merge once and deploy, or keep the
adapter separate if you want to hot-swap between multiple fine-tuned behaviors
on the same base.

## Quick Reference

| Term                   | What it is                                                             |
|------------------------|------------------------------------------------------------------------|
| **LoRA**               | Low-Rank Adaptation: learn a small ΔW ≈ A × B instead of a full ΔW     |
| **Rank (r)**           | Width of the low-rank factorization; 8–32 typical                      |
| **Alpha**              | Scaling factor for the LoRA branch; typically equal to rank            |
| **Frozen base**        | The pre-trained weights; loaded but never updated during LoRA training |
| **Adapter**            | The A and B matrices; the only parameters that train                   |
| **QLoRA**              | LoRA with a 4-bit quantized base model; ~4× memory reduction           |
| **NF4**                | 4-bit data type optimized for normally-distributed weights             |
| **Merge**              | W_merged = W + A × B × (α/r); produces a standalone model              |
| **When to use LoRA**   | You have the VRAM; want maximum fidelity                               |
| **When to use QLoRA**  | You're memory-constrained; single-GPU fine-tuning of large models      |
| **Quality difference** | Negligible (< 1%); memory should drive the choice                      |

> **Referenced by:** [SupervisedFineTuning.md](./SupervisedFineTuning.md) · [DPO.md](./DPO.md) · [MidTrainingAndRLVR.md](./MidTrainingAndRLVR.md)
