<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-7) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 1: Parallel Sessions and Subagents](../M7%2001%20-%20Parallel%20Sessions%20and%20Subagents/README.md) |  | [Lesson 3: AI in the PR Review Loop](../M7%2003%20-%20AI%20in%20the%20PR%20Review%20Loop/README.md) |

</div>

---

# Lesson 2 — Give Claude a Feedback Loop

> **Module 7** | Agent Fleet Operations for Software Delivery · 📄 Article (Stage 4: Test)
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/agent-fleet-operations-for-software-delivery/489399)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Feedback loop vs verifier subagent](#topic-1)
> 2. [How to execute it](#topic-2)
> 3. [Protect the loop](#topic-3)
> 4. [Governance and measurement](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

> **Always give Claude a way to verify its own work** (tests, a build, a screenshot diff), so it checks and fixes its mistakes **before an engineer sees them**.

<a id="topic-1"></a>

## 1. [Feedback loop vs verifier subagent](#key-topics)

| | **Feedback loop** | **Verifier subagent** ([M7 01](../M7%2001%20-%20Parallel%20Sessions%20and%20Subagents/README.md)) |
| - | ----------------- | ------------------------------------------------- |
| When | **Throughout** the task, as many times as needed | **Once**, when the session believes it's done |
| Context | Same session | **Fresh context**, so the verdict isn't coloured by the assumptions that produced the code |

| Traditional | AI-native |
| ----------- | --------- |
| The "it works" signal arrives late (CI minutes, tester days, prod weeks). With agent-written code, a person checking everything becomes the **bottleneck** | The session checks itself (tests, build, screenshot) and iterates until it passes; **what reaches the engineer already passed** |

---

<a id="topic-2"></a>

## 2. [How to execute it](#key-topics)

- **Infrastructure:** a test suite and build that run locally **with one command each**; for UI, a **browser or screenshot tool** (e.g. via MCP).

1. **Wrap checking in one target** (`make test`, `npm test`) that **exits non-zero on failure**.
2. In `CLAUDE.md`'s Commands section, list each command **with an example of healthy output**.
3. **State a quantifiable target**: *"All tests in `test_status.py` pass"*, *"the screenshot matches the attached mock"*, *"the endpoint returns 200 with the new field"*.
4. **Bug fixes: failing test first.** Claude reproduces the bug as a test, runs it, confirms it **fails for the expected reason**, commits it; only then makes it pass **without editing the test**. A pre-existing test the agent couldn't rewrite **proves the bug is gone**.
5. **UI work:** implement → screenshot → compare with the mock → adjust; **2–3 rounds** is normal.
6. **Make verification part of "done"** in `CLAUDE.md`.

```markdown
## Verifying your work
- Build: make build (must finish with "Build succeeded")
- Test: make test (all green; never skip or delete a failing test)
- Lint: make lint (zero warnings)

Run all three before reporting any task complete, and paste the output.
If a test fails, fix the code, not the test.
```

---

<a id="topic-3"></a>

## 3. [Protect the loop](#key-topics)

> ⚠️ **An agent fixing code must not be able to weaken the check on that code.**

- A **hook that blocks edits to test files during a fix task** (or reject diffs touching tests in review).

```bash
#!/bin/bash
# PreToolUse on Edit|Write during fix tasks
f=$(jq -r '.tool_input.file_path // empty')
[[ "$f" == *"/tests/"* || "$f" == *"test_"* ]] && { echo "Fix the code, not the test." >&2; exit 2; }
exit 0
```

---

<a id="topic-4"></a>

## 4. [Governance and measurement](#key-topics)

| Aspect | Detail |
| ------ | ------ |
| **Enforced** | Verification before "done" + the test-file block, **as hooks** where it must be guaranteed |
| **Evidence** | The **literal output** of `make test`, the build log, the screenshot diff, from the toolchain |
| **Logged** | Session transcript (→ OTel export) and the **PR's check run** |
| **Approves** | The code owner, who can focus on **intent and risk** because mechanical evidence is attached |

| Indicator | Metric |
| --------- | ------ |
| **Leading** | **First-pass CI success rate** for agent-written changes |
| **Lagging** | **Review time per PR** (should fall) and **change failure rate** |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Self-verification throughout the task | Removes the human bottleneck |
| One-command checks that exit non-zero; healthy output in CLAUDE.md | Machine-checkable |
| **Quantifiable targets** | Claude verifies without asking |
| **Failing test first**, committed, then fix without editing it | Proof the bug is gone |
| **Block test edits during fixes** (hook) | Agent can't weaken its own check |
| Evidence = literal tool output | Trustworthy |
| Leading: first-pass CI success · Lagging: review time, change failure rate | Measurement |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Why write and commit the failing test before asking for the fix?
<details><summary>Answer</summary>A test that existed before the fix (and that the agent couldn't rewrite) proves the bug is actually gone, instead of the agent writing a test that fits its own fix.</details>

<br>

2. How do you stop Claude from "fixing" a bug by changing the test?
<details><summary>Answer</summary>A hook that blocks edits to test files during fix tasks (exit 2 with a message), or rejecting diffs that touch tests in review, plus a CLAUDE.md rule "fix the code, not the test".</details>

<br>

3. Feedback loop or verifier subagent: which gives an unbiased final verdict?
<details><summary>Answer</summary>The verifier subagent: it runs once at the end in a fresh context, uncoloured by the assumptions that produced the code. The feedback loop iterates throughout the task.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Always give Claude a **way to verify**: one-command test/build/screenshot.
- Quantifiable targets; **failing test first**; UI → screenshot loop.
- **Protect the loop**: block test edits during fixes.
- Measure first-pass CI success, review time, change failure rate.
