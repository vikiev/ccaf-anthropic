# Chapter 16: Prompt Caching & Reliability Patterns

> **Domain D5 — Production Operations & Reliability (15% of exam)**

---

## Why This Chapter Matters

You've built an agent that works beautifully in development. Then production hits: latency spikes, costs balloon, and a single API timeout cascades into a full outage. This chapter covers the two pillars that separate a demo from a production system: **prompt caching** (slash your costs and latency) and **reliability patterns** (keep running when things go wrong).

The exam tests whether you can design systems that are *economically viable* and *operationally resilient*. Let's build both.

---

## 16.1 Prompt Caching: The Mechanism

### What Is Prompt Caching?

Prompt caching allows you to mark portions of your prompt as cacheable so that repeated requests sharing the same prefix avoid re-processing identical content. Think of it as a CDN for your prompt tokens.

```
┌─────────────────────────────────────────────────────┐
│                  API Request                         │
├─────────────────────────────────────────────────────┤
│  System Prompt (cached)          ← 10,000 tokens   │
│  Tool Definitions (cached)       ←  3,000 tokens   │
│  Long Document Context (cached)  ← 50,000 tokens   │
│  ─── cache breakpoint ───                          │
│  User Message (NOT cached)       ←    200 tokens   │
└─────────────────────────────────────────────────────┘
```

### Cache Breakpoints

You control *where* caching stops using `cache_control` markers. The API caches everything from the beginning of the prompt up to (and including) the marked block.

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system=[
        {
            "type": "text",
            "text": "You are a legal document analyst. " * 500,
            "cache_control": {"type": "ephemeral"}
        }
    ],
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": long_contract_text,
                    "cache_control": {"type": "ephemeral"}
                },
                {
                    "type": "text",
                    "text": "Summarize the termination clause."
                }
            ]
        }
    ]
)
```

### TTL (Time-to-Live)

| Cache Type | TTL | Use Case |
|-----------|-----|----------|
| `ephemeral` | 5 minutes (refreshed on hit) | Multi-turn conversations, iterative workflows |
| Extended (1h) | 1 hour | Batch processing, long-running sessions |

The TTL resets on every cache **hit**, so active conversations keep their cache warm indefinitely.

### What Gets Cached (and in What Order)

The cache operates on a **prefix-matching** basis. The order matters:

```
1. System prompt blocks (in order)
2. Tool definitions (in order)
3. Message history (in order)
```

If *any* token changes before your cache breakpoint, everything after it is a cache **miss**.

---

## 16.2 Cache Economics: Hit vs. Miss

This is the single most important cost optimization for production Claude deployments.

| Operation | Cost (per 1M tokens, Sonnet) | Relative |
|-----------|------------------------------|----------|
| Standard input | $3.00 | 1x |
| Cache **write** (miss) | $3.75 | 1.25x |
| Cache **read** (hit) | $0.30 | 0.1x |

**A cache hit costs 90% less than a standard input token.**

### Break-Even Analysis

```
Cache write costs 1.25x. Cache read costs 0.1x.
Break-even: 1.25 + (N × 0.1) < N × 1.0
            1.25 < 0.9N
            N > 1.39

→ After just 2 requests sharing the same prefix, caching saves money.
```

### Real-World Savings Example

A customer support agent with a 15,000-token system prompt + tool definitions, handling 1,000 conversations/day:

| Scenario | Daily Input Cost | Monthly |
|----------|-----------------|---------|
| No caching | $45.00 | $1,350 |
| With caching (95% hit rate) | $5.85 | $175 |
| **Savings** | **$39.15/day** | **$1,175/mo** |

---

## 16.3 What to Cache: Strategic Placement

### High-Value Cache Targets

```python
tools = [
    {
        "name": "search_knowledge_base",
        "description": "Search the company knowledge base...",
        "input_schema": { ... }
    },
    {
        "name": "create_ticket",
        "description": "Create a support ticket...",
        "input_schema": { ... },
        "cache_control": {"type": "ephemeral"}
    }
]
```

Place `cache_control` on the **last** tool definition to cache all tools at once.

### Multi-Turn Conversation Caching

```python
messages = [
    {"role": "user", "content": "What's your refund policy?"},
    {"role": "assistant", "content": "Our refund policy..."},
    {"role": "user", "content": "Does it apply to digital goods?"},
    {"role": "assistant", "content": "Yes, for digital goods..."},
    {
        "role": "user",
        "content": [
            {
                "type": "text",
                "text": "What about subscriptions?",
                "cache_control": {"type": "ephemeral"}
            }
        ]
    }
]
```

Each turn extends the cached prefix. The conversation history grows, but you only pay full price for the *new* tokens.

---

## 16.4 Reliability Pattern: Retry with Exponential Backoff

APIs fail. Networks hiccup. Rate limits trigger. Production code must handle this gracefully.

```python
import time
import random
import anthropic

