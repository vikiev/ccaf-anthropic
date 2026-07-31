# Chapter 15: Context Window Management

> **Domain D5 – Deployment & Operations (15% of exam)**
> Estimated study time: 50 minutes

---

## In This Chapter

- Context window sizes across the model family
- What consumes context (and what you can't see)
- The "lost in the middle" problem
- The progressive summarization trap
- Strategies for long conversations
- Token budgeting for agents
- When to start fresh vs continue
- Context pressure indicators
- Code examples for context management

---

## 15.1 Context Window Sizes

| Model | Context Window | Max Output | Best Use |
|-------|---------------|------------|----------|
| Claude Opus 4 | 200K tokens | 32K tokens | Complex reasoning, long documents |
| Claude Sonnet 4 | 200K tokens | 16K tokens | Balanced daily work |
| Claude Haiku 3.5 | 200K tokens | 8K tokens | Fast, high-volume tasks |
| Claude Sonnet 5 / Opus 5 (Fable) | 1M tokens | 64K tokens | Massive codebases, book-length docs |

**Exam note:** The 1M context window (Fable-generation models) changes the economics of context management. With 200K models, you must be aggressive about pruning. With 1M, you can afford to keep more — but attention degradation still applies.

### Token Math

```
┌─────────────────────────────────────────────────────────┐
│           200K CONTEXT WINDOW BUDGET                     │
│                                                         │
│   System prompt:          ~2,000 tokens  (1%)           │
│   Tool definitions:       ~3,000 tokens  (1.5%)         │
│   Conversation history:   ~150,000 tokens (75%)         │
│   Current turn context:   ~30,000 tokens (15%)          │
│   Reserved for output:    ~15,000 tokens (7.5%)         │
│                                                         │
│   Total:                  ~200,000 tokens               │
│                                                         │
│   ⚠ Tool RESULTS count as conversation history.         │
│   ⚠ A single large file read can consume 20K+ tokens.   │
└─────────────────────────────────────────────────────────┘
```

---

## 15.2 What Consumes Context

Everything in the API request counts toward the context window:

| Component | Typical Size | Hidden Cost? |
|-----------|-------------|--------------|
| System prompt | 500–3,000 tokens | No |
| Tool definitions (schemas) | 200–500 tokens per tool | Yes — 20 tools = 10K tokens |
| User messages | Varies | No |
| Assistant messages | Varies | No |
| **Tool results** | **500–50,000+ tokens** | **Yes — often the biggest consumer** |
| Thinking blocks (extended) | 1,000–10,000 tokens | Yes — internal reasoning counts |

**The silent killer:** Tool results. A single `read_file` call returning a 2,000-line source file injects ~15,000 tokens. Ten such calls and you've consumed 75% of a 200K window without the user saying a word.

---

## 15.3 The "Lost in the Middle" Problem

Research (Liu et al., 2023; validated by Anthropic) shows that LLMs attend less to information in the middle of long contexts:

```
Retrieval Accuracy
     95% │██                              ██
         │████                          ████
     85% │██████                      ██████
         │████████                  ████████
     75% │██████████              ██████████
         │████████████          ████████████
     65% │████████████████████████████████████
         └──────────────────────────────────────
         START         MIDDLE            END
         Position in Context Window
```

**Implications for agents:**
- A tool result returned 40 turns ago is effectively invisible.
- Critical decisions made mid-conversation get "forgotten" as context grows.
- The model's behavior drifts as the ratio of relevant-to-irrelevant context drops.

**Mitigation:** Re-inject critical context near the current turn. Don't rely on the model "remembering" something from 50 messages ago.

---

## 15.4 The Progressive Summarization Trap

A naive approach to long conversations: "Just summarize old messages to save space."

```
┌─────────────────────────────────────────────────────────┐
│         THE SUMMARIZATION DEGRADATION SPIRAL            │
│                                                         │
│   Turn 1-10: Full context (accurate)                    │
│       │                                                 │
│       ▼ Summarize turns 1-10                            │
│   Turn 11-20: Summary + new context (slight loss)       │
│       │                                                 │
│       ▼ Summarize summary + turns 11-20                 │
│   Turn 21-30: Summary of summary (noticeable loss)      │
│       │                                                 │
│       ▼ Summarize again                                 │
│   Turn 31-40: Lossy whisper of original context         │
│       │                                                 │
│       ▼                                                 │
│   Turn 41+: Model hallucinates "remembered" facts       │
│             that were lost in compression               │
└─────────────────────────────────────────────────────────┘
```

**Why it fails:**
- Each summarization pass is lossy — details, exact values, and decisions get compressed away.
- Summaries of summaries compound the error.
- The model treats the summary as ground truth, then reasons from degraded premises.

**The fix:** Strategic summarization (Section 15.5) — preserve decisions and facts, drop verbose tool output.

---

## 15.5 Strategies for Long Conversations

### Strategy 1: Sliding Window

Keep only the N most recent messages. Drop everything older.

```python
def sliding_window(messages, max_turns=20):
    if len(messages) <= max_turns * 2:
        return messages
    return messages[-(max_turns * 2):]
```

**Pros:** Simple, predictable token usage.
**Cons:** Loses all early context. Bad for tasks that reference initial requirements.

### Strategy 2: Strategic Summarization

Summarize old turns but **preserve structured decisions**:

```python
def strategic_summarize(messages, client):
    old_messages = messages[:-10]
    recent_messages = messages[-10:]

    summary_prompt = """Summarize this conversation history.
You MUST preserve:
- All decisions made (with rationale)
- All file paths and function names mentioned
- All error messages and their resolutions
- Current task state and next steps

You MAY drop:
- Verbose tool outputs (keep only the conclusion)
- Repeated failed attempts (keep only the final approach)
- Pleasantries and acknowledgments

Output as structured bullet points."""

    summary_response = client.messages.create(
        model="claude-haiku-3-5-20241022",
        max_tokens=2000,
        messages=[{
            "role": "user",
            "content": summary_prompt + "\n\n" + format_messages(old_messages)
        }]
    )

    return [
        {"role": "user", "content": f"<conversation_summary>\n{summary_response.content[0].text}\n</conversation_summary>"},
        {"role": "assistant", "content": "Understood. Continuing from the summary."},
        *recent_messages
    ]
```

**Key insight:** Use a cheaper model (Haiku) for summarization. The summary preserves *decisions* but drops *verbose output*.

### Strategy 3: External Memory (RAG / Database)

Don't keep everything in context. Store it externally and retrieve on demand:

```
┌────────────────────────────────────────────────────┐
│           EXTERNAL MEMORY PATTERN                   │
│                                                    │
│   Context Window (200K)                            │
│   ┌──────────────────────────────────────────┐    │
│   │ System prompt + tools + recent turns     │    │
│   │ + RETRIEVED relevant memories            │    │
│   └──────────────────────────────────────────┘    │
│                                                    │
│   External Store (unlimited)                       │
│   ┌──────────────────────────────────────────┐    │
│   │ Vector DB: past decisions, code snippets │    │
│   │ SQL DB: structured facts, user prefs     │    │
│   │ File system: full tool outputs, logs     │    │
│   └──────────────────────────────────────────┘    │
│                                                    │
│   Retrieval: semantic search pulls relevant        │
│   memories INTO context only when needed.          │
└────────────────────────────────────────────────────┘
```

### Strategy 4: Checkpointing

At natural breakpoints, save full state and start a fresh conversation with a structured handoff:

```python
def checkpoint(messages, client):
    state_response = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=3000,
        messages=[{
            "role": "user",
            "content": "Create a checkpoint summary of this session. "
                       "Include: task goal, completed steps, current state, "
                       "pending actions, key decisions, and all file paths touched.",
        }] + messages
    )
    return state_response.content[0].text

def resume_from_checkpoint(checkpoint_text):
    return [
        {"role": "user", "content": f"<session_checkpoint>\n{checkpoint_text}\n</session_checkpoint>\n\nContinue from this checkpoint."},
        {"role": "assistant", "content": "Resuming from checkpoint. Ready to continue."}
    ]
```

---

## 15.6 Token Budgeting for Agents

Production agents need explicit budgets:

```python
TOKEN_BUDGET = {
    "system_prompt": 2000,
    "tool_definitions": 4000,
    "conversation_history": 120000,
    "current_turn_context": 40000,
    "reserved_output": 16000,
    "safety_margin": 18000,
}

TOTAL = sum(TOKEN_BUDGET.values())

def check_budget(messages, tools):
    history_tokens = estimate_tokens(messages)
    tool_tokens = estimate_tokens(tools)
    available = TOKEN_BUDGET["conversation_history"] - history_tokens

    if available < 10000:
        return "CRITICAL: summarize or checkpoint now"
    elif available < 30000:
        return "WARNING: prune old tool results"
    return "OK"
```

### Budget Rules of Thumb

| Rule | Threshold |
|------|-----------|
| Start pruning tool results | History > 60% of budget |
| Trigger summarization | History > 75% of budget |
| Force checkpoint + new conversation | History > 90% of budget |
| Never let a single tool result exceed | 15% of total window |
| Truncate file reads to relevant sections | Always (use grep, not full reads) |

---

## 15.7 When to Start Fresh vs Continue

| Continue the conversation | Start a new conversation |
|---------------------------|--------------------------|
| Task is mid-flow, context is relevant | Task is complete; new unrelated task |
| History < 70% of window | History > 85% and growing |
| Model is still referencing earlier decisions correctly | Model is contradicting earlier decisions |
| Tool results are still relevant | Old tool results are stale/misleading |
| User says "continue" | User says "new task" or changes topic entirely |

**The drift test:** If the model's last 3 responses show it "forgetting" constraints from the system prompt or early messages, context pressure is degrading quality. Checkpoint and restart.

---

## 15.8 Context Pressure Indicators

Watch for these symptoms in production:

| Indicator | Cause | Action |
|-----------|-------|--------|
| Model repeats questions it already answered | Relevant info lost in middle | Re-inject key context |
| Tool calls reference wrong file paths | Early context compressed away | Checkpoint + structured handoff |
| Responses become generic/vague | Signal-to-noise ratio dropped | Prune old tool results |
| Model contradicts its own earlier output | Summarization lost nuance | Use strategic (not naive) summarization |
| Latency spikes | Context near max; model processing more | Reduce history before hitting limit |
| `max_tokens` errors on output | Input consumed too much window | Enforce per-turn budgets |

---

## 15.9 Practical Code: Context-Aware Agent Loop

```python
import anthropic

client = anthropic.Anthropic()
MAX_HISTORY_TOKENS = 120000

def agent_loop(user_message, messages, tools, system_prompt):
    messages.append({"role": "user", "content": user_message})

    while True:
        token_estimate = estimate_tokens(messages)

        if token_estimate > MAX_HISTORY_TOKENS * 0.9:
            messages = checkpoint_and_restart(messages, system_prompt)
        elif token_estimate > MAX_HISTORY_TOKENS * 0.7:
            messages = prune_tool_results(messages)

        response = client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=4096,
            system=system_prompt,
            tools=tools,
            messages=messages
        )

        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason == "end_turn":
            return response, messages

        tool_results = []
        for block in response.content:
            if block.type == "tool_use":
                result = execute_tool(block.name, block.input)
                truncated = truncate_result(result, max_tokens=8000)
                tool_results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": truncated
                })

        messages.append({"role": "user", "content": tool_results})


def prune_tool_results(messages):
    pruned = []
    for msg in messages:
        if isinstance(msg.get("content"), list):
            new_content = []
            for block in msg["content"]:
                if block.get("type") == "tool_result":
                    content = block.get("content", "")
                    if len(content) > 2000:
                        block["content"] = content[:500] + "\n[...truncated...]\n" + content[-500:]
                new_content.append(block)
            msg["content"] = new_content
        pruned.append(msg)
    return pruned


def truncate_result(result, max_tokens=8000):
    if estimate_tokens_str(result) <= max_tokens:
        return result
    lines = result.split("\n")
    keep = max_tokens // 10
    return "\n".join(lines[:keep]) + "\n[...truncated...]"
```

---

## 15.10 The 1M Context Window: Does Management Still Matter?

Yes. Even with 1M tokens:

- **Attention still degrades in the middle.** A 1M window doesn't mean uniform attention across all tokens.
- **Cost scales linearly.** 1M input tokens at Sonnet pricing = significant cost per request.
- **Latency increases.** More tokens = slower time-to-first-token.
- **Signal-to-noise ratio drops.** Dumping an entire codebase in context is worse than retrieving the 5 relevant files.

**The 1M window is a safety net, not a strategy.** Good context management remains the difference between a reliable agent and one that drifts.

---

## Key Takeaways

- Context is consumed by system prompts, tool definitions, messages, **and tool results** (the hidden cost).
- The "lost in the middle" effect means position matters — re-inject critical context near the current turn.
- **Naive summarization degrades quality** through compounding information loss. Use strategic summarization that preserves decisions.
- Four strategies: sliding window, strategic summarization, external memory (RAG), and checkpointing.
- Set explicit **token budgets** and trigger pruning at 60-75% utilization.
- Truncate tool results aggressively — a single file read can consume 15% of your window.
- Watch for **drift indicators**: contradictions, repetition, generic responses.
- Even with 1M context windows, management matters for cost, latency, and attention quality.

---

## Exam Tips

- "An agent's quality degrades after 30 turns. What's the MOST likely cause?" → Context pressure; old information lost in the middle or compressed by naive summarization.
- "What consumes the MOST context in a tool-heavy agent?" → Tool results, not tool definitions.
- "Best strategy for a 200-turn coding session?" → Checkpointing with structured handoff, not infinite summarization.
- Know the four strategies by name and when each applies.
- "A developer dumps a 500K-token codebase into a 1M context window. Why might quality still suffer?" → Lost-in-the-middle attention degradation and poor signal-to-noise ratio.

---

## What's Next

In **Chapter 16**, we cover **Evaluation & Quality Assurance** — how to build eval suites for Claude applications, measure prompt effectiveness, detect regression, and use model-graded evaluation at scale. This is the capstone of the Deployment & Operations domain.
