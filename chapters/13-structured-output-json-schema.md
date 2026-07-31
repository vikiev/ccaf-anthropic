# Chapter 13: Structured Output & JSON Schema

> **Domain D4 – Prompt Engineering (20% of exam)**
> Estimated study time: 45 minutes

---

## In This Chapter

- Why `tool_use` is the canonical structured-output mechanism
- The "dummy tool" pattern for forcing JSON output
- JSON Schema definition and validation
- Retry loops for schema validation failures
- Few-shot examples for deterministic output
- Free-form text vs JSON mode vs tool_use comparison
- Structured data extraction patterns
- Common pitfalls and exam scenarios

---

## 13.1 The Core Insight: tool_use IS Structured Output

Here's the mental model that trips up most candidates:

```
┌──────────────────────────────────────────────────────────────┐
│           STRUCTURED OUTPUT IN CLAUDE                         │
│                                                              │
│   "I need JSON back" ──► Don't ask for JSON in text.        │
│                          USE A TOOL DEFINITION.              │
│                                                              │
│   tool_use gives you:                                        │
│     ✓ Schema-enforced structure                              │
│     ✓ Typed fields (string, number, enum, array)            │
│     ✓ Required field guarantees                              │
│     ✓ Parseable output (no regex on prose)                  │
│                                                              │
│   Free-form "respond in JSON" gives you:                    │
│     ✗ Trailing commas                                        │
│     ✗ Markdown code fences around the JSON                  │
│     ✗ Missing fields                                         │
│     ✗ Inconsistent nesting                                   │
└──────────────────────────────────────────────────────────────┘
```

The Anthropic API does not have a separate "JSON mode" like some providers. The **tool_use mechanism is the structured output mechanism**. Even when you aren't calling an external service, you define a tool whose `input_schema` describes the shape of data you want back.

---

## 13.2 The Dummy Tool Pattern

When you want structured data extracted from text — not an actual tool call — you define a tool that will never execute. You force Claude to "call" it, then read the `input` as your structured result.

```python
import anthropic
import json

client = anthropic.Anthropic()

extraction_tool = {
    "name": "extract_invoice_data",
    "description": "Extracts structured fields from an invoice document.",
    "input_schema": {
        "type": "object",
        "properties": {
            "vendor_name": {"type": "string"},
            "invoice_number": {"type": "string"},
            "date": {"type": "string", "pattern": "^\\d{4}-\\d{2}-\\d{2}$"},
            "line_items": {
                "type": "array",
                "items": {
                    "type": "object",
                    "properties": {
                        "description": {"type": "string"},
                        "quantity": {"type": "integer", "minimum": 1},
                        "unit_price": {"type": "number"}
                    },
                    "required": ["description", "quantity", "unit_price"]
                }
            },
            "total": {"type": "number"}
        },
        "required": ["vendor_name", "invoice_number", "date", "line_items", "total"]
    }
}

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=[extraction_tool],
    tool_choice={"type": "tool", "name": "extract_invoice_data"},
    messages=[{
        "role": "user",
        "content": "Extract data from this invoice:\n\n" + invoice_text
    }]
)

tool_block = next(b for b in response.content if b.type == "tool_use")
structured_data = tool_block.input
```

Notice: we never execute the tool. The `tool_block.input` **is** our structured output.

---

## 13.3 JSON Schema as a Contract

The `input_schema` field accepts standard JSON Schema (draft 2020-12 subset). Use it aggressively:

| Schema Keyword | Purpose | Example |
|----------------|---------|---------|
| `type` | Enforce data type | `"type": "integer"` |
| `enum` | Restrict to known values | `"enum": ["low", "medium", "high"]` |
| `pattern` | Regex validation | `"pattern": "^[A-Z]{2}-\\d{4}$"` |
| `minimum` / `maximum` | Numeric bounds | `"minimum": 0, "maximum": 100` |
| `minLength` / `maxLength` | String length bounds | `"minLength": 1` |
| `items` | Array element schema | See nested example above |
| `required` | Mandatory fields | `"required": ["name", "email"]` |
| `additionalProperties` | Reject unknown fields | `"additionalProperties": false` |

### Schema Design Rules

