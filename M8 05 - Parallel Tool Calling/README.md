<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-8) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 4: Cut the Cost of Tool-Heavy Workflows](../M8%2004%20-%20Cut%20the%20Cost%20of%20Tool-Heavy%20Workflows/README.md) |  | [Lesson 6: Streaming Tool Calls](../M8%2006%20-%20Streaming%20Tool%20Calls/README.md) |

</div>

---

# Lesson 5 — Parallel Tool Calling: Cut the Latency

> **Module 8** | Cost & Latency Optimization at Scale · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/cost-and-latency-optimization-at-scale/489410) · [▶️ YouTube](https://www.youtube.com/watch?v=ZzI3hwXsnPA)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Several tool calls in one response](#topic-1)
> 2. [Run every call, concurrently](#topic-2)
> 3. [All results in one message](#topic-3)
> 4. [Errors as results](#topic-4)
> 5. [The full loop](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

> Meridian's job-site readiness check: **one call at a time 19.9 s vs parallel 10.8 s**.

<a id="topic-1"></a>

## 1. [Several tool calls in one response](#key-topics)

> When tools don't depend on each other, Claude asks for them **all in one response**, **by default**. Your loop must handle **every** call.

```json
{ "role": "assistant", "stop_reason": "tool_use", "content": [
  {"type": "tool_use", "id": "toolu_01", "name": "get_project_status", "input": {"job_number": "MEG-2026-0142"}},
  {"type": "tool_use", "id": "toolu_02", "name": "get_site_weather",   "input": {"site": "Riverside"}},
  {"type": "tool_use", "id": "toolu_03", "name": "get_permit_state",   "input": {"permit_id": "P-88213"}} ] }
```

---

<a id="topic-2"></a>

## 2. [Run every call, concurrently](#key-topics)

- ❌ A loop that reads **only the first** `tool_use` sends one result; the other two get none → **the API rejects the request**.

```python
calls = [b for b in resp.content if b.type == "tool_use"]
with ThreadPoolExecutor() as pool:                 # waits overlap instead of adding up
    results = list(pool.map(run_tool, calls))
```

- Concurrent is usually safe for **read-only, independent** calls. Tools that **change data** or must run **in order** → run them **sequentially**.

---

<a id="topic-3"></a>

## 3. [All results in one message](#key-topics)

> **Every `tool_use` gets exactly one `tool_result` (matching `tool_use_id`), and they all go in the next user message.**

```python
messages.append({"role": "assistant", "content": resp.content})
messages.append({"role": "user", "content": results})        # ONE message, all results
```

- ⚠️ Sending each result **in its own message** makes the conversation look like Claude asked one at a time, a **common reason Claude makes fewer parallel calls**.

---

<a id="topic-4"></a>

## 4. [Errors as results](#key-topics)

> One call can fail while two succeed. An uncaught exception stops the loop and **loses the good results**. **Send the failure back as a result.**

```python
def run_tool(call):
    result = {"type": "tool_result", "tool_use_id": call.id}
    try:
        result["content"] = HANDLERS[call.name](**call.input)   # handlers return strings
    except Exception as exc:
        result["content"] = f"{call.name} failed: {exc}"         # say what went wrong / what to try
        result["is_error"] = True
    return result
```

---

<a id="topic-5"></a>

## 5. [The full loop](#key-topics)

```python
while True:
    resp = client.messages.create(model="claude-sonnet-5", max_tokens=4096, tools=tools, messages=messages)
    if resp.stop_reason != "tool_use":
        break
    calls = [b for b in resp.content if b.type == "tool_use"]
    with ThreadPoolExecutor() as pool:
        results = list(pool.map(run_tool, calls))
    messages.append({"role": "assistant", "content": resp.content})
    messages.append({"role": "user", "content": results})
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Parallel `tool_use` blocks are the **default** | Loop must handle all |
| Handling only the first block → API rejects | Classic bug |
| Run independent read-only calls concurrently; ordered/mutating ones sequentially | Safety |
| **All `tool_result`s in ONE user message** | Splitting reduces parallelism |
| Failures as `tool_result` with **`is_error: true`** | Don't lose good results |
| Latency: waits overlap (19.9 s → 10.8 s) | Why it matters |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Your loop returns a result only for the first <code>tool_use</code> block. What happens?
<details><summary>Answer</summary>The other tool calls get no results, and the API rejects the next request. Every <code>tool_use</code> needs a matching <code>tool_result</code>.</details>

<br>

2. Claude has stopped making parallel calls in your app. Likely cause?
<details><summary>Answer</summary>Your code sends each tool result in a separate user message, which makes the history look like one call at a time. Put all results in one message.</details>

<br>

3. One of three parallel lookups throws. What should your code send?
<details><summary>Answer</summary>All three results, with the failed one as a <code>tool_result</code> whose content explains the error and <code>is_error: true</code>.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Parallel `tool_use` is default → **collect every block**, run independent ones **concurrently**.
- **One `tool_result` per call, all in one message.**
- Errors → `is_error: true` result; mutating/ordered tools → sequential.
