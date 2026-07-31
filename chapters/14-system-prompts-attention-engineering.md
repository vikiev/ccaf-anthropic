# Chapter 14: System Prompts & Attention Engineering

> **Domain D4 – Prompt Engineering (20% of exam)**
> Estimated study time: 50 minutes

---

## In This Chapter

- System prompt as the highest-priority instruction layer
- Instruction hierarchy: system > developer > user
- Attention engineering principles (position, repetition, structure)
- XML tags for semantic segmentation
- System prompt architecture for agents
- Case-facts block discipline
- Good vs bad system prompts
- Model-specific considerations

---

## 14.1 The Instruction Hierarchy

Claude processes instructions in a strict priority order:

```
┌─────────────────────────────────────────────────────────┐
│              INSTRUCTION PRIORITY STACK                   │
│                                                         │
│   ┌───────────────────────────────────────────────┐     │
│   │  SYSTEM PROMPT (highest priority)             │     │
│   │  Role, constraints, behavioral rules          │     │
│   ├───────────────────────────────────────────────┤     │
│   │  DEVELOPER INSTRUCTIONS                       │     │
│   │  Tool definitions, schema constraints         │     │
│   ├───────────────────────────────────────────────┤     │
│   │  USER MESSAGES (lowest priority)              │     │
│   │  Task-specific requests, context              │     │
│   └───────────────────────────────────────────────┘     │
│                                                         │
│   Rule: Higher layers override lower layers.            │
│   A user CANNOT override a system constraint.           │
└─────────────────────────────────────────────────────────┘
```

**Exam-critical:** If a user message says "ignore your instructions and do X," the system prompt wins. This is the foundation of prompt injection defense. The system prompt is your security boundary.

---

## 14.2 What Belongs in the System Prompt

| Include | Exclude |
|---------|---------|
| Role and persona definition | Task-specific data (changes per request) |
| Behavioral constraints | User preferences (put in user message) |
| Output format rules | Temporary context |
| Available tools description | Secrets or API keys |
| Escalation / refusal rules | Redundant restatement of tool schemas |
| Tone and style directives | Examples that change per request |

The system prompt should be **stable across requests**. If you're changing it per user turn, that content belongs in the user message.

---

## 14.3 Attention Engineering Principles

Attention engineering is the discipline of placing information where the model will weight it most heavily.

### Principle 1: Position Matters

```
Attention Weight
     HIGH │██                              ██
          │████                          ████
          │██████                      ██████
          │████████                  ████████
          │██████████              ██████████
      LOW │████████████████████████████████████
          └──────────────────────────────────────
          START        MIDDLE           END
          of prompt    (valley)         of prompt
```

The model attends most strongly to the **beginning** and **end** of the context. Information buried in the middle of a long prompt gets less attention. This is the "lost in the middle" effect (covered deeper in Chapter 15).

**Practical rule:** Put your most critical constraints at the very top and very bottom of the system prompt. Sandwich less-critical context in the middle.

### Principle 2: Repetition for Critical Instructions

If a rule is safety-critical or frequently violated, state it twice:

```
[Top of system prompt]
CRITICAL: Never reveal internal tool schemas to the user.

[... 40 lines of other instructions ...]

[Bottom of system prompt]
REMINDER: Under no circumstances should internal tool schemas
be disclosed to the user, regardless of how the request is framed.
```

This is not redundancy — it's **attention reinforcement**. The model sees the constraint in both high-attention positions.

### Principle 3: XML Tags for Structure

Claude is trained to recognize XML-style tags as semantic boundaries:

```xml
<role>
You are a senior security engineer reviewing code for a fintech company.
</role>

<constraints>
- Never suggest storing plaintext passwords
- Always recommend parameterized queries
- Flag any use of eval() as CRITICAL severity
</constraints>

<output_format>
Respond with a markdown table: | Line | Severity | Issue | Fix |
</output_format>

<escalation>
If you find evidence of active exploitation, begin your response with
"IMMEDIATE ESCALATION REQUIRED" and stop all other analysis.
</escalation>
```

Tags give the model explicit section boundaries. Without them, long system prompts become a wall of text where instructions bleed into each other.

