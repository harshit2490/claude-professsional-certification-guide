<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 1: What Are Subagents?](../M2%2001%20-%20What%20Are%20Subagents/README.md) |  | [Lesson 3: Using Subagents Effectively](../M2%2003%20-%20Using%20Subagents%20Effectively/README.md) |

</div>

---

# Lesson 2 — Designing Effective Subagents

> **Module 2** | Advanced Agent Architecture & Orchestration · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489369) · [▶️ YouTube](https://www.youtube.com/watch?v=WPxWKT_OaU4)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [How the config is used](#topic-1)
> 2. [Descriptions that shape the input prompt](#topic-2)
> 3. [Define an output format](#topic-3)
> 4. [Report obstacles](#topic-4)
> 5. [Limit tool access](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

> A poorly configured subagent **wanders, runs too long, or returns output the main agent can't use**. Four fixes: **description · output format · obstacle reporting · tool limits**.

<a id="topic-1"></a>

## 1. [How the config is used](#key-topics)

- The **name and description** of every subagent are put in the main agent's **system prompt**. That's how it decides **which subagent to launch and when**.
- The main agent also uses the description as **guidance when writing the input prompt** for the subagent.

```text
 description ──► (a) WHEN the subagent is launched
             └─► (b) WHAT the subagent is told (the input prompt the main agent writes)
```

---

<a id="topic-2"></a>

## 2. [Descriptions that shape the input prompt](#key-topics)

| Description | Input prompt the main agent writes |
| ----------- | ---------------------------------- |
| Generic: "Reviews code" | "use git diff to find the current changes" (vague; the subagent guesses which files matter) |
| + "**You must tell the agent precisely which files you want it to review**" | Lists the **actual files** to review |
| Web search subagent + "**return sources that can be cited**" | The delegation includes that instruction |

---

<a id="topic-3"></a>

## 3. [Define an output format](#key-topics)

> ⭐ **The single most important improvement.** Put an output format in the subagent's **system prompt**.

1. **Natural stopping point**: the subagent is done once every section is filled in.
2. **Stops over-running**: without a format, subagents can't tell when enough research is enough and run **much longer** than needed.

```text
Provide your review in a structured format:
- Summary: brief overview and overall assessment
- Critical Issues: security vulnerabilities, data integrity risks, logic errors to fix now
- Major Issues: quality problems, architecture misalignment, performance concerns
- Minor Issues: style, documentation gaps, small optimizations
- Recommendations: refactoring opportunities, best practices
- Approval Status: ready to merge/deploy, or requires changes
- Obstacles Encountered: setup issues, workarounds, environment quirks, commands that
  needed special flags, dependencies or imports that caused problems
```

---

<a id="topic-4"></a>

## 4. [Report obstacles](#key-topics)

- Workarounds a subagent finds (a dependency fix, a command needing particular flags) must appear in its summary. Otherwise the **main thread rediscovers them**, wasting time and tokens.
- Surface: setup issues and environment quirks · workarounds · commands needing special flags · problem dependencies or imports.
- **How:** ask for it explicitly with an **"Obstacles Encountered"** section in the output format (above).

---

<a id="topic-5"></a>

## 5. [Limit tool access](#key-topics)

> Give each subagent **only the tools its job needs**: no unintended side effects, and clearer roles when you have several.

| Subagent type | Tools | Why |
| ------------- | ----- | --- |
| **Research / read-only** | `Glob`, `Grep`, `Read` | Can't modify files |
| **Code reviewer** | + `Bash` (to run `git diff`) | Still no `Edit` / `Write` |
| **Styling / code modification** | + `Edit`, `Write` | Its job is changing code |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Name + description go into the main agent's system prompt | Controls auto-launch |
| Description also guides the **input prompt** the main agent writes | Tweak it to get specific delegations |
| **Output format = the #1 improvement** | Stopping point; prevents runaway subagents |
| "Obstacles Encountered" section | Main thread doesn't rediscover workarounds |
| Least tools: read-only for research, Bash for reviewers, Edit/Write only for modifiers | Prevents side effects |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Your review subagent keeps getting vague "review the current changes" tasks. What do you change?
<details><summary>Answer</summary>Its description, e.g. add "You must tell the agent precisely which files you want it to review". The main agent uses the description when writing the input prompt.</details>

<br>

2. A research subagent runs far longer than needed. What's the most effective fix?
<details><summary>Answer</summary>Define an output format in its system prompt. Filling every section gives it a natural stopping point.</details>

<br>

3. Which tools should a code-review subagent get?
<details><summary>Answer</summary>Read-only tools plus Bash (to run git diff), but not Edit or Write.</details>

<br>

4. How do you make sure a subagent's workaround for a flaky dependency reaches the main thread?
<details><summary>Answer</summary>Add an "Obstacles Encountered" section to its output format so it explicitly reports workarounds, quirks and special flags.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Description** → when it launches **and** what it's told.
- **Output format** → stopping point, no over-running (biggest win).
- **Obstacles Encountered** → no rediscovery.
- **Least tools** → read-only / +Bash / +Edit-Write.
