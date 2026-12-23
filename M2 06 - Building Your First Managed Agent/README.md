<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 5: What Are Managed Agents?](../M2%2005%20-%20What%20Are%20Managed%20Agents/README.md) |  | [Lesson 7: Context Management](../M2%2007%20-%20Context%20Management/README.md) |

</div>

---

# Lesson 6 — Building Your First Managed Agent

> **Module 2** | Advanced Agent Architecture & Orchestration · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489373) · [▶️ YouTube](https://www.youtube.com/watch?v=1Rl3gZrlQJo)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [When to delegate the loop](#topic-1)
> 2. [The four primitives](#topic-2)
> 3. [Five steps to a working agent](#topic-3)
> 4. [The trade and reconnecting](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [When to delegate the loop](#key-topics)

> A hand-written loop is often the right shape. But when it runs **minutes or hours**, across **many tools**, with **state, files, and work to resume after a network hiccup**, you don't want it on your server. **A managed agent is an agent loop running on Anthropic's infrastructure.**

- Enabled by default for every API account; no special access.

---

<a id="topic-2"></a>

## 2. [The four primitives](#key-topics)

| Primitive | What | Lifetime |
| --------- | ---- | -------- |
| **Agent** | The persona: **model, system prompt, toolset** | **Reusable** across many runs |
| **Environment** | Where it runs: cloud or self-hosted, **networking** config | Reusable |
| **Session** | **One run** of an agent in an environment: **the unit of work** | Per task |
| **Events** | Messages in and out: actions, tool calls, results, replies | Stream |

```text
 your app ──events in──► SESSION ──drives work in──► ENVIRONMENT (sandbox)
          ◄─events out──┘
 You're not running a while loop: you SEND events and READ events.
```

---

<a id="topic-3"></a>

## 3. [Five steps to a working agent](#key-topics)

> Task: create a file in the temp directory, count its lines, report back. Tools: the **agent toolset**, Anthropic's bundled file, bash and web tools.

**1. Create the agent** (once; reuse its ID):

```python
import anthropic
client = anthropic.Anthropic()

agent = client.beta.agents.create(
    name="Line Counter",
    model="claude-opus-5",
    system="You are a helpful agent that completes small file tasks.",
    tools=[{"type": "agent_toolset_20260401", "default_config": {"enabled": True}}],
)
```

**2. Create the environment.** With `limited` networking, the sandbox and web tools reach **only hosts in `allowed_hosts`** (none here). Use `unrestricted` only when the agent must reach sites you can't list in advance. **Each session gets its own sandbox.**

```python
environment = client.beta.environments.create(
    name="line-counter-env",
    config={"type": "cloud", "networking": {"type": "limited"}},
)
```

**3. Create the session:**

```python
session = client.beta.sessions.create(agent=agent.id, environment_id=environment.id,
                                      title="Count lines demo")
```

**4. Open the stream FIRST, then send the kickoff.** The stream only delivers events that happen **after it opens**.

```python
with client.beta.sessions.events.stream(session_id=session.id) as stream:
    client.beta.sessions.events.send(session_id=session.id, events=[{   # "events", plural
        "type": "user.message",
        "content": [{"type": "text", "text": "Create a file in the temp directory, count its lines, and report back."}],
    }])
```

**5. Consume the stream:**

```python
    for event in stream:
        if event.type == "agent.message":
            for block in event.content:
                if block.type == "text":
                    print(block.text, end="", flush=True)
        elif event.type == "agent.tool_use":
            print(f"\n[tool] {event.name}")
        elif event.type == "session.status_idle":
            print("\n--- Agent done ---")
            break
```

| Event | Meaning |
| ----- | ------- |
| `agent.message` | Claude's text |
| `agent.tool_use` | Which tool Claude picked |
| `session.status_idle` | Agent stopped, **waiting for input** |

> ⚠️ In a real app, check **`event.stop_reason.type`** on idle: **`end_turn`** = turn finished (or you interrupted); **`requires_action`** = a tool call **needs an answer from you**.

---

<a id="topic-4"></a>

## 4. [The trade and reconnecting](#key-topics)

- You delegate **the loop, the sandbox and resumability**, and just consume events.
- **Event history is stored on the server.** If your connection drops: open a **new stream**, **list past events** to see what you missed, and **skip live events the list already returned** (docs: *Reconnect without missing events*).
- Production shape: long-running, file-touching jobs. E.g. a **file-share cleanup** agent that reads a target folder spec, sorts thousands of files, archives duplicates and zero-byte files, and flags what it can't place.

| Use managed agents when | Use a manual loop when |
| ----------------------- | ---------------------- |
| The loop runs too long, does too much, or must survive a hiccup | You want full control |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Order: **agent → environment → session → events** | Agent and environment reusable; session = unit of work |
| Agent toolset (`agent_toolset_20260401`) = bundled file/bash/web tools | No custom tools needed |
| `limited` networking + `allowed_hosts`; `unrestricted` only when unavoidable | Least-privilege network |
| **Open the stream before sending the kickoff** | Stream only shows events after it opens |
| `session.status_idle` + `stop_reason.type`: `end_turn` vs `requires_action` | Don't assume done |
| Server-side event history → reconnect by listing past events | Resumability |

---

<a id="self-check"></a>

## ✅ Self-Check

1. You send the kickoff message, then open the stream, and miss the agent's first actions. Why?
<details><summary>Answer</summary>The stream only delivers events that happen after it opens. Open the stream first, then send the kickoff.</details>

<br>

2. A session goes idle with <code>stop_reason.type == "requires_action"</code>. What does it mean?
<details><summary>Answer</summary>A tool call (e.g. a custom tool or an approval) needs an answer from your app before the agent can continue. It's not finished.</details>

<br>

3. Which primitives are reusable across runs?
<details><summary>Answer</summary>The agent (model, system prompt, toolset) and the environment. Each session is a single run.</details>

<br>

4. Your client disconnects mid-session. How do you recover?
<details><summary>Answer</summary>Open a new stream, list the session's past events (stored server-side) to catch up, and skip any live event the list already returned.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Agent** (reusable) → **Environment** (sandbox, networking) → **Session** (one run) → **Events**.
- **Stream first, then send.** Watch `agent.message`, `agent.tool_use`, `session.status_idle` (+ `stop_reason.type`).
- Server keeps history → reconnect safely. Long, file-heavy jobs → managed; full control → manual loop.
