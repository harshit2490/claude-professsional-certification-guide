<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [M1 · Module Review](../M1%2003%20-%20Module%20Review/README.md) |  | [Lesson 2: Designing Effective Subagents](../M2%2002%20-%20Designing%20Effective%20Subagents/README.md) |

</div>

---

# Lesson 1 — What Are Subagents?

> **Module 2** | Advanced Agent Architecture & Orchestration · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489368) · [▶️ YouTube](https://www.youtube.com/watch?v=jKErNxuxPXg)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What a subagent is](#topic-1)
> 2. [Why subagents matter: context is finite](#topic-2)
> 3. [Built-in and custom subagents](#topic-3)
> 4. [🎯 Exam Focus](#exam-focus)
> 5. [✅ Self-Check](#self-check)
> 6. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [What a subagent is](#key-topics)

> A **subagent** is a specialized assistant Claude Code delegates a task to. It runs in **its own context window**, does the work, and returns **only a summary** to the main thread.

A subagent starts with:
- **A custom system prompt** from its configuration file (its role and behaviour)
- **A task description** the **parent agent writes** from what you asked

```text
 main thread ──"which service handles refunds?"──► subagent (own context)
                                                    ├─ reads 15 files
                                                    ├─ runs searches
                                                    └─ traces calls
 main thread ◄──────── summary only ───────────────┘   (full transcript saved to a separate file)
```

- Intermediate work (file reads, searches, tool calls) **never enters the main context**.
- ⚖️ **Trade-off:** the main thread **doesn't see how** the subagent reached its conclusion.

---

<a id="topic-2"></a>

## 2. [Why subagents matter: context is finite](#key-topics)

- Every tool call, file read and search result in the main thread fills the context window. Once it fills, Claude **loses track** of earlier parts of the conversation.
- With a subagent, the main context records **only the question and the summary**. The less noise in the main context, the **longer and better** you can work.

| Benefit | |
| ------- | - |
| Focus | Each subagent concentrates on one task |
| Clean context | Intermediate work stays isolated |
| Concise results | Only what you need comes back |

---

<a id="topic-3"></a>

## 3. [Built-in and custom subagents](#key-topics)

| Built-in | Use for |
| -------- | ------- |
| **General purpose** | Multi-step tasks needing **both exploration and action** |
| **Explore** | Fast **searching and navigating** a codebase |
| **Plan** | Used in **plan mode** to research the codebase before presenting a plan |

**Custom subagents:** your own system prompt and tool access, e.g. a code reviewer, test writer or docs generator. They live as markdown files in `.claude/agents/`:

```markdown
---
name: code-reviewer
description: Reviews changed files for bugs and security issues. Tell it exactly which files to review.
tools: Bash, Glob, Grep, Read
model: sonnet
---
You are a code reviewer. Run git diff on the files you are given...
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Subagent = **own context window**, returns a **summary** | Keeps the main context clean |
| Starting context = **custom system prompt + parent-written task description** | Not your conversation history |
| Main thread doesn't see the subagent's reasoning | The trade-off |
| Full subagent transcript saved separately | Available for inspection |
| Built-ins: general purpose, Explore, Plan | Know each one's role |
| Custom subagents in `.claude/agents/` | Own prompt, own tools |

---

<a id="self-check"></a>

## ✅ Self-Check

1. What two things make up a subagent's starting context?
<details><summary>Answer</summary>The custom system prompt from its configuration file, and a task description written by the parent agent.</details>

<br>

2. A subagent reads 20 files to answer a question. What lands in the main thread's context?
<details><summary>Answer</summary>Only the question and the subagent's summary. The rest stays in the subagent's context and its separate transcript file.</details>

<br>

3. Which built-in subagent runs during plan mode?
<details><summary>Answer</summary>Plan: it researches and analyzes the codebase before Claude presents a plan.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Subagent = **separate context**, **summary back**, intermediate work isolated.
- Starts with **system prompt + parent's task description**.
- Built-ins: **general purpose · Explore · Plan**. Custom ones in `.claude/agents/`.
