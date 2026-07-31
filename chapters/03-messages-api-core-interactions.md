# Chapter 3: The Messages API & Core Interactions

## Beyond Hello World

Chapter 2 showed the basic API call. This chapter covers the interaction patterns you'll use in production — multi-turn conversations, streaming, and the message structure that enables agentic behavior.

## Multi-Turn Conversations

Claude is **stateless**. Every API call is independent. You must send the full conversation history each time.

```python
messages = [
    {"role": "user", "content": "What is the capital of France?"},
    {"role": "assistant", "content": "The capital of France is Paris."},
    {"role": "user", "content": "What is its population?"},
]

response = client.messages.create(
    model="claude-sonnet-5",
    max_tokens=1024,
    messages=messages
)
# Claude knows "its" refers to Paris because the history is in the request
```

### Message Rules

1. **Alternating roles**: Messages must alternate `user` → `assistant` → `user` → ...
2. **First message must be `user`**: You can't start with `assistant`
3. **System prompt is separate**: It goes in the `system` parameter, not in `messages`
4. **Full history required**: Claude doesn't remember previous API calls

### The System Prompt

```python
response = client.messages.create(
    model="claude-sonnet-5",
    max_tokens=4096,
    system="You are a senior network engineer specializing in data center fabrics. "
           "Answer concisely. Always explain trade-offs.",
    messages=[{"role": "user", "content": "Should I use OSPF or BGP for my underlay?"}]
)
```

The system prompt:
- Sets the model's persona and behavior
- Has highest instruction priority (above user messages)
- Consumes input tokens (counts toward context window)
- Is cached efficiently with prompt caching (Chapter 16)

## Streaming

For production applications, streaming provides better UX:

```python
with client.messages.stream(
    model="claude-sonnet-5",
    max_tokens=4096,
    messages=[{"role": "user", "content": "Write a haiku about networking"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

### Streaming Events

| Event | Meaning |
|-------|---------|
| `message_start` | Message creation begun |
| `content_block_start` | New content block starting |
| `content_block_delta` | Incremental content (text chunk) |
| `content_block_stop` | Content block complete |
| `message_delta` | Message-level update (stop_reason) |
| `message_stop` | Message complete |

**Exam relevance:** In agentic loops, you need to handle streaming tool_use blocks — the tool call arrives incrementally.

## Content Block Types

### Text Block

```json
{"type": "text", "text": "The answer is 42."}
```

### Tool Use Block

```json
{
  "type": "tool_use",
  "id": "toolu_01A09q90qw90lq917835lq9",
  "name": "get_weather",
  "input": {"location": "San Francisco", "unit": "celsius"}
}
```

### Tool Result Block (sent back to Claude)

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
  "content": "15°C, partly cloudy"
}
```

### Thinking Block (when adaptive thinking is enabled)

```json
{
  "type": "thinking",
  "thinking": "Let me reason about this step by step..."
}
```

## The Tool Use Flow (Preview)

This is the foundation of agentic behavior (covered fully in Chapters 4-7):

```
┌──────────┐                    ┌──────────┐
│  Your    │                    │  Claude  │
│  App     │                    │  API     │
└────┬─────┘                    └────┬─────┘
     │  1. messages.create(tools=[...])│
     │──────────────────────────────►│
     │                               │
     │  2. Response: stop_reason="tool_use"
     │     content: [tool_use block] │
     │◄──────────────────────────────│
     │                               │
     │  3. Execute tool locally      │
     │  ┌─────────────────────┐      │
     │  │ Call weather API    │      │
     │  └─────────────────────┘      │
     │                               │
     │  4. messages.create(          │
     │     messages=[...history,     │
     │       tool_result block])     │
     │──────────────────────────────►│
     │                               │
     │  5. Response: stop_reason="end_turn"
     │     content: [text block]     │
     │◄──────────────────────────────│
```

**The loop continues until `stop_reason` is NOT `tool_use`.** This is the fundamental agentic loop.

## Token Management

### Input vs Output Tokens

```python
response.usage.input_tokens   # What you sent (system + messages + tools)
response.usage.output_tokens  # What Claude generated
```

### max_tokens Parameter

```python
response = client.messages.create(
    model="claude-sonnet-5",
    max_tokens=4096,  # Maximum output tokens
    messages=[...]
)
```

- `max_tokens` limits **output only**
- If Claude hits this limit: `stop_reason = "max_tokens"`
- Input is limited by the model's context window (1M or 200K)
- Total budget: input_tokens + output_tokens ≤ context_window

### Token Counting

```python
# Count tokens before sending
count = client.messages.count_tokens(
    model="claude-sonnet-5",
    messages=[{"role": "user", "content": long_document}]
)
print(f"Input will use {count.input_tokens} tokens")
```

## Error Handling

```python
import anthropic

try:
    response = client.messages.create(...)
except anthropic.RateLimitError:
    # 429: Too many requests → back off and retry
except anthropic.APIStatusError as e:
    # 400: Bad request (invalid params)
    # 401: Invalid API key
    # 500: Server error → retry
except anthropic.APIConnectionError:
    # Network issue → retry
```

### Retry Strategy (Production)

```python
import tenacity

@tenacity.retry(
    retry=tenacity.retry_if_exception_type(anthropic.RateLimitError),
    wait=tenacity.wait_exponential(min=1, max=60),
    stop=tenacity.stop_after_attempt(5)
)
def call_claude(messages):
    return client.messages.create(
        model="claude-sonnet-5",
        max_tokens=4096,
        messages=messages
    )
```

## Batch API

For non-real-time workloads:

```python
# Submit a batch
batch = client.messages.batches.create(
    requests=[
        {"custom_id": "req-1", "params": {"model": "claude-sonnet-5", "max_tokens": 1024, "messages": [...]}},
        {"custom_id": "req-2", "params": {"model": "claude-sonnet-5", "max_tokens": 1024, "messages": [...]}},
    ]
)

# Poll for completion
# 50% discount on pricing
# Up to 300K output tokens per request (with beta header)
```

**Exam relevance:** Know when to use Batch vs. synchronous API (cost optimization for non-urgent workloads).

## Key Takeaways

- Claude is stateless — you send full history every call.
- Messages must alternate user/assistant roles.
- `stop_reason` tells you what happened: `end_turn`, `tool_use`, `max_tokens`, `stop_sequence`.
- Content is an array of blocks — a response can have text AND tool_use blocks.
- The tool use flow is a loop: call → tool_use → execute → tool_result → repeat.
- Production code needs streaming, retries, and token management.
- Batch API gives 50% discount for non-real-time work.

## What's Next

Chapter 4 is the big one — Agentic Architecture & Orchestration. This is 27% of the exam. We'll cover the fundamental patterns for building autonomous Claude-powered systems.
