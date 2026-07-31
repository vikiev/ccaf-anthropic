# Chapter 6: Subagents & Multi-Agent Patterns

## When to Use Multiple Agents

The exam loves asking: "Should this be one agent or multiple?" Here's the decision framework:

### Use a Single Agent When:
- Task is linear (step A → B → C)
- All tools fit comfortably (< 15 tools)
- Context fits in one window
- No need for different models per step
- Latency matters (multi-agent adds round trips)

### Use Multiple Agents When:
- Task decomposes into independent subtasks
- Different subtasks need different tools (avoiding the 18-tool cliff)
- Different subtasks benefit from different models
- Context isolation prevents contamination
- Parallel execution saves time

## The Context Isolation Rule

**This is the #1 exam concept for multi-agent:**

> Subagents NEVER inherit parent context. They start with a blank slate.

```python
# The orchestrator must EXPLICITLY pass context
def delegate_research(task_description, relevant_context):
    subagent = Agent(
        model="claude-sonnet-5",
        tools=[web_search, read_url],
        system=f"You are a research specialist. Context: {relevant_context}"
    )
    return subagent.run(task_description)
```

**Why this matters:**
- Prevents context pollution (irrelevant info confusing the subagent)
- Enables focused tool sets (subagent only sees its tools)
- Allows different models per subagent
- Makes debugging easier (each agent's context is self-contained)

**Anti-pattern:** Dumping the entire parent conversation into a subagent's system prompt. This defeats the purpose of isolation.

## Hub-and-Spoke Pattern (Deep Dive)

```
                    ┌─────────────────┐
                    │  ORCHESTRATOR    │
                    │  (Opus 5)       │
                    │  Decides routing │
                    │  Aggregates     │
                    └───┬─────┬─────┬─┘
                        │     │     │
           ┌────────────┘     │     └────────────┐
           │                  │                   │
    ┌──────┴──────┐   ┌──────┴──────┐   ┌──────┴──────┐
    │  Research   │   │   Code      │   │   Writer    │
    │  (Sonnet 5) │   │  (Opus 5)   │   │  (Sonnet 5) │
    │  Tools:     │   │  Tools:     │   │  Tools:     │
    │  - search   │   │  - run_code │   │  - format   │
    │  - read_url │   │  - write_file│  │  - publish  │
    └─────────────┘   └─────────────┘   └─────────────┘
```

### Orchestrator Responsibilities

1. **Decompose** the user's request into subtasks
2. **Route** each subtask to the appropriate specialist
3. **Pass context** explicitly to each subagent
4. **Aggregate** results from subagents
5. **Synthesize** a final response
6. **Handle failures** (retry, reroute, escalate)

### Implementation

```python
@tool
def research_subagent(task: str, context: str) -> str:
    """Delegate a research task to the research specialist."""
    agent = Agent(
        model="claude-sonnet-5",
        tools=[web_search, read_url, summarize],
        system="You are a research specialist. Be thorough and cite sources.",
        max_turns=10
    )
    result = agent.run(f"Context: {context}\n\nTask: {task}")
    return result.output

@tool
def code_subagent(task: str, context: str) -> str:
    """Delegate a coding task to the code specialist."""
    agent = Agent(
        model="claude-opus-5",
        tools=[run_python, read_file, write_file],
        system="You are a senior developer. Write clean, tested code.",
        max_turns=15
    )
    result = agent.run(f"Context: {context}\n\nTask: {task}")
    return result.output

orchestrator = Agent(
    model="claude-opus-5",
    tools=[research_subagent, code_subagent],
    system="""You are a project manager coordinating specialists.
    Decompose tasks, delegate to the right specialist, and synthesize results.
    Always pass relevant context to subagents.""",
    max_turns=10
)
```

## Pipeline Pattern (Sequential Multi-Agent)

```
[Agent A] ──► [Agent B] ──► [Agent C] ──► [Agent D]
 (Plan)        (Execute)     (Test)        (Review)
```

Each agent's output becomes the next agent's input:

```python
def pipeline(task):
    plan = plan_agent.run(f"Create a plan for: {task}")
    code = code_agent.run(f"Implement this plan: {plan.output}")
    tests = test_agent.run(f"Write tests for: {code.output}")
    review = review_agent.run(f"Review this code and tests: {code.output}\n{tests.output}")
    return review.output
```

**When to use:** Tasks with clear sequential phases where each phase needs different expertise.

## Debate / Verification Pattern

```
┌──────────┐         ┌──────────┐
│ Agent A  │◄───────►│ Agent B  │
│ (Propose)│         │ (Critique)│
└──────────┘         └──────────┘
       │                    │
       └────────┬───────────┘
                ▼
         ┌──────────┐
         │  Judge   │
         │ (Decide) │
         └──────────┘
```

**When to use:** High-stakes decisions, code review, fact-checking.

```python
proposal = proposer_agent.run(f"Propose a solution for: {task}")
critique = critic_agent.run(f"Critique this proposal: {proposal.output}")
revision = proposer_agent.run(f"Revise based on critique: {critique.output}")
decision = judge_agent.run(f"Choose the best version:\nA: {proposal.output}\nB: {revision.output}")
```

## Anti-Patterns (Exam Favorites)

### Anti-Pattern 1: Over-Decomposition

```
WRONG: 10 agents for a task that one agent could do
  → Adds latency, cost, and coordination overhead
  → Each handoff loses information
  → Debugging nightmare

RIGHT: Use the minimum number of agents that provides clear benefit
```

### Anti-Pattern 2: Shared Mutable State

```
WRONG: Agents reading/writing the same state object
  → Race conditions, inconsistent state
  → Agents make decisions based on stale data

RIGHT: Pass immutable snapshots between agents
  → Each agent gets a consistent view
  → Orchestrator merges results
```

### Anti-Pattern 3: Infinite Delegation

```
WRONG: Orchestrator delegates to subagent, which delegates back
  → Circular dependency, infinite loop

RIGHT: Strict hierarchy — subagents cannot delegate upward
  → DAG structure, not cycles
```

### Anti-Pattern 4: Context Dumping

```
WRONG: Passing entire 50K-token parent context to every subagent
  → Wastes tokens, confuses the subagent
  → Defeats the purpose of isolation

RIGHT: Pass only the relevant subset
  → "Here's the specific task and the 3 facts you need"
```

## Exam Scenario: Multi-Agent Research System

This is one of the 13 exam scenarios. Typical questions:

**Q:** A research system needs to search the web, analyze documents, and write a report. Which architecture?

**A:** Hub-and-spoke with three specialists (search, analysis, writing) coordinated by an orchestrator. The orchestrator decomposes the research question, delegates search tasks, passes found documents to analysis, and sends analyzed findings to the writer.

**Q:** The analysis agent needs results from the search agent. How is context passed?

**A:** The orchestrator explicitly passes the search results to the analysis agent's prompt. The analysis agent does NOT have access to the search agent's conversation history.

**Q:** The search agent sometimes returns irrelevant results. How should the system handle this?

**A:** The orchestrator evaluates search results before passing them to analysis. If quality is low, it re-queries with refined terms. This is the orchestrator's quality gate responsibility.

## Key Takeaways

- Subagents NEVER inherit parent context — this is the golden rule.
- Hub-and-spoke: orchestrator decomposes, delegates, aggregates.
- Pipeline: sequential agents, each phase feeds the next.
- Debate: propose → critique → revise → judge (for high-stakes).
- Use the MINIMUM number of agents that provides clear benefit.
- Anti-patterns: over-decomposition, shared state, circular delegation, context dumping.
- The orchestrator is responsible for quality gates between stages.
- Each subagent should have a focused tool set (avoid 18-tool cliff).

## What's Next

Chapter 7 covers Tool Design & Tool Calling — the mechanism that gives agents their capabilities. This is Domain 2 (18% of the exam).
