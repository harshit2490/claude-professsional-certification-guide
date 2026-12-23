<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-7) | Next → |
| :--------: | :------------------------------------: | :----: |
| [M6 · Module Review](../M6%2005%20-%20Module%20Review/README.md) |  | [Lesson 2: Give Claude a Feedback Loop](../M7%2002%20-%20Give%20Claude%20a%20Feedback%20Loop/README.md) |

</div>

---

# Lesson 1 — Parallel Sessions and Subagents

> **Module 7** | Agent Fleet Operations for Software Delivery · 📄 Article
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/agent-fleet-operations-for-software-delivery/489398)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Parallel sessions vs subagents](#topic-1)
> 2. [How to execute it](#topic-2)
> 3. [Example: a verifier subagent](#topic-3)
> 4. [Governance and measurement](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Parallel sessions vs subagents](#key-topics)

| | **Parallel session** | **Subagent** |
| - | -------------------- | ------------ |
| What | **Another full Claude Code instance** on a separate task, in its **own Git worktree** | A **scoped helper inside one session**, own context window and tool limits |
| Knows about others? | **No**; the engineer steering them is the only shared thing | Reports back to its parent session |
| Raises | **Tasks in flight** per engineer | **Focus** of each session |
| Suits | Independent tasks touching different files | **Recurring jobs** across tasks (verify, simplify, research) |

| Traditional | AI-native |
| ----------- | --------- |
| One engineer, one task; lots of time waiting on builds, tests, reviews; context switching is tiring | One engineer runs **several sessions**, each in its own worktree; repeated jobs become subagents; the engineer **orchestrates**, then builds and monitors loops |

---

<a id="topic-2"></a>

## 2. [How to execute it](#key-topics)

- **Prerequisites:** `CLAUDE.md` (all sessions read it); the feedback loop ([M7 02](../M7%2002%20-%20Give%20Claude%20a%20Feedback%20Loop/README.md)) means less supervision. **Infrastructure:** a Git repo (isolation = worktrees) and **permission settings tuned** so sessions don't wait on prompts for commands the org considers safe.

1. Split the work into tasks touching **different files** (use the plan from plan mode). Tasks that **share files** run **sequentially in one session**.
2. Each parallel task gets its **own worktree**:
   ```bash
   claude --worktree feature-auth      # terminal 1
   claude --worktree fix-rate-limit    # terminal 2
   ```
3. Start with **2–3 sessions**. **The ceiling is how many streams one person can review properly**: add sessions only while review keeps up.
4. Turn repeated jobs into **subagents** in `.claude/agents/` (name, when-to-use description, allowed tools), e.g. a **code simplifier**, a **verifier**, a **researcher**. **Check them into Git.**

---

<a id="topic-3"></a>

## 3. [Example: a verifier subagent](#key-topics)

`.claude/agents/verifier.md`:

```markdown
---
name: verifier
description: Runs the app and checks the change works before the session reports done
tools: Bash, Read
---
Start the app with make run. Exercise the changed behavior and the two
nearest neighboring flows. Report what you ran, what you saw, and any
behavior that does not match plan.md. Do not fix anything; report only.
```

Note the design: **limited tools**, a clear **output** ("what you ran, what you saw, mismatches"), and **report only** (no fixing).

---

<a id="topic-4"></a>

## 4. [Governance and measurement](#key-topics)

- More sessions = more output, so **controls come from repo configuration**: hooks and permissions apply to **all** sessions; each session's actions are **logged and attributed to the engineer** who ran it.

| Indicator | Metric |
| --------- | ------ |
| **Leading** | Concurrent sessions per engineer **while review quality holds** (OTel export); share of the day spent **steering vs waiting** |
| **Lagging** | Changes merged per engineer per week **alongside rework rate** (PR history) |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Parallel session = full instance in **its own worktree**; isolated | Prevents file collisions |
| Subagent = scoped helper inside a session for recurring jobs | Focus, not throughput |
| Tasks sharing files → **one session, sequential** | Avoid conflicts |
| Limit = **review capacity**; start 2–3 | Don't outrun review |
| Tune permissions so sessions don't stall on safe prompts | Throughput |
| Repo config (hooks, permissions) governs all sessions; actions attributed to engineer | Governance |
| Measure merged changes **with rework rate** | Volume alone misleads |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Two tasks both modify `billing/service.py`. Run them in parallel sessions?
<details><summary>Answer</summary>No. Tasks that share files should run one after another in a single session; parallel sessions are for independent tasks touching different files.</details>

<br>

2. What limits how many parallel sessions an engineer should run?
<details><summary>Answer</summary>How many streams they can review properly. Add sessions only while review quality holds.</details>

<br>

3. How do parallel sessions avoid overwriting each other's changes?
<details><summary>Answer</summary>Each runs in its own Git worktree (e.g. <code>claude --worktree feature-auth</code>), a separate checkout on its own branch.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Parallel sessions** (worktrees) = more tasks in flight; **subagents** = focused recurring helpers.
- Independent files → parallel; shared files → sequential.
- 2–3 sessions; ceiling = review capacity. Agents in `.claude/agents/`, in Git.
- Measure throughput **with** rework rate.
