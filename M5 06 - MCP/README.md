<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 5: Trust It](../M5%2005%20-%20Trust%20It%20-%20Verifying%20Unsupervised%20Runs/README.md) |  | [Lesson 7: Connectors](../M5%2007%20-%20Connectors/README.md) |

</div>

---

# Lesson 6 — MCP

> **Module 5** | Runtime Guardrails & Production Security · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security/489390) · [▶️ YouTube](https://www.youtube.com/watch?v=hftmYd97LBw)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The maintenance problem](#topic-1)
> 2. [Tools vs skills vs MCP](#topic-2)
> 3. [Connecting with the MCP connector](#topic-3)
> 4. [Filtering tools (read-only Slack)](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [The maintenance problem](#key-topics)

> Why MCP when we have tools? **It comes down to who maintains the integration code.**

- Agent needs Asana + Google Calendar + Slack → with custom tools you write **three integrations** and **maintain them every time each API changes**.
- **MCP shifts maintenance to the provider**: Asana, Slack, Google publish MCP servers exposing tools (descriptions, schemas, auth) via a standard protocol. Their API changes → **they update their server; you change nothing**.

---

<a id="topic-2"></a>

## 2. [Tools vs skills vs MCP](#key-topics)

| Feature | Connects Claude to | Who maintains it |
| ------- | ------------------ | ---------------- |
| **Tools** | **Your** internal systems (DB, tracker, proprietary APIs) | **You** |
| **Skills** | **Your procedures** (report template, review checklist): instructions, not integrations | You |
| **MCP** | **Third-party services** | **The provider** |

> 🔑 **Tools for your stuff · skills for your processes · MCP for everyone else's stuff.**

---

<a id="topic-3"></a>

## 3. [Connecting with the MCP connector](#key-topics)

Two pieces: **`mcp_servers`** declares the connection; an **`mcp_toolset`** tool grants access (default: all tools).

```python
import os
import anthropic

client = anthropic.Anthropic()
response = client.beta.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "What tools do you have available?"}],
    mcp_servers=[{
        "type": "url",
        "url": "https://mcp.linear.app/mcp",
        "name": "linear",
        "authorization_token": os.environ["LINEAR_MCP_TOKEN"],   # from .env, never hard-coded
    }],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "linear"}],
    betas=["mcp-client-2025-11-20"],                             # MCP connector is in beta
)
```

- **No tool schemas written.** Claude **introspects** the server, gets its tools and schemas, picks the right one.
- Works with basically any compliant server; directory at **modelcontextprotocol.io**.

---

<a id="topic-4"></a>

## 4. [Filtering tools (read-only Slack)](#key-topics)

> Servers often expose many tools. You may not want **write permissions**, or all those definitions **eating context**. **Disable all by default, enable specific ones.**

```python
tools=[{
    "type": "mcp_toolset",
    "mcp_server_name": "slack",
    "default_config": {"enabled": False},
    "configs": {
        "search_messages": {"enabled": True},
        "list_channels":   {"enabled": True},
    },
}]
```

Now Claude can search and list channels, but **can't post or delete**.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| MCP = **provider maintains** the integration | The "why" |
| Tools (yours) / skills (procedures) / MCP (third-party) | Pick the right feature |
| `mcp_servers` (type, url, name, optional token) **+** `mcp_toolset` in `tools` | Both halves required |
| Beta header `mcp-client-2025-11-20` | Connector is beta |
| Claude **introspects** tools; no schemas to write | Discovery |
| `default_config.enabled: false` + `configs` allowlist | Least privilege + less context |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Your agent needs your internal billing DB and Linear. Which feature for each?
<details><summary>Answer</summary>A custom tool for the internal DB (you own and maintain it); Linear's MCP server for Linear (Linear maintains it).</details>

<br>

2. How do you let Claude read Slack but never post?
<details><summary>Answer</summary>In the <code>mcp_toolset</code>, set <code>default_config: {"enabled": false}</code> and enable only read tools (e.g. <code>search_messages</code>, <code>list_channels</code>) in <code>configs</code>.</details>

<br>

3. You declare a server in <code>mcp_servers</code> but Claude has no tools from it. What's missing?
<details><summary>Answer</summary>An <code>mcp_toolset</code> entry in <code>tools</code> naming that server (and the MCP connector beta header).</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- MCP = someone else maintains it. **Tools = yours, skills = processes, MCP = theirs.**
- `mcp_servers` + `mcp_toolset` + beta header; Claude introspects tools.
- Disable by default, allowlist the tools you want (e.g. read-only).
