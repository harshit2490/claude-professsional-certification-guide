<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 9: Sharing Skills](../M2%2009%20-%20Sharing%20Skills/README.md) |  | [Lesson 11: Skills as Institutional Knowledge](../M2%2011%20-%20Skills%20as%20Institutional%20Knowledge/README.md) |

</div>

---

# Lesson 10 — Validating Skills for Plugins

> **Module 2** | Advanced Agent Architecture & Orchestration · 📄 Article (interactive) · ⏱ ~8 min
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489377)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Why test a skill before sharing](#topic-1)
> 2. [How skill-creator's evals work](#topic-2)
> 3. [Iterate on the skill](#topic-3)
> 4. [🎯 Exam Focus](#exam-focus)
> 5. [✅ Self-Check](#self-check)
> 6. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Why test a skill before sharing](#key-topics)

- A shared skill is **a small product others will use**. You know how to work around its quirks; a teammate phrases things differently, gives different inputs, hits **edge cases** (requests just outside what it was designed for). That's where skills stumble, and the user won't know why.
- An **eval** here is just a **try-out**: a realistic request goes in, you judge what comes out, and you tell Claude what to fix. No code, no test scripts.

---

<a id="topic-2"></a>

## 2. [How skill-creator's evals work](#key-topics)

> **skill-creator** (Claude's built-in helper for building skills) walks you through evals.

```text
 skill-creator writes 2+ realistic prompts
     └─ for each prompt: output WITH your skill   vs   output WITHOUT your skill (baseline)
            └─ you review the pairs side by side, give plain-English feedback
                   └─ Claude revises the skill ──► re-run the same prompts
```

- The **without-skill baseline** shows what difference the skill actually makes: not "is this OK?" but **"is this better than Claude alone?"**
- For each pair ask: **Is the skill version the one I'd use?** (if yes, note why) · **If not, what's missing?** Be specific: *"it skipped the executive summary"* is actionable; *"not quite right"* isn't.

---

<a id="topic-3"></a>

## 3. [Iterate on the skill](#key-topics)

- **Your feedback is the fix.** Claude rewrites instructions, adjusts examples, tightens requirements; re-run to check the change stuck.
- **Change one thing at a time** so you know what moved the needle.
- It's a **loop, not a one-time gate**; most skills are ready after **one or two rounds**. Great on the first pass? You're done.
- **Shipping bar:** not perfect evals. **The cases you care about pass meaningfully better than the baseline, and you've named the cases you don't handle yet.**

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Evaluate a skill before sharing; teammates hit edge cases you don't | Skills are products |
| skill-creator: realistic prompts, **with vs without skill** pairs | Baseline comparison |
| Specific feedback → Claude revises | Vague feedback can't be acted on |
| One change per iteration | Attribution |
| Ship when key cases beat baseline + unhandled cases are named | Not perfection |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Why does skill-creator produce an output without the skill for every prompt?
<details><summary>Answer</summary>It's the baseline, showing whether the skill actually improves on what Claude would do on its own.</details>

<br>

2. Round one shows the skill is too wordy and misses a section. What do you fix?
<details><summary>Answer</summary>The one that matters more first, then re-run and review again. One change at a time shows what made the difference.</details>

<br>

3. What's the bar for sharing a skill?
<details><summary>Answer</summary>The cases you care about pass meaningfully better than the baseline, and you've named the cases it doesn't handle yet.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Eval = realistic try-out. **With-skill vs without-skill**.
- Specific feedback → revise → re-run; **one change at a time**.
- Ship when it beats baseline on key cases and gaps are named.
