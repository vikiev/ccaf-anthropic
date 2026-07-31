# Chapter 9: Claude Code Configuration & CLAUDE.md

**Domain D3 — Deployment & Operations | Exam Weight: 20%**

---

## Why This Chapter Matters

Claude Code is Anthropic's agentic coding tool that runs in your terminal. It reads project context from `CLAUDE.md` files and applies configuration from `settings.json`. On the exam, you'll be tested on file hierarchy, precedence rules, and configuration scenarios. This domain carries 20% weight — the single largest slice.

---

## 9.1 What Claude Code Is

Claude Code is a **terminal-native AI agent** that can:

- Read, write, and edit files across your repository
- Execute shell commands (with permission)
- Search codebases with grep/glob
- Run tests, linters, and build tools
- Maintain context via CLAUDE.md instructions

It is *not* an IDE plugin — it's a CLI tool (`claude`) that operates with full filesystem and shell access, governed by a permission model.

```
┌──────────────────────────────────────────────────┐
│                 Claude Code                       │
│                                                  │
│  Terminal ──► claude ──► Reads CLAUDE.md        │
│                     ──► Reads settings.json     │
│                     ──► Executes with perms     │
│                     ──► Edits files             │
│                     ──► Runs commands           │
│                                                  │
│  Scope: entire project + shell access           │
└──────────────────────────────────────────────────┘
```

---

## 9.2 CLAUDE.md File Hierarchy

Claude Code reads instructions from multiple locations. Understanding precedence is **critical for the exam**.

```
Precedence (highest → lowest):

  ┌─────────────────────────────────────────┐
  │  4. subdirectory/CLAUDE.md              │  ← Most specific
  ├─────────────────────────────────────────┤
  │  3. project-root/CLAUDE.md              │  ← Project-level
  ├─────────────────────────────────────────┤
  │  2. project-root/.claude/CLAUDE.md      │  ← Project (hidden dir)
  ├─────────────────────────────────────────┤
  │  1. ~/.claude/CLAUDE.md                 │  ← Global (least specific)
  └─────────────────────────────────────────┘
```

| Location | Scope | Use For |
|----------|-------|---------|
| `~/.claude/CLAUDE.md` | All projects | Personal preferences, global style |
| `project/CLAUDE.md` | This project | Build commands, conventions, architecture |
| `project/.claude/CLAUDE.md` | This project (alternative) | Same as above; hidden from repo listing |
| `project/src/api/CLAUDE.md` | Files under `src/api/` | API-specific patterns, endpoint conventions |

**Precedence rule:** More specific (deeper) files **override** less specific (higher) files when instructions conflict.

---

## 9.3 What Goes in CLAUDE.md

A well-structured CLAUDE.md contains:

```markdown
# Project: Acme API

## Build & Run
- Install: `npm ci`
- Dev server: `npm run dev`
- Build: `npm run build`

## Testing
- Run all: `npm test`
- Single file: `npm test -- path/to/file.test.ts`
- Framework: Vitest

## Linting
- Lint: `npm run lint`
- Typecheck: `npm run typecheck`
- Auto-fix: `npm run lint -- --fix`

## Conventions
- Use named exports, never default exports
- Error handling: always use Result<T, E> pattern
- File naming: kebab-case for files, PascalCase for components
- No `any` types; use `unknown` and narrow

## Architecture
- src/routes/ — Express route handlers
- src/services/ — Business logic (no HTTP concerns)
- src/db/ — Drizzle ORM schemas and queries
```

**Exam tip:** Claude Code uses these instructions to decide *how* to run tests, *which* linter to invoke, and *what style* to follow. Missing instructions = Claude guesses (often wrong).

---

## 9.4 YAML Frontmatter for Glob Scoping

You can restrict a CLAUDE.md to specific file patterns using frontmatter:

```markdown
---
globs:
  - "src/api/**/*.ts"
  - "tests/api/**/*.ts"
---

# API Layer Conventions

- All endpoints return { data, error, meta } envelope
- Use zod for request validation
- Never expose internal IDs; use UUIDs
```

This file only applies when Claude Code is working with files matching those globs. It's the mechanism behind directory-specific behavior without physical directory placement.

| Scoping Method | Mechanism | Flexibility |
|----------------|-----------|-------------|
| Directory placement | File lives in subdirectory | Tied to folder structure |
| YAML `globs` frontmatter | Pattern matching | Cross-cutting; any file pattern |

---

## 9.5 Configuration via settings.json

Claude Code reads settings from multiple levels:

```
~/.claude/settings.json          ← Global user settings
project/.claude/settings.json    ← Project settings (committed)
project/.claude/settings.local.json  ← Local overrides (gitignored)
```