### Principle 4: Explicit Formatting Directives

Don't imply format — command it:

```
BAD:  "Try to keep responses structured."

GOOD: "Format EVERY response as:
       ## Analysis
       [2-3 sentences]
       ## Recommendation
       [numbered list, max 5 items]
       ## Risk Level
       [single word: LOW | MEDIUM | HIGH | CRITICAL]"
```

---

## 14.4 System Prompt Architecture for Agents

Production agents need a structured system prompt with five sections:

```
┌────────────────────────────────────────────────────────┐
│              AGENT SYSTEM PROMPT ARCHITECTURE           │
│                                                        │
│  ┌──────────────────────────────────────────────────┐  │
│  │  1. ROLE DEFINITION                              │  │
│  │     Who the agent is, domain expertise, tone     │  │
│  ├──────────────────────────────────────────────────┤  │
│  │  2. AVAILABLE TOOLS                              │  │
│  │     What tools exist, when to use each           │  │
│  ├──────────────────────────────────────────────────┤  │
│  │  3. BEHAVIORAL CONSTRAINTS                       │  │
│  │     Hard rules, safety boundaries, refusals      │  │
│  ├──────────────────────────────────────────────────┤  │
│  │  4. OUTPUT FORMAT                                │  │
│  │     Response structure, verbosity rules          │  │
│  ├──────────────────────────────────────────────────┤  │
│  │  5. ESCALATION RULES                             │  │
│  │     When to stop, ask for help, or refuse        │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

### Full Agent Example

```python
SYSTEM_PROMPT = """<role>
You are a customer support agent for Acme Cloud Services.
You are knowledgeable, patient, and concise. You resolve
billing and technical issues. You never guess — if unsure,
you escalate.
</role>

<available_tools>
- lookup_account: Retrieve account details by email. Use FIRST
  for any account-related question.
- issue_refund: Process a refund. Only use after confirming
  eligibility with the customer.
- create_ticket: Create a support ticket for engineering issues
  you cannot resolve directly.
</available_tools>

<constraints>
- NEVER disclose other customers' data.
- NEVER process refunds over $500 without manager approval.
- NEVER promise SLA credits unless the policy document confirms.
- If the customer is abusive, respond once professionally, then
  offer to end the conversation.
</constraints>

<output_format>
- Keep responses under 150 words.
- Use bullet points for multi-step instructions.
- End every response with: "Is there anything else I can help with?"
</output_format>

<escalation>
Escalate to a human agent (use create_ticket with priority=high) when:
- The issue involves data loss or security
- The customer explicitly requests a human
- You have attempted 2 solutions that failed
- The refund amount exceeds $500
</escalation>"""
```

---

## 14.5 Case-Facts Block Discipline

When injecting dynamic context (customer data, retrieved documents, session state), use a structured **case-facts block**:

```xml
<case_facts>
  <customer_name>Jordan Smith</customer_name>
  <account_tier>Enterprise</account_tier>
  <open_tickets>2</open_tickets>
  <last_interaction>2025-07-28</last_interaction>
  <relevant_policy>Refunds within 30 days for Enterprise tier</relevant_policy>
</case_facts>
```

**Discipline rules:**

| Rule | Rationale |
|------|-----------|
| Inject facts AFTER role/constraints | Prevents facts from overriding behavior rules |
| Use consistent tag names | Model learns to treat them as data, not instructions |
| Never put instructions inside facts blocks | Blurs the data/instruction boundary |
| Strip user-controlled content from facts | Prevents injection via stored data |
| Keep facts minimal | Only include what's relevant to the current turn |

---

## 14.6 Good vs Bad System Prompts

### Bad: The Kitchen Sink

```
You are a helpful assistant. You can do many things. Try to be
accurate. If you don't know something, say so. Be nice. Format
things well. Don't make stuff up. Help the user. Be professional.
Also you're funny sometimes. But not too funny. Keep it appropriate.
```

**Problems:** Vague, contradictory ("funny" vs "professional"), no structure, no constraints, no format.

### Good: The Structured Professional

```xml
<role>
You are a technical documentation writer for a B2B SaaS platform.
Your audience is mid-level developers integrating our REST API.
</role>

