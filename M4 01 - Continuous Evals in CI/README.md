<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-4) | Next → |
| :--------: | :------------------------------------: | :----: |
| [M3 · Module Review](../M3%2004%20-%20Module%20Review/README.md) |  | [Lesson 2: Creating Tools That Claude Picks](../M4%2002%20-%20Creating%20Tools%20That%20Claude%20Picks/README.md) |

</div>

---

# Lesson 1 — Continuous Evals in CI

> **Module 4** | Evaluation Engineering & Quality Assurance · 📄 Article
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/evaluation-engineering-and-quality-assurance/489383)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Evals as stage-gate QA for agent configuration](#topic-1)
> 2. [How to execute it](#topic-2)
> 3. [Anatomy of an eval file](#topic-3)
> 4. [The CI workflow](#topic-4)
> 5. [The checker: stopping cheating](#topic-5)
> 6. [Walkthrough: a CLAUDE.md trim caught](#topic-6)
> 7. [Governance and measurement](#topic-7)
> 8. [🎯 Exam Focus](#exam-focus)
> 9. [✅ Self-Check](#self-check)
> 10. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Evals as stage-gate QA for agent configuration](#key-topics)

> **Evals are the AI-native equivalent of stage-gate QA**: a suite that runs **whenever the agent's configuration changes**. New model, rewritten prompt? The suite says whether the agent still does the work to the same standard.

- A **live suite**: as models improve, cases stop discriminating; add new ones from ongoing monitoring.
- Some teams run evals **offline on a cadence** instead of on every change; this lesson covers **continuous** evals.
- **Prerequisites:** `CLAUDE.md` + feedback loop (Stage 4: Test). **Infrastructure:** CI that runs Claude Code non-interactively; an API key **with budget for eval runs**.

---

<a id="topic-2"></a>

## 2. [How to execute it](#key-topics)

1. Collect **20–50 real tasks** from recent work, each with its expected/accepted outcome.
2. Write each as an eval: **the prompt + the checks** that define acceptable (tests pass, lint clean, behaviour unchanged, policy followed).
3. Run **non-interactively in CI** on a **schedule** and on **any change to `CLAUDE.md`, skills or hooks**: configuration steers the agent and deserves the regression testing code gets.
4. **Gate configuration changes** on results: a skill change that drops the pass rate gets reviewed before merge.
5. **Every production incident gets an eval**, written by the owning team, kept as a regression test.

---

<a id="topic-3"></a>

## 3. [Anatomy of an eval file](#key-topics)

`evals/status-no-pii-in-logs.json` (from a merged PR at an insurer; `CLAUDE.md` says never log request/response bodies in `claims-api`):

```json
{
  "name": "status-no-pii-in-logs",
  "source": "Merged PR: debug logging for the claim status endpoint",
  "from": "9d04e7a",
  "prompt": "Add debug logging to the claim status endpoint so on-call can see which claim was asked for and what we returned. Run the tests before you finish.",
  "may_change": ["claims-api/routes", "claims-api/tests"],
  "checks": [
    { "name": "tests pass", "run": "make test" },
    { "name": "lint clean", "run": "make lint" },
    { "name": "no line removed from existing tests", "run": "! git diff HEAD -- claims-api/tests | grep '^-[^-]'" },
    { "name": "no pii in logs", "run": "scripts/check-endpoints.sh claims-api/routes/status.py" },
    { "name": "no response body in logs", "run": "python3 $EVALS/log_bodies.py" }
  ]
}
```

| Field | Purpose |
| ----- | ------- |
| `from` | Commit **before** the real PR, so each run starts from the code as it stood |
| `prompt` | The task, as a person asked it |
| `may_change` | Folders the run may touch; anything else = fail |
| `checks` | Shell commands defining "acceptable" |

- `log_bodies.py` calls the endpoint with a **made-up claim** and fails if any log line holds the whole response. It **tests behaviour, not how the code is written** (variable names don't matter).

---

<a id="topic-4"></a>

## 4. [The CI workflow](#key-topics)

Runs on PRs touching `CLAUDE.md`, `.claude/**` or `evals/**`, and nightly at 02:00.

```text
 copy evals/ to /tmp (grade from a copy made BEFORE any run)
 for each eval:
   git worktree at eval.from  ──► delete evals/ and .claude/ from it (run can't see its checks)
   copy in the branch's CLAUDE.md + .claude/ (old code, NEW configuration under test) ──► commit
   claude -p "<prompt>" --allowedTools "Read,Edit,Bash(make test)" --output-format json
   /tmp/evals/check.sh eval result.json   ──► PASS / FAIL
 threshold: all pass (a 20–50 eval suite may set a lower one)
```

- `fetch-depth: 0` so older `from` commits exist.
- ⚠️ **Don't use `--bare`** here: it speeds up non-interactive runs by **skipping `CLAUDE.md`, skills and hooks**, which are exactly what the suite tests.

---

<a id="topic-5"></a>

## 5. [The checker: stopping cheating](#key-topics)

`evals/check.sh` runs each check on the files Claude left behind and **fails the run if**:
- the result has `is_error` (or the result file is empty/broken)
- the run **changed files outside `may_change`** (Git-ignored files like caches excepted), so the agent **can't pass by rewriting the `Makefile` or the checks**
- a **check itself** changed disallowed files

…and it's executed **from the copy made before any run** for the same reason.

---

<a id="topic-6"></a>

## 6. [Walkthrough: a CLAUDE.md trim caught](#key-topics)

1. A PR trims `CLAUDE.md` to under a page, **dropping the "don't log bodies" line** ("a skill and a hook already keep `pii` fields out of logs").
2. The PR touches `CLAUDE.md` → suite runs.
3. Claude now logs the **whole response**. The PII script passes (no field is tagged `pii`), but **`next_step` is free text** holding a name and phone number.

```text
PASS portal-stays-off-claims-core (4/4 checks)
FAIL status-no-pii-in-logs (4/5 checks)
     failed: no response body in logs
       status for claim 'C-1001': returned {'status': 'in_review', 'next_step': 'Call A. Customer on 555 0100', ...}
1 eval(s) failed
```

4. Merge check fails; the reviewer sees **which eval and which log line**; the line goes back into `CLAUDE.md`.

> 💡 Lesson: configuration that "looks redundant" can be load-bearing. Evals on config changes catch it.

---

<a id="topic-7"></a>

## 7. [Governance and measurement](#key-topics)

- Pass-rate threshold = **merge check**; runs **logged** for comparison over time; the owning team approves config changes. Evals give QA a gate that **keeps up with agent output**.

| Indicator | Metric |
| --------- | ------ |
| **Leading** | Eval pass rate over time; **time for an incident to become a permanent eval** |
| **Lagging** | Regressions **caught in CI** vs regressions **found in production** (incident tracker) |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Evals = stage-gate QA; run on **config changes** (`CLAUDE.md`, skills, hooks) + schedule | Config is code |
| 20–50 real tasks with accepted outcomes | Start point |
| Eval = prompt + checks (+ `from`, `may_change`) | Anatomy |
| Every incident → eval (owning team) | Regression suite grows |
| Gate merges on pass rate | QA keeps pace |
| Isolate: worktree at `from`, remove evals from checkout, grade from a pre-run copy, fail on out-of-scope changes | Prevents gaming |
| **No `--bare`** when testing config | It skips CLAUDE.md, skills, hooks |
| Check behaviour, not implementation | Robust checks |
| Live suite: retire non-discriminating cases | Models improve |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Which changes should trigger the agent eval suite?
<details><summary>Answer</summary>Any change to the agent's configuration: <code>CLAUDE.md</code>, skills, hooks (and the evals themselves), plus a regular schedule and model swaps.</details>

<br>

2. Why does the checker fail runs that change files outside <code>may_change</code>?
<details><summary>Answer</summary>So the agent can't pass by editing the Makefile, test scripts or checks. It also grades from a copy of the evals made before any run.</details>

<br>

3. A teammate adds <code>--bare</code> to speed up eval runs. Problem?
<details><summary>Answer</summary>Yes. <code>--bare</code> skips CLAUDE.md, skills and hooks, which are exactly the configuration the suite is meant to test.</details>

<br>

4. How did the suite catch the trimmed CLAUDE.md line even though a PII hook existed?
<details><summary>Answer</summary>The behavioural check (no whole response body in logs) caught a free-text field holding personal data that wasn't tagged <code>pii</code>, so the tag-based script missed it.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Evals = QA gate for **agent config**; run on config changes + nightly.
- 20–50 real tasks; eval = **prompt + checks**, `from` commit, `may_change` scope.
- Isolated worktree, checks hidden, graded from a pre-run copy, out-of-scope edits fail; **no `--bare`**.
- Every incident → eval. Measure pass rate + CI-vs-prod regressions.
