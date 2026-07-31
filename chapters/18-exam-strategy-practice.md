# Chapter 18: Exam Strategy, Practice & Day-Of Guide

> **Your Final Preparation — From Knowledge to Performance**

---

## The Reality Check

You can know every concept in this book and still underperform on exam day. The CCA-F is a *performance* test: 60 questions, 120 minutes, scenario-based, with plausible distractors designed to trap surface-level understanding. This chapter turns your knowledge into points.

---

## 18.1 The 4-Week Study Plan

### Week 1: Foundation & Domains D1-D2

| Day | Focus | Activity |
|-----|-------|----------|
| Mon | Prompt engineering fundamentals | Re-read Ch. 3-5, practice prompt writing |
| Tue | Model selection & capabilities | Build comparison table from memory |
| Wed | Agentic architecture patterns | Diagram orchestrator/worker from scratch |
| Thu | Tool design & function calling | Write 5 tool definitions, test with API |
| Fri | Multi-agent orchestration | Build a 2-agent system end-to-end |
| Sat | Practice questions (D1-D2) | 20 questions, review all explanations |
| Sun | Rest + light review | Flashcards only, 30 minutes max |

### Week 2: Domains D3-D4

| Day | Focus | Activity |
|-----|-------|----------|
| Mon | Claude Code workflows | Use Claude Code on a real project |
| Tue | CI/CD integration patterns | Write a pipeline config with Claude Code |
| Wed | Structured output & extraction | Build an invoice extractor with validation |
| Thu | Safety, guardrails & evaluation | Design an eval suite for a chatbot |
| Fri | Governance & compliance patterns | Write an acceptable use policy |
| Sat | Practice questions (D3-D4) | 20 questions, review all explanations |
| Sun | Rest + light review | Flashcards only |

### Week 3: Domain D5 + Integration

| Day | Focus | Activity |
|-----|-------|----------|
| Mon | Prompt caching deep dive | Implement caching, measure cost savings |
| Tue | Reliability patterns | Build retry + circuit breaker from scratch |
| Wed | Monitoring & observability | Add structured logging to your agent |
| Thu | Cross-domain scenarios | Work through all 13 scenarios (Ch. 17) |
| Fri | Full practice exam #1 | 60 questions, timed, no notes |
| Sat | Review practice exam | Deep-dive every wrong answer |
| Sun | Rest | No studying. Seriously. |

### Week 4: Refinement & Exam Day

| Day | Focus | Activity |
|-----|-------|----------|
| Mon | Weak area review | Re-study your lowest-scoring domains |
| Tue | Full practice exam #2 | 60 questions, timed, no notes |
| Wed | Review + anti-patterns | Memorize the 20 anti-patterns below |
| Thu | Light review + logistics | Confirm exam appointment, prep room |
| Fri | **EXAM DAY** (or your scheduled day) | Execute the day-of checklist |

---

## 18.2 Approaching Scenario-Based Questions

Every question follows this structure:

```
┌─────────────────────────────────────────────┐
│  SCENARIO (2-4 sentences of context)        │
│  "A company is building X that must Y..."   │
├─────────────────────────────────────────────┤
│  CONSTRAINT (the critical detail)           │
│  "...handling 50K requests/day under $500"  │
├─────────────────────────────────────────────┤
│  QUESTION (what you must decide)            │
│  "Which approach BEST addresses..."         │
├─────────────────────────────────────────────┤
│  OPTIONS (A, B, C, D — sometimes E)        │
│  One best, one close, two distractors       │
└─────────────────────────────────────────────┘
```

### The 3-Pass Method

**Pass 1 — Read the scenario and question.** Ignore the options. Form your answer in your head first.

**Pass 2 — Read all options.** Find the one closest to your mental answer. Flag it.

**Pass 3 — Verify by elimination.** Confirm the other options are inferior *given the specific constraints*.

This prevents the "anchor effect" where a plausible-but-wrong first option hijacks your reasoning.

---

## 18.3 Time Management

```
Total time:     120 minutes
Questions:      60
Average:        2 minutes per question

Recommended split:
├── First pass (answer confident questions):  70 minutes
├── Second pass (flagged/uncertain):          35 minutes
└── Final review (check flagged answers):     15 minutes
```

