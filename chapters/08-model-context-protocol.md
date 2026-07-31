# Chapter 8: Model Context Protocol (MCP)

**Domain D2 — Tool Use & Integration**

---

## Why This Chapter Matters

MCP is Anthropic's open standard for connecting AI models to external systems. On the exam, you'll need to distinguish MCP from direct tool definitions, identify its architecture components, and know when to reach for it. Think of MCP as "USB-C for AI integrations" — one protocol, many peripherals.

---

## 8.1 What MCP Is

The Model Context Protocol is a **client-server protocol** that standardizes how AI applications discover and invoke external capabilities. Instead of hard-coding tool definitions per model, you expose them through an MCP server that any compliant host can consume.

```
┌────────────────────────────────────────────────────────────┐
│                      MCP Ecosystem                         │
│                                                            │
│  ┌──────────┐     ┌──────────┐     ┌──────────────────┐  │
│  │   Host   │────►│  Client  │────►│   MCP Server     │  │
│  │(Claude   │     │(protocol │     │(your backend,    │  │
│  │ Desktop, │     │ handler) │     │ DB, API, etc.)   │  │
│  │ IDE, CLI)│     │          │     │                  │  │
│  └──────────┘     └──────────┘     └──────────────────┘  │
│                                                            │
│  One Host ──► Many Clients ──► Many Servers               │
└────────────────────────────────────────────────────────────┘
```

---

## 8.2 MCP Architecture

| Component | Role | Example |
|-----------|------|---------|
| **Host** | The AI application the user interacts with | Claude Desktop, Cursor, Claude Code |
| **Client** | Protocol connector inside the host; manages one server connection | Built into the host; you don't write this |
| **Server** | Exposes capabilities (tools, resources, prompts) to clients | Your Python/Node service |

A single host can connect to **multiple servers simultaneously** (e.g., a GitHub server + a Postgres server + a Slack server).

---

## 8.3 The Three MCP Primitives

### Tools

Executable functions the model can invoke. Analogous to the tool definitions from Chapter 7, but served over the protocol.

```python
@mcp.tool()
def query_database(sql: str, database: str = "main") -> str:
    """Executes a read-only SQL query and returns results as JSON."""
    conn = get_connection(database)
    rows = conn.execute(sql).fetchall()
    return json.dumps([dict(r) for r in rows])
```

### Resources

Read-only data the model can access (files, DB records, API responses). Resources are **URI-addressed** and can be static or dynamic.

```python
@mcp.resource("config://app/settings")
def get_app_settings() -> str:
    """Returns the current application configuration."""
    return json.dumps(load_settings())
```

### Prompts

Reusable prompt templates the host can present to the user or model.

```python
@mcp.prompt()
def code_review(diff: str) -> str:
    """Generates a structured code review for a given diff."""
    return f"Review this diff for bugs, style, and performance:\n\n{diff}"
```

| Primitive | Direction | Mutability | Analogy |
|-----------|-----------|------------|---------|
| Tools | Model → Server | Can mutate state | POST endpoint |
| Resources | Model ← Server | Read-only | GET endpoint |
| Prompts | User/Host ← Server | Template | Saved snippet |

---

## 8.4 MCP vs Direct Tool Definitions

This is a **high-probability exam topic**. Know the decision matrix:

| Criterion | Direct Tools | MCP |
|-----------|-------------|-----|
| Number of integrations | 1–3 | 4+ |
| Reuse across apps | No | Yes (any MCP host) |
| Dynamic discovery | No (hard-coded) | Yes (server advertises capabilities) |
| Deployment complexity | Low | Medium (server process) |
| Multi-team ownership | Painful | Clean (each team owns a server) |
| Exam answer for "one quick tool" | ✓ | Overkill |

**Rule:** If you're building a single-purpose app with 2–3 tools, use direct definitions. If you're building a platform or need cross-application reuse, use MCP.

---

