<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-8) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 3: What Is Thinking?](../M8%2003%20-%20What%20Is%20Thinking/README.md) |  | [Lesson 5: Parallel Tool Calling](../M8%2005%20-%20Parallel%20Tool%20Calling/README.md) |

</div>

---

# Lesson 4 — Cut the Cost of Tool-Heavy Workflows

> **Module 8** | Cost & Latency Optimization at Scale · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/cost-and-latency-optimization-at-scale/489409) · [▶️ YouTube](https://www.youtube.com/watch?v=gccCX7-qkvk)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Why tool agents get expensive](#topic-1)
> 2. [Measure input tokens per request](#topic-2)
> 3. [Programmatic tool calling](#topic-3)
> 4. [Cache tool definitions](#topic-4)
> 5. [Combine them](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Why tool agents get expensive](#key-topics)

> **An agent sends everything again on every request**: tool definitions, system prompt, question, **every tool result so far**. Cost **grows with each tool call**.

- Meridian (40 engineers): *"Which engineers were under 70% utilization in June 2026?"* with `list_employees` + `get_employee_hours` → **42 requests, 1,124,799 input tokens, $2.29**.

---

<a id="topic-2"></a>

## 2. [Measure input tokens per request](#key-topics)

```python
resp = client.messages.create(...)
print(resp.usage.input_tokens, "input tokens")
```

| Request | Carries | Input tokens |
| ------- | ------- | ------------ |
| 1 | Tool defs + system prompt + question | 606 |
| 37 | The same **+ 36 earlier tool results** | 47,905 |

→ The growth is **old tool results being re-sent**.

---

<a id="topic-3"></a>

## 3. [Programmatic tool calling](#key-topics)

> Claude **writes a script** that calls your tools; the **code execution tool** runs it in a container. **Only what the script prints reaches Claude**: the 40 timesheets stay with the script.

**Check first:** doesn't support tools with **`strict: true`**, **`disable_parallel_tool_use`**, or `tool_choice` forcing a call from the script; **not on Haiku 4.5**; runs on the Claude API, Claude Platform on AWS, Foundry hosted on Anthropic.

**Four changes:**
1. Add the **code execution tool** to `tools`.
2. Mark callable tools with **`allowed_callers`** naming code execution (**`code_execution_20260120` or later**).
3. **Send the container ID back** with each request that returns tool results.
4. **Describe each tool's result shape** (the script must parse it): `Returns one engineer's hours for the month as JSON: {"name": str, "billable_hours": float, "utilization": float 0-1}`

```python
CODE_EXECUTION = "code_execution_20260120"
TOOLS = [
    {"type": CODE_EXECUTION, "name": "code_execution"},
    {**LIST_EMPLOYEES, "allowed_callers": [CODE_EXECUTION]},
    {**GET_EMPLOYEE_HOURS, "allowed_callers": [CODE_EXECUTION]},
]
messages, container = [{"role": "user", "content": QUESTION}], None
while True:
    resp = client.messages.create(model="claude-sonnet-5", max_tokens=4096,
                                  tools=TOOLS, messages=messages, container=container)
    print(resp.usage.input_tokens, "input tokens")
    if resp.stop_reason not in ("tool_use", "pause_turn"):
        break
    container = resp.container.id                       # send it back every time
    messages.append({"role": "assistant", "content": resp.content})
    if resp.stop_reason == "tool_use":
        messages.append({"role": "user", "content": run_tools(resp)})   # results go to the SCRIPT
print("".join(b.text for b in resp.content if b.type == "text"))
```

| Run | Requests | Tool calls | Input tokens | Token cost |
| --- | -------- | ---------- | ------------ | ---------- |
| Classic loop | 42 | 41 | 1,124,799 | $2.29 |
| **Programmatic** | **3** | 41 | **28,486** | **$0.0667** |

- Code execution time is **billed separately**. Best for **independent lookups**; helps little when Claude must **reason over each result** before the next call.

---

<a id="topic-4"></a>

## 4. [Cache tool definitions](#key-topics)

> Prompt caching stores the **prefix up to a cache point**; re-reading it costs far less. A 14-tool agent's definitions = **3,305 tokens** per request.

```python
TOOLS[-1]["cache_control"] = {"type": "ephemeral"}      # cache point on the LAST tool → whole list cached
```

| Item (Sonnet 5) | Price vs normal input |
| --------------- | --------------------- |
| Cache **read** | **0.1×** |
| Cache **write** (5-min TTL, renewed on use) | **1.25×** |
| Cache write with `"ttl": "1h"` | **2×** |

- Result: 8 questions, input cost **$0.0554 → $0.0154**.
- **Automatic caching:** one top-level `cache_control`, the API places the point.
- ⚠️ Watch for:
  - **Changing any tool definition** invalidates the whole cache.
  - Minimum cacheable prefix (**1,024 tokens** on Sonnet 5): shorter = **silently not cached**.
  - With caching, `input_tokens` **excludes** the cached prefix; **true total = `input_tokens` + `cache_read_input_tokens` + `cache_creation_input_tokens`**.

---

<a id="topic-5"></a>

## 5. [Combine them](#key-topics)

1. **Start with caching**: one line.
2. **Test programmatic tool calling**: run usual traffic with and without `allowed_callers`; compare billed input tokens.

| Where most input tokens sit | Feature |
| --------------------------- | ------- |
| Repeated **tool definitions / system prompt** | **Prompt caching** |
| Accumulated **tool results** | **Programmatic tool calling** |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Every request re-sends defs + all prior results | Cost grows per tool call |
| Print `usage.input_tokens` per request | Find the expensive part |
| Programmatic tool calling: code execution + `allowed_callers` + container ID + result-shape descriptions | Only script output reaches Claude |
| Incompatible: `strict: true`, `disable_parallel_tool_use`, forced `tool_choice`; not Haiku 4.5 | Constraints |
| Best for independent lookups | Not for reason-per-result chains |
| `cache_control` on the **last tool**; read 0.1×, write 1.25× (1h: 2×) | Caching math |
| Any tool change busts cache; ≥ 1,024-token minimum (silent) | Gotchas |
| True input = input + cache_read + cache_creation | Accounting |
| Caching first, then programmatic | Order |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Request 1 has 600 input tokens; request 37 has 48,000. What's driving the growth, and which feature addresses it?
<details><summary>Answer</summary>Accumulated tool results re-sent every request. Programmatic tool calling keeps results with the script so only its printout reaches Claude.</details>

<br>

2. Your cache hit rate is zero even with <code>cache_control</code> on the last tool. Two likely causes?
<details><summary>Answer</summary>The prefix is below the minimum cacheable length (silently not cached), or something in the prefix changes between requests (e.g. a tool definition), invalidating it.</details>

<br>

3. With caching on, <code>input_tokens</code> dropped sharply. Is that the full input?
<details><summary>Answer</summary>No. Add <code>cache_read_input_tokens</code> and <code>cache_creation_input_tokens</code> for the true total.</details>

<br>

4. Can you use programmatic tool calling with tools marked <code>strict: true</code>?
<details><summary>Answer</summary>No (as of the lesson), and not with <code>disable_parallel_tool_use</code> or forced <code>tool_choice</code> from the script.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Agents re-send everything → measure `usage.input_tokens`.
- **Caching** (repeated prefix): `cache_control` on last tool; 0.1× read, 1.25×/2× write; ≥1,024 tokens; any change busts it.
- **Programmatic tool calling** (accumulated results): code execution + `allowed_callers` + container ID; 42→3 requests, $2.29→$0.07.
- Caching first, then test programmatic.
