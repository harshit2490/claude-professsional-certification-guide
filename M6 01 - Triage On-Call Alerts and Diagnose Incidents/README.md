<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-6) | Next → |
| :--------: | :------------------------------------: | :----: |
| [M5 · Module Review](../M5%2010%20-%20Module%20Review/README.md) |  | [Lesson 2: Triage Escalations](../M6%2002%20-%20Triage%20Escalations%20and%20Alert%20Only%20for%20P1/README.md) |

</div>

---

# Lesson 1 — Triage On-Call Alerts and Diagnose Incidents

> **Module 6** | Advanced Debugging & Incident Response · 📄 Article (Claude Tag use case)
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-debugging-and-incident-response/489394)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The pattern](#topic-1)
> 2. [Set up and the standing instruction](#topic-2)
> 3. [Follow-ups: rollback, schedules, handoff](#topic-3)
> 4. [Tips](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [The pattern](#key-topics)

> On-call's first job: **is the alert real, and what changed?** (dashboards, logs, recent deploys, sometimes from a phone at night).

```text
 alert posted (integration includes @Claude) ─► Claude investigates (proactive replies ON, no human tag needed)
   ─► posts in the alert thread: WHAT broke, WHY, PROPOSED FIX; mentions whoever is on call
   ─► team corrects/steers in the thread
   ─► ON-CALL APPROVES rollback in the thread ─► Claude runs the runbook step via the deploy connection, confirms recovery
   ─► opens the fix as a DRAFT pull request + incident summary page
```

- Add Claude Tag to the **on-call channel**; connect **monitoring, paging and the code host**.
- **Proactive replies** (`Respond automatically` on): Claude picks up each paging alert that tags it.
- Give it the job + runbook **once** as a **standing responsibility**.

---

<a id="topic-2"></a>

## 2. [Set up and the standing instruction](#key-topics)

```text
/invite @Claude
@Claude what can you access from this channel?
```

Send the standing instruction **once**, as a new message (Claude saves it for the channel). Include:
- **Who to mention** when something breaks (e.g. whoever is on call)
- That Claude **waits for a person's approval before any rollback**
- Links to the **runbook and owner list** if not already in the channel

Example result: two alerts one Tuesday morning; nobody tagged Claude; it replied in the checkout alert's thread covering both and mentioned *Sana*, who was on call.

> ✅ **Before approving:** open the linked PR and the latency dashboard and **check the deploy came before the latency rise**.

---

<a id="topic-3"></a>

## 3. [Follow-ups: rollback, schedules, handoff](#key-topics)

| Follow-up | How |
| --------- | --- |
| **Approve the rollback** | Anyone can steer in the thread; **only after the on-call approves** does Claude run the runbook's rollback through the channel's deploy connection, confirm recovery, then post a **draft PR** + summary |
| **Scheduled dashboard check** | A **routine** compares the alerting dashboard with its last state and investigates anything new, catching **slow-building problems that page nobody**; posts only on change |
| **Monday on-call handoff** | A **scheduled routine** builds the handoff from the week's alert threads (what happened, what's open); include a **time zone** |
| **List routines** | Ask Claude; anyone can change or disable one **by name** |

---

<a id="topic-4"></a>

## 4. [Tips](#key-topics)

- **High-volume channels:** with proactive replies on, Claude looks at **every** post. In noisy feeds (warnings, deploy notices), tell it **which post types to investigate and which to ignore**.
- **Decide what Claude may change:** its access and permissions in the channel's tool connection decide whether it **runs** the rollback or **writes it out** for a person to run.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Claude Tag in the on-call channel + monitoring/paging/code-host connections | Setup |
| Proactive replies + **standing responsibility** (instruction sent once) | No human tag needed |
| Output: what broke, why, proposed fix, in the alert thread | Diagnosis |
| **Human approves rollback** before Claude runs it; fix as a **draft PR** | Human-in-the-loop on consequential actions |
| Verify causality (deploy before latency rise) before approving | Don't rubber-stamp |
| Routines: scheduled dashboard diff (slow problems), Monday handoff | Proactive monitoring |
| Connection permissions decide run vs write-out | Least privilege |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Claude proposes a rollback for a latency alert. What should the on-call check before approving?
<details><summary>Answer</summary>Open the linked PR and the latency dashboard and confirm the deploy happened before the latency rise, i.e. that the proposed cause fits the evidence.</details>

<br>

2. How do you catch a problem that builds slowly and never pages anyone?
<details><summary>Answer</summary>A routine that compares the alerting dashboard with its state at the last check and investigates anything new, posting only when something changed.</details>

<br>

3. What decides whether Claude runs the rollback itself or writes out the steps?
<details><summary>Answer</summary>The access and permissions the admin gives Claude in the channel's deploy connection.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Claude Tag in on-call channel; **standing instruction once**; proactive replies on.
- Thread reply: **what · why · fix**; mention on-call.
- **Human approves rollback** → Claude runs it → draft PR.
- Routines: dashboard diff, Monday handoff. Filter noisy channels.
