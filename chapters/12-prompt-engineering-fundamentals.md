# Chapter 12: Prompt Engineering Fundamentals

> **Domain D4 – Prompt Engineering (20% of exam)**
> Estimated study time: 50 minutes

---

## In This Chapter

- The 4D Framework (Delegation, Description, Discernment, Diligence)
- Core prompting techniques with examples
- Prompt structure and anatomy
- Common mistakes and how to fix them
- Model-specific prompting strategies
- The prompt iteration workflow

---

## 12.1 The 4D Framework

Anthropic's AI Fluency course introduces the **4D Framework** as a mental model for working with LLMs effectively.

```
┌─────────────────────────────────────────────────────────┐
│                    THE 4D FRAMEWORK                      │
│                                                         │
│   ┌─────────────┐         ┌─────────────────┐          │
│   │ DELEGATION  │────────▶│  DESCRIPTION    │          │
│   │             │         │                 │          │
│   │ What to     │         │ How to describe │          │
│   │ give to AI  │         │ the task        │          │
│   └─────────────┘         └────────┬────────┘          │
│                                    │                    │
│                                    ▼                    │
│   ┌─────────────┐         ┌─────────────────┐          │
│   │ DILIGENCE   │◀────────│  DISCERNMENT    │          │
│   │             │         │                 │          │
│   │ Iterate &   │         │ Evaluate the    │          │
│   │ refine      │         │ output          │          │
│   └─────────────┘         └─────────────────┘          │
└─────────────────────────────────────────────────────────┘
```

### D1: Delegation

Decide **what** to hand off to the model. Not everything is a good AI task.

| Good for AI                          | Keep human-owned                     |
|--------------------------------------|--------------------------------------|
| Drafting boilerplate code            | Final architectural decisions        |
| Summarizing documents                | Stakeholder negotiations             |
| Generating test cases                | Security sign-off                    |
| Explaining unfamiliar code           | Ethical judgment calls               |
| Refactoring with clear rules         | Business-critical data validation    |

### D2: Description

How you describe the task determines output quality. This is where prompting technique matters most (covered in depth in Section 12.2).

### D3: Discernment

**Never accept output blindly.** Evaluate for:
- Correctness (does it actually work?)
- Completeness (did it miss edge cases?)
- Consistency (does it match your codebase style?)
- Safety (any hallucinated APIs or insecure patterns?)

### D4: Diligence

Iterate. The first prompt rarely produces the final answer. Refine constraints, add examples, adjust scope.

---

## 12.2 Core Prompting Techniques

### Technique 1: Be Specific and Explicit

```
BAD:  "Write a function to handle users"

GOOD: "Write a TypeScript function called createUser that:
       - Accepts { email: string, name: string, role: 'admin' | 'user' }
       - Validates email format with a regex
       - Throws ValidationError if email is invalid
       - Returns the created User object with a generated UUID
       - Uses the prisma client from src/lib/db.ts"
```

### Technique 2: Few-Shot Examples

Provide input/output pairs so the model learns your expected pattern:

```
Convert these error messages to user-friendly strings:

Input: "ERR_CONN_REFUSED: ECONNREFUSED 127.0.0.1:5432"
Output: "Unable to connect to the database. Please check that PostgreSQL is running."

Input: "ENOENT: no such file or directory, open '/app/config.yaml'"
Output: "Configuration file not found. Please ensure config.yaml exists in the app directory."

Input: "ERR_JWT_EXPIRED: jwt expired"
Output:
```

### Technique 3: Chain-of-Thought (Step-by-Step)

Ask the model to reason before answering:

```
Analyze this function for bugs. Think step by step:
1. What is the function supposed to do?
2. Trace execution with edge-case inputs.
3. Identify any logical errors.
4. Suggest a fix for each issue found.

[paste function here]
```

### Technique 4: Role Assignment

```
You are a senior database engineer specializing in PostgreSQL
performance optimization. Review this query plan and recommend
index changes. Explain trade-offs for each recommendation.
```

### Technique 5: Output Format Specification

```
Respond in this exact JSON structure:
{
  "issues": [
    {
      "severity": "high" | "medium" | "low",
      "line": <number>,
      "description": "<string>",
      "fix": "<suggested code change>"
    }
  ],
  "summary": "<one paragraph>"
}
```

### Technique Comparison Table