def call_with_retry(
    client,
    messages,
    max_retries=5,
    base_delay=1.0,
    max_delay=60.0
):
    for attempt in range(max_retries):
        try:
            return client.messages.create(
                model="claude-sonnet-4-20250514",
                max_tokens=4096,
                messages=messages
            )
        except anthropic.RateLimitError:
            delay = min(base_delay * (2 ** attempt), max_delay)
            jitter = random.uniform(0, delay * 0.1)
            time.sleep(delay + jitter)
        except anthropic.APIStatusError as e:
            if e.status_code >= 500:
                delay = min(base_delay * (2 ** attempt), max_delay)
                time.sleep(delay)
            else:
                raise
    raise RuntimeError("Max retries exceeded")
```

### Backoff Schedule

```
Attempt 1: fail → wait 1s
Attempt 2: fail → wait 2s
Attempt 3: fail → wait 4s
Attempt 4: fail → wait 8s
Attempt 5: fail → wait 16s → give up
```

**Exam tip:** Always add jitter. Without it, a fleet of clients retrying simultaneously creates a "thundering herd" that overwhelms the recovering service.

---

## 16.5 Reliability Pattern: Circuit Breaker

When a downstream service is *down*, retrying is wasteful and delays recovery. A circuit breaker stops calling a failing service and fails fast.

```
┌──────────┐    failures > threshold    ┌──────────┐
│  CLOSED  │ ─────────────────────────► │   OPEN   │
│ (normal) │                            │ (reject) │
└──────────┘                            └──────────┘
     ▲                                        │
     │          success on probe              │ timeout expires
     │                                        ▼
     │                                  ┌───────────┐
     └───────────────────────────────── │ HALF-OPEN │
                                        │  (probe)  │
                                        └───────────┘
```

```python
import time
from enum import Enum

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitBreaker:
    def __init__(self, failure_threshold=5, recovery_timeout=30):
        self.state = CircuitState.CLOSED
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.last_failure_time = None

    def call(self, func, *args, **kwargs):
        if self.state == CircuitState.OPEN:
            if time.time() - self.last_failure_time > self.recovery_timeout:
                self.state = CircuitState.HALF_OPEN
            else:
                raise CircuitOpenError("Circuit is open, failing fast")

        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise

    def _on_success(self):
        self.failure_count = 0
        self.state = CircuitState.CLOSED

    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
```

---

## 16.6 Reliability Pattern: Graceful Degradation

When your primary model is unavailable or overloaded, fall back to a smaller/faster model rather than failing entirely.

```python
MODEL_TIER = [
    "claude-sonnet-4-20250514",
    "claude-haiku-4-20250414",
]

def call_with_fallback(client, messages, max_tokens=4096):
    for model in MODEL_TIER:
        try:
            return client.messages.create(
                model=model,
                max_tokens=max_tokens,
                messages=messages
            )
        except (anthropic.APIStatusError, anthropic.APIConnectionError):
            continue
    raise AllModelsUnavailableError("All model tiers exhausted")
```

**Design principle:** Define what "degraded" means for your use case. A support chatbot falling back to Haiku still answers questions. A legal analysis tool falling back to Haiku might produce unacceptable output — in that case, queue the request instead.

---

## 16.7 Idempotent Tool Design

When an agent retries a tool call after a timeout, the tool might execute *twice*. Idempotent tools produce the same result regardless of how many times they're called.

| Tool | Idempotent? | Why |
|------|-------------|-----|
| `search_database(query)` | Yes | Read-only, same result |
| `create_order(items)` | **No** | Creates duplicate orders |
| `create_order(items, idempotency_key)` | Yes | Deduplicates on key |
| `send_email(to, body)` | **No** | Sends duplicate emails |
| `send_email(to, body, dedup_id)` | Yes | Skips if already sent |

```python
def create_ticket(subject, description, idempotency_key):
    existing = db.tickets.find_one({"idempotency_key": idempotency_key})
    if existing:
        return {"ticket_id": existing["id"], "status": "already_created"}

    ticket_id = db.tickets.insert({
        "subject": subject,
        "description": description,
        "idempotency_key": idempotency_key,
        "created_at": datetime.utcnow()
    })
    return {"ticket_id": ticket_id, "status": "created"}
```

---

## 16.8 Structured HITL (Human-in-the-Loop) Handoff

Not everything should be fully autonomous. High-stakes actions need human approval.

```python
HITL_THRESHOLDS = {
    "refund_amount": 500,
    "account_deletion": True,
    "external_email": True,
}

