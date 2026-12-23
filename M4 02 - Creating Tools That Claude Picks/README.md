<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-4) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 1: Continuous Evals in CI](../M4%2001%20-%20Continuous%20Evals%20in%20CI/README.md) |  | [Module Review](../M4%2003%20-%20Module%20Review/README.md) |

</div>

---

# Lesson 2 — Creating Tools That Claude Picks

> **Module 4** | Evaluation Engineering & Quality Assurance · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/evaluation-engineering-and-quality-assurance/489384) · [▶️ YouTube](https://www.youtube.com/watch?v=GqHhQGou3sE)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Look at the definition first](#topic-1)
> 2. [The four parts of a tool definition](#topic-2)
> 3. [Write a detailed description](#topic-3)
> 4. [Combine overlapping tools](#topic-4)
> 5. [Measure with an eval; fix only the part at fault](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Look at the definition first](#key-topics)

> Symptoms: Claude calls the **wrong tool**, makes **three calls for one fact**, passes `0142` where you need `MEG-2026-0142`.

- **Claude never sees the function**, only **the definition you send and the results you return**. So when Claude misuses a tool, **fix the definition first**.
- **Meridian** (fictional consultancy) rewrote its definitions: **14 → 26 of 30** test questions, **same model**.

---

<a id="topic-2"></a>

## 2. [The four parts of a tool definition](#key-topics)

```json
{
  "name": "lookup_project_status",
  "description": "Returns current facts about a single Meridian project ...",
  "input_schema": {
    "type": "object",
    "properties": {
      "project_id": { "type": "string",
        "description": "Full Meridian job number in the format MEG-YYYY-NNNN, e.g. MEG-2026-0142." },
      "fields": { "type": "array",
        "items": { "type": "string", "enum": ["phase","status","lead","hours","deadline","site","client"] },
        "description": "Which fields to return. Omit to return everything." }
    },
    "required": ["project_id"]
  },
  "input_examples": [
    { "project_id": "MEG-2026-0142", "fields": ["phase", "status"] },
    { "project_id": "MEG-2025-0417", "fields": ["lead", "hours"] },
    { "project_id": "MEG-2024-0233" }
  ]
}
```

| Part | Role |
| ---- | ---- |
| `name` | What Claude calls it by |
| `description` | Plain text Claude reads to decide **whether** to call it |
| `input_schema` | Parameters in JSON Schema, **each with its own description**; `required` list |
| `input_examples` | **Optional** examples of good input. Each **must validate against `input_schema`**, or the API returns **400** |

---

<a id="topic-3"></a>

## 3. [Write a detailed description](#key-topics)

> ⭐ **The description does the most.** At least **3–4 sentences** (more for complex tools), covering:
> **what it does · when to use it (and when not) · what each parameter means · what it doesn't return**

```text
Returns current facts about a single Meridian project: phase, schedule status, project lead,
hours budgeted and consumed, deadline, site city, and client. Use this only when the user asks
about a specific project by name or job number; if only a partial number is given (e.g. 'the
0142 job'), normalize it to the full MEG-YYYY-NNNN format before calling. Pass the fields
parameter to fetch just the fields the question needs instead of the whole record. This tool
does not return permit or invoicing information. Use get_permit_status or get_billing_summary for those.
```

- Saying **when not to use it** and **naming the right alternative tools** prevents wrong picks.

---

<a id="topic-4"></a>

## 4. [Combine overlapping tools](#key-topics)

> A good description can't fix **several tools doing nearly the same job**.

```text
 BEFORE: 6 thin tools, one-line descriptions          AFTER: 3 tools
   get_project_phase ┐                                  lookup_project_status(project_id, fields[])
   get_project_lead  ├─ 4 overlapping fact tools ──►    get_permit_status        (different job, kept)
   get_project_hours │   (Claude guesses which)         get_billing_summary      (different job, kept)
   get_project_site  ┘
   get_permit_status, get_billing_summary
```

---

<a id="topic-5"></a>

## 5. [Measure with an eval; fix only the part at fault](#key-topics)

> **Eval = fixed test questions with known right answers, run and scored.** Meridian: 30 employee questions labelled with the right tool calls, run on `claude-sonnet-5` with each tool set.

| Tool set | Tools | Score |
| -------- | ----- | ----- |
| Thin | 6 | 14/30 (47%) |
| Consolidated | 3 | **26/30 (87%)** |

**Fix one failure:** find the part at fault → change **only that part** → rerun the eval.

| Symptom | Part to change | Fix |
| ------- | -------------- | --- |
| Wrong tool, or more tools than needed | **Description** | Say what it does and when to use it; **merge overlapping tools** |
| Wrong value type or format | **Schema + examples** | Put the format in the **parameter's description**; add **`input_examples`** |

More symptoms: [Troubleshooting tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use#claude-calls-the-wrong-tool).

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Claude sees only the **definition and results**, never your code | Fix the definition first |
| Description: **3–4+ sentences**: what, when/when not, params, what it doesn't return | Biggest lever |
| Name alternative tools in the description | Prevents wrong picks |
| **Merge overlapping tools** into one with a parameter (e.g. `fields`) | 6 → 3 tools, 47% → 87% |
| Format issues → parameter description + `input_examples` | Must validate, else **400** |
| Measure with an eval; change one part at a time | Attribution |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Claude passes <code>0142</code> instead of <code>MEG-2026-0142</code>. Which part do you change?
<details><summary>Answer</summary>The schema and examples: state the format in the parameter's own description and add <code>input_examples</code> with full job numbers (and/or tell it to normalize partial numbers in the description).</details>

<br>

2. You have four tools that each return one project fact, and Claude keeps calling the wrong ones. Fix?
<details><summary>Answer</summary>Combine them into one tool with a parameter (e.g. <code>fields</code>) choosing which facts to return.</details>

<br>

3. What happens if an <code>input_examples</code> entry doesn't match <code>input_schema</code>?
<details><summary>Answer</summary>The API returns a 400 error. Every example must validate against the schema.</details>

<br>

4. How do you know a rewrite actually helped?
<details><summary>Answer</summary>Run the same eval (fixed questions labelled with the right tool calls) before and after, on the same model, and compare scores.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Misuse → **fix the definition** (Claude never sees your code).
- Description 3–4+ sentences: **what · when/when not · params · what it doesn't return**.
- **Merge overlaps**; formats go in param descriptions + `input_examples` (must validate).
- Measure with an eval; change only the faulty part.
