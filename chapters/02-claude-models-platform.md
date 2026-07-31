# Chapter 2: Claude Models & Platform Fundamentals

## The Model Family (2026)

Anthropic's model lineup follows a clear hierarchy. For the CCA-F, you need to know when to use which model and their capabilities.

### Current Models

| Model | API ID | Best For | Context | Max Output | Price (in/out per MTok) |
|-------|--------|----------|---------|-----------|------------------------|
| **Fable 5** | `claude-fable-5` | Long-running agents, highest capability | 1M tokens | 128K | $10 / $50 |
| **Opus 5** | `claude-opus-5` | Complex agentic coding, enterprise | 1M tokens | 128K | $5 / $25 |
| **Sonnet 5** | `claude-sonnet-5` | Speed + intelligence balance | 1M tokens | 128K | $3 / $15 |
| **Haiku 4.5** | `claude-haiku-4-5` | Fastest, near-frontier | 200K tokens | 64K | $1 / $5 |

### Model Selection Decision Tree

```
Need maximum capability for complex multi-step agents?
  → Fable 5

Need strong coding + agentic work at reasonable cost?
  → Opus 5

Need good intelligence with fast latency?
  → Sonnet 5

Need speed above all (classification, extraction, simple tasks)?
  → Haiku 4.5
```

### Key Model Concepts for the Exam

**Context Window:**
- 1M tokens for Fable/Opus/Sonnet 5 (~555K words)
- 200K tokens for Haiku 4.5 (~150K words)
- This is the TOTAL input + output budget per request

**Adaptive Thinking:**
- Fable 5: Always on (built into the model)
- Opus 5, Sonnet 5: Available via `thinking` parameter
- Haiku 4.5: Not available
- The model reasons internally before responding

**Knowledge Cutoff:**
- Models have a training data cutoff date
- They don't know events after that date
- Use tools/RAG for current information

## The Messages API

The Messages API is the core interface for interacting with Claude programmatically.

### Basic Request Structure

```python
import anthropic

client = anthropic.Anthropic()

message = client.messages.create(
    model="claude-sonnet-5",
    max_tokens=4096,
    system="You are a helpful assistant.",
    messages=[
        {"role": "user", "content": "Explain VXLAN in one sentence."}
    ]
)
```

### The Request Object

```json
{
  "model": "claude-sonnet-5",
  "max_tokens": 4096,
  "system": "You are a helpful assistant.",
  "messages": [
    {"role": "user", "content": "Hello"},
    {"role": "assistant", "content": "Hi! How can I help?"},
    {"role": "user", "content": "What is 2+2?"}
  ],
  "temperature": 1.0,
  "tools": [...],
  "tool_choice": {...}
}
```

### The Response Object

```json
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "2 + 2 = 4"
    }
  ],
  "model": "claude-sonnet-5",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 25,
    "output_tokens": 12
  }
}
```

### Critical Response Fields

| Field | Values | Meaning |
|-------|--------|---------|
| `stop_reason` | `end_turn` | Model finished naturally |
| | `tool_use` | Model wants to call a tool |
| | `max_tokens` | Hit the output token limit |
| | `stop_sequence` | Hit a custom stop sequence |
| `content` | Array of blocks | Can contain `text` and/or `tool_use` blocks |
| `usage` | Token counts | Input and output tokens consumed |

**`stop_reason` is critical for the exam.** It's the authoritative signal for what the model wants to do next. We'll cover this deeply in Chapter 5.

## Deployment Platforms

Claude is available through multiple platforms:

| Platform | Use Case | Model ID Format |
|----------|----------|----------------|
| **Claude API (direct)** | Most control, latest features | `claude-sonnet-5` |
| **AWS Bedrock** | AWS-native, VPC, IAM | `anthropic.claude-sonnet-5` |
| **Google Vertex AI** | GCP-native | `claude-sonnet-5` |
| **Microsoft Foundry** | Azure-native | `claude-sonnet-5` |
| **Claude Platform on AWS** | Anthropic-managed on AWS | Same as direct API |

### Exam-Relevant Platform Differences

- **Direct API**: Latest features first, simplest integration
- **Bedrock**: Uses different model IDs, supports VPC endpoints, IAM auth
- **Vertex**: Uses `@version` suffix for model versions
- All platforms support the same Messages API format

## Tokens: The Currency of LLMs

Everything in Claude is measured in tokens:

```
~1 token ≈ 4 characters of English text
~1 token ≈ 0.75 words
1M tokens ≈ 555K words ≈ ~750 pages
```

**Why tokens matter for the exam:**
- Context window limits (1M or 200K tokens)
- Pricing (per million tokens, input vs output)
- Prompt caching (cache tokens to reduce cost)
- `max_tokens` parameter (limits output length)
- Tool definitions consume input tokens

## The Content Block Model

Claude's responses use a **content block** architecture:

```json
"content": [
  {"type": "text", "text": "Let me look that up."},
  {"type": "tool_use", "id": "toolu_01A", "name": "search", "input": {"query": "weather"}},
  {"type": "text", "text": "Here's what I found..."}
]
```

A single response can contain **multiple blocks** in sequence:
- Text blocks (model's reasoning/explanation)
- Tool use blocks (model requesting tool execution)
- Thinking blocks (internal reasoning, when enabled)

This multi-block model is why counting `tool_use` blocks is fragile — there might be text blocks interspersed. The `stop_reason` field is the single authoritative indicator.

## API Authentication

```python
import anthropic

# Method 1: Environment variable (ANTHROPIC_API_KEY)
client = anthropic.Anthropic()

# Method 2: Explicit key
client = anthropic.Anthropic(api_key="sk-ant-...")

# Method 3: AWS Bedrock (IAM-based)
client = anthropic.AnthropicBedrock(
    aws_region="us-east-1"
)
```

## Rate Limits and Tiers

| Tier | Requests/min | Tokens/min | Use Case |
|------|-------------|-----------|----------|
| Free | Limited | Limited | Evaluation |
| Scale | Higher | Higher | Production |
| Enterprise | Custom | Custom | High-volume |

For the exam: understand that rate limits exist and that production systems need retry logic with exponential backoff.

## Key Takeaways

- Know the 4 current models and when to use each (Fable > Opus > Sonnet > Haiku).
- The Messages API is the core interface — know request/response structure cold.
- `stop_reason` is the most important response field for agentic control flow.
- Content is an array of blocks (text, tool_use) — not a single string.
- Deployment platform affects model IDs but not API format.
- Tokens are the unit of cost, context, and limits.

## What's Next

Chapter 3 dives deeper into the Messages API — multi-turn conversations, streaming, and the interaction patterns that underpin everything else.