## 8.5 MCP Server Implementation (Python SDK)

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("weather-service")

@mcp.tool()
def get_forecast(city: str, days: int = 3) -> str:
    """Returns a weather forecast for the given city.

    Args:
        city: City name (e.g., 'Tokyo')
        days: Number of forecast days (1-7)
    """
    data = fetch_forecast(city, days)
    return json.dumps(data)

@mcp.resource("cities://supported")
def list_supported_cities() -> str:
    """Lists all cities available in the forecast database."""
    return json.dumps(SUPPORTED_CITIES)

if __name__ == "__main__":
    mcp.run()
```

The `FastMCP` class handles schema generation from type hints and docstrings — no manual JSON Schema required.

---

## 8.6 Transport Mechanisms

| Transport | Use Case | Notes |
|-----------|----------|-------|
| **stdio** | Local servers, CLI tools | Server runs as a subprocess; communicates via stdin/stdout |
| **HTTP + SSE** | Remote servers, cloud deployment | Server exposes an HTTP endpoint; streams events via Server-Sent Events |

```
stdio:
  Host ──spawn──► Server Process
       ◄──stdin/stdout──►

HTTP/SSE:
  Host ──HTTP POST──► https://mcp.example.com/messages
       ◄──SSE stream──
```

For the exam: **stdio = local, HTTP/SSE = remote**. That's the core distinction.

---

## 8.7 MCP vs Skills (Exam Topic)

| Aspect | MCP Server | Skills (prompt-based) |
|--------|-----------|----------------------|
| Execution | External process runs code | Model follows instructions in-context |
| State | Can maintain state across calls | Stateless within conversation |
| Latency | Network/process overhead | Zero (in-prompt) |
| Capability | Anything (DB, API, filesystem) | Text transformation only |
| When to use | Need real side effects | Need behavioral guidance |

**Exam heuristic:** If the task requires *doing* something external, it's MCP. If it requires *knowing how* to format or reason, it's a skill/prompt.

---

## 8.8 Security Considerations

- **Principle of least privilege** — MCP servers should expose only what's needed
- **Input validation** — Never trust model-generated parameters; validate server-side
- **Auth boundaries** — The server enforces auth; the model never sees raw credentials
- **Sandboxing** — Run servers with minimal OS permissions
- **Audit logging** — Log every tool invocation with parameters and caller identity

```
┌─────────────────────────────────────────┐
│         Security Boundary               │
│                                         │
│  Model ──► MCP Client ──► │ Server │   │
│                           │ validates│  │
│                           │ authz    │  │
│                           │ executes │  │
│                           └──────────┘  │
│                                         │
│  Model NEVER touches secrets directly   │
└─────────────────────────────────────────┘
```

---

## 8.9 Connecting a Host to an MCP Server

Claude Desktop configuration (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "weather": {
      "command": "python",
      "args": ["-m", "weather_mcp_server"],
      "env": {
        "API_KEY": "${WEATHER_API_KEY}"
      }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "DATABASE_URL": "${PG_CONNECTION_STRING}"
      }
    }
  }
}
```

Each entry spawns a server process (stdio transport) and makes its tools/resources available to the host.

---

## Key Takeaways

- MCP is an **open standard** with three primitives: Tools, Resources, Prompts.
- Architecture is **Host → Client → Server**; one host connects to many servers.
- Use MCP when you need **reuse, dynamic discovery, or multi-team ownership**.
- Use direct tool definitions for **simple, single-app integrations**.
- Transport: **stdio for local**, **HTTP/SSE for remote**.
- Security: validate inputs server-side, enforce auth at the server boundary, never expose secrets to the model.

---

## What's Next

In **Chapter 9**, we shift to **Claude Code Configuration & CLAUDE.md** — the file-based system that governs how Claude Code behaves in your projects. You'll learn the file hierarchy, precedence rules, and how to write configuration that passes exam scenarios.
