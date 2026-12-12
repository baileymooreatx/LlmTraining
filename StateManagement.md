## The API Landscape, Organized by State

The fundamental question every API answers differently is: **"Who holds the
conversation history?"**

| API                                           | Provider                                       | Where state lives         | How you reference prior turns                               |
|-----------------------------------------------|------------------------------------------------|---------------------------|-------------------------------------------------------------|
| **Chat Completions** (`/v1/chat/completions`) | OpenAI, Bedrock, SageMaker, vLLM, SGLang, etc. | **Client** (you)          | You resend the full `messages` array every call             |
| **Messages** (`/v1/messages`)                 | Anthropic                                      | **Client** (you)          | You resend the full `messages` array every call             |
| **Converse** (`InvokeModel` / `Converse`)     | AWS Bedrock                                    | **Client** (you)          | You resend the full `messages` array every call             |
| **Invoke** (raw)                              | AWS Bedrock, SageMaker                         | **Client** (you)          | You resend the full raw prompt every call                   |
| **Responses** (`/v1/responses`)               | OpenAI, Bedrock (`bedrock-mantle`), Alibaba    | **Server** (the provider) | You send `previous_response_id`; the server holds the chain |

## The two camps

### Stateless (client-managed state)

Every request is self-contained. The server processes your input, returns
output, and **forgets everything** the moment the response is sent. You are the
database.

```python
# Chat Completions / Messages / Converse — all look like this:
response = client.messages.create(
    model="claude-sonnet-5.5",
    messages=[
        {"role": "user", "content": "What's the capital of France?"},
        {"role": "assistant", "content": "Paris."},
        {"role": "user", "content": "And its population?"},  # ← you included turn 1
    ],
)
```

**Implications:**

- You control exactly what the model sees (you can edit, summarize, or drop old
  turns)
- You pay for the full history in tokens every call
- You hit body-size limits (SageMaker: 6 MB; others: context window)
- No server-side retention to worry about (privacy advantage)
- If you crash, your state is in your application's memory/database

### Stateful (server-managed state)

The server stores the conversation. You reference it by ID. The server
reassembles the history for you.

```python
# Responses API
resp1 = client.responses.create(
    model="gpt-6.1",
    input="What's the capital of France?",
)  # Server stores this. Returns resp1.id

resp2 = client.responses.create(
    model="gpt-6.1",
    previous_response_id=resp1.id,  # ← server looks up the history
    input="And its population?",
)
```

**Implications:**

- You don't resend history (saves client-side serialization, but tokens are
  still billed)
- The server retains state for a limited time (OpenAI: 30 days; Alibaba: 7 days;
  Bedrock: 30 days)
- You can't edit or compact the server-side history (it's opaque to you)
- If the server's retention expires, the chain breaks
- You can't port the conversation to a different model or provider

## The middle ground: Conversations API

OpenAI also has a **Conversations API** (separate from Responses) that lets you
create a named conversation object, append items to it, and reference it across
multiple response calls. It's more explicit than `previous_response_id` (you get
a `conversation_id` you manage) but still server-side:

```python
conv = client.conversations.create()
resp1 = client.responses.create(model="gpt-6.1", input="Hi", conversation=conv.id)
resp2 = client.responses.create(model="gpt-6.1", input="How are you?", conversation=conv.id)
```

This is useful when you want to **branch** (fork a conversation) or **share** a
conversation across multiple users/sessions, which `previous_response_id` (a
linear chain) can't do.

## Why the split exists

|                             | Stateless                                                  | Stateful                                           |
|-----------------------------|------------------------------------------------------------|----------------------------------------------------|
| **Design philosophy**       | "The model is a pure function: f(input) → output"          | "The model is a participant in a session"          |
| **Who owns the transcript** | You                                                        | The provider                                       |
| **Flexibility**             | High (edit, compact, fork, switch models mid-conversation) | Low (the server's chain is fixed)                  |
| **Simplicity**              | Low (you manage history, compaction, token budgets)        | High (just send the next user message)             |
| **Portability**             | High (your transcript is just JSON; move it anywhere)      | Low (tied to one provider's storage)               |
| **Privacy**                 | Data never persists server-side                            | Data persists on the provider's servers for N days |

## The practical rule

- If you need **compaction, editing, branching, or model-switching**
  mid-conversation → stateless (Chat Completions / Messages / Converse)
- If you want **simple multi-turn with minimal client code** and can accept the
  provider's retention window → stateful (Responses API)
- If you need **server-side state + fine-tuned model + no self-hosting** →
  Responses API on `bedrock-mantle` (GPT-OSS-20B / Qwen3-32B) or Alibaba Cloud
  (Qwen)

The stateless APIs are where the ecosystem is (every provider supports them,
every inference framework serves them). The stateful API is a convenience layer
on top, and it's still expanding (AWS added it in 2026, Alibaba has it, Meta's
closed API has it). But it's not universal, and it locks you to the provider's
storage model.
