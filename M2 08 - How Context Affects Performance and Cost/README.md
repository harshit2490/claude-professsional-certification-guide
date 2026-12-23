<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 7: Context Management](../M2%2007%20-%20Context%20Management/README.md) |  | [Lesson 9: Sharing Skills](../M2%2009%20-%20Sharing%20Skills/README.md) |

</div>

---

# Lesson 8 — How Context Affects Claude's Performance and Cost

> **Module 2** | Advanced Agent Architecture & Orchestration · 📄 Article (interactive)
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489375)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Where answers come from](#topic-1)
> 2. [Adding context and the window limit](#topic-2)
> 3. [Compaction](#topic-3)
> 4. [Written memory](#topic-4)
> 5. [Prepended context: re-sent every turn](#topic-5)
> 6. [Agentic context and effort](#topic-6)
> 7. [🎯 Exam Focus](#exam-focus)
> 8. [✅ Self-Check](#self-check)
> 9. [📌 Quick Revision](#quick-revision)

---

> 💡 **When an LLM produces incorrect information, it's usually because of missing, incorrect or low-quality context**, not deception. Knowing where knowledge comes from tells you where mistakes are likely and where your tokens go.

<a id="topic-1"></a>

## 1. [Where answers come from](#key-topics)

| Source | What it is |
| ------ | ---------- |
| **Parametric memory** | Knowledge **in the weights**, learned as a side-effect of predicting text. Better at some things than others (weak on niche, recent or precise facts) |
| **Context** | Whatever is **in the window**: your messages, attachments, system prompt |
| **Agentic context** | What the model **looks up itself** (search, tools) |

---

<a id="topic-2"></a>

## 2. [Adding context and the window limit](#key-topics)

- Adding context makes questions the model can't answer from training noticeably easier. Giving it everything it might need = **context stuffing**: works, but hits limits.
- Flagship models hold up to **~1M tokens** (about three copies of *Moby-Dick*).
- **Where do tokens go?** In the lesson's example: question **28** tokens, system prompt **345**, search result **184**. → **Most of what you pay for in a long conversation is context you didn't write.**

---

<a id="topic-3"></a>

## 3. [Compaction](#key-topics)

> When the window nears its limit, the app has Claude **summarize the conversation**, and the summary **replaces** the history.

```text
 1. app notices the window is nearly full → WITHHOLDS your next turn
 2. Claude summarizes the conversation ("produce a summary of everything so far")
 3. summary replaces history → your withheld turn is sent → conversation continues
```

- Lets you **continue** instead of starting over. Better than early versions, but **still a summary: details can be lost**.

---

<a id="topic-4"></a>

## 4. [Written memory](#key-topics)

> **Compaction** continues **one** conversation past the limit. **Written memory** carries important details **across** conversations.

- Claude writes a note in one conversation; the note is **inserted into context at the start of the next** (Memento-style).
- Products differ in **where**: Claude Code reads **`CLAUDE.md`** files; claude.ai keeps memory in **settings**. The process is the same.
- **What's worth remembering:** your project, preferences, working relationships. **Not** ephemeral details (an RSVP count, a catering quote): look those up fresh next time, since they change.

---

<a id="topic-5"></a>

## 5. [Prepended context: re-sent every turn](#key-topics)

- A lot is added **before your first token**: system prompt, memory, tool definitions, etc. (it varies by product).
- **Every message re-sends the entire conversation**, including hidden prepended context. So:
  - A short question **late in a long conversation costs more** than the same question in a fresh one.
  - **Starting a new chat** can be the **cheapest and fastest** way to get an answer.
- Anthropic **publishes its apps' system prompts** ([release notes](https://platform.claude.com/docs/en/release-notes/system-prompts)): a good way to see how much behaviour comes from the prompt rather than training.

---

<a id="topic-6"></a>

## 6. [Agentic context and effort](#key-topics)

- On every turn Claude decides: answer from what it has, or **reach out for more context** (search, read, check).
- **Effort** influences this: **higher effort** → more likely to search and verify (usually a better answer, **bigger context**); **lower effort** → more likely to answer directly. See [M8 02 Effort](../M8%2002%20-%20Choosing%20the%20Right%20Effort%20Level/README.md).

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Errors usually come from **missing / wrong / low-quality context** | Fix context, not "honesty" |
| Parametric (weights) vs context (window) vs agentic (lookups) | Three knowledge sources |
| Most tokens in long chats = context you didn't write | Cost intuition |
| **Whole conversation re-sent every turn** | Late questions cost more; new chats are cheap |
| Compaction = summary replaces history; can lose details | One conversation |
| Written memory = notes reinserted next session; store durable facts only | Across conversations |
| Higher effort → more lookups, bigger context | Effort ↔ cost |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Why can a one-line question cost more late in a conversation than in a new chat?
<details><summary>Answer</summary>Every turn re-sends the whole conversation plus prepended context (system prompt, memory, tools), so late questions carry a much larger input.</details>

<br>

2. What's the difference between compaction and written memory?
<details><summary>Answer</summary>Compaction summarizes a single conversation so it can continue past the window limit. Written memory stores notes that are reinserted at the start of future conversations.</details>

<br>

3. Should an assistant memorize this week's catering quote?
<details><summary>Answer</summary>No. Ephemeral details change; look them up fresh. Memory is for durable things like projects, preferences and working relationships.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Knowledge: **weights · window · lookups**. Wrong answers ≈ bad context.
- Context is **re-sent every turn**; most of it you didn't write.
- **Compaction** = one conversation, lossy summary. **Written memory** = across conversations (CLAUDE.md, settings).
- Higher effort → more lookups → bigger context.
