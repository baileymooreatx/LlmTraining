<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Tokenization and Training Data](#tokenization-and-training-data)
  - [The Problem](#the-problem)
  - [What a Token Actually Is](#what-a-token-actually-is)
  - [How the Tokenizer Is Built: Byte Pair Encoding (BPE)](#how-the-tokenizer-is-built-byte-pair-encoding-bpe)
    - [Step 1: Start with bytes](#step-1-start-with-bytes)
    - [Step 2: Count pairs](#step-2-count-pairs)
    - [Step 3: Merge the most frequent pair](#step-3-merge-the-most-frequent-pair)
    - [Step 4: Repeat](#step-4-repeat)
    - [The result](#the-result)
    - [Encoding new text](#encoding-new-text)
  - [From Token IDs to Network Input](#from-token-ids-to-network-input)
  - [Where the Training Text Comes From](#where-the-training-text-comes-from)
  - [Data Cleaning](#data-cleaning)
  - [The "Data Mixing" Concept](#the-data-mixing-concept)
  - [Quick Reference](#quick-reference)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Tokenization and Training Data

> **File 6 of 15** · [← Back: Gradient Descent And 
> Optimizers](GradientDescentAndOptimizers.md) 
> · [Next: Pre-training →](Pretraining.md)

## The Problem

The network expects numbers as input. But the "raw data" for an LLM is text:
sentences, paragraphs, books, code. Something has to convert "The quick brown
fox" into a sequence of numbers the network can process. That something is a
**tokenizer**.

A tokenizer splits text into **tokens** (small chunks of text), assigns each
token an integer ID, and the network works with those IDs. The token is the
atomic unit of text that the model sees. It's not a word, not a character, and
not a syllable — it's whatever the tokenizer decides a "chunk" is.

## What a Token Actually Is

A token is a short string of characters, typically 1–4 characters long (in
English). Some common words are single tokens ("the", "play", "ing"). Rare or
long words get split into multiple tokens ("unbelievable" → "un", "believ",
"able").

Here's a concrete example. The sentence:

```text
"The quick brown fox jumps over the lazy dog."
```

Might be tokenized as:

```text
["The", " quick", " brown", " fox", " jump", "s", " over", " the", " lazy", " dog", "."]
```

That's 11 tokens. Note that "jumps" is split into "jump" + "s" because the tokenizer learned that "jump" is a common stem and "s" is a common suffix. The leading space on " quick" is part of the token (a convention used by GPT-family tokenizers).

The corresponding token IDs might be:

```text
[464, 374, 6101, 4218, 3839, 304, 338, 257, 9693, 1772, 0]
```

Those integers are what the network actually receives.

## How the Tokenizer Is Built: Byte Pair Encoding (BPE)

The tokenizer isn't hand-designed. It's **learned from a large corpus of text** using an algorithm called **Byte Pair Encoding (BPE)**. Here's how it works:

### Step 1: Start with bytes

Every piece of text is ultimately a sequence of bytes (values 0–255). So the "base vocabulary" starts as those 256 byte values. This guarantees that *any* text in *any* language can be represented — no "unknown token" problem.

### Step 2: Count pairs

Scan the training corpus and count how often each pair of adjacent tokens appears. For example, in the word "low":

```text
l  o  w
```

The pairs are: (l, o) and (o, w). Count them across the entire corpus.

### Step 3: Merge the most frequent pair

Take the pair that appears most often, and create a **new token** from it. So if (l, o) appears 10,000 times, you create a new token "lo" and replace every occurrence of the pair with it.

```text
l  o  w    →    lo  w
```

### Step 4: Repeat

Go back to step 2. Now count pairs in the updated corpus. Maybe (lo, w) is now the most frequent pair, so you merge it into "low". Repeat until you've created enough new tokens to reach your target vocabulary size.

### The result

After thousands of merges, you have a vocabulary of, say, 128,256 tokens. Common words and subwords are single tokens. Rare words are still decomposable into smaller pieces. The **ordered list of merges** is the tokenizer itself.

### Encoding new text

When you want to tokenize a new sentence (one the tokenizer has never seen), you don't recount frequencies. You apply the learned merge rules **in the order they were learned** (earliest merge first), greedily, until no more rules apply. Whatever's left is your token sequence.

A word the tokenizer never saw during training, like "lowest", gets split using the merges it *does* know: "low" + "est" → 2 tokens. It never fails.

## From Token IDs to Network Input

The network doesn't work with the integer IDs directly. The first layer of the network is an **embedding table**: a giant lookup matrix with one row per token in the vocabulary.

```text
Embedding table: 128,256 rows × 4,096 columns
```

When the tokenizer produces the ID `464` (for "The"), the embedding layer simply **looks up row 464** and outputs that row's 4,096 numbers as the input vector for that position. No multiplication, no addition — just a table lookup.

So the full pipeline for one token is:

```text
"The"  →  tokenizer  →  ID 464  →  embedding lookup  →  [0.12, -0.34, 0.87, ..., 0.05]
                                                          (4,096 numbers)
```

A sequence of 100 tokens becomes a 100 × 4,096 matrix that gets fed into the first transformer layer.

## Where the Training Text Comes From

The model needs **trillions of tokens** of text to train on (Llama 3 405B used ~15 trillion). That text is assembled from several sources:

| Source | Typical share | What it provides |
|--------|--------------|-----------------|
| **Filtered web text** (Common Crawl, etc.) | 60–80% | Breadth of knowledge, current events, diverse topics |
| **Code** (GitHub, Stack Overflow) | 5–15% | Logical structure, syntax, step-by-step reasoning |
| **Books and long-form prose** | 5–10% | Long-range coherence, narrative structure |
| **Scientific/math** (arXiv, textbooks) | 1–5% | Rigorous reasoning, formal proofs |
| **Reference/curated** (Wikipedia, encyclopedias) | 1–10% | Factual accuracy, often upsampled (repeated multiple times) |

The exact mix is a tuned hyperparameter. Research consistently shows that increasing the code share improves math reasoning, and upsampling Wikipedia improves factuality. The proportions are not "obvious" — they're found through experimentation.

## Data Cleaning

Raw web text is noisy. Before it enters training, it goes through several cleaning stages:

**1. Deduplication**

The same article appears on hundreds of websites. If the model sees the same paragraph 50 times, it overfits to it. Deduplication (exact-match and fuzzy) removes repeated content.

**2. Quality filtering**

A classifier (often a small model trained on labeled "good" vs. "bad" web pages) scores each document. Pages that are mostly navigation menus, boilerplate, spam, or low-effort content get discarded.

**3. Language identification**

If you're training an English model, you filter out non-English text (or set it aside for multilingual training).

**4. PII and safety filtering**

Removal of personal information, explicit content, and other material you don't want the model to learn.

## The "Data Mixing" Concept

Not all tokens are equally valuable. A token from a well-written physics textbook teaches the model more per token than a token from a spammy blog post. **Data mixing** is the practice of sampling different sources at different rates:

- High-quality sources (Wikipedia, textbooks) might be sampled **4× more often** than their natural proportion would suggest
- Low-quality web text gets sampled less

This is a form of curriculum: the model sees the "textbook" material more frequently, so it learns from it more deeply, while still getting breadth from the web.

## Quick Reference

| Term | What it is |
|------|-----------|
| **Token** | The atomic unit of text the model processes (1–4 characters typically) |
| **Tokenizer** | The algorithm that splits text into tokens (BPE is the standard) |
| **BPE** | Byte Pair Encoding: start with bytes, iteratively merge most frequent pairs |
| **Vocabulary** | The set of all possible tokens (e.g., 128,256 for Llama) |
| **Token ID** | The integer assigned to each token in the vocabulary |
| **Embedding table** | A lookup matrix that converts token IDs into dense vectors |
| **Corpus** | The full collection of text used for training |
| **Deduplication** | Removing repeated content from the corpus |
| **Quality filtering** | Discarding low-quality documents (spam, boilerplate, etc.) |
| **Data mixing** | Sampling different sources at different rates to control what the model learns |
| **Upsampling** | Repeating a high-quality source multiple times so the model sees it more often |

> **Next up:** [Pre-training →](Pretraining.md)  
> The training loop itself: how the network processes trillions of tokens to 
> learn language.