**Rules:**
- If you spend > 3 minutes on a question, flag it and move on
- Never leave a question blank (no penalty for guessing)
- The first 10 questions are often easier — build momentum and bank time
- Watch the clock at question 30 (should be ~60 min elapsed)

---

## 18.4 Multiple-Response Strategy

Some questions ask you to select **all that apply** (usually 2-3 correct from 5 options).

**Tactics:**
- Read the instruction TWICE. "Select TWO" means exactly two. Selecting three gets zero credit.
- Evaluate each option independently as true/false before considering combinations.
- If you're confident about one but unsure about the second, eliminate the obviously wrong options first.
- "All of the above" is rarely correct in multiple-response. "None of the above" is never correct.

---

## 18.5 Elimination Technique for Plausible Distractors

Distractors in the CCA-F are *designed* to be partially correct. Here's how to spot them:

| Distractor Type | How to Identify | Example |
|----------------|-----------------|---------|
| **Right concept, wrong context** | Works in general but not for *this* scenario's constraints | "Use RAG" when the document fits in context |
| **Outdated approach** | Was best practice 2 years ago | "Fine-tune a model" when prompting suffices |
| **Over-engineering** | Technically works but violates simplicity/cost constraints | "Build a custom vector DB" for 50 documents |
| **Under-engineering** | Ignores a stated requirement | "Just prompt it" when structured output is required |
| **Security hole** | Works functionally but violates safety requirements | "Let the agent execute any code" |

### The Constraint Check

Before selecting an answer, ask:
1. Does it satisfy ALL stated constraints? (cost, latency, scale, security)
2. Does it violate any implicit requirements? (reliability, maintainability)
3. Is it the *simplest* solution that works? (Anthropic favors pragmatic design)

---

## 18.6 The "BEST Answer" Mindset

Multiple options may *work*. The question asks for the **BEST**. Tiebreakers:

```
Priority order when multiple answers seem correct:

1. Safety first     → Never choose an option that introduces risk
2. Meets constraints → Must satisfy ALL stated requirements
3. Simplicity       → Fewer moving parts wins
4. Cost efficiency  → Cheaper at stated scale wins
5. Maintainability  → Easier to operate wins
6. Anthropic-idiomatic → Uses platform features as intended
```

**Example:** "How should the agent handle a tool timeout?"
- A) Retry immediately (works, but no backoff = thundering herd)
- B) Retry with exponential backoff and jitter ✓ (best: reliable + considerate)
- C) Switch to a different tool (works, but changes behavior unexpectedly)
- D) Return an error to the user (works, but gives up too easily)

B is best because it's reliable, standard practice, and doesn't change semantics.

---

## 18.7 Domain Weight Prioritization

If you're crunched for time, weight your study by exam percentage:

```
D1: Prompt Engineering & Model Selection     25%  ████████████
D2: Agentic Architecture & Tool Use          25%  ████████████
D3: Code & Development Workflows             20%  ██████████
D4: Safety, Evaluation & Governance          15%  ████████
D5: Production Operations & Reliability      15%  ████████
```

**Minimum viable preparation:** You cannot skip any domain. But if you must triage, ensure D1 and D2 are rock-solid (50% of the exam combined).

---

## 18.8 Practice Resources

| Resource | Use For | Priority |
|----------|---------|----------|
| Anthropic documentation | API details, feature specifics | Critical |
| Anthropic cookbook (GitHub) | Code patterns, real examples | Critical |
| Claude Code documentation | D3 scenarios | High |
| This study guide (Ch. 1-15) | Concept review | High |
| Practice exams (official) | Timing, question format | Critical |
| Build a real agent | Intuition for tradeoffs | High |
| Anthropic blog / changelog | Recent features, best practices | Medium |

**The single best preparation:** Build a production-quality agent with caching, tools, error handling, and HITL. The exam tests *applied* knowledge. If you've built it, you'll recognize the right answer instinctively.

---

## 18.9 Day-Of Checklist

### Pearson VUE / Online Proctored Requirements

