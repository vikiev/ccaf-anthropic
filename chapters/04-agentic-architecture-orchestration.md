# Chapter 4: Agentic Architecture & Orchestration

## This Is 27% of Your Exam

Domain 1 (Agentic Architecture & Orchestration) is the single largest domain. Roughly 1 in 4 questions will come from here. Master this chapter and you're a quarter of the way to passing.

## What Is an Agent?

An **agent** is a system where Claude doesn't just respond once — it **loops**, taking actions (tool calls), observing results, and deciding next steps until the task is complete.

```
Traditional LLM call:
  User → Prompt → Response → Done

Agent:
  User → Prompt → Think → Act → Observe → Think → Act → Observe → ... → Done
```

The key distinction: **the model controls the loop**, not your code. Your code provides tools; Claude decides when and how to use them.

## The Agentic Loop

The fundamental pattern:

```python
def agentic_loop(messages, tools):
    while True:
        response = client.messages.create(
            model="claude-sonnet-5",
            max_tokens=4096,
            messages=messages,
            tools=tools
        )
        
        # Check stop_reason — THE critical decision point
        if response.stop_reason == "end_turn":
            return response  # Task complete
        
        if response.stop_reason == "tool_use":
            # Extract tool calls from content blocks
            tool_results = []
            for block in response.content:
                if block.type == "tool_use":
                    result = execute_tool(block.name, block.input)
                    tool_results.append({
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": result
                    })
            
            # Append assistant response + tool results to history
            messages.append({"role": "assistant", "content": response.content})
            messages.append({"role": "user", "content": tool_results})
        
        elif response.stop_reason == "max_tokens":
            # Handle truncation — maybe continue or error
            raise Exception("Output truncated")
```

### Why `stop_reason` Is King

**Exam question pattern:** "Why use `stop_reason` instead of counting `tool_use` blocks?"

**Answer:** `stop_reason` is a single authoritative field set during generation, designed for control flow. Counting blocks forces enumeration of `response.content` and breaks on multi-block responses (where text and tool_use blocks are interspersed).

```python
# WRONG: Fragile block counting
tool_calls = [b for b in response.content if b.type == "tool_use"]
if len(tool_calls) > 0:
    # What if there are also text blocks? What if order changes?
    pass

# RIGHT: Authoritative stop_reason
if response.stop_reason == "tool_use":
    # Process all tool_use blocks in content
    pass
```

## Orchestration Patterns

The exam tests your ability to choose the right pattern for a given scenario.

### Pattern 1: Single Agent (Simple Loop)

```
┌─────────────────────────────────┐
│           SINGLE AGENT           │
│                                  │
│  ┌──────────────────────────┐   │
│  │  Claude (with tools)     │   │
│  │  Loop until end_turn     │   │
│  └──────────────────────────┘   │
│         │                        │
│    [Tool A] [Tool B] [Tool C]   │
└─────────────────────────────────┘
```

**When to use:** Task is well-defined, one model can handle it, tools are simple.

**Examples:** Customer support bot, data extraction, code review.

### Pattern 2: Hub-and-Spoke (Orchestrator + Subagents)

```
┌─────────────────────────────────────────────┐
│              ORCHESTRATOR                     │
│         (Claude - decides routing)           │
└──────┬──────────┬──────────┬────────────────┘
       │          │          │
  ┌────┴───┐ ┌───┴────┐ ┌───┴────┐
  │Worker A│ │Worker B│ │Worker C│
  │(search)│ │(code)  │ │(write) │
  └────────┘ └────────┘ └────────┘
```

**When to use:** Task decomposes into independent subtasks, each needing different tools/context.

**Critical rule:** Subagents NEVER inherit parent context. They start fresh with only what the orchestrator explicitly passes.

### Pattern 3: Multi-Agent Coordination

```
┌────────┐     ┌────────┐     ┌────────┐
│Agent A │◄───►│Agent B │◄───►│Agent C │
│(plan)  │     │(execute)│     │(verify)│
└────────┘     └────────┘     └────────┘
```

**When to use:** Complex workflows where agents need to communicate results to each other.

**Examples:** Research pipeline (search → analyze → write), code pipeline (plan → code → test → review).

## Session State Management

Agents need state across turns. Options:

| Approach | Pros | Cons |
|----------|------|------|
| Full history in messages | Simple, complete | Context window fills up |
| Summarized history | Saves tokens | Lossy, may lose details |
| External state (DB/file) | Persistent, scalable | More complex |
| Checkpoints | Resumable, debuggable | Storage overhead |

### The Progressive Summarization Trap

**Exam anti-pattern:** Summarizing conversation history at every turn to "save context."

**Why it's wrong:** Each summarization loses information. After 20 turns of summarization, critical early context is gone. The model makes decisions based on degraded information.

**Better approach:** Keep full history until context pressure forces action, then summarize strategically (preserve decisions, drop verbose tool outputs).

## Escalation Patterns

When should an agent escalate to a human?

```python
ESCALATION_TRIGGERS = [
    "confidence_below_threshold",    # Model is uncertain
    "tool_failure_repeated",         # Same tool fails 3+ times
    "loop_detected",                 # Agent repeating same actions
    "sensitive_action",              # Irreversible operations
    "token_budget_exceeded",         # Running too long
    "user_requested",                # Explicit human handoff
]
```

### Structured HITL (Human-in-the-Loop) Handoff

```python
def escalate_to_human(context):
    handoff = {
        "reason": context.escalation_reason,
        "summary": context.task_summary,
        "actions_taken": context.action_log,
        "current_state": context.state,
        "options": context.remaining_options,
        "question": "What should I do next?"
    }
    return present_to_human(handoff)
```

**Exam key:** The handoff must be **structured** — not just "I'm stuck." Include what was tried, what failed, and what options remain.

## Design Decisions the Exam Tests

| Decision | Options | Key Consideration |
|----------|---------|-------------------|
| Single vs multi-agent | Complexity, context isolation | Don't multi-agent what one agent can do |
| Synchronous vs async | Latency, throughput | Async for independent subtasks |
| Stateful vs stateless | Persistence, scalability | Stateless + external state for production |
| Max iterations | Safety, cost | Always cap the loop (prevent runaway) |
| Error handling | Retry, escalate, abort | Different errors need different responses |
| Model selection | Capability vs cost | Haiku for simple, Opus/Fable for complex |

## The 18-Tool Degradation Cliff

**Exam concept:** When you give Claude too many tools (roughly 18+), its ability to select the correct tool degrades significantly.

**Solutions:**
- Group related tools into fewer, broader tools
- Use subagents (each with a focused tool set)
- Dynamically load tools based on context
- Use `tool_choice` to constrain selection

## Key Takeaways

- The agentic loop is: call → check stop_reason → execute tools → repeat.
- `stop_reason` is THE control flow signal. Never count blocks instead.
- Three orchestration patterns: single agent, hub-and-spoke, multi-agent.
- Subagents NEVER inherit parent context — explicit handoff only.
- Progressive summarization is a trap — it degrades information over time.
- Always cap iterations and define escalation triggers.
- The 18-tool cliff means: fewer, better tools > many mediocre ones.
- Choose the simplest pattern that solves the problem.

## What's Next

Chapter 5 covers the Agent SDK — Anthropic's framework for building agentic systems — and the loop mechanics in detail.
