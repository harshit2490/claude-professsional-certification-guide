<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 4: Permission Modes](../M5%2004%20-%20Permission%20Modes/README.md) |  | [Lesson 6: MCP](../M5%2006%20-%20MCP/README.md) |

</div>

---

# Lesson 5 — Trust It: Verifying Unsupervised Runs

> **Module 5** | Runtime Guardrails & Production Security · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security/489389) · [▶️ YouTube](https://www.youtube.com/watch?v=sXonYL7kAoc)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Verify in proportion to how little you watched](#topic-1)
> 2. [Four checks](#topic-2)
> 3. [🎯 Exam Focus](#exam-focus)
> 4. [✅ Self-Check](#self-check)
> 5. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Verify in proportion to how little you watched](#key-topics)

> **The less you watched, the more you verify.**

```text
 watched every step (short session) ──────────────► quick glance
 left it running unattended ──────────────────────► real check
 fired in CI with nobody in the loop ─────────────► reconstruct after the fact (JSON result + exit code)
```

- Keep unattended work runs in **auto mode**, **not bypass**: the classifier still flags dangerous actions. But it **never judges correctness**, so your verification bar doesn't drop.

---

<a id="topic-2"></a>

## 2. [Four checks](#key-topics)

| # | Check | How | Why |
| - | ----- | --- | --- |
| 1 | **Start with the diff, not the summary** | `/code-review` to walk the changes, then your own eyes on `git diff`: planned files first, then **anything outside the plan** | A tidy summary can hide a change to a file you didn't expect. **A clean write-up isn't proof of clean code** |
| 2 | **Tests as a gate, not a promise** | **Stop hook** runs tests and refuses to end on failure; **PostToolUse hook** lints/type-checks after every edit; both **exit 2** | Claude can't skip or merely *claim* it ran them; failures go back to Claude, which fixes them unprompted |
| 3 | **Headless runs by their result** | Check the **JSON result and exit code** of `claude -p … --output-format json` | No one saw the run |
| 4 | **Cold second opinion** | A **fresh session or subagent** reviews the changed code with **no memory of how it was built** | Catches what the author **rationalized away** |

```json
{ "hooks": {
    "Stop":        [ { "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/run-tests.sh" } ] } ],
    "PostToolUse": [ { "matcher": "Edit|Write",
                       "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/lint-typecheck.sh" } ] } ] } }
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Verification ∝ how unsupervised the run was | Proportional rigor |
| Unattended → **auto**, not bypass; classifier ≠ correctness | Keep the safety net |
| **Diff over summary** (`/code-review` + `git diff`) | Summaries can mislead |
| Tests via **Stop hook (exit 2)**; lint via PostToolUse | Can't be skipped or faked |
| Headless: check JSON result + exit code | CI verification |
| Fresh-context reviewer | Author bias |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Claude's summary of an overnight run looks perfect. What do you check first?
<details><summary>Answer</summary>The diff: run <code>/code-review</code> and read <code>git diff</code>, especially any files outside the plan. A clean summary isn't proof.</details>

<br>

2. How do you guarantee tests actually ran and passed before Claude says it's done?
<details><summary>Answer</summary>A Stop hook that runs the tests and exits 2 on failure, so Claude can't end the turn and gets the failure as feedback.</details>

<br>

3. Why use a fresh session for the second review?
<details><summary>Answer</summary>It has no memory or stake in how the code was built, so it catches issues the original run talked itself past.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Less watched → more verified. Unattended = **auto**, not bypass.
- **Diff, not summary** · **tests as a Stop-hook gate** · **JSON result + exit code** · **cold second opinion**.
