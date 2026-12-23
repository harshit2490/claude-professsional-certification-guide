<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 2: Designing Effective Subagents](../M2%2002%20-%20Designing%20Effective%20Subagents/README.md) |  | [Lesson 4: What Is Tool Use?](../M2%2004%20-%20What%20Is%20Tool%20Use/README.md) |

</div>

---

# Lesson 3 — Using Subagents Effectively

> **Module 2** | Advanced Agent Architecture & Orchestration · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489370) · [▶️ YouTube](https://www.youtube.com/watch?v=n5LoKZ8Oa-A)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [When subagents shine](#topic-1)
> 2. [When subagents hurt: three anti-patterns](#topic-2)
> 3. [The decision rule](#topic-3)
> 4. [🎯 Exam Focus](#exam-focus)
> 5. [✅ Self-Check](#self-check)
> 6. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [When subagents shine](#key-topics)

> Subagents work best when **exploration is separate from execution**: you need the **result**, not the journey.

| Use case | Why a subagent wins |
| -------- | ------------------- |
| **Research** | Reads dozens of files in its own context; the main thread gets e.g. `JWT validation happens in middleware/auth.js line 42, called from route/api.js` |
| **Code review** | Claude reviews better when code is presented as **someone else's**. A main thread that built the feature over many turns gives weak feedback; a reviewer in a **fresh context** sees it with fresh eyes. Also encodes **team review standards** in its system prompt |
| **Custom system prompt** | Claude Code's default prompt favours concise code-focused output. A **copywriting** subagent can have tone/audience/voice rules; a **styling** subagent can be told to read the design system files first |

---

<a id="topic-2"></a>

## 2. [When subagents hurt: three anti-patterns](#key-topics)

> The overhead (hidden work, compressed summary) only pays off when the subagent does something **the main thread can't**.

| Anti-pattern | Why it fails |
| ------------ | ------------ |
| **"Expert" personas** ("you are a Python expert") | Claude already has that knowledge; adds nothing |
| **Sequential pipelines** (reproduce → debug → fix agents) | Each step depends on the last one's discoveries; **information is lost in the handoffs** |
| **Test runners** | Return "tests failed" and **hide the output** you need to debug. In testing, this pattern **performed worst** of all configurations |

---

<a id="topic-3"></a>

## 3. [The decision rule](#key-topics)

> ❓ ***Does the intermediate work matter?*** No → delegate. Yes → keep it in the main thread.

```text
                Does the intermediate work matter to the main thread?
                     ┌──────────────┴──────────────┐
                    NO                              YES
                     │                               │
          DELEGATE to a subagent          KEEP in the main thread
          • research / exploration        • dependent multi-step work (bug fixing)
          • code review                   • test runs (you need full output)
          • needs a custom system prompt  • "expert" persona tasks
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Decision rule: **does the intermediate work matter?** | Core judgment question |
| Review in a **separate context** | Self-review of code Claude wrote is weak |
| Custom system prompt is a valid reason (copywriting, styling) | Default prompt is code-focused |
| "Expert" personas add nothing | Common distractor |
| Sequential pipelines lose info at handoffs | Bug fixing is dependent work |
| Test-runner subagents hide failure output; **worst performer** | Keep tests in the main thread |

---

<a id="self-check"></a>

## ✅ Self-Check

1. A team builds reproduce → debug → fix subagents for bug triage. Good design?
<details><summary>Answer</summary>No. Each step depends on the previous one's discoveries, and information gets lost in each handoff. Keep dependent work in the main thread.</details>

<br>

2. Why use a reviewer subagent instead of asking the main thread to review the feature it just built?
<details><summary>Answer</summary>The main thread helped write it and struggles to see it with fresh eyes. A subagent in a separate context reviews it as someone else's code, and can carry team review standards in its system prompt.</details>

<br>

3. Should test runs go to a subagent?
<details><summary>Answer</summary>No. A summary like "tests failed" hides the output you need to diagnose. Test-runner subagents performed worst in testing.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- ✅ Research · code review · custom system prompt.
- ❌ Expert personas · dependent pipelines · test runners.
- Rule: **does the intermediate work matter?** No → subagent.
