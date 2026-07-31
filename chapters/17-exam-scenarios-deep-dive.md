# Chapter 17: The 13 Exam Scenarios Deep Dive

> **Cross-Domain Application — All Five Domains Represented**

---

## How to Use This Chapter

The CCA-F exam presents 60 questions across 13 architectural scenarios. Each scenario is a mini case study: you'll get context, constraints, and a question that tests whether you can make the *right* design decision under realistic conditions.

This chapter gives you a reconnaissance pass over all 13. For each, you'll learn:
- What the scenario looks like on exam day
- Which domains it draws from
- The key architectural decisions being tested
- What to focus on in your preparation

---

## Scenario Map: Domain Coverage

```
Scenario                          D1    D2    D3    D4    D5
─────────────────────────────────────────────────────────────
 1. Customer Support Agent        ██    ██          ██    ██
 2. Code Gen with Claude Code           ██    ██    ██
 3. Multi-Agent Research          ██    ██    ██          ██
 4. Developer Productivity              ██    ██    ██
 5. Claude Code in CI/CD                ██    ██    ██    ██
 6. Structured Data Extraction    ██          ██    ██
 7. Agentic Tool Design           ██    ██    ██
 8. Long Document Processing      ██          ██          ██
 9. Claude for Operations               ██          ██    ██
10. Conversational AI Patterns    ██    ██          ██
11. Enterprise KM Skills                ██    ██    ██
12. Developer Tooling Skills            ██    ██    ██
13. Code Execution Skills               ██    ██    ██    ██
─────────────────────────────────────────────────────────────
D1: Prompt Engineering & Model Selection
D2: Agentic Architecture & Tool Use
D3: Code & Development Workflows
D4: Safety, Evaluation & Governance
D5: Production Operations & Reliability
```

---

## Scenario 1: Customer Support Resolution Agent

**What it looks like:** A company wants to automate tier-1 support. The agent must search a knowledge base, create tickets, process refunds under $50, and escalate complex cases to humans.

**Domains tested:** D1, D2, D4, D5

**Key architectural decisions:**
- Tool design: how to structure `search_kb`, `create_ticket`, `process_refund`
- HITL thresholds: what triggers human escalation (refund > $50, angry sentiment, legal keywords)
- Prompt structure: system prompt with policy documents (cache this!)
- Guardrails: preventing the agent from promising things outside policy
- Reliability: what happens when the ticketing system is down

**Sample question pattern:**
> "The agent processes 10,000 conversations/day. The system prompt contains 12,000 tokens of policy. Which optimization reduces cost the most?"
>
> A) Switch to Haiku for all conversations
> B) Add cache_control to the system prompt block ✓
> C) Reduce max_tokens to 256
> D) Batch conversations in groups of 10

**Study focus:** Cache economics, HITL patterns, tool idempotency, graceful degradation.

---

## Scenario 2: Code Generation with Claude Code

**What it looks like:** A team integrates Claude Code into their IDE workflow. Developers use it for feature implementation, bug fixing, and refactoring across a 200K-line codebase.

**Domains tested:** D2, D3, D4

**Key architectural decisions:**
- Context management: how to feed relevant files without exceeding context window
- CLAUDE.md configuration: project conventions, build commands, test patterns
- Permission model: which file operations are auto-approved vs. require confirmation
- Output validation: running tests/linters after generation
- Multi-file edits: maintaining consistency across modules

**Sample question pattern:**
> "A developer asks Claude Code to refactor an authentication module. The module imports from 8 other files. What should Claude Code do FIRST?"
>
> A) Rewrite the module immediately
> B) Read the dependent files to understand interfaces ✓
> C) Ask the developer to provide all file contents
> D) Generate a plan and wait for approval

**Study focus:** Agentic loops, context window management, CLAUDE.md, permission boundaries.

---

## Scenario 3: Multi-Agent Research System

**What it looks like:** An orchestrator agent delegates research tasks to specialized sub-agents (web search, document analysis, data retrieval). Results are synthesized into a final report.

**Domains tested:** D1, D2, D3, D5

