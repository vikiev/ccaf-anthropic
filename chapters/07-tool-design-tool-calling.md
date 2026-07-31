# Chapter 7: Tool Design & Tool Calling

**Domain D2 — Tool Use & Integration | Exam Weight: 18%**

---

## Why This Chapter Matters

Tool use is where Claude stops being a text generator and starts being an *agent*. On the CCA-F exam, you'll be tested on how tools are defined, how Claude selects them, and how to design schemas that produce reliable, deterministic behavior. This is the highest-weighted domain on the exam — treat it accordingly.

---

## 7.1 Tool Definition Structure

Every tool you give Claude is a JSON object with three fields:

```python
tool = {
    "name": "get_weather",
    "description": "Retrieves current weather for a given city. Returns temperature in Celsius and a short condition string.",
    "input_schema": {
        "type": "object",
        "properties": {
            "city": {
                "type": "string",
                "description": "The city name, e.g. 'London' or 'New York'"
            },
            "units": {
                "type": "string",
                "enum": ["celsius", "fahrenheit"],
                "description": "Temperature unit. Defaults to celsius."
            }
        },
        "required": ["city"]
    }
}
```

| Field | Purpose | Exam Tip |
|-------|---------|----------|
| `name` | Identifier Claude uses in its response | Use verb_noun format (`get_weather`, `create_ticket`) |
| `description` | Tells Claude *when* and *why* to use the tool | This is the selection signal — write it like an API doc |
| `input_schema` | JSON Schema defining valid parameters | Constrain with enums, patterns, and required fields |

---

## 7.2 Descriptions as the Deterministic Selector

Here's the critical mental model:

```
┌─────────────────────────────────────────────────────┐
│              Claude's Tool Selection                 │
│                                                     │
│   User Prompt ──► Match against descriptions ──►   │
│                   Pick best-fit tool(s)             │
│                                                     │
│   The description IS the routing logic.             │
│   No description = no selection.                    │
│   Bad description = wrong selection.                │
└─────────────────────────────────────────────────────┘
```

Claude does **not** inspect your backend code. It reads the `description` string and decides. Think of descriptions as the deterministic selector — they replace what would otherwise be an if/else routing tree.

**Good description:**
> "Searches the internal knowledge base for articles matching a query string. Returns up to 10 results with title, snippet, and URL. Use this when the user asks about company policies or product documentation."

**Bad description:**
> "Searches stuff."

---

## 7.3 The 18-Tool Degradation Cliff

Anthropic's research shows a measurable drop in tool selection accuracy as tool count increases:

```
Accuracy
  100% │████████████████████████
   95% │████████████████████████
   90% │██████████████████████▓▓
   85% │██████████████████▓▓▓▓▓▓
   80% │████████████████▓▓▓▓▓▓▓▓
   75% │████████████▓▓▓▓▓▓▓▓▓▓▓▓
   70% │████████▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓
       └──────────────────────────── Tool Count
        1   5   10   15   18  25  50
                              ▲
                         Degradation
                          Cliff
```

**Exam rule of thumb:** Keep active tools under 15–18 per request. If you have 40 tools, group them and present only the relevant subset per turn.

---

## 7.4 tool_choice Modes

You control *whether* Claude must use a tool via the `tool_choice` parameter:

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=[get_weather_tool, search_tool],
    tool_choice={"type": "auto"},
    messages=[{"role": "user", "content": "What's the weather in Tokyo?"}]
)
```

| Mode | Behavior | Use Case |
|------|----------|----------|
| `auto` | Claude decides whether to call a tool | Default; general conversation |
| `any` | Claude *must* call at least one tool | Force structured output |
| `tool` | Claude *must* call the named tool | Deterministic pipelines |
| `none` | Claude must NOT call any tool | Pure text generation phase |

Forced tool example:

```python
tool_choice={"type": "tool", "name": "get_weather"}
```

---

## 7.5 Tool Result Format and isError

After Claude emits a `tool_use` block, your code executes the tool and returns a `tool_result`:

```python
tool_result_message = {
    "role": "user",
    "content": [
        {
            "type": "tool_result",
            "tool_use_id": tool_use_block.id,
            "content": '{"temperature": 22, "condition": "Partly cloudy"}',
            "is_error": False
        }
    ]
}
```

When something goes wrong, set `is_error: True` and provide a useful message:

```python
{
    "type": "tool_result",
    "tool_use_id": tool_use_block.id,
    "content": "City 'Atlantis' not found in weather database.",
    "is_error": True
}
```

---

## 7.6 The Four isError Categories

The exam expects you to classify errors correctly:

| Category | Example | Recovery Strategy |
|----------|---------|-------------------|
| **Transient** | API timeout, rate limit | Retry with backoff |
| **Input** | Invalid parameter, missing field | Ask user or re-prompt Claude |
| **Permission** | Auth token expired, 403 | Escalate to user; do not retry blindly |
| **Fatal** | Service decommissioned, schema mismatch | Abort; surface to developer |

Claude can reason about `is_error` results and adjust its approach — but only if your error message is descriptive. `"Error"` is useless. `"Rate limited: retry after 30s"` gives Claude actionable context.

---

## 7.7 Best Practices

1. **Descriptive names** — `create_jira_ticket`, not `do_thing`
2. **Rich descriptions** — Include when to use, what it returns, and edge cases
3. **Constrained schemas** — Use `enum`, `pattern`, `minLength`, `maximum`
4. **One job per tool** — Don't build a Swiss Army knife
5. **Idempotent where possible** — Makes retries safe
6. **Return structured data** — JSON, not prose paragraphs

---

## 7.8 Anti-Patterns (Exam Favorites)

| Anti-Pattern | Why It Fails | Fix |
|--------------|--------------|-----|
| Vague description ("handles data") | Claude can't route correctly | Describe inputs, outputs, and trigger conditions |
| Overlapping tools (`search_v1`, `search_v2`) | Ambiguous selection; Claude guesses | Consolidate or clearly scope each |
| 20+ parameters | Claude hallucinates values | Split into multiple focused tools |
| No `required` fields | Claude omits critical params | Mark all mandatory fields |
| Free-text where enum works | Invalid values slip through | Constrain with `enum` |

---

## 7.9 Full Tool Use Flow (Python)

```python
import anthropic
import json

client = anthropic.Anthropic()

tools = [
    {
        "name": "get_weather",
        "description": "Gets current weather for a city. Returns temp (C) and condition.",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "City name"}
            },
            "required": ["city"]
        }
    }
]

messages = [{"role": "user", "content": "Weather in Paris?"}]

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=tools,
    messages=messages
)

for block in response.content:
    if block.type == "tool_use":
        result = execute_tool(block.name, block.input)
        messages.append({"role": "assistant", "content": response.content})
        messages.append({
            "role": "user",
            "content": [{
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": json.dumps(result)
            }]
        })

final = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=tools,
    messages=messages
)
print(final.content[0].text)
```

---

## Key Takeaways

- Tool descriptions are the **routing logic** — Claude selects tools based on them, not your code.
- Stay under **18 tools** per request to avoid accuracy degradation.
- Use `tool_choice` to control determinism: `auto` for flexibility, `tool` for pipelines.
- Always set `is_error: True` with a **descriptive message** so Claude can recover.
- Classify errors into transient / input / permission / fatal for proper handling.
- Constrain schemas aggressively — enums and required fields prevent hallucinated inputs.

---

## What's Next

In **Chapter 8**, we explore the **Model Context Protocol (MCP)** — the open standard that lets you expose tools, resources, and prompts through a unified interface. You'll learn when MCP replaces inline tool definitions and how to build an MCP server from scratch.
