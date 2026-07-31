# Chapter 11: Claude Code in CI/CD & Headless Mode

> **Domain D3 – Claude Code (20% of exam)**
> Estimated study time: 40 minutes

---

## In This Chapter

- Headless mode and the `-p` flag
- Integrating Claude Code into GitHub Actions
- CI use cases: code review, PR generation, test writing, migrations
- Security and permission scoping in CI
- Output formats for pipeline integration
- Exam scenario walkthrough

---

## 11.1 Headless Mode: The `-p` Flag

In interactive mode, Claude Code waits for user input. In **headless mode**, you pass a prompt directly and Claude executes non-interactively — perfect for CI.

```bash
claude -p "Review the diff in this PR and post comments on any security issues"
```

### Key Flags for CI

| Flag                  | Purpose                                          |
|-----------------------|--------------------------------------------------|
| `-p "prompt"`         | Non-interactive; run prompt and exit             |
| `--output-format`     | `text`, `json`, or `stream-json`                 |
| `--allowedTools`      | Restrict which tools Claude can use              |
| `--max-turns`         | Limit agentic loops (cost/safety control)        |
| `--model`             | Pin model version for reproducibility            |
| `--permission-mode`   | `auto` to skip interactive permission prompts    |

### Example: Generate a Unit Test File

```bash
claude -p "Write unit tests for src/utils/parseDate.ts using vitest. \
  Output only the test file content." \
  --output-format text \
  --max-turns 3 \
  > tests/utils/parseDate.test.ts
```

---

## 11.2 Claude Code in GitHub Actions

Anthropic provides a first-party GitHub Action: `anthropics/claude-code-action`.

### Minimal Workflow

```yaml
name: Claude Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            Review this PR diff. Focus on:
            - Security vulnerabilities
            - Performance regressions
            - Missing error handling
            Post inline comments for critical issues only.
```

### What Happens Under the Hood

```
┌────────────────────────────────────────────────────────┐
│  GitHub Actions Runner                                 │
│                                                        │
│  1. Checkout repo (full history for diff)              │
│  2. claude-code-action installs Claude Code CLI        │
│  3. Runs: claude -p "<prompt>" --permission-mode auto  │
│  4. Claude reads git diff, analyzes code               │
│  5. Claude uses gh CLI to post review comments         │
│  6. Action reports success/failure                     │
└────────────────────────────────────────────────────────┘
```

---

## 11.3 CI Use Cases

### Automated Code Review

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    prompt: |
      You are a senior security engineer. Review the diff
      for OWASP Top 10 violations. Flag any hardcoded
      secrets, SQL injection vectors, or XSS risks.
```

### PR Description Generation

```bash
claude -p "Generate a PR description summarizing the changes \
  between main and HEAD. Include: summary, changes list, \
  testing notes. Output markdown." \
  --output-format text
```

### Automated Test Writing

```yaml
- name: Generate tests for changed files
  run: |
    CHANGED=$(git diff --name-only origin/main -- '*.ts' | head -5)
    for file in $CHANGED; do
      claude -p "Write vitest unit tests for $file. \
        Cover edge cases. Output only the test file." \
        --output-format text \
        --max-turns 5 \
        > "tests/$(basename $file .ts).test.ts"
    done
```

### Database Migration Generation

```bash
claude -p "Compare prisma/schema.prisma with the last committed \
  version. Generate the SQL migration file for the changes." \
  --allowedTools "Read,Bash(npx prisma migrate diff*)" \
  --output-format text > migrations/$(date +%Y%m%d%H%M%S).sql
```

---

## 11.4 Configuration for CI

### API Key Management

Never hardcode keys. Use GitHub Secrets:

```yaml
env:
  ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

### Permission Scoping

Restrict what Claude can do in CI with `--allowedTools`:

```bash
claude -p "Review this code" \
  --allowedTools "Read,Grep,Glob" \
  --max-turns 10
```

This prevents Claude from writing files or running arbitrary commands.

### Permission Presets

| Scenario           | Allowed Tools                          |
|--------------------|----------------------------------------|
| Code review        | `Read,Grep,Glob`                       |
| Test generation    | `Read,Grep,Glob,Write`                 |
| Full implementation| `Read,Grep,Glob,Write,Edit,Bash`       |
| Read-only analysis | `Read,Grep,Glob`                       |

---

## 11.5 Output Formats

| Format          | Use Case                                      |
|-----------------|-----------------------------------------------|
| `text`          | Human-readable; pipe to files or PR comments  |
| `json`          | Programmatic parsing in downstream steps      |
| `stream-json`   | Real-time streaming for long-running tasks    |

### Parsing JSON Output