Example project settings:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm test)",
      "Bash(npm run lint)",
      "Bash(npm run typecheck)",
      "Bash(git status)",
      "Bash(git diff)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(curl * | bash)"
    ]
  },
  "env": {
    "NODE_ENV": "test"
  }
}
```

---

## 9.6 Permission Model

Claude Code operates on an **allow/deny** permission system for tool use:

```
┌────────────────────────────────────────────────────┐
│              Permission Evaluation                  │
│                                                    │
│  Tool Call ──► Check deny list ──► BLOCKED?       │
│                    │ no                            │
│                    ▼                               │
│              Check allow list ──► ALLOWED?        │
│                    │ no                            │
│                    ▼                               │
│              Prompt user for approval             │
│                                                    │
│  Deny always wins over allow.                     │
└────────────────────────────────────────────────────┘
```

| Permission Pattern | Meaning |
|-------------------|---------|
| `Bash(npm test)` | Allow only exact command |
| `Bash(npm *)` | Allow any npm subcommand |
| `Read(*)` | Allow reading any file |
| `Edit(src/**)` | Allow editing files under src/ |
| `Bash(rm *)` in deny | Block all rm commands |

**Exam rule:** Deny rules take absolute precedence. If a command matches both allow and deny, it is **denied**.

---

## 9.7 How Claude Code Reads and Applies CLAUDE.md

The loading sequence:

1. Claude Code starts in a directory
2. Loads `~/.claude/CLAUDE.md` (global context)
3. Walks up from CWD to repo root, collecting `CLAUDE.md` files
4. Loads `project/CLAUDE.md` and `project/.claude/CLAUDE.md`
5. When editing a file, checks for subdirectory `CLAUDE.md` files and glob-scoped frontmatter
6. Merges all instructions; **later (more specific) wins on conflict**
7. Injects merged context into the system prompt for that session

```
Session Start
     │
     ▼
~/.claude/CLAUDE.md ──────────────┐
     │                            │
project/CLAUDE.md ────────────────┤──► Merged Context ──► System Prompt
     │                            │
project/.claude/CLAUDE.md ────────┤
     │                            │
src/api/CLAUDE.md (if relevant) ──┘
```

---

## 9.8 Exam-Relevant Configuration Scenarios

### Scenario 1: Conflicting Instructions

> Global CLAUDE.md says "use tabs." Project CLAUDE.md says "use 2 spaces."

**Answer:** Project wins. More specific overrides less specific. Claude Code uses 2 spaces.

### Scenario 2: Permission Denial

> settings.json allows `Bash(npm *)` but denies `Bash(npm run deploy)`.

**Answer:** `npm run deploy` is blocked. Deny always wins.

### Scenario 3: Glob Scoping

> A CLAUDE.md with `globs: ["*.test.ts"]` says "use vitest." The project CLAUDE.md says "use jest."

**Answer:** When working on `*.test.ts` files, vitest instruction applies (more specific). For other files, jest applies.

### Scenario 4: Missing CLAUDE.md

> No CLAUDE.md exists anywhere.

**Answer:** Claude Code operates with no project-specific guidance. It will infer conventions from code but may guess wrong. Best practice: always provide at least a project-level CLAUDE.md.

### Scenario 5: settings.json vs settings.local.json

> Project `settings.json` allows `Bash(docker *)`. Local `settings.local.json` denies `Bash(docker rm *)`.

**Answer:** `docker rm` is denied locally. Local overrides project. The `.local.json` file is for personal overrides not committed to version control.

---

## 9.9 Best Practices Summary

| Practice | Rationale |
|----------|-----------|
| Commit `CLAUDE.md` to repo root | Whole team gets consistent agent behavior |
| Put build/test/lint commands first | Claude Code's most common failure is wrong commands |
| Use `settings.json` for team permissions | Shared safety rules |
| Use `settings.local.json` for personal prefs | Don't commit personal overrides |
| Add subdirectory CLAUDE.md for monorepos | Each package gets its own conventions |
| Use glob frontmatter for cross-cutting rules | Test conventions, API patterns |
| Keep CLAUDE.md under 200 lines | Diminishing returns; context window cost |

---

## Key Takeaways

- Claude Code is a **terminal agent** governed by CLAUDE.md and settings.json.
- CLAUDE.md hierarchy: global → project → subdirectory. **Specific overrides general.**
- YAML frontmatter `globs` enables pattern-based scoping without directory placement.
- Permission model: **deny always wins** over allow; unmatched commands prompt the user.
- settings.local.json is for personal overrides (gitignored); settings.json is shared.
- Always include build, test, and lint commands in your project CLAUDE.md.

---

## What's Next

In **Chapter 10**, we tackle **Prompt Caching & Cost Optimization** — how to structure your prompts to hit cache breakpoints, reduce latency by 85%, and cut token costs. This is a Domain D3 topic that pairs directly with the configuration knowledge you just built.
