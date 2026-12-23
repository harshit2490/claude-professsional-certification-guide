<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-8) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 5: Parallel Tool Calling](../M8%2005%20-%20Parallel%20Tool%20Calling/README.md) |  | [Module Review](../M8%2007%20-%20Module%20Review/README.md) |

</div>

---

# Lesson 6 — Streaming Tool Calls: No More Frozen Spinners

> **Module 8** | Cost & Latency Optimization at Scale · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/cost-and-latency-optimization-at-scale/489411) · [▶️ YouTube](https://www.youtube.com/watch?v=S1LrVAQ96nU)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The frozen spinner](#topic-1)
> 2. [What a streamed tool call looks like](#topic-2)
> 3. [Show the tool as soon as it opens](#topic-3)
> 4. [The streaming request](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [The frozen spinner](#key-topics)

> A user stares at "thinking…" for 8 seconds because the loop waits for **finished** responses. Meanwhile Claude picks a tool, writes its input, your code runs it, Claude writes the answer, and the UI shows nothing.

- **With streaming**, your code gets the response **piece by piece**, so the screen can say *"Looking up project…"* the moment Claude picks the tool. (**Perceived latency** drops; total time doesn't.)

---

<a id="topic-2"></a>

## 2. [What a streamed tool call looks like](#key-topics)

Replace `client.messages.create(...)` with **`client.messages.stream(...)`**: the response arrives as **server-sent events**.

> Like someone reading you a phone number: *"Here's the plumber's number"* (**whose**), then a few digits at a time (**pieces**), then *"That's it"* (**done**).

```json
{"type": "content_block_start", "index": 0,
 "content_block": {"type": "tool_use", "id": "toolu_01", "name": "lookup_project_status", "input": {}}}
{"type": "content_block_delta", "index": 0, "delta": {"type": "input_json_delta", "partial_json": "{\"project_"}}
{"type": "content_block_delta", "index": 0, "delta": {"type": "input_json_delta", "partial_json": "id\": \"MEG-2"}}
{"type": "content_block_delta", "index": 0, "delta": {"type": "input_json_delta", "partial_json": "026-0142\"}"}}
{"type": "content_block_stop", "index": 0}
```

| Event | Carries |
| ----- | ------- |
| `content_block_start` | Block type + **tool name** (+ id), empty input |
| `content_block_delta` (`input_json_delta`) | **Partial JSON** input pieces |
| `content_block_stop` | Block complete; input now parseable |

(Current models may also stream **thinking** blocks.)

---

<a id="topic-3"></a>

## 3. [Show the tool as soon as it opens](#key-topics)

> **The tool's name is in `content_block_start`**, the first event, so update the status line right then.

```python
STATUS = {"lookup_project_status": "Looking up project...",
          "get_permit_state":      "Checking permit..."}
```

---

<a id="topic-4"></a>

## 4. [The streaming request](#key-topics)

```python
with client.messages.stream(model="claude-sonnet-5", max_tokens=4096,
                            tools=tools, messages=messages) as stream:
    for event in stream:
        if event.type == "content_block_start" and event.content_block.type == "tool_use":
            on_status(STATUS.get(event.content_block.name, "Working..."))   # your UI callback
    resp = stream.get_final_message()     # same object messages.create() returns
# rest of the tool loop unchanged: check resp.stop_reason, run tools, append results
```

- **`stream.get_final_message()`** returns the finished response, so **the rest of the loop doesn't change**.
- Don't act on a tool input until its block is complete (Foundations M2: never act on a partial block).

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| `messages.stream()` → SSE events | Switch from `create` |
| Tool **name in `content_block_start`**; input as `input_json_delta` pieces | Show status early |
| Input parseable only after `content_block_stop` | Don't run partial inputs |
| `get_final_message()` → same object as `create()` | Loop unchanged |
| Improves **perceived** latency (no frozen spinner) | UX |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Which event tells you which tool Claude chose?
<details><summary>Answer</summary><code>content_block_start</code> for a <code>tool_use</code> block. It carries the tool's name before any input arrives.</details>

<br>

2. After switching to streaming, how do you avoid rewriting your tool loop?
<details><summary>Answer</summary>Call <code>stream.get_final_message()</code> at the end. It returns the same message object as <code>messages.create()</code>.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- `stream()` → events: **start (name) → deltas (partial JSON) → stop**.
- Show status on `content_block_start`; parse input after stop.
- `get_final_message()` keeps the loop unchanged.
