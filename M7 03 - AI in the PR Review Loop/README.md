<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-7) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 2: Give Claude a Feedback Loop](../M7%2002%20-%20Give%20Claude%20a%20Feedback%20Loop/README.md) |  | [Lesson 4: GitHub Actions and Code Review](../M7%2004%20-%20GitHub%20Actions%20and%20Code%20Review/README.md) |

</div>

---

# Lesson 3 — AI in the PR Review Loop

> **Module 7** | Agent Fleet Operations for Software Delivery · 📄 Article
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/agent-fleet-operations-for-software-delivery/489400)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What changes](#topic-1)
> 2. [How to execute it](#topic-2)
> 3. [REVIEW.md and an example check run](#topic-3)
> 4. [Governance and measurement](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [What changes](#key-topics)

> Claude **gives** reviews (against org policies) and **receives** them (addresses comments on its own PRs). Humans focus on **intent and risk**.

| Traditional | AI-native |
| ----------- | --------- |
| Review capacity planned around human output; PRs wait; quality varies with reviewer load | **Every PR gets the same review passes**, findings **ranked by severity**; human attention moves up to *"does it do what the plan intended, and is the risk acceptable?"* |

- **Prerequisites:** updated `CLAUDE.md`, skills (if passes enforce written policies), defined subagents.
- **Infrastructure:** the managed **Code Review** service (enabled by a Claude org **Owner**) **or** `claude-code-action` in your own CI (Bedrock/Vertex/Foundry if needed); branch protection requiring **code-owner approval**.

---

<a id="topic-2"></a>

## 2. [How to execute it](#key-topics)

1. **Fastest start:** managed **Code Review**. Use **claude-code-action** when you need **pipeline control** or calls routed through **your cloud agreement**.
2. Tech lead writes **`REVIEW.md`** at the repo root: passes for **bugs**, **security**, **compliance** (against `spec.md`, `plan.md`, design principles); defines **Important vs Nit** and **what to skip**.
3. **Human threshold:** findings **don't approve or block** on their own; branch protection still requires a code owner. To gate on findings, read the **machine-readable severity tally** the check run publishes.
4. **Fix loop:** tag **`@claude`** on a review comment → Claude addresses it and **pushes the fix** (via claude-code-action). In the managed service, `@claude review` requests a **fresh review** instead. For Claude's own PRs, a custom slash command can **babysit to merge**: sweep unresolved comments + failing checks, fix, push, until green and awaiting code-owner approval.
5. **Findings feed `CLAUDE.md`:** a mistake flagged **a second time** → correction added to `CLAUDE.md`; review reads it, so it's caught from the next PR. Review also flags when `CLAUDE.md` is outdated.
6. **Monthly tuning:** rate findings, **cap nit volume**, exclude generated paths and anything CI already enforces.

---

<a id="topic-3"></a>

## 3. [REVIEW.md and an example check run](#key-topics)

```markdown
# Review instructions
## Passes
Run three passes and tag each finding with its pass:
- Bugs: logic errors, broken edge cases, subtle regressions
- Security: injection risks, authentication gaps, PII in logs
- Compliance: the change matches spec.md, plan.md and our design principles
## What Important means here
Reserve Important for findings that would break behavior, leak data or breach a policy. Style and naming are nits.
## Cap the nits
Report at most five nits per review; summarize the rest as a count.
## Do not report
Generated files under src/gen/ and anything CI already enforces.
```

| Severity | File:Line | Issue |
| -------- | --------- | ----- |
| Important | `portal/src/claims/StatusPanel.tsx:22` | **Compliance:** fetches on every render; `plan.md` says it must cache (claims-core allows 50 req/s) |
| Important | `claims-api/routes/status.py:31` | **Security:** error path logs the whole claims-core response incl. `policy_holder_name` |
| Nit | `claims-api/tests/test_status.py:8` | **Bugs:** no test for a `paid` claim with no expected date |

> 💡 The first finding exists **only because the compliance pass reads the committed `plan.md`**, which a diff-only reviewer wouldn't have open.

---

<a id="topic-4"></a>

## 4. [Governance and measurement](#key-topics)

- **Separation of duties:** the agent that wrote the code **can't approve it**; approval is a **human via branch protection**, informed by findings. `REVIEW.md` applies to all PRs; findings, fixes, ratings and approvals live in **PR history = the audit record**.

| Indicator | Metric |
| --------- | ------ |
| **Leading** | **Time to first review** (→ minutes); share of review comments **resolved without a human touching the branch** |
| **Lagging** | Defects/vulnerabilities **caught before merge vs escaping to production** |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Managed Code Review (fast) vs claude-code-action (control, own cloud) | Choosing the path |
| `REVIEW.md`: passes, Important vs Nit, nit cap, do-not-report | Policy as config |
| Compliance pass reads `spec.md` / `plan.md` | Catches what diff-only review misses |
| Findings **don't approve or block**; code owner approves | Separation of duties |
| `@claude` on a comment → fix pushed (action); `@claude review` → fresh review (managed) | Trigger semantics |
| Repeated finding → **add to CLAUDE.md** | Learning loop |
| Leading: time to first review · Lagging: caught vs escaped defects | Measurement |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Can Claude's review findings block a merge by themselves?
<details><summary>Answer</summary>No. Findings inform; branch protection still requires a human code owner's approval. To gate on findings, a platform engineer reads the severity tally the check run publishes.</details>

<br>

2. The same review mistake shows up on a second PR. What do you do?
<details><summary>Answer</summary>Add the correction to CLAUDE.md as part of that review. Review reads CLAUDE.md, so it's caught from the next PR onwards.</details>

<br>

3. Reviewers complain about a flood of style comments. Fix?
<details><summary>Answer</summary>In REVIEW.md, reserve Important for behaviour/data/policy issues, cap nits (e.g. at most five per review, rest as a count), and exclude generated paths and what CI already enforces.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Same passes on every PR (**bugs · security · compliance**), ranked by severity.
- `REVIEW.md` defines passes, Important vs Nit, nit cap, exclusions.
- Findings inform; **humans approve**. `@claude` fix loop; repeated mistakes → CLAUDE.md.