**Key architectural decisions:**
- Orchestration pattern: sequential vs. parallel vs. hierarchical
- Sub-agent prompt design: narrow scope, clear output contracts
- Result aggregation: how to merge conflicting findings
- Error handling: what if one sub-agent fails or times out
- Token budget allocation across agents

**Sample question pattern:**
> "Three sub-agents return conflicting data about market size. The orchestrator should:"
>
> A) Use the most recent source
> B) Average the three numbers
> C) Flag the conflict and present all findings with sourcing ✓
> D) Re-run all three agents

**Study focus:** Orchestration patterns, sub-agent contracts, conflict resolution, parallel execution.

---

## Scenario 4: Developer Productivity Tools

**What it looks like:** Building internal tools that help developers: PR summarization, code review assistance, documentation generation, and commit message creation.

**Domains tested:** D2, D3, D4

**Key architectural decisions:**
- Integration points: GitHub webhooks, IDE plugins, CLI tools
- Context assembly: diff + related files + project conventions
- Output format: structured (JSON) vs. prose depending on consumer
- Review vs. auto-apply: when to suggest vs. when to act
- Security: not leaking secrets from code into prompts

**Sample question pattern:**
> "A PR review tool needs to comment on security issues. Which approach is MOST effective?"
>
> A) Send the entire repo to Claude for analysis
> B) Provide the diff plus relevant security policy in the system prompt ✓
> C) Use a fine-tuned model trained on CVEs
> D) Run static analysis only, skip Claude

**Study focus:** Context window strategy, structured output, security in prompts, tool integration.

---

## Scenario 5: Claude Code in CI/CD

**What it looks like:** Claude Code runs as part of a CI/CD pipeline — auto-fixing lint errors, generating tests for new code, updating changelogs, and creating PRs from issue descriptions.

**Domains tested:** D2, D3, D4, D5

**Key architectural decisions:**
- Headless operation: no human to approve actions
- Scoped permissions: restrict to specific directories/file types
- Failure handling: don't block the pipeline on Claude failure
- Idempotency: re-running the pipeline shouldn't create duplicate PRs
- Cost control: token budgets per pipeline run

**Sample question pattern:**
> "Claude Code in CI generates a test file that fails to compile. The pipeline should:"
>
> A) Retry Claude Code up to 3 times, then skip test generation ✓
> B) Block the entire deployment
> C) Commit the broken test and let a human fix it
> D) Roll back the entire commit

**Study focus:** Headless agent patterns, permission scoping, pipeline resilience, idempotency.

---

## Scenario 6: Structured Data Extraction

**What it looks like:** Extracting structured data (JSON) from unstructured documents: invoices, contracts, medical records, resumes. Must handle missing fields, ambiguous formats, and validation.

**Domains tested:** D1, D3, D4

**Key architectural decisions:**
- Output schema enforcement: tool_use vs. JSON mode vs. structured output
- Validation: schema validation post-extraction
- Ambiguity handling: what to do when a field is unclear (null vs. guess)
- Batch processing: handling 1,000 documents efficiently
- Confidence scoring: flagging low-confidence extractions for review

**Sample question pattern:**
> "An invoice extraction system encounters a document with no visible date. The BEST approach is:"
>
> A) Infer the date from the document content
> B) Set the date field to null and flag for human review ✓
> C) Use today's date as default
> D) Reject the entire document

**Study focus:** Structured output (tool_use pattern), JSON schema validation, graceful handling of ambiguity.

---

## Scenario 7: Agentic Tool Design

**What it looks like:** Designing the tool interface for a complex agent. You must decide tool granularity, naming, parameter design, error messages, and composition patterns.

**Domains tested:** D1, D2, D3

**Key architectural decisions:**
- Granularity: one `manage_database` tool vs. separate `query`, `insert`, `update`, `delete`
- Parameter design: enums vs. free text, required vs. optional
- Error messages: actionable errors that guide the agent's next step
- Tool count: too many tools confuse the model; too few limit capability
- Naming: verb-noun convention, descriptive but concise