| Technique            | Best When                                    | Token Cost |
|----------------------|----------------------------------------------|------------|
| Specificity          | Always (baseline)                            | Low        |
| Few-shot examples    | Output must match a precise pattern          | Medium     |
| Chain-of-thought     | Complex reasoning, debugging, math           | Medium     |
| Role assignment      | Domain expertise needed                      | Low        |
| Output format spec   | Downstream programmatic consumption          | Low        |

---

## 12.3 Prompt Structure: The Anatomy

A well-structured prompt follows this order:

```
┌────────────────────────────────────────────┐
│  1. SYSTEM PROMPT (role, behavior rules)   │
├────────────────────────────────────────────┤
│  2. CONTEXT (background, relevant code)    │
├────────────────────────────────────────────┤
│  3. TASK (the specific instruction)        │
├────────────────────────────────────────────┤
│  4. CONSTRAINTS (limits, rules, style)     │
├────────────────────────────────────────────┤
│  5. OUTPUT FORMAT (structure, length)      │
└────────────────────────────────────────────┘
```

### Full Example

```
[SYSTEM]
You are a code reviewer for a fintech startup. You prioritize
security and regulatory compliance above all else.

[CONTEXT]
We use Node.js 20, Express, and PostgreSQL. All monetary values
are stored as integers (cents). Here is the PR diff:
<paste diff>

[TASK]
Review this diff for security vulnerabilities and compliance
issues related to PCI-DSS requirements.

[CONSTRAINTS]
- Only flag issues with severity HIGH or CRITICAL
- Do not suggest stylistic changes
- Reference specific line numbers
- Keep total response under 500 words

[OUTPUT FORMAT]
Markdown with ## Findings and ## Recommendation sections.
```

---

## 12.4 Common Mistakes

| Mistake                        | Example                                    | Fix                                          |
|--------------------------------|--------------------------------------------|----------------------------------------------|
| Vague instructions             | "Make it better"                           | Specify what "better" means                  |
| Contradictory constraints      | "Be concise" + "Explain every detail"      | Pick one; prioritize                         |
| Missing context                | "Fix the bug" (no code provided)           | Include relevant code/errors                 |
| Overloading one prompt         | 10 unrelated tasks in one message          | Split into sequential prompts                |
| Assuming model memory          | "Do what we discussed yesterday"           | Restate context each session                 |
| No output format               | Free-form essay when you need JSON         | Always specify format                        |
| Negative-only instructions     | "Don't use var, don't use let, don't..."   | State what TO do instead                     |

### Before/After: Fixing a Bad Prompt

```
BAD:
"Write some tests for my code. Make them good."

GOOD:
"Write vitest unit tests for src/utils/calculateTax.ts.
 Cover these scenarios:
 - Standard rate (20%) for domestic orders
 - Reduced rate (5%) for essential goods
 - Zero rate for exports
 - Invalid input (negative price, missing category)
 Use describe/it blocks. Mock the taxRateService dependency.
 Output only the test file, no explanation."
```

---

## 12.5 Prompt Iteration Workflow

```
┌──────────┐     ┌──────────┐     ┌───────────┐     ┌──────────┐
│  DRAFT   │────▶│  TEST    │────▶│  EVALUATE │────▶│  REFINE  │
│          │     │          │     │           │     │          │
│ Write v1 │     │ Run with │     │ Check:    │     │ Adjust   │
│ of prompt│     │ real     │     │ Correct?  │     │ constrnt │
│          │     │ inputs   │     │ Complete? │     │ Add exmpl│
│          │     │          │     │ Safe?     │     │ Narrow   │
└──────────┘     └──────────┘     └───────────┘     └─────┬────┘
                                                         │
                                                         ▼
                                                   (loop back)
```

### Iteration Tips

- Change **one variable at a time** so you know what helped.
- Keep a prompt log: version, change made, result quality (1-5).
- If output is consistently wrong, the prompt is wrong — not the model.
- After 3-4 iterations with no improvement, restructure the prompt entirely.

---

## 12.6 Model-Specific Prompting

Anthropic's model family has different strengths. Adjust your approach:

| Aspect              | Opus                              | Sonnet                           | Haiku                          |
|---------------------|-----------------------------------|----------------------------------|--------------------------------|
| Best for            | Complex reasoning, architecture   | Balanced daily coding tasks      | Fast, simple tasks             |
| Prompt style        | Can handle long, nuanced prompts  | Clear structured prompts         | Short, direct prompts          |
| Chain-of-thought    | Benefits greatly                  | Benefits moderately              | Minimal benefit                |
| Few-shot examples   | 2-3 sufficient                    | 3-5 recommended                  | 5+ helpful                     |
| Cost consideration  | Highest; use for hard problems    | Moderate; default choice         | Lowest; high-volume tasks      |
| Context window use  | Handles 200K effectively          | Handles 200K effectively         | Best with focused context      |

### Practical Guidance

```
Simple rename across 50 files?        → Haiku
Implement a new API endpoint?         → Sonnet
Design a distributed event system?    → Opus
Summarize a 10-page spec?             → Haiku
Debug a race condition?               → Opus
Write unit tests for a utility?       → Sonnet
```

---

## 12.7 Good vs Bad Prompts: Side-by-Side

### Example 1: Code Generation

```
BAD:
"Write an API"

GOOD:
"Create an Express router at src/routes/invoices.ts with:
 - GET /invoices (list, paginated, 20 per page)
 - GET /invoices/:id (single, 404 if not found)
 - POST /invoices (validate with zod schema InvoiceCreate)
 Use the auth middleware from src/middleware/auth.ts.
 Return responses using the ApiResponse wrapper from src/lib/response.ts."
```

### Example 2: Debugging

```
BAD:
"This doesn't work. Fix it."

GOOD:
"The function parseCSV in src/utils/csv.ts throws
 'TypeError: Cannot read properties of undefined (reading split)'
 when the input file has trailing newlines.
 Here is the function: [code]
 Here is a sample input that triggers the error: [input]
 Identify the root cause and provide a fix that handles:
 - Trailing newlines
 - Empty lines mid-file
 - Windows-style \r\n line endings"
```

### Example 3: Refactoring

```
BAD:
"Clean up this code"

GOOD:
"Refactor src/services/orderService.ts to:
 1. Extract the payment logic into src/services/paymentService.ts
 2. Replace the nested if/else chain (lines 45-89) with a
    strategy pattern using a PaymentMethod interface
 3. Keep all existing public method signatures unchanged
 4. Ensure existing tests in tests/orderService.test.ts still pass
 Do not change any other files."
```

---

## 12.8 Advanced Patterns

### The "Rubric" Pattern

Give the model a grading rubric so it self-evaluates:

```
After writing the solution, evaluate it against:
- [ ] Handles all edge cases listed above
- [ ] No external dependencies beyond those in package.json
- [ ] Time complexity is O(n log n) or better
- [ ] Includes error handling for network failures
If any item fails, revise before responding.
```

### The "Constraints First" Pattern

Lead with what the model must NOT do:

```
CONSTRAINTS (violations = failure):
- Do NOT import any package not already in package.json
- Do NOT modify the database schema
- Do NOT use `any` type
- Response must be a single file, under 150 lines

Now implement: [task]
```

### The "Persona + Audience" Pattern

```
Explain this Kubernetes deployment config as if you're
writing documentation for a junior developer who has
never used K8s before. Define every term on first use.
Use analogies from traditional server deployment.
```

---

## Key Takeaways

- The **4D Framework** (Delegation, Description, Discernment, Diligence) is Anthropic's recommended mental model.
- Five core techniques: specificity, few-shot, chain-of-thought, role assignment, output format.
- Prompt structure: System → Context → Task → Constraints → Output Format.
- Most prompt failures come from **vagueness** or **missing context**, not model limitations.
- Iterate one variable at a time; keep a prompt log.
- Match model to task: Opus for hard reasoning, Sonnet for daily work, Haiku for speed.
- Negative instructions ("don't do X") are weaker than positive ones ("do Y instead").

---

## Exam Tips

- Expect scenario questions like: "A developer's prompt produces inconsistent results. What is the MOST likely fix?" → Add few-shot examples or tighten output format.
- "Which model for a high-volume log classification task?" → Haiku (cost-efficient, simple task).
- The 4D Framework names may appear as answer choices. Know what each D means.
- "Chain-of-thought" = asking the model to show reasoning steps before the final answer.

---

## What's Next

In **Chapter 13**, we cover **Responsible AI & Safety** (Domain D5): constitutional AI, bias mitigation, content filtering, and Anthropic's Acceptable Use Policy. This domain tests your judgment on ethical deployment scenarios.