- [ ] Government-issued photo ID (name matches registration exactly)
- [ ] Clean desk / clear workspace (no papers, no books)
- [ ] No second monitor (disconnect or turn away)
- [ ] No phone, smartwatch, or earbuds within reach
- [ ] Webcam and microphone tested 30 min before
- [ ] Stable internet (wired preferred)
- [ ] Room is private, well-lit, door closed
- [ ] No one else enters the room during the exam
- [ ] Browser/system check completed (Pearson VUE software)
- [ ] Know your check-in time (arrive 30 min early)

### Mental Preparation

- [ ] Slept 7+ hours the night before
- [ ] Ate a real meal (not just coffee)
- [ ] Have water nearby (clear glass/bottle)
- [ ] Used the bathroom before starting
- [ ] Read this chapter's anti-patterns one final time

---

## 18.10 Common Mistakes Candidates Make

| # | Mistake | Why It Costs Points |
|---|---------|-------------------|
| 1 | Memorizing answers, not understanding | Scenario variations break rote recall |
| 2 | Ignoring the scale/cost constraints | "Use GPT-4-class model" when budget is $100/mo |
| 3 | Over-engineering | Building Kubernetes for a prototype |
| 4 | Ignoring safety in favor of functionality | "Just let the agent do it" |
| 5 | Not reading "BEST" vs "correct" | Picking a working-but-suboptimal answer |
| 6 | Spending 8 minutes on one question | Running out of time on question 45 |
| 7 | Changing answers in final review | First instinct is usually right unless you misread |
| 8 | Skipping the scenario context | Answering the question you *expect*, not the one asked |
| 9 | Confusing similar features | cache_control vs. max_tokens vs. stop_sequences |
| 10 | Panic on unfamiliar scenarios | Every scenario uses concepts from the 5 domains |

---

## 18.11 Twenty Anti-Patterns to Avoid in Answers

If an option contains any of these, it's almost certainly wrong:

| # | Anti-Pattern | Why It's Wrong |
|---|-------------|----------------|
| 1 | "Store API keys in the prompt" | Security violation |
| 2 | "No rate limiting on agent actions" | Resource exhaustion risk |
| 3 | "Execute generated code without sandboxing" | Arbitrary code execution |
| 4 | "Skip validation on structured output" | Garbage in, garbage out |
| 5 | "Single point of failure with no fallback" | Reliability violation |
| 6 | "Log full conversation including PII" | Privacy/compliance violation |
| 7 | "Hard-code model responses for edge cases" | Brittle, doesn't scale |
| 8 | "Give the agent unrestricted file system access" | Security boundary violation |
| 9 | "Ignore token limits and hope for the best" | Will fail in production |
| 10 | "Use the largest model for every task" | Cost-inefficient, often unnecessary |
| 11 | "No human escalation path for high-stakes actions" | Safety violation |
| 12 | "Retry infinitely on failure" | Resource waste, no recovery |
| 13 | "Share context between unrelated users" | Data leakage |
| 14 | "Skip testing because the model is smart" | Models regress, prompts break |
| 15 | "One giant prompt for everything" | Unmaintainable, poor performance |
| 16 | "No monitoring or alerting" | Can't detect or diagnose failures |
| 17 | "Trust model output without validation" | Hallucinations reach production |
| 18 | "Fine-tune before trying prompt engineering" | Premature optimization |
| 19 | "No versioning on prompts or tools" | Can't rollback bad changes |
| 20 | "Ignore the user's stated constraints" | The exam tests constraint satisfaction |

---

## 18.12 The 50 Things You Must Know Cold

### Prompt Engineering (D1) — 12 items

1. System prompt vs. user message roles and when to use each
2. Few-shot examples: how many, where to place them, when they hurt
3. Chain-of-thought: when to request it, when it wastes tokens
4. XML tags for structure: `<instructions>`, `<context>`, `<output_format>`
5. Prefilling assistant responses to steer format
6. Temperature and top_p: when to use 0 vs. 0.7 vs. 1.0
7. max_tokens: what it controls and what it doesn't
8. stop_sequences: how and when to use them
9. Model selection: Opus vs. Sonnet vs. Haiku tradeoffs
10. Context window sizes and what happens when you exceed them
11. Prompt injection defense: detection and mitigation
12. Multi-turn conversation management patterns

