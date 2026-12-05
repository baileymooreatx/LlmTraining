<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Retrieval-Augmented Generation (RAG)](#retrieval-augmented-generation-rag)
  - [The Problem It Solves](#the-problem-it-solves)
  - [The Pipeline](#the-pipeline)
    - [Phase 1: Indexing (done once, then on document changes)](#phase-1-indexing-done-once-then-on-document-changes)
    - [Phase 2: Query time (every user question)](#phase-2-query-time-every-user-question)
  - [How It Connects to What You Already Know](#how-it-connects-to-what-you-already-know)
  - [The Key Tradeoff vs. Fine-Tuning](#the-key-tradeoff-vs-fine-tuning)
  - [The Quality Bottleneck](#the-quality-bottleneck)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Retrieval-Augmented Generation (RAG)

The one-sentence version: **before the model answers, you look up relevant
passages from your own documents and paste them into the prompt.**

## The Problem It Solves

The model's knowledge is frozen at training time. It can't answer questions
about:

- Your company's internal policies (never in the training data)
- Documents published after the training cutoff
- Private data (customer records, medical files, legal contracts)

Fine-tuning *could* inject knowledge, but it's expensive, slow to update, and
the knowledge gets "smeared" into billions of weights where you can't trace
which fact came from which document. RAG is the cheaper, more transparent
alternative: the model reads the answer from the prompt you give it, not from
its own weights.

## The Pipeline

Two phases:

### Phase 1: Indexing (done once, then on document changes)

```text
Your documents (PDFs, web pages, databases, etc.)
    ↓
Chunk into small pieces (~300–1,500 tokens each)
    ↓
Convert each chunk to an embedding (a vector of numbers)
    ↓
Store embeddings in a vector database (Pinecone, Qdrant, pgvector, etc.)
```

The embedding is the same concept as the embedding table you saw in
TokenizationAndData.md — a dense vector that captures "meaning." Two chunks with
similar meaning end up with similar vectors (close together in vector space).

### Phase 2: Query time (every user question)

```text
User asks: "What's our refund policy for international orders?"
    ↓
Convert the question to an embedding (same model as the documents)
    ↓
Search the vector database for the closest chunks (cosine similarity)
    ↓
Retrieve top 3–10 chunks
    ↓
Build the prompt:
    "Answer based ONLY on the following context:
     [chunk 1] [chunk 2] [chunk 3]
     Question: What's our refund policy for international orders?"
    ↓
Model generates an answer (citing the chunks)
```

That's it. The model is just doing what it always does — predicting the next
token — but now the "context" includes your documents, so the prediction is
grounded in them.

## How It Connects to What You Already Know

| Concept                 | Where you've seen it                                                                                                                                                                                                     |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Embedding**           | The "From Token IDs to Network Input" section in [Tokenization and Data](ModelTraining/TokenizationAndData.md) — a token ID becomes a dense vector. RAG uses a *different* embedding model (one that encodes whole sentences/paragraphs, not individual tokens) |
| **Forward pass**        | The LLM still does a normal forward pass. RAG doesn't change the model at all — it changes the *input*                                                                                                                   |
| **Fine-tuning vs. RAG** | Fine-tuning changes the *weights* (bakes knowledge in). RAG changes the *prompt* (feeds knowledge in at query time). You can use both                                                                                    |

## The Key Tradeoff vs. Fine-Tuning

|                       | RAG                                                                                         | Fine-tuning                                         |
|-----------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------|
| **Knowledge updates** | Instant (update the document, re-index)                                                     | Requires retraining                                 |
| **Transparency**      | You can point to the exact source document                                                  | Knowledge is distributed across billions of weights |
| **Cost**              | Cheap (no training; just a search + a prompt)                                               | Expensive (GPU training)                            |
| **Ceiling**           | Limited by retrieval quality (if the search misses the right chunk, the model can't answer) | Limited by training data quality                    |
| **Best for**          | Factual lookup, document QA, private data                                                   | Changing *behavior* (tone, format, domain style)    |

## The Quality Bottleneck

The model's answer is only as good as the chunks you retrieve. If the search
misses the relevant passage, the model either hallucinates or says "I don't
know." This is why so much RAG engineering goes into:

- **Chunking strategy** (too small = loses context; too large = dilutes
  relevance)
- **Hybrid search** (combine vector similarity with keyword matching for exact
  terms like error codes)
- **Reranking** (retrieve 50 candidates cheaply, then use a second model to pick
  the best 5)

The model itself is the easy part. The retrieval is where the hard problems
live.