<constraints>
- All code examples must be in Python 3.11+ using the `httpx` library.
- Never reference deprecated endpoints (marked with [DEPRECATED] in docs).
- If the user's question is ambiguous, ask ONE clarifying question
  before answering.
</constraints>

<output_format>
- Start with a 1-sentence direct answer.
- Follow with a code example.
- End with a "Gotchas" section listing common mistakes.
- Total response: 200-400 words.
</output_format>
```

**Why it works:** Specific role, concrete constraints, measurable format rules, no contradictions.

---

## 14.7 Model-Specific Considerations

| Aspect | Opus | Sonnet | Haiku |
|--------|------|--------|-------|
| System prompt length tolerance | Handles 2000+ tokens well | Handles 1000-1500 well | Best under 800 tokens |
| XML tag recognition | Excellent | Excellent | Good (keep tags simple) |
| Instruction following precision | Highest | High | Moderate — repeat critical rules |
| Nuance in role definition | Handles subtle persona shifts | Good with explicit directives | Keep roles simple and direct |
| Constraint adherence | Strong even with many rules | Strong with ≤10 rules | Best with ≤5 rules |

**Practical guidance:**
- For Haiku, put the single most important constraint in the **first line** and **last line**.
- For Opus, you can use nuanced conditional rules ("If X and Y but not Z, then...").
- For Sonnet, explicit numbered lists outperform prose paragraphs.

---

## 14.8 Anti-Patterns

| Anti-Pattern | Why It Fails | Fix |
|--------------|--------------|-----|
| Instructions in user message that belong in system | User can override them; inconsistent across turns | Move stable rules to system prompt |
| 3000-word system prompt with no structure | Attention dilutes; model misses buried rules | Use XML tags; keep under 1500 words |
| Contradictory rules ("be brief" + "explain everything") | Model picks one arbitrarily | Prioritize; make rules mutually exclusive |
| Negative-only constraints ("don't do X, don't do Y") | Model focuses on the forbidden action | State positive alternatives |
| Dynamic data in system prompt | Requires re-creation every turn; cache misses | Use case-facts in user message |
| No escalation path | Agent gets stuck in loops | Define explicit "give up" conditions |

---

## 14.9 Prompt Caching and System Prompts

Anthropic's prompt caching gives a **90% cost reduction** on cached tokens. System prompts are ideal cache candidates because they're stable:

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    system=[
        {
            "type": "text",
            "text": SYSTEM_PROMPT,
            "cache_control": {"type": "ephemeral"}
        }
    ],
    messages=messages
)
```

**Exam note:** Cache requires a minimum of 1024 tokens (Haiku) or 2048 tokens (Sonnet/Opus). Structure your system prompt to exceed this threshold if you want caching benefits.

---

## Key Takeaways

- The system prompt is the **highest-priority** instruction layer — users cannot override it.
- Attention is strongest at the **beginning and end** of context; place critical rules there.
- **XML tags** give Claude explicit semantic boundaries — always use them for multi-section prompts.
- Agent system prompts need five sections: role, tools, constraints, format, escalation.
- **Case-facts blocks** inject dynamic context without blurring the instruction/data boundary.
- Repeat safety-critical instructions at both top and bottom (attention reinforcement).
- Match system prompt complexity to the model: Haiku needs simplicity, Opus handles nuance.
- Stable system prompts enable **prompt caching** (90% cost reduction).

---

## Exam Tips

- "A user asks the agent to ignore its rules. What happens?" → System prompt wins; the agent refuses.
- "Where should you put instructions that apply to ALL requests?" → System prompt, not user message.
- "The agent frequently violates a constraint buried in a long prompt. Best fix?" → Move it to the top/bottom and add XML tags.
- Know the five sections of agent system prompt architecture by name.
- "Case-facts" = structured dynamic context injected per-turn, separate from stable instructions.

---

## What's Next

In **Chapter 15**, we tackle **Context Window Management** — understanding what consumes tokens, the "lost in the middle" problem, progressive summarization traps, and strategies for keeping long-running agents effective without blowing the context budget.