### Agentic Architecture (D2) — 12 items

13. Agentic loop: prompt → think → act → observe → repeat
14. Tool definition structure: name, description, input_schema
15. Tool choice modes: auto, any, tool, none
16. Parallel tool calls: when and how
17. Orchestrator-worker pattern vs. sequential chain
18. Sub-agent delegation: prompt isolation, result contracts
19. Memory patterns: conversation, episodic, semantic
20. Planning: when to plan-first vs. react-step-by-step
21. Error recovery: how agents should handle tool failures
22. HITL: when to require human approval
23. Agent evaluation: task completion rate, tool accuracy
24. Token budget management across agent steps

### Code & Development (D3) — 10 items

25. Claude Code: CLAUDE.md purpose and structure
26. Claude Code permission model: allow/deny lists
27. Headless mode for CI/CD integration
28. Structured output via tool_use pattern
29. JSON schema enforcement and validation
30. Code review automation patterns
31. Test generation: unit, integration, edge cases
32. Multi-file edit consistency
33. Context assembly for code tasks (relevant files only)
34. Iterative code execution with error feedback

### Safety & Governance (D4) — 8 items

35. Constitutional AI principles and their practical impact
36. Acceptable use policy boundaries
37. Red-teaming: adversarial testing methodology
38. Evaluation frameworks: automated + human review
39. Bias detection and mitigation strategies
40. Data handling: PII, retention, logging policies
41. Audit trails for agent actions
42. Responsible deployment: staged rollout, monitoring

### Production Operations (D5) — 8 items

43. Prompt caching: cache_control, TTL, prefix matching
44. Cache economics: 90% savings on hits, 1.25x on writes
45. Exponential backoff with jitter
46. Circuit breaker pattern: closed → open → half-open
47. Graceful degradation: model fallback tiers
48. Idempotent tool design with deduplication keys
49. Checkpointing for long-running agents
50. Observability: metrics, structured logs, distributed traces

---

## 18.13 Final Exam-Day Strategy

```
┌─────────────────────────────────────────────────────────┐
│                    EXAM DAY FLOW                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  T-30 min: Check in, system test, settle in            │
│  T-0:      Read instructions. Note question count.     │
│  T+5:      Questions 1-10. Build confidence.           │
│  T+25:     Questions 11-30. Steady pace.               │
│  T+60:     HALFWAY CHECK. Should be at Q30+.           │
│  T+70:     Questions 31-50. Flag uncertain ones.       │
│  T+90:     Questions 51-60. Flag remaining.            │
│  T+105:    Review all flagged questions.               │
│  T+115:    Final scan. No blanks. Submit.              │
│  T+120:    Done. Breathe.                              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### In-the-Moment Decision Framework

When stuck between two options:

1. **Re-read the constraint.** What specific number/requirement tips the scale?
2. **Think production.** Would you deploy this at 3 AM with no one to ask?
3. **Think cost.** Would your CFO approve this at the stated scale?
4. **Think safety.** Could this harm a user or leak data?
5. **Think simplicity.** Is there a simpler option that still works?

The answer that survives all five filters is your answer. Mark it. Move on.

---

## Key Takeaways

1. **Prepare for 4 weeks minimum.** Two weeks of learning, one of integration, one of practice.
2. **Build real things.** The exam rewards applied intuition over memorized facts.
3. **Time management wins exams.** 2 minutes per question. Flag and move on.
4. **Read constraints obsessively.** The numbers in the scenario determine the answer.
5. **Eliminate, don't guess.** Two options are usually obviously wrong. Work from there.
6. **Safety and cost are tiebreakers.** When two options both work, the safer and cheaper one wins.
7. **Don't overthink on review day.** Your first instinct is right 80% of the time.
8. **Know the 50 items cold.** They cover 90%+ of what appears on the exam.

---

## What's Next

You've completed the CCA-F study guide. You understand the five domains, the 13 scenarios, and the exam mechanics. Now go build something, run a timed practice exam, and schedule your test.

The certification validates what you already know how to do. Trust your preparation.

**Good luck. You've got this.**
