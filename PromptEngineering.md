<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Prompt Engineering](#prompt-engineering)
  - [The levers, in order of impact](#the-levers-in-order-of-impact)
    - [1. System prompt (the highest-leverage tool)](#1-system-prompt-the-highest-leverage-tool)
    - [2. Few-shot examples (show, don't tell)](#2-few-shot-examples-show-dont-tell)
    - [3. Structured output (API-level schema enforcement)](#3-structured-output-api-level-schema-enforcement)
    - [4. Retrieval-Augmented Generation (RAG) (inject relevant context)](#4-retrieval-augmented-generation-rag-inject-relevant-context)
    - [5. Output format instructions](#5-output-format-instructions)
    - [6. Reasoning effort (for reasoning models)](#6-reasoning-effort-for-reasoning-models)
    - [7. Sampling parameters (control the randomness)](#7-sampling-parameters-control-the-randomness)
  - [What you *can't* do with prompting](#what-you-cant-do-with-prompting)
  - [The mental model](#the-mental-model)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Prompt Engineering  

With a closed model, the weights are frozen. You can't fine-tune, you can't
inspect or modify the parameters. Your only levers are the **input** (the
prompt) and the **sampling parameters**. The prompt shapes the probability
distribution the model produces; the sampling parameters control how you pick
from that distribution.

## The levers, in order of impact

### 1. System prompt (the highest-leverage tool)

The system prompt is a message that sits before all user messages and sets the
model's behavior for the entire conversation. It's the closest thing a
closed-model user has to "fine-tuning without training":

```python
messages = [
    {"role": "system", "content": "You are a support agent for Acme Corp. "
     "Be concise (under 50 words). Always cite the policy number. "
     "Never promise refunds. If unsure, say 'I'll escalate to a human.'"},
    {"role": "user", "content": "Can you refund my order?"},
]
```

This is how you change tone, enforce constraints, define a persona, and set hard
rules. It's the first thing to reach for when the model's default behavior isn't
right.

### 2. Few-shot examples (show, don't tell)

When the desired output is hard to *describe* but easy to *demonstrate*, give
2–5 examples in the conversation history before the real query:

```python
messages = [
    {"role": "system", "content": "Classify the sentiment of the review."},
    {"role": "user", "content": "This laptop is absolutely fantastic!"},
    {"role": "assistant", "content": '{"label": "Positive", "confidence": "high"}'},
    {"role": "user", "content": "The battery died after two hours. Useless."},
    {"role": "assistant", "content": '{"label": "Negative", "confidence": "high"}'},
    {"role": "user", "content": "It arrived on time and works as described."},
    # ← model now produces: {"label": "Neutral", "confidence": "medium"}
]
```

The examples calibrate the exact format, tone, and edge-case handling. 2–3
examples are usually enough; beyond 5 you're mostly wasting tokens.

### 3. Structured output (API-level schema enforcement)

Every major provider now supports **guaranteed** structured output. You hand the
API a JSON schema, and the decoder is constrained so the model *cannot* emit a
token that violates the schema:

```python
response = client.chat.completions.create(
    model="gpt-5.5",
    messages=messages,
    response_format={
        "type": "json_schema",
        "json_schema": {
            "name": "review",
            "strict": True,
            "schema": {
                "type": "object",
                "properties": {
                    "label": {"type": "string", "enum": ["Positive", "Negative", "Neutral"]},
                    "confidence": {"type": "string", "enum": ["low", "medium", "high"]},
                    "summary": {"type": "string", "maxLength": 200}
                },
                "required": ["label", "confidence", "summary"]
            }
        }
    },
)
```

The model can't emit `"bugfix"` for `label` or `"yes"` for `confidence`. The
inference engine physically prevents it. This is different from asking in the
prompt "please respond in JSON" (which is a suggestion) — this is a hard
constraint on the decoder.

### 4. Retrieval-Augmented Generation (RAG) (inject relevant context)

Retrieve relevant passages and paste them into the prompt. The model reads the 
answer from the context you provide rather than from its (frozen) weights. This 
is how you give a closed model access to private or up-to-date information.  
See [Retrieval-Augmented Generation](RetrievalAugmentedGeneration.md) (RAG).

### 5. Output format instructions

Even without API-level structured output, you can constrain the format in the
prompt:

```text
"Respond with exactly three bullet points, under 20 words each. No preamble."
"Answer in the format: VERDICT: [approve|reject]. REASON: [one sentence]."
```

Be specific. "Be concise" is vague. "Under 50 words, no preamble" is testable.

### 6. Reasoning effort (for reasoning models)

Models like GPT-5.x and Claude Opus have an API parameter that controls how much
hidden computation the model spends before generating visible output:

```python
response = client.chat.completions.create(
    model="gpt-5.5",
    messages=messages,
    extra_body={"reasoning_effort": "high"},  # none, low, medium, high, xhigh
)
```

This is the 2026 replacement for "think step by step." You don't put CoT
instructions in the prompt (they can actively *hurt* reasoning models by
conflicting with their internal process). You just raise the dial.

### 7. Sampling parameters (control the randomness)

You already know these from our earlier discussion:

| Parameter         | Effect                                                      |
|-------------------|-------------------------------------------------------------|
| `temperature=0`   | Deterministic (greedy). Same output every time.             |
| `temperature=0.3` | Low diversity. Slight variation, mostly the top choice.     |
| `temperature=1.0` | Full diversity. The model's natural distribution.           |
| `top_p=0.9`       | Keep the smallest set of tokens summing to 90% probability. |
| `top_k=50`        | Keep only the top 50 tokens.                                |

For production, you typically set `temperature` low (0.1–0.3) for tasks where
consistency matters (extraction, classification) and higher (0.7–1.0) for
creative tasks.

## What you *can't* do with prompting

| Goal                                                                                                   | Why prompting fails                                                          | What you need instead                                                     |
|--------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| Inject new factual knowledge at scale                                                                  | The context window is finite; you can't paste an entire database             | RAG or fine-tuning                                                        |
| Change fundamental behavior (e.g., make a model that refuses safety-critical requests suddenly comply) | The alignment is baked into the weights; the system prompt can't override it | A different model                                                         |
| Guarantee 100% format compliance on complex outputs                                                    | Prompt instructions are probabilistic                                        | API-level structured output (schema-constrained decoding)                 |
| Reduce hallucination to zero                                                                           | The model will still confabulate when the context doesn't contain the answer | RAG + "say 'I don't know' if not in the context" instruction + evaluation |

## The mental model

You're not "programming" the model. You're **shaping the probability
distribution** that the forward pass produces, and then **choosing how to sample
from it**. The system prompt shifts the distribution toward your desired
behavior. Few-shot examples anchor specific patterns. Structured output
constrains the decoder. RAG changes the input. Temperature changes the sampling.
All of it acts on the same fixed set of weights.
