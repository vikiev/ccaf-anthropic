# Chapter 10: Claude Code Skills, Hooks & Workflows

> **Domain D3 – Claude Code (20% of exam)**
> Estimated study time: 45 minutes

---

## In This Chapter

- What Skills are and how they differ from `CLAUDE.md`
- Skills frontmatter and file structure
- The Hooks system (PreToolUse / PostToolUse)
- Plan Mode and when to use it
- End-to-end workflow patterns

---

## 10.1 What Are Skills?

A **Skill** is a reusable markdown file that Claude Code automatically injects into its context when a matching condition is met. Think of it as a "micro-prompt library" that activates based on the files you're working on.

```
┌─────────────────────────────────────────────────┐
│  User opens src/components/Button.tsx           │
│                    │                            │
│                    ▼                            │
│  Claude matches glob: "src/components/**"       │
│                    │                            │
│                    ▼                            │
│  Skill "react-components.md" is injected        │
│                    │                            │
│                    ▼                            │
│  Claude now follows your component conventions  │
└─────────────────────────────────────────────────┘
```

Skills solve a real problem: you shouldn't have to repeat "use functional components, name files PascalCase, export a default" every single session.

---

## 10.2 Skills Frontmatter Shape

Every skill file begins with YAML frontmatter:

```yaml
---
name: react-component-conventions
description: Enforces team conventions for React components
globs:
  - "src/components/**/*.tsx"
  - "src/components/**/*.ts"
---
```

| Field         | Required | Purpose                                        |
|---------------|----------|------------------------------------------------|
| `name`        | Yes      | Unique identifier; shown in `/skills` listing  |
| `description` | Yes      | Helps Claude decide relevance                  |
| `globs`       | Yes      | File patterns that trigger the skill           |

After the frontmatter, the body is plain markdown instructions:

```markdown
---
name: api-route-conventions
description: Standards for Express API route handlers
globs:
  - "src/routes/**/*.ts"
---

- Every route handler must validate input with zod before processing.
- Return errors using the AppError class from src/lib/errors.ts.
- Always add JSDoc with @route and @method tags.
- Use async/await; never raw .then() chains.
```

---

## 10.3 Creating a Skill: File Structure

Skills live in the `.claude/skills/` directory at the project root:

```
my-project/
├── .claude/
│   ├── skills/
│   │   ├── react-components.md
│   │   ├── api-routes.md
│   │   └── database-migrations.md
│   └── settings.json
├── CLAUDE.md
├── src/
└── package.json
```

To create a skill:

1. Create the `.claude/skills/` directory if it doesn't exist.
2. Add a `.md` file with valid frontmatter.
3. Write your instructions in the body.
4. Claude Code picks it up automatically on next invocation.

You can verify loaded skills by asking Claude: "What skills are active?"

---

## 10.4 Skills vs CLAUDE.md

This is a **high-probability exam topic**. Know the distinction cold.

| Aspect            | CLAUDE.md                          | Skills                              |
|-------------------|------------------------------------|-------------------------------------|
| Scope             | Always active, entire project      | Conditional, file-pattern based     |
| Location          | Project root (or `~/.claude/`)     | `.claude/skills/*.md`               |
| Best for          | Global conventions, tooling setup  | Domain-specific rules               |
| Activation        | Automatic on every session         | Auto-triggered by glob match        |
| Size guidance     | Keep concise (< 200 lines)         | Can be detailed per domain          |
| Example content   | "Use pnpm, run tests with vitest"  | "React components must use memo()"  |

**Rule of thumb:** If the instruction applies everywhere, put it in `CLAUDE.md`. If it only matters when touching certain files, make it a Skill.

---

## 10.5 The Hooks System

Hooks let you run **shell commands** at specific points in Claude Code's tool execution lifecycle. They are configured in `.claude/settings.json`.

### Hook Lifecycle

```
User request
     │
     ▼
┌──────────────┐     ┌──────────────────┐
│ PreToolUse   │────▶│  Tool executes   │
│ hook runs    │     │  (Write, Bash…)  │
└──────────────┘     └────────┬─────────┘
                              │
                              ▼
                     ┌──────────────────┐
                     │ PostToolUse      │
                     │ hook runs        │
                     └──────────────────┘
```

### Hook Types

| Hook Type      | When it fires                        | Common use                          |
|----------------|--------------------------------------|-------------------------------------|
| `PreToolUse`   | Before a tool call executes          | Validate, block dangerous commands  |
| `PostToolUse`  | After a tool call completes          | Lint, format, run tests             |