def execute_action(action):
    if requires_human_approval(action):
        approval = request_human_review(
            action=action,
            context=get_conversation_context(),
            timeout_minutes=30,
            on_timeout="escalate_to_queue"
        )
        if approval.status == "approved":
            return perform_action(action)
        elif approval.status == "modified":
            return perform_action(approval.modified_action)
        else:
            return {"status": "denied", "reason": approval.reason}
    return perform_action(action)
```

### Handoff State Machine

```
┌──────────┐     threshold hit     ┌──────────────┐
│ AUTONOMOUS│ ───────────────────► │ AWAITING_HUMAN│
└──────────┘                       └──────────────┘
                                         │
                          ┌──────────────┼──────────────┐
                          ▼              ▼              ▼
                    ┌──────────┐  ┌──────────┐  ┌──────────┐
                    │ APPROVED │  │ MODIFIED │  │  DENIED  │
                    └──────────┘  └──────────┘  └──────────┘
                          │              │              │
                          ▼              ▼              ▼
                    ┌─────────────────────────────────────────┐
                    │          RESUME AGENT LOOP               │
                    └─────────────────────────────────────────┘
```

---

## 16.9 Checkpoints for Long-Running Agents

Agents that run for minutes (or hours) must survive crashes. Checkpoint after every meaningful step.

```python
import json

class CheckpointedAgent:
    def __init__(self, agent_id, checkpoint_store):
        self.agent_id = agent_id
        self.store = checkpoint_store
        self.state = self._load_or_init()

    def _load_or_init(self):
        saved = self.store.get(self.agent_id)
        if saved:
            return json.loads(saved)
        return {"step": 0, "messages": [], "results": []}

    def run_step(self, step_fn):
        result = step_fn(self.state["messages"])
        self.state["step"] += 1
        self.state["results"].append(result)
        self.store.set(self.agent_id, json.dumps(self.state))
        return result

    def resume(self):
        return self.state["step"]
```

**Key design decisions:**
- Checkpoint *after* each tool execution, not before
- Store the full message history so the agent can resume context
- Use a durable store (Redis, DynamoDB, PostgreSQL) — not in-memory

---

## 16.10 Monitoring & Observability

You cannot improve what you cannot measure. Production agents need three pillars:

### Metrics

| Metric | What It Tells You | Alert Threshold |
|--------|-------------------|-----------------|
| Cache hit rate | Cost efficiency | < 70% → investigate |
| p95 latency | User experience | > 10s → degrade |
| Tool error rate | Downstream health | > 5% → circuit break |
| Token usage/request | Cost per interaction | Trending up → audit |
| HITL escalation rate | Autonomy level | > 30% → retrain prompts |

### Structured Logging

```python
import structlog

logger = structlog.get_logger()

def log_agent_step(agent_id, step, tool_name, duration_ms, tokens_used, cache_hit):
    logger.info(
        "agent_step",
        agent_id=agent_id,
        step=step,
        tool=tool_name,
        duration_ms=duration_ms,
        tokens=tokens_used,
        cache_hit=cache_hit,
        model="claude-sonnet-4-20250514"
    )
```

### Tracing

Wrap each agent run in a trace span. Each tool call becomes a child span. This gives you a full waterfall view of where time is spent.

```
Trace: agent-run-abc123 (total: 8.2s)
├── Span: llm-call-1 (2.1s) [cache_hit=true]
├── Span: tool-search_db (0.8s)
├── Span: llm-call-2 (3.5s) [cache_hit=true]
├── Span: tool-create_ticket (1.2s)
└── Span: llm-call-3 (0.6s) [cache_hit=true]
```

---

## Key Takeaways

1. **Cache breakpoints** mark the end of a cacheable prefix. Place them on the last stable block (system prompt, final tool def, or latest message).
2. **Cache hits cost 90% less** than standard input. The break-even is just 2 requests.
3. **Prefix ordering matters.** Any change before a breakpoint invalidates everything after it.
4. **Exponential backoff + jitter** prevents thundering herds during recovery.
5. **Circuit breakers** fail fast when a service is down, allowing recovery.
6. **Graceful degradation** means defining acceptable fallback behavior *before* an incident.
7. **Idempotent tools** use deduplication keys so retries don't cause side effects.
8. **HITL handoffs** need explicit thresholds, timeouts, and state machines.
9. **Checkpoint after every step** so long-running agents survive crashes.
10. **Observe everything:** cache hit rate, latency percentiles, tool error rates, token trends.

---

## What's Next

In **Chapter 17**, we dissect all 13 exam scenarios — the exact architectural situations you'll face on test day. You'll see which domains each scenario draws from, what decisions are being tested, and how to recognize the "best" answer under pressure.
