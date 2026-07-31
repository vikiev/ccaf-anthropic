# Chapter 5: Agent SDK & Agentic Loops

## The Agent SDK

Anthropic's Agent SDK provides a structured framework for building agentic systems. It abstracts the loop mechanics so you focus on tools and logic.

### Core Concepts

```python
from anthropic_agent import Agent, tool

@tool
def search_database(query: str) -> str:
    """Search the product database for matching items."""
    results = db.search(query)
    return format_results(results)

@tool
def send_email(to: str, subject: str, body: str) -> str:
    """Send an email to the specified recipient."""
    email_service.send(to, subject, body)
    return f"Email sent to {to}"

agent = Agent(
    model="claude-sonnet-5",
    tools=[search_database, send_email],
    system="You are a helpful customer support agent.",
    max_turns=20  # Safety cap
)

result = agent.run("Find the order status for order #12345 and email the customer")
```

### Agent Configuration

| Parameter | Purpose | Exam Relevance |
|-----------|---------|---------------|
| `model` | Which Claude model | Match capability to task |
| `tools` | Available actions | Tool design (Chapter 7) |
| `system` | Behavior instructions | Prompt engineering (Chapter 12) |
| `max_turns` | Loop safety cap | Prevents runaway agents |
| `stop_condition` | Custom stop logic | Beyond stop_reason |

## Loop Mechanics Deep Dive

### The Turn Structure

Each "turn" in the agentic loop:

```
Turn N:
  1. Send messages + tools to Claude
  2. Receive response
  3. Parse content blocks
  4. If stop_reason == "tool_use":
     a. Extract all tool_use blocks
     b. Execute each tool
     c. Build tool_result messages
     d. Append to history
     e. Go to Turn N+1
  5. If stop_reason == "end_turn":
     a. Extract final text
     b. Return result
  6. If stop_reason == "max_tokens":
     a. Handle truncation
```

### Parallel Tool Calls

Claude can request **multiple tools in a single response**:

```json
{
  "stop_reason": "tool_use",
  "content": [
    {"type": "text", "text": "Let me check both sources."},
    {"type": "tool_use", "id": "toolu_01A", "name": "search_db", "input": {"query": "orders"}},
    {"type": "tool_use", "id": "toolu_01B", "name": "search_db", "input": {"query": "shipping"}}
  ]
}
```

You must return a `tool_result` for **every** `tool_use` block:

```python
tool_results = []
for block in response.content:
    if block.type == "tool_use":
        result = execute_tool(block.name, block.input)
        tool_results.append({
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": result
        })

messages.append({"role": "assistant", "content": response.content})
messages.append({"role": "user", "content": tool_results})
```

### Error Handling in Tools

```python
@tool
def risky_operation(param: str) -> str:
    """Perform a potentially failing operation."""
    try:
        result = do_something(param)
        return result
    except SpecificError as e:
        return f"ERROR: {str(e)}. Try a different approach."
```

**Key principle:** Return errors as tool_result content (not exceptions). Let Claude see the error and decide how to handle it. The model is remarkably good at adapting when it sees error messages.

### The isError Flag

Tool results can signal errors explicitly:

```python
tool_results.append({
    "type": "tool_result",
    "tool_use_id": block.id,
    "content": "File not found: /path/to/file.txt",
    "is_error": True  # Explicit error signal
})
```

**Four isError categories (exam topic):**

| Category | Example | Model Behavior |
|----------|---------|---------------|
| Transient | Network timeout | Retry same tool |
| Input error | Invalid parameter | Adjust parameters |
| Permission | Access denied | Try alternative approach |
| Fatal | Service unavailable | Escalate or abort |

## Session State Patterns

### Pattern: Accumulating Context

```python
class AgentSession:
    def __init__(self):
        self.messages = []
        self.tools_used = []
        self.state = {}
    
    def add_turn(self, response):
        self.messages.append({"role": "assistant", "content": response.content})
        for block in response.content:
            if block.type == "tool_use":
                self.tools_used.append(block.name)
    
    def get_context_summary(self):
        return {
            "turns": len(self.messages) // 2,
            "tools_used": self.tools_used,
            "state": self.state
        }
```

### Pattern: Checkpoint and Resume

```python
import json

def save_checkpoint(session, path):
    checkpoint = {
        "messages": session.messages,
        "state": session.state,
        "timestamp": datetime.now().isoformat()
    }
    with open(path, 'w') as f:
        json.dump(checkpoint, f)

def resume_checkpoint(path):
    with open(path, 'r') as f:
        data = json.load(f)
    session = AgentSession()
    session.messages = data["messages"]
    session.state = data["state"]
    return session
```

**Exam relevance:** Long-running agents need checkpoints for:
- Crash recovery
- Human review points
- Debugging
- Cost management (don't re-run completed steps)

## Loop Safety

### Maximum Turns

```python
agent = Agent(
    model="claude-sonnet-5",
    tools=tools,
    max_turns=25  # Hard cap
)
```

### Loop Detection

```python
def detect_loop(recent_actions, window=3):
    """Detect if agent is repeating the same actions."""
    if len(recent_actions) < window * 2:
        return False
    recent = recent_actions[-window:]
    previous = recent_actions[-window*2:-window]
    return recent == previous
```

### Budget Controls

```python
MAX_TOKENS_PER_SESSION = 100_000
MAX_COST_PER_SESSION = 5.00  # dollars

def check_budget(session):
    total_tokens = sum(m.get("usage", {}).get("output_tokens", 0) for m in session.responses)
    if total_tokens > MAX_TOKENS_PER_SESSION:
        raise BudgetExceeded("Token budget exceeded")
```

## Orchestration with the Agent SDK

### Hub-and-Spoke

```python
research_agent = Agent(model="claude-sonnet-5", tools=[web_search, read_url])
code_agent = Agent(model="claude-opus-5", tools=[run_code, write_file])
writer_agent = Agent(model="claude-sonnet-5", tools=[format_doc])

orchestrator = Agent(
    model="claude-opus-5",
    tools=[
        delegate_to_research,  # Wraps research_agent.run()
        delegate_to_code,      # Wraps code_agent.run()
        delegate_to_writer,    # Wraps writer_agent.run()
    ],
    system="You coordinate a team of specialists. Delegate tasks appropriately."
)
```

**Critical:** Each subagent starts with a FRESH context. The orchestrator must pass all relevant information explicitly.

## Key Takeaways

- The Agent SDK abstracts the loop: define tools, set constraints, call `run()`.
- Each turn: send → receive → check stop_reason → execute tools → repeat.
- Claude can request multiple tools in one response — handle all of them.
- Return errors as tool_result content with `is_error: True` — let Claude adapt.
- Always set `max_turns` — runaway agents burn tokens and money.
- Checkpoints enable crash recovery and human review.
- Subagents get fresh context — explicit information handoff is mandatory.
- Loop detection and budget controls are production necessities.

## What's Next

Chapter 6 covers subagents and multi-agent patterns in depth — when to decompose, how to coordinate, and the anti-patterns to avoid.
