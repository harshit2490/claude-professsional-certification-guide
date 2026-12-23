<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-6) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 2: Triage Escalations](../M6%2002%20-%20Triage%20Escalations%20and%20Alert%20Only%20for%20P1/README.md) |  | [Lesson 4: Support Incident Postmortem](../M6%2004%20-%20Support%20Incident%20Postmortem/README.md) |

</div>

---

# Lesson 3 — Draft the Incident Postmortem

> **Module 6** | Advanced Debugging & Incident Response · 📄 Article (Claude Cowork use case)
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-debugging-and-incident-response/489396)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Set up](#topic-1)
> 2. [The prompt and why it works](#topic-2)
> 3. [Make it a skill, schedule it, share it](#topic-3)
> 4. [🎯 Exam Focus](#exam-focus)
> 5. [✅ Self-Check](#self-check)
> 6. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Set up](#key-topics)

| Step | Detail |
| ---- | ------ |
| **Try a plugin** | The **Engineering plugin** ships `/incident-response` (and other ops skills), structured to walk an incident channel and rebuild a timeline. Optional |
| **Connect tools** | Cowork › **Customize → Connectors** (Slack, PagerDuty, etc.); you control permissions |
| **Working folder** | Put your **postmortem template, runbook, log exports, graph screenshots** in one folder; Cowork reads the template and writes the draft, timeline and action-item tracker back. Make it a **Cowork project** so template, severity definitions and blameless-language guide stay attached |

---

<a id="topic-2"></a>

## 2. [The prompt and why it works](#key-topics)

```text
From #inc-2026-04-22-checkout-5xx, reconstruct the sequence of events with timestamps, write the
customer impact summary, identify the root cause and contributing factors, and draft the postmortem
in our template with owners on every action item. Be blameless: describe what the system did, not
who made a mistake.
```

| Technique | Why |
| --------- | --- |
| **Reconstruct, don't summarize** | A **timestamped sequence** builds the timeline from **evidence**, not memory |
| **Root cause vs contributing factors** | Forces a **real causal chain** instead of one scapegoat line |
| **State the tone (blameless)** | Language stays on **system behaviour**; the doc survives review |
| **Template as context** | Output drops into your sections, severity scale, action-item format |
| + **an example to match** | Matches your structure and voice |
| + **"flag anything you're not confident about"** | Tells reviewers where to look first |

---

<a id="topic-3"></a>

## 3. [Make it a skill, schedule it, share it](#key-topics)

```text
 run once ─► "Make this into a skill / edit /incident-response with my feedback"
          ─► /schedule: "Every weekday at 6pm, check PagerDuty for incidents resolved in the last 24 hours,
                         run /incident-response on each one, and write the draft to Incidents/<id>/incident-response-draft.md"
          ─► Share (… menu → Share) or Publish to org (if admin allows)
```

- Goal: the draft **exists before the review meeting is scheduled**; the meeting starts at *"is this right?"* not *"who's writing this?"*.
- A shared skill carries your **template, severity definitions and blameless rules**, so every on-call writes it the same way.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Timeline **reconstructed with timestamps** from source evidence | Not a memory-based summary |
| **Root cause + contributing factors**, separately | Real causal chain |
| **Blameless**: system behaviour, not people | Postmortem culture |
| Owners on **every action item** | Follow-through |
| Template/example as context; flag uncertainty | Quality and reviewability |
| Turn it into a **skill**, **schedule** it on resolution, **share** it | Repeatable, consistent |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Why ask Claude to "reconstruct the sequence of events with timestamps" instead of "summarize the incident"?
<details><summary>Answer</summary>It forces a timeline built from evidence in the channel and tools, not a vague recollection, which makes the causal analysis checkable.</details>

<br>

2. How do you make sure every postmortem uses the same template and blameless language?
<details><summary>Answer</summary>Save the customized workflow as a skill (with the template and tone rules), schedule it to run on resolved incidents, and share or publish it to the team/org.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Connectors + working folder (template, runbook, logs).
- Prompt: **timestamped timeline · impact · root cause vs contributing · template · owners · blameless**.
- Skill → `/schedule` on resolved incidents → share.
