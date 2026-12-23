<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 6: Building Your First Managed Agent](../M2%2006%20-%20Building%20Your%20First%20Managed%20Agent/README.md) |  | [Lesson 8: How Context Affects Performance and Cost](../M2%2008%20-%20How%20Context%20Affects%20Performance%20and%20Cost/README.md) |

</div>

---

# Lesson 7 — Context Management

> **Module 2** | Advanced Agent Architecture & Orchestration · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489374) · [▶️ YouTube](https://www.youtube.com/watch?v=jZQ6b_vVHRc)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What counts as context](#topic-1)
> 2. [Pattern 1: Just-in-time context](#topic-2)
> 3. [Pattern 2: Server-side compaction](#topic-3)
> 4. [Pattern 3: Prompt caching](#topic-4)
> 5. [Pattern 4: The memory tool](#topic-5)
> 6. [Layering the patterns](#topic-6)
> 7. [🎯 Exam Focus](#exam-focus)
> 8. [✅ Self-Check](#self-check)
> 9. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [What counts as context](#key-topics)

> **Context = everything Claude sees on a turn**: system prompt · message history · tool definitions and results · attached files and skills · thinking blocks.

- It's the input to **every** call: you pay for it, and **once the window is full, the request fails**.
- A million tokens runs out fast in a real agent. **Goal: fit the *right* things in**, not everything.
- Anthropic publishes **four patterns**: three are API features, one is a design pattern.

---

<a id="topic-2"></a>

## 2. [Pattern 1: Just-in-time context](#key-topics)

> **Load what the agent needs now; let it pull more in via tools.** (The design pattern; nothing special in the API.)

- A compliance agent doesn't get the whole building-code book in its system prompt; it calls `lookup_building_code` when it needs a section.

---

<a id="topic-3"></a>

## 3. [Pattern 2: Server-side compaction](#key-topics)

> In long conversations, the API **summarizes old turns into a single block** once input crosses the **trigger threshold**. You don't track length yourself.

```python
response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5",
    max_tokens=1024,
    context_management={"edits": [{"type": "compact_20260112"}]},
    messages=messages,
)
```

> ⚠️ From the API docs: append the full `response.content` (not just its text) to your messages each turn, so the **compaction block** is kept.

---

<a id="topic-4"></a>

## 4. [Pattern 3: Prompt caching](#key-topics)

- Mark the **stable parts** (system prompt, tool definitions, a long document) and reuse them across calls **at a fraction of the cost**.
- Example from the lesson: a 4,000-token system prompt × 100 calls an hour. Caching is *"the difference between a usable bill and a phone call from finance"*.

---

<a id="topic-5"></a>

## 5. [Pattern 4: The memory tool](#key-topics)

> For context that must **survive across sessions**: user preferences, running notes, last week's decisions.

- Claude **reads and writes a memory directory through tool calls**.
- **You implement the storage backend client-side** (file system, database, encrypted store…).
- Anthropic **auto-injects a system instruction** telling Claude to **check the memory directory before starting work**.

---

<a id="topic-6"></a>

## 6. [Layering the patterns](#key-topics)

| Pattern | Fixes | Type |
| ------- | ----- | ---- |
| **Just-in-time** | Window size (don't preload) | Design pattern |
| **Server-side compaction** | Window size (long conversations) | API (`context_management`) |
| **Prompt caching** | **Cost** of re-sent stable content | API |
| **Memory tool** | **Statelessness** across sessions | API tool, your backend |

- Production agents usually **layer all four**: the compliance agent caches its system prompt + tool definitions and pulls code sections just in time.
- **Managed Agents ship with caching and compaction on by default.**

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Context includes tool defs/results, files, skills, **thinking blocks** | Not just your messages |
| Full window → **request fails** | Hard limit |
| Just-in-time = design choice (load via tools) | Not an API flag |
| Compaction: `context_management` + `compact_20260112` + beta `compact-2026-01-12` | Auto-summarizes past a threshold |
| Caching = cost lever for stable prefixes | System prompt, tools, docs |
| Memory tool: **you own the storage**; Claude checks memory first (auto-injected instruction) | Cross-session state |
| Match pattern to failure: cost / window size / statelessness | Scenario questions |
| Managed Agents: caching + compaction on by default | Less to wire |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Your agent forgets user preferences between sessions. Which pattern?
<details><summary>Answer</summary>The memory tool: Claude reads and writes a memory directory via tool calls, with a storage backend you implement.</details>

<br>

2. Your bill is dominated by a large system prompt and tool list re-sent on every call. Which pattern?
<details><summary>Answer</summary>Prompt caching of the stable prefix (system prompt and tool definitions).</details>

<br>

3. A long agent session starts failing near the context limit. Which API feature helps without you tracking length?
<details><summary>Answer</summary>Server-side compaction: add <code>context_management</code> with a <code>compact_20260112</code> edit (beta <code>compact-2026-01-12</code>), and the API summarizes old turns past the trigger threshold.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Context = everything per turn; full window = failure.
- **Just-in-time** (design) · **Compaction** (window) · **Caching** (cost) · **Memory tool** (across sessions).
- Layer them; Managed Agents has caching + compaction on by default.
