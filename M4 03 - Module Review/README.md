<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-4) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 2: Creating Tools That Claude Picks](../M4%2002%20-%20Creating%20Tools%20That%20Claude%20Picks/README.md) |  | [Module 5 · Lesson 1: Hooks (Claude Code 101)](../M5%2001%20-%20Hooks%20-%20Claude%20Code%20101/README.md) |

</div>

---

# Module 4 Review — Evaluation Engineering & Quality Assurance

> 📝 Exam-prep review (my summary, not a course lesson). The exam domain also covers **calibrating LLM-as-judge evaluators**, which the course teaches through the linked articles; the summaries below point you to them. Foundations M4 ([Evals & Judges](../../claude-foundation/M4%2002%20-%20Evals%20%26%20Judges/README.md)) covers graders and calibration in depth.

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Domain study questions, answered](#questions)
> 2. [Evaluating non-deterministic agents](#agents)
> 3. [One-page cheat sheet](#cheat-sheet)
> 4. [Further reading](#reading)

---

<a id="questions"></a>

## [Domain study questions, answered](#key-topics)

| Question | Answer |
| -------- | ------ |
| How do you catch **drift** in production? | Run evals **on a schedule** (not only on change), sample **production traffic** into offline/batch evals, and watch metrics with **control bands** ([M3 02](../M3%2002%20-%20Closing%20the%20Loop%20on%20Metrics/README.md)). Retire cases that stop discriminating; add cases from monitoring and incidents. (📄 Academy: *Evals in production: CI, batch, and drift*) |
| How do you run **evals in CI**? | Real tasks as prompt + checks; non-interactive `claude -p` per eval in an isolated worktree; trigger on config changes + nightly; gate merges on pass rate ([M4 01](../M4%2001%20-%20Continuous%20Evals%20in%20CI/README.md)) |
| How do you evaluate an agent whose **results vary between runs**? | See below |
| How do you evaluate an agent's **tools**? | A fixed question set labelled with the **correct tool calls**; compare definitions on the same model; fix description vs schema ([M4 02](../M4%2002%20-%20Creating%20Tools%20That%20Claude%20Picks/README.md)); the tool-evaluation cookbook automates this |

---

<a id="agents"></a>

## [Evaluating non-deterministic agents](#key-topics)

> 📰 Source: [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) · [Infrastructure noise in agentic coding evals](https://www.anthropic.com/engineering/infrastructure-noise)

- **Run each task several times** and report a **pass rate** (and pass@k / all-k consistency), not a single pass/fail.
- **Grade the outcome** (final state: tests, files, DB) over the exact path; agents can reach the right result many ways.
- **Mix graders:** deterministic code checks first; **LLM-as-judge** for open-ended quality, with a clear rubric, reasoning before the score, and **calibration against human labels** before you trust it.
- **Separate model noise from infrastructure noise**: flaky environments, timeouts and resource limits can move scores, so control the harness before comparing models or prompts.
- **Read transcripts**, not just scores, to see *why* runs fail.

```text
 task set ─► N runs per task ─► graders (code checks → calibrated LLM judge) ─► pass rate ± noise ─► compare / gate
                                  └─ read failing transcripts ─► fix prompt/tool/config ─► rerun
```

---

<a id="cheat-sheet"></a>

## [One-page cheat sheet](#key-topics)

```text
 CI EVALS ────► evals = stage-gate QA for agent CONFIG │ trigger: CLAUDE.md / skills / hooks changes + schedule
                20–50 real tasks │ eval = prompt + checks + from commit + may_change scope
                worktree at `from` │ hide evals from run │ grade from pre-run copy │ out-of-scope edits = FAIL
                NO --bare (skips CLAUDE.md, skills, hooks) │ every incident → eval │ gate merge on pass rate
                leading: pass rate, incident→eval time │ lagging: CI-caught vs prod-found regressions
 TOOL EVALS ──► Claude sees definition + results only │ description 3–4+ sentences (what/when/not/params/doesn't)
                merge overlapping tools (6→3: 47%→87%) │ formats → param description + input_examples (400 if invalid)
                fix only the faulty part, rerun
 AGENT EVALS ─► repeat runs → pass rate │ grade outcomes │ code checks + calibrated judge │ control infra noise
 DRIFT ───────► scheduled + production-sampled evals │ control bands │ retire stale cases, add new ones
```

---

<a id="reading"></a>

## [Further reading](#key-topics)

| Resource | Type |
| -------- | ---- |
| [Evals in production: CI, batch, and drift](https://academy.claude.com/courses/introduction-to-evals/evals-in-production) | 📄 Academy lesson |
| [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | 📰 Article |
| [Infrastructure noise in agentic coding evals](https://www.anthropic.com/engineering/infrastructure-noise) | 📰 Article |
| [Tool evaluation](https://platform.claude.com/cookbook/tool-evaluation-tool-evaluation) | 📄 Cookbook |
| [Writing effective tools for AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | 📰 Article |