```bash
RESULT=$(claude -p "List all TODO comments in src/" --output-format json)
echo "$RESULT" | jq '.result' | jq length
```

---

## 11.6 Safety in CI

### The Threat Model

In CI, Claude runs with the permissions of the GitHub token. An adversarial PR could inject prompt content via code comments.

### Mitigations

```
┌─────────────────────────────────────────────────┐
│  SAFETY LAYERS                                  │
│                                                 │
│  1. Restrict GITHUB_TOKEN permissions           │
│     (contents: read, pull-requests: write)      │
│                                                 │
│  2. Use --allowedTools to limit capabilities    │
│                                                 │
│  3. Set --max-turns to bound cost/execution     │
│                                                 │
│  4. Run in a container with no network egress   │
│     (except api.anthropic.com)                  │
│                                                 │
│  5. Never grant write access to main branch     │
│                                                 │
│  6. Review Claude's output before merging       │
└─────────────────────────────────────────────────┘
```

### GitHub Permissions Block

```yaml
permissions:
  contents: read
  pull-requests: write
  issues: read
```

Do NOT use `permissions: write-all`.

---

## 11.7 Full Example: CI Pipeline with Multiple Claude Steps

```yaml
name: Claude-Powered PR Pipeline
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  claude-pipeline:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Security Review
        uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            Review the PR diff for security issues.
            Post comments only for HIGH or CRITICAL findings.

      - name: Generate Missing Tests
        run: |
          claude -p "Identify changed .ts files with no \
            corresponding test file. Write tests for them." \
            --allowedTools "Read,Grep,Glob,Write" \
            --max-turns 15 \
            --permission-mode auto

      - name: Update PR Description
        run: |
          DESC=$(claude -p "Summarize this PR in 3 sections: \
            What, Why, How. Markdown format." \
            --output-format text \
            --max-turns 3)
          gh pr edit ${{ github.event.pull_request.number }} \
            --body "$DESC"
        env:
          GH_TOKEN: ${{ github.token }}
```

---

## 11.8 Exam Scenario: "Claude Code in CI/CD"

This is one of the **13 official exam scenarios**. Expect questions like:

**Q:** A team wants automated code review on every PR. Which approach is correct?

- A) Run Claude Code interactively on a developer's machine before pushing
- B) Use `claude -p` in a GitHub Action with `--allowedTools "Read,Grep,Glob"`
- C) Give Claude full tool access so it can fix issues automatically
- D) Use CLAUDE.md to trigger reviews

**Answer: B.** Headless mode with restricted tools in CI is the correct pattern. A is manual, C is unsafe, D is not how CLAUDE.md works.

**Q:** What is the primary risk of running Claude Code in CI without `--allowedTools`?

**Answer:** Claude could execute arbitrary shell commands or modify files beyond the intended scope, especially if adversarial content exists in the PR diff.

---

## 11.9 Best Practices and Anti-Patterns

### Best Practices

| Practice                                | Why                                        |
|-----------------------------------------|--------------------------------------------|
| Pin `--model` in CI                     | Reproducible results across runs           |
| Set `--max-turns`                       | Prevent runaway costs                      |
| Use `fetch-depth: 0` in checkout        | Claude needs full history for diffs        |
| Scope GitHub token permissions tightly  | Least privilege                            |
| Log Claude's full output as artifacts   | Debugging and audit trail                  |
| Run Claude steps after lint/build       | Don't waste tokens on broken code          |

### Anti-Patterns

| Anti-Pattern                            | Risk                                       |
|-----------------------------------------|--------------------------------------------|
| `permissions: write-all`                | Full repo compromise if prompt injected    |
| No `--max-turns`                        | Unbounded cost ($$$)                       |
| Claude auto-merges PRs                  | No human review gate                       |
| Hardcoded API key in workflow file      | Secret exposure in repo history            |
| Running Claude on every push to main    | Wasteful; use PR triggers instead          |
| Ignoring Claude's output exit code      | Silent failures in pipeline                |

---

## Key Takeaways

- **Headless mode** (`claude -p`) enables non-interactive, scriptable Claude Code.
- The `anthropics/claude-code-action` GitHub Action is the recommended CI integration.
- Always restrict tools with `--allowedTools` and bound execution with `--max-turns`.
- Output formats (`text`, `json`, `stream-json`) let you integrate with any pipeline.
- Security in CI = least-privilege tokens + tool restrictions + human review gates.
- "Claude Code in CI/CD" is a named exam scenario — know the flags and safety model.

---

## What's Next

In **Chapter 12**, we shift from tooling to **technique**. Prompt Engineering Fundamentals (Domain D4) covers the 4D Framework, core prompting techniques, and how to structure prompts for maximum model performance. This domain is 20% of your exam score.