```
┌─────────────────────────────────────────────────────┐
│           SCHEMA DESIGN HIERARCHY                    │
│                                                     │
│   1. Mark ALL mandatory fields as required          │
│   2. Use enum wherever values are finite            │
│   3. Add pattern constraints for IDs/dates/codes    │
│   4. Set additionalProperties: false                │
│   5. Keep nesting ≤ 3 levels deep                  │
│   6. One schema = one concept (don't overload)      │
└─────────────────────────────────────────────────────┘
```

---

## 13.4 Retry Loops for Validation Failures

Even with `tool_choice` forcing, edge cases produce invalid output. Build a validation retry loop:

```python
import jsonschema

MAX_RETRIES = 3

def extract_structured(text, tool_def, schema):
    messages = [{"role": "user", "content": text}]

    for attempt in range(MAX_RETRIES):
        response = client.messages.create(
            model="claude-sonnet-4-20250514",
            max_tokens=1024,
            tools=[tool_def],
            tool_choice={"type": "tool", "name": tool_def["name"]},
            messages=messages
        )

        tool_block = next(
            (b for b in response.content if b.type == "tool_use"), None
        )

        if tool_block is None:
            messages.append({"role": "assistant", "content": response.content})
            messages.append({
                "role": "user",
                "content": "You must respond using the tool. Try again."
            })
            continue

        try:
            jsonschema.validate(tool_block.input, schema)
            return tool_block.input
        except jsonschema.ValidationError as e:
            messages.append({"role": "assistant", "content": response.content})
            messages.append({
                "role": "user",
                "content": f"Validation failed: {e.message}. Fix and retry."
            })

    raise RuntimeError("Extraction failed after max retries")
```

**Exam insight:** The retry loop feeds the *error message back to Claude* so it can self-correct. This is more effective than simply re-sending the same prompt.

---

## 13.5 Few-Shot Examples for Deterministic Extraction

When the extraction task is ambiguous, add examples in the user message:

```python
messages = [
    {
        "role": "user",
        "content": """Extract sentiment and entities from reviews.

Example 1:
Input: "The battery life is amazing but the screen cracks easily."
Output: {"sentiment": "mixed", "positive_aspects": ["battery life"], "negative_aspects": ["screen durability"]}

Example 2:
Input: "Terrible customer service, waited 3 hours."
Output: {"sentiment": "negative", "positive_aspects": [], "negative_aspects": ["customer service", "wait time"]}

Now extract from:
"The keyboard feels great but the trackpad is unresponsive."
"""
    }
]
```

Few-shot examples reduce variance by anchoring the model to your exact output shape. For structured extraction, **2-3 examples** typically suffice.

---

## 13.6 Comparison: Three Approaches to Structure

| Approach | Reliability | Parseability | Token Cost | Best For |
|----------|-------------|--------------|------------|----------|
| Free-form "respond in JSON" | Low (~70%) | Fragile (regex needed) | Lowest | Prototyping only |
| Prefilled assistant `{` | Medium (~85%) | Moderate | Low | Simple flat objects |
| **tool_use with schema** | **High (~98%)** | **Guaranteed parseable** | **Medium** | **Production systems** |

### The Prefill Trick (Legacy Approach)

```python
messages = [
    {"role": "user", "content": "Extract name and age. Respond in JSON."},
    {"role": "assistant", "content": "{"}
]
```

This nudges Claude to continue JSON but provides **no schema enforcement**. Fields can be missing, types can be wrong. Use only for quick prototypes.

### When Free-Form Is Acceptable

- Human will read the output (no downstream parsing)
- The structure is trivially simple (a single number or word)
- You're in an exploratory/prototyping phase

---

## 13.7 Structured Data Extraction Patterns

### Pattern 1: Document Classification

```python
classification_tool = {
    "name": "classify_document",
    "description": "Classifies a document by type, language, and confidence.",
    "input_schema": {
        "type": "object",
        "properties": {
            "doc_type": {
                "type": "string",
                "enum": ["invoice", "contract", "receipt", "letter", "other"]
            },
            "language": {"type": "string", "pattern": "^[a-z]{2}$"},
            "confidence": {"type": "number", "minimum": 0, "maximum": 1},
            "key_entities": {
                "type": "array",
                "items": {"type": "string"},
                "maxItems": 10
            }
        },
        "required": ["doc_type", "language", "confidence"]
    }
}
```