### Configuration Example

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "command": "npx eslint --fix $CLAUDE_FILE_PATH"
      },
      {
        "matcher": "Write",
        "command": "npx prettier --write $CLAUDE_FILE_PATH"
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "python scripts/validate-command.py \"$CLAUDE_TOOL_INPUT\""
      }
    ]
  }
}
```

### Environment Variables Available in Hooks

| Variable              | Description                              |
|-----------------------|------------------------------------------|
| `$CLAUDE_FILE_PATH`   | Path of the file being written/edited    |
| `$CLAUDE_TOOL_INPUT`  | Raw input to the tool                    |
| `$CLAUDE_TOOL_NAME`   | Name of the tool being invoked           |

### Use Case: Lint After Every File Write

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "npx eslint --fix $CLAUDE_FILE_PATH && npx prettier --write $CLAUDE_FILE_PATH"
      }
    ]
  }
}
```

### Use Case: Block Dangerous Commands Before Execution

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": "echo \"$CLAUDE_TOOL_INPUT\" | grep -qE 'rm -rf|DROP TABLE|format' && exit 1 || exit 0"
      }
    ]
  }
}
```

If a PreToolUse hook exits with a non-zero code, the tool call is **blocked**.

---

## 10.6 Plan Mode

Plan Mode is a restricted execution mode where Claude **thinks and plans but does not modify files or run commands**.

### Entering Plan Mode

- Type `/plan` in the Claude Code CLI
- Or press `Shift+Tab` to toggle

### What Changes in Plan Mode

| Capability          | Normal Mode | Plan Mode |
|---------------------|-------------|-----------|
| Read files          | Yes         | Yes       |
| Search codebase     | Yes         | Yes       |
| Write/Edit files    | Yes         | **No**    |
| Run shell commands  | Yes         | **No**    |
| Produce a plan      | Optional    | **Yes**   |

### When to Use Plan Mode

- Before a large refactor (get the plan, review it, then execute)
- When exploring an unfamiliar codebase
- In pair-programming: one person plans, the other reviews
- When you want a cost estimate before committing tokens to execution

### Exiting Plan Mode

Press `Shift+Tab` again or type `/plan` to return to normal mode. Claude retains the plan context.

---

## 10.7 Workflow Patterns

The recommended professional workflow follows four phases:

```
┌───────────┐    ┌───────────┐    ┌──────────────┐    ┌──────────┐
│  RESEARCH │───▶│   PLAN    │───▶│  IMPLEMENT   │───▶│  VERIFY  │
│           │    │           │    │              │    │          │
│ Read docs │    │ Plan Mode │    │ Normal Mode  │    │ Run tests│
│ Grep code │    │ Outline   │    │ Write code   │    │ Lint     │
│ Ask Qs    │    │ Get review│    │ Edit files   │    │ Typecheck│
└───────────┘    └───────────┘    └──────────────┘    └──────────┘
```

### Example Session

```
You: /plan
You: I need to add rate limiting to all API routes.
     Research how routes are structured first.

Claude: [reads src/routes/, identifies 12 route files,
         checks for existing middleware patterns]

Claude: Here's my plan:
        1. Create src/middleware/rateLimit.ts using express-rate-limit
        2. Apply globally in src/app.ts
        3. Add per-route overrides for /auth (stricter)
        4. Add tests in tests/middleware/rateLimit.test.ts

You: [reviews plan] Looks good. Execute it.
You: [exits plan mode]
You: Go ahead with the plan.

Claude: [implements all four steps]

You: Run the tests and lint.

Claude: [runs vitest, eslint — all pass]
```

---

## 10.8 Combining Skills + Hooks + Workflows

A mature project setup looks like this:

```
.claude/
├── settings.json          ← Hooks config
├── skills/
│   ├── react.md           ← Component conventions
│   ├── api.md             ← Route handler rules
│   └── testing.md         ← Test writing standards
CLAUDE.md                  ← Global: use pnpm, node 20, vitest
```

When Claude edits `src/components/Modal.tsx`:
1. `CLAUDE.md` provides global context (package manager, test runner)
2. `react.md` skill activates (glob match on `src/components/**`)
3. PostToolUse hook runs eslint + prettier on the saved file
4. You verify with `vitest run`

---

## Key Takeaways

- **Skills** are conditional, glob-triggered instruction files in `.claude/skills/`.
- **CLAUDE.md** is always-on, project-wide configuration. Use it for global rules.
- **Hooks** run shell commands before (`PreToolUse`) or after (`PostToolUse`) tool calls.
- A non-zero exit from a `PreToolUse` hook **blocks** the tool call.
- **Plan Mode** disables writes and commands; use it for safe exploration and planning.
- The professional workflow is: Research → Plan → Implement → Verify.
- Skills + Hooks + CLAUDE.md together form a "guardrail system" for AI-assisted development.

---

## Exam Tips

- You may see a scenario asking which mechanism to use for "enforce formatting on every file save." Answer: **PostToolUse hook**.
- "Provide coding standards only when working in the database layer." Answer: **Skill with glob `src/db/**`**.
- "Let Claude explore but prevent accidental changes." Answer: **Plan Mode**.

---

## What's Next

In **Chapter 11**, we take Claude Code out of the interactive terminal and into **CI/CD pipelines** using headless mode. You'll learn how to wire Claude into GitHub Actions for automated code review, PR generation, and test writing — a scenario that appears directly on the exam.
