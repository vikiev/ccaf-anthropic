# Chapter 1: Exam Overview & The Claude Ecosystem

## What You're Signing Up For

The Claude Certified Architect — Foundations (CCA-F) is Anthropic's first professional certification. Launched March 12, 2026, it validates that you can **design, build, and operate production-grade systems powered by Claude**.

This is not a "what is AI?" exam. This is a "can you architect an agentic system that won't fall over in production?" exam.

### Exam Facts (Memorize These)

| Fact | Value |
|------|-------|
| Questions | 60 (scenario-based MCQ + multiple-response) |
| Time | 120 minutes (~2 min/question) |
| Passing | 720 / 1000 (scaled score) |
| Format | Closed-book, online proctored (Pearson VUE) |
| Fee | $125 (free for Partner Network employees) |
| Validity | 12 months |
| Retakes | 14 days → 30 days → 90 days; max 4 per year |
| No guessing penalty | Always answer every question |

### What Makes This Exam Different

Unlike AWS/Azure certifications that test "which button do you click," the CCA-F tests **architectural judgment**:

- Given a scenario, which orchestration pattern do you choose?
- Why is `stop_reason` preferred over counting `tool_use` blocks?
- When should a capability be an MCP tool vs. a Claude Code Skill?
- How do you structure a system prompt for a 50-turn agent conversation?

The questions are **scenario-based**. You'll see a business problem and must choose the best architectural decision. Multiple answers may seem plausible — you need to pick the *best* one.

## The Claude Ecosystem

Before diving into technical depth, let's map the ecosystem:

```
┌─────────────────────────────────────────────────────────────────┐
│                    ANTHROPIC ECOSYSTEM                            │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    PRODUCTS                              │    │
│  │  Claude.ai (chat) │ Claude Code │ Claude API │ Cowork   │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    MODELS                                │    │
│  │  Fable 5 │ Opus 5 │ Sonnet 5 │ Haiku 4.5               │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    PLATFORM                              │    │
│  │  Messages API │ Batch API │ Agent SDK │ MCP             │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    DEPLOYMENT                            │    │
│  │  Direct API │ AWS Bedrock │ Google Vertex │ MS Foundry  │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │                    TOOLING                               │    │
│  │  Claude Code │ Skills │ Hooks │ Connectors │ Plugins    │    │
│  └─────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

## The Certification Family

Anthropic offers four certifications (as of 2026):

| Certification | Code | Role | Level |
|--------------|------|------|-------|
| Claude Certified Associate — Foundations | CCAO-F | Practitioner | Entry |
| **Claude Certified Architect — Foundations** | **CCA-F** | **Architect** | **Foundations** |
| Claude Certified Architect — Professional | CCA-P | Architect | Advanced |
| Claude Certified Developer — Foundations | CCDV-F | Developer | Foundations |

The CCA-F is the **architect track, foundations level**. It tests design thinking, not just implementation. You're expected to know *why* you'd choose one pattern over another, not just *how* to code it.

## The 5 Domains (Your Study Blueprint)

```
┌────────────────────────────────────────────────────────────┐
│  D1: Agentic Architecture & Orchestration          27%     │
│  ████████████████████████████                              │
│  Agent loops, subagents, stop_reason, session state,       │
│  escalation, multi-agent coordination                      │
├────────────────────────────────────────────────────────────┤
│  D3: Claude Code Configuration & Workflows         20%     │
│  ████████████████████                                      │
│  CLAUDE.md hierarchy, Skills, hooks, Plan Mode, CI/CD      │
├────────────────────────────────────────────────────────────┤
│  D4: Prompt Engineering & Structured Output        20%     │
│  ████████████████████                                      │
│  System prompts, 4D framework, JSON schema, attention      │
├────────────────────────────────────────────────────────────┤
│  D2: Tool Design & MCP Integration                 18%     │
│  ██████████████████                                        │
│  Tool calling, tool_choice, MCP servers, error contracts   │
├────────────────────────────────────────────────────────────┤
│  D5: Context Management & Reliability              15%     │
│  ███████████████                                           │
│  Context window, prompt caching, HITL, checkpoints         │
└────────────────────────────────────────────────────────────┘
```

**Study time allocation should match weights.** D1 is 27% — spend more than a quarter of your prep time there.

## The 13 Exam Scenarios

The exam draws from a pool of 13 scenarios. Six are in the official guide; seven were added at launch:

| # | Scenario | In Official Guide |
|---|----------|-------------------|
| 1 | Customer Support Resolution Agent | Yes |
| 2 | Code Generation with Claude Code | Yes |
| 3 | Multi-Agent Research System | Yes |
| 4 | Developer Productivity Tools | Yes |
| 5 | Claude Code in CI/CD | Yes |
| 6 | Structured Data Extraction | Yes |
| 7 | Agentic Tool Design | Added at launch |
| 8 | Long Document Processing | Added at launch |
| 9 | Claude for Operations | Added at launch |
| 10 | Conversational AI Patterns | Added at launch |
| 11 | Agent Skills for Enterprise KM | Added at launch |
| 12 | Agent Skills for Developer Tooling | Added at launch |
| 13 | Agent Skills with Code Execution | Added at launch |

Each scenario is a mini case study. Questions reference the scenario and ask you to make architectural decisions within it.

## Who Should Take This Exam

**You're ready if you:**
- Build or design systems that use the Claude API
- Work with agentic patterns (tool use, multi-step reasoning)
- Configure Claude Code for development workflows
- Design prompts for production applications
- Need to make architecture decisions about Claude integration

**You're NOT ready if you:**
- Have only used Claude via the chat interface
- Haven't written code that calls the Messages API
- Don't know what MCP is
- Can't explain the difference between `stop_reason` values

## Key Takeaways

- CCA-F is a **design and architecture** exam, not a trivia quiz.
- 60 questions, 120 minutes, 720/1000 to pass. Closed-book.
- D1 (Agentic Architecture) is 27% — the single most important domain.
- Scenarios are the exam's backbone — understand all 13.
- The exam tests judgment: "which is the BEST approach?" not "which works?"
- No guessing penalty — always answer every question.

## What's Next

Chapter 2 covers the Claude model family and platform fundamentals — the building blocks everything else is built on.
