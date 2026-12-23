<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-7) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 5: Scheduled Tasks and Headless](../M7%2005%20-%20Scheduled%20Tasks%20and%20Headless/README.md) |  | [Lesson 7: Governing Customizations](../M7%2007%20-%20Governing%20Customizations/README.md) |

</div>

---

# Lesson 6 — Steering Long Sessions

> **Module 7** | Agent Fleet Operations for Software Delivery · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/agent-fleet-operations-for-software-delivery/489403) · [▶️ YouTube](https://www.youtube.com/watch?v=RWH3Z0ROCVc)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Scope first with plan mode](#topic-1)
> 2. [Steer: directed compaction](#topic-2)
> 3. [Steer: rewind](#topic-3)
> 4. [Autonomy: goal and loop](#topic-4)
> 5. [Parallel work with worktrees](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

> Long tasks (multi-file refactors, new features) can take hours. Two habits: **scope before Claude starts, steer while it runs.**

<a id="topic-1"></a>

## 1. [Scope first with plan mode](#key-topics)

- In **plan mode**, Claude researches **without editing source files** and hands you a plan.
- **Read it, don't skim.** Ask Claude to add what's missing. **Iterating on a plan is much faster** than cleaning up a run that went wrong.

---

<a id="topic-2"></a>

## 2. [Steer: directed compaction](#key-topics)

> **Compact** summarizes the conversation, uses the summary as new context, deletes old messages. Risk: something important is dropped and Claude **drifts**.

```text
/compact Focus on the --version flag implementation
```

- Text after `/compact` **shapes what the summary keeps**: your steering wheel for context.

---

<a id="topic-3"></a>

## 3. [Steer: rewind](#key-topics)

> Wrong path? Don't prompt your way out. **Every user prompt creates a checkpoint.** Open the menu: **double-tap Esc on an empty prompt.**

| Option | Effect |
| ------ | ------ |
| **Restore code and conversation** | Roll back both |
| **Restore conversation** | Roll back just the chat |
| **Restore code** | Roll back just the files |
| **Summarize from here** | Compress everything **after** the checkpoint (e.g. a side conversation) |
| **Summarize up to here** | Compress everything **before** it (a long setup phase), keeping the implementation intact |

---

<a id="topic-4"></a>

## 4. [Autonomy: goal and loop](#key-topics)

| Command | Does | Notes |
| ------- | ---- | ----- |
| **`/goal <condition>`** | Keeps working **across turns** until a **fast evaluator** confirms the condition | Evaluator **reads only the transcript**, so the condition must be **checkable from output** (e.g. test results). `/goal clear` cancels |
| **`/loop`** | Runs a prompt **on an interval** between turns (fixed or self-paced) to **poll external state** (CI run, deploy) | Self-paced: **Esc** stops it while waiting; fixed interval: runs until cancelled or **7 days** |

```text
/goal all tests in src/billing pass, and the type checker reports zero errors
```

> Use a goal when you can describe **"done" better than the steps**.

---

<a id="topic-5"></a>

## 5. [Parallel work with worktrees](#key-topics)

- Two sessions on the same files = "two steering wheels in one car". **Worktrees** give each session an **independent file tree**, so they can't clobber each other; a **clean worktree is auto-removed** on exit.
- **`.worktreeinclude`** at the repo root lists **git-ignored files to copy** into each worktree (e.g. `.env`, local config) without committing them.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Plan mode = research without edits; **read the plan** | Cheaper than cleanup |
| `/compact <focus>` steers what survives | Undirected compaction drifts |
| Rewind: double-Esc; restore code/conversation/both; summarize from/up to here | Course-correct cheaply |
| `/goal`: evaluator reads **transcript only** → checkable conditions | Trap: unverifiable goals |
| `/loop`: poll external state; fixed interval ≤ 7 days | Autonomy |
| Worktrees + `.worktreeinclude` for git-ignored files | Parallel safety |

---

<a id="self-check"></a>

## ✅ Self-Check

1. You finished debugging and now only care about the new API. How do you compact without losing that focus?
<details><summary>Answer</summary>Add focus instructions after the command, e.g. <code>/compact Focus on the new API changes</code>, so the summary keeps what matters.</details>

<br>

2. Why might <code>/goal make the UI look nicer</code> fail?
<details><summary>Answer</summary>The goal evaluator only reads the transcript, so the condition must be checkable from Claude's output (e.g. tests pass, type checker zero errors). "Nicer" isn't.</details>

<br>

3. A long setup phase is eating context but you want to keep the implementation detail. Which rewind option?
<details><summary>Answer</summary>"Summarize up to here" at the checkpoint where implementation began: it compresses everything before it.</details>

<br>

4. Each worktree needs your git-ignored <code>.env</code>. How?
<details><summary>Answer</summary>List it in a <code>.worktreeinclude</code> file at the repo root.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Scope** (plan mode, read it) → **steer** (`/compact <focus>`, rewind via double-Esc).
- **`/goal`** = transcript-checkable done condition; **`/loop`** = poll on an interval.
- **Worktrees** for parallel sessions; `.worktreeinclude` for ignored files.
