<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-8) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 1: Choosing the Right Model](../M8%2001%20-%20Choosing%20the%20Right%20Model/README.md) |  | [Lesson 3: What Is Thinking?](../M8%2003%20-%20What%20Is%20Thinking/README.md) |

</div>

---

# Lesson 2 — Choosing the Right Effort Level in Claude Code

> **Module 8** | Cost & Latency Optimization at Scale · 📄 Article (interactive)
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/cost-and-latency-optimization-at-scale/489407)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Effort ≠ knowledge](#topic-1)
> 2. [When to change effort](#topic-2)
> 3. [Effort or model?](#topic-3)
> 4. [Setting the effort level](#topic-4)
> 5. [Try it yourself](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Effort ≠ knowledge](#key-topics)

> **Effort sets how hard the model works, not how much it knows.** The **model** determines capability.

- **Lowest effort:** achieve the goal with as few resources as possible: fewer tool calls, fewer tokens, less work.
- **Max effort:** use as many resources as needed.
- Match effort to task complexity; **cost is what happens when you don't, in either direction**.

---

<a id="topic-2"></a>

## 2. [When to change effort](#key-topics)

| Effort too low | Effort too high |
| -------------- | --------------- |
| Stops early, returns **unfinished work**; you re-prompt to continue; can cost **more** overall | More tokens, longer responses, **overthinking**, inventing extra tasks: you signalled "this is really complex" |

- **The default sits in the middle**, tuned per model so most tasks finish without overspending. **Start there.**
- **Go down** for tasks you know are simple: run one level lower; no quality drop? Keep going down one level at a time.
- **Go up** for long, multi-turn, double-check-heavy work, or work **you can't quickly check yourself** (more self-checking). One level at a time; stop when it finishes what it should.

---

<a id="topic-3"></a>

## 3. [Effort or model?](#key-topics)

> **Change the model only if more effort didn't fix it.**

```text
 Did it KNOW enough but not try hard enough? ─► raise EFFORT
 Did it know enough but work TOO hard? ──────► lower EFFORT
 More effort doesn't fix it (and not on the top model)? ─► the model lacks capability → change MODEL
```

- **Changing models? Start again at the default**: the same level name means **different work** on different models. A more capable model may finish **at lower effort**; don't leave it on max.
- **New model (even a newer version)?** Revisit your tasks: same results at lower effort = cheaper.

---

<a id="topic-4"></a>

## 4. [Setting the effort level](#key-topics)

| Scope | Method |
| ----- | ------ |
| **This session only** | `--effort <level>` flag at launch |
| **This and future sessions** | `/effort` (slider), `/effort <level>`, `/effort auto` (reset to model default) · in `/model`, left/right arrows · settings `effortLevel`: `low`/`medium`/`high`/`xhigh` · env `CLAUDE_CODE_EFFORT_LEVEL` (level or `auto`) |
| **One skill or subagent** | `effort` in its markdown frontmatter |

- A level set with `/effort` **persists** into the next session; use `--effort` for one run.
- **`max` is session-only** (unless set via the env var), so it can't be left on by accident.
- **Ultracode** is **not an effort level**: a session-only setting that runs at `xhigh` and, for substantive tasks, orchestrates **dynamic workflows** across multiple agents.
- When several methods set effort, a **precedence order** decides (see Model configuration docs). **Enterprise admins can cap the maximum effort per model**: higher levels disappear from the picker, and requests above it run at the cap with a notice.

---

<a id="topic-5"></a>

## 5. [Try it yourself](#key-topics)

```bash
mkdir effort-low && cd effort-low && claude --effort low          # run 1
cd .. && mkdir effort-default && cd effort-default && claude      # run 2, then /effort auto
cd .. && mkdir effort-max && cd effort-max && claude --effort max # run 3
```

Same prompt in each (CSV → JSON script tested on a sample), check **`/usage`** for the session's tokens, `/exit`. Tokens climb low → max; compare how much got built.

> 🔑 Habit: **start at the default, watch what comes back, adjust one level at a time.**

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Effort = how hard; model = how capable | Which dial to turn |
| Too low → unfinished work (can cost more); too high → overthinking | Both directions cost |
| Start at the **default**; move one level at a time | Tuned per model |
| Raise effort before switching model; **reset to default when switching** | Same level ≠ same work |
| `--effort` (one session) vs `/effort` (persists); `max` session-only | Persistence rules |
| Skill/subagent frontmatter `effort` | Per-task override |
| Ultracode ≠ effort level (xhigh + dynamic workflows) | Distractor |
| Enterprise per-model effort caps | Governance |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Claude keeps stopping with half-finished work on a big refactor. First change?
<details><summary>Answer</summary>Raise the effort one level. It likely knows enough but isn't spending enough resources. Change model only if more effort doesn't fix it.</details>

<br>

2. You maxed effort on Haiku, quality still falls short, and you switch to Opus. What effort level do you start at?
<details><summary>Answer</summary>The default. The same level name means different amounts of work on different models, and the more capable model may succeed with less.</details>

<br>

3. You want low effort for a single throwaway session without changing future sessions. How?
<details><summary>Answer</summary>Launch with <code>claude --effort low</code>. <code>/effort</code> persists into future sessions.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Effort = work, model = capability.** Start at the default; ±1 level at a time.
- Effort first, model second; reset to default after switching models.
- `--effort` (one run) · `/effort` (persists) · settings/env · frontmatter; `max` session-only; admin caps.