**Sample question pattern:**
> "An agent has 47 tools and frequently selects the wrong one. The BEST fix is:"
>
> A) Add more detailed descriptions to all 47 tools
> B) Group related tools and use a router to select the relevant subset ✓
> C) Switch to a larger model
> D) Remove all tools and use prompt-based actions

**Study focus:** Tool design principles, description quality, error message design, tool routing.

---

## Scenario 8: Long Document Processing

**What it looks like:** Processing documents that approach or exceed context limits: 100-page contracts, full codebases, research paper collections. Requires chunking, summarization, or RAG strategies.

**Domains tested:** D1, D3, D5

**Key architectural decisions:**
- Strategy selection: full context vs. chunking vs. RAG vs. map-reduce
- Chunk boundaries: semantic vs. fixed-size vs. structural (sections/chapters)
- Context window management: what to include, what to summarize
- Multi-pass processing: extract → summarize → synthesize
- Cost management: caching the document, processing incrementally

**Sample question pattern:**
> "A 200-page contract must be analyzed for 15 specific clauses. The MOST cost-effective approach is:"
>
> A) Send all 200 pages in a single request
> B) Use RAG to retrieve only relevant sections per clause ✓
> C) Summarize the entire document first, then analyze
> D) Split into 10-page chunks and process sequentially

**Study focus:** Context window limits, RAG vs. full-context tradeoffs, caching for repeated access, map-reduce.

---

## Scenario 9: Claude for Operations

**What it looks like:** Using Claude for operational tasks: incident response, log analysis, infrastructure troubleshooting, runbook execution, and alert triage.

**Domains tested:** D2, D4, D5

**Key architectural decisions:**
- Safety boundaries: what operational actions can be automated vs. require approval
- Context assembly: logs + metrics + runbooks + recent changes
- Urgency handling: fast triage vs. thorough analysis
- Audit trail: logging every action for compliance
- Escalation: when to page a human

**Sample question pattern:**
> "An ops agent detects a memory leak pattern in logs. It should FIRST:"
>
> A) Restart the affected service immediately
> B) Correlate with recent deployments and present findings to on-call ✓
> C) Scale up the instance to buy time
> D) Open a ticket and wait for the next business day

**Study focus:** HITL for high-stakes actions, observability integration, safety guardrails, audit logging.

---

## Scenario 10: Conversational AI Patterns

**What it looks like:** Building a multi-turn conversational interface: maintaining context, handling topic switches, managing conversation state, and providing consistent personality.

**Domains tested:** D1, D2, D4

**Key architectural decisions:**
- Conversation memory: full history vs. summarized vs. sliding window
- State management: tracking user intent across turns
- Topic switching: detecting and handling context changes
- Personality consistency: system prompt design for tone
- Edge cases: adversarial inputs, prompt injection attempts

**Sample question pattern:**
> "A conversation has gone 50 turns. The context window is filling up. The BEST approach is:"
>
> A) Truncate the oldest messages
> B) Summarize early turns and keep recent ones verbatim ✓
> C) Start a new conversation and lose all context
> D) Increase max_tokens to compensate

**Study focus:** Conversation state management, summarization strategies, prompt injection defense, system prompt design.

---

## Scenario 11: Agent Skills for Enterprise KM

**What it looks like:** Building an enterprise knowledge management agent that searches internal wikis, documents, and databases to answer employee questions with proper citation and access control.

**Domains tested:** D2, D3, D4

**Key architectural decisions:**
- Access control: respecting document permissions in retrieval
- Citation: always attributing answers to source documents
- Freshness: handling outdated information gracefully
- Multi-source synthesis: combining answers from wiki + Confluence + SharePoint
- Confidence: saying "I don't know" vs. hallucinating

**Sample question pattern:**
> "An employee asks about the travel policy. The agent finds two documents: one from 2023 and one from 2025. It should:"
>
> A) Use the 2023 document (more established)
> B) Present the 2025 policy and note the 2023 version is superseded ✓
> C) Average both policies
> D) Ask the employee which version they want