### Pattern 2: Multi-Step Agent Decision

```python
decision_tool = {
    "name": "agent_decision",
    "description": "Records the agent's next action decision with reasoning.",
    "input_schema": {
        "type": "object",
        "properties": {
            "action": {
                "type": "string",
                "enum": ["search", "ask_user", "execute", "escalate", "finish"]
            },
            "reasoning": {"type": "string", "maxLength": 500},
            "parameters": {"type": "object"},
            "confidence": {"type": "number", "minimum": 0, "maximum": 1}
        },
        "required": ["action", "reasoning", "confidence"]
    }
}
```

### Pattern 3: Batch Extraction

```python
batch_tool = {
    "name": "extract_contacts",
    "description": "Extracts all contact entries from unstructured text.",
    "input_schema": {
        "type": "object",
        "properties": {
            "contacts": {
                "type": "array",
                "items": {
                    "type": "object",
                    "properties": {
                        "name": {"type": "string"},
                        "email": {"type": "string", "format": "email"},
                        "phone": {"type": "string"},
                        "company": {"type": "string"}
                    },
                    "required": ["name"]
                }
            },
            "total_found": {"type": "integer", "minimum": 0}
        },
        "required": ["contacts", "total_found"]
    }
}
```

---

## 13.8 Common Pitfalls

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Schema too complex (>5 nested levels) | Claude truncates or omits deep fields | Flatten; split into multiple calls |
| Missing `required` array | Optional fields returned as null randomly | Mark all mandatory fields explicitly |
| No `enum` for categorical fields | Claude invents novel category names | Always constrain finite sets |
| Using `tool_choice: auto` for extraction | Claude sometimes responds in prose | Use `tool_choice: {"type": "tool", ...}` |
| Schema description too terse | Claude misinterprets field semantics | Add 1-sentence description per property |
| Expecting perfect output without retry | ~2% failure rate in production | Always wrap in validation + retry |
| One mega-schema for everything | 30+ fields, Claude loses track | Decompose into focused schemas |

---

## 13.9 The Exam Scenario: Structured Data Extraction

Expect a question like:

> *A team needs to extract 15 fields from PDF invoices with 99%+ accuracy. They're currently asking Claude to "respond in JSON" and getting inconsistent results. What is the BEST recommendation?*

**Correct answer path:**
1. Define a tool with a strict `input_schema` (all 15 fields, typed, required)
2. Use `tool_choice: {"type": "tool", "name": "extract_invoice"}` to force usage
3. Add a validation retry loop with `jsonschema`
4. Include 2-3 few-shot examples for ambiguous fields

**Wrong answers to eliminate:**
- "Add more examples to the system prompt" (insufficient without schema enforcement)
- "Switch to a larger model" (the problem is structural, not capability)
- "Use a regex parser on the text output" (fragile, defeats the purpose)

---

## Key Takeaways

- **tool_use is the structured output mechanism** in the Anthropic API. There is no separate JSON mode.
- The "dummy tool" pattern forces structured extraction without executing anything.
- `tool_choice: {"type": "tool", "name": "..."}` guarantees Claude uses your schema.
- Always validate output with `jsonschema` and build a **retry loop** that feeds errors back.
- Constrain schemas aggressively: `enum`, `pattern`, `required`, `additionalProperties: false`.
- Keep schemas under 3 nesting levels and under ~15 fields per tool.
- Few-shot examples (2-3) anchor ambiguous extraction tasks.

---

## Exam Tips

- If a question mentions "inconsistent JSON output," the answer involves **tool_use + schema**, not "better prompting."
- Know the difference between `tool_choice: any` (must use *some* tool) and `tool_choice: tool` (must use *this specific* tool).
- "Prefilling the assistant turn with `{`" is a valid but weaker technique — know its limitations.
- Retry loops should feed the **validation error message** back to Claude, not just re-send the original prompt.

---

## What's Next

In **Chapter 14**, we dive into **System Prompts & Attention Engineering** — how to structure the highest-priority instruction layer, position critical information for maximum model attention, and architect system prompts for production agents.