**Study focus:** RAG architecture, access control in retrieval, citation patterns, freshness handling.

---

## Scenario 12: Agent Skills for Developer Tooling

**What it looks like:** Creating agent skills (reusable capability packages) for developer workflows: code review, dependency updates, migration assistance, and API documentation generation.

**Domains tested:** D2, D3, D4

**Key architectural decisions:**
- Skill packaging: self-contained prompts + tools + examples
- Composability: skills calling other skills
- Version management: updating skills without breaking consumers
- Testing: evaluating skill performance across diverse inputs
- Distribution: sharing skills across teams

**Sample question pattern:**
> "A 'dependency update' skill needs to handle breaking changes. The BEST design is:"
>
> A) Auto-update all dependencies and fix errors
> B) Update one dependency at a time, run tests, report results ✓
> C) Only update patch versions, skip minor/major
> D) Generate a report and let the developer do everything manually

**Study focus:** Skill design patterns, incremental execution, test-driven validation, composability.

---

## Scenario 13: Agent Skills with Code Execution

**What it looks like:** Agents that write AND execute code: data analysis, visualization, computation, file transformation. Requires sandboxing, resource limits, and output handling.

**Domains tested:** D2, D3, D4, D5

**Key architectural decisions:**
- Sandboxing: isolated execution environment (containers, VMs)
- Resource limits: CPU, memory, disk, network restrictions
- Output handling: capturing stdout, files, images, errors
- Iteration: agent sees execution results and fixes errors
- Security: preventing malicious code execution, data exfiltration

**Sample question pattern:**
> "An agent generates Python code that includes `import requests; requests.get('http://evil.com')`. The sandbox should:"
>
> A) Allow it — the agent is trusted
> B) Block network access entirely in the sandbox ✓
> C) Allow it but log the request
> D) Ask the user for permission before each import

**Study focus:** Sandbox design, resource limits, iterative code execution, security boundaries.

---

## Cross-Scenario Themes

Across all 13 scenarios, certain themes recur. If you're short on study time, master these:

| Theme | Appears In | Priority |
|-------|-----------|----------|
| Cache economics | 1, 3, 8 | Critical |
| HITL / escalation | 1, 5, 9, 13 | Critical |
| Tool design quality | 2, 7, 11, 12 | Critical |
| Structured output | 6, 10, 12 | High |
| Safety guardrails | 9, 13, 5 | High |
| Context management | 8, 10, 3 | High |
| Idempotency | 1, 5 | Medium |
| Graceful degradation | 1, 5, 9 | Medium |

---

## How Scenarios Are Scored

Each scenario contributes questions across difficulty levels:

```
┌─────────────────────────────────────────────────┐
│  Recall (20%)     │ "What is cache_control?"    │
├───────────────────┼─────────────────────────────┤
│  Application (50%)│ "Given this scenario, which │
│                   │  approach reduces cost?"    │
├───────────────────┼─────────────────────────────┤
│  Analysis (30%)   │ "Why is option B better     │
│                   │  than option A here?"       │
└───────────────────┴─────────────────────────────┘
```

Most questions are **application** and **analysis** level. Memorizing definitions won't be enough — you need to reason about tradeoffs.

---

## Key Takeaways

1. **Every scenario tests tradeoffs**, not just knowledge. There's rarely one "correct" answer — there's a *best* answer given the constraints.
2. **Domains overlap.** A single scenario draws from 3-4 domains simultaneously.
3. **Cost and reliability** (D5) appear in nearly every scenario. Know cache economics cold.
4. **Safety and HITL** (D4) are non-negotiable in any scenario involving real-world actions.
5. **Tool design quality** (D2) is the most frequently tested technical skill.
6. **Read the constraints.** The scenario's specific numbers (10K requests/day, 200-page document, $50 threshold) determine the best answer.

---

## What's Next

In **Chapter 18**, we shift from *what* to study to *how* to perform on exam day. You'll get a 4-week study plan, question-answering strategies, time management tactics, and a day-of checklist to ensure nothing surprises you at the testing center.
