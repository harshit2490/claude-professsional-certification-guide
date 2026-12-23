<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-6) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 1: Triage On-Call Alerts](../M6%2001%20-%20Triage%20On-Call%20Alerts%20and%20Diagnose%20Incidents/README.md) |  | [Lesson 3: Draft the Incident Postmortem](../M6%2003%20-%20Draft%20the%20Incident%20Postmortem/README.md) |

</div>

---

# Lesson 2 — Triage Escalations Automatically, Alert a Person Only for a P1

> **Module 6** | Advanced Debugging & Incident Response · 📄 Article (Claude Tag use case)
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-debugging-and-incident-response/489395)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The pattern](#topic-1)
> 2. [Follow-ups](#topic-2)
> 3. [Draft, don't send](#topic-3)
> 4. [🎯 Exam Focus](#exam-focus)
> 5. [✅ Self-Check](#self-check)
> 6. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [The pattern](#key-topics)

> No one has to read every post in the escalations channel to catch the urgent one. Claude Tag **assesses and routes each message as it arrives** and **@-mentions a person only for a P1**.

- Connect the **ticketing tool**; give the job as a **standing responsibility**; **proactive replies** on.
- For each escalation (in its thread): sets **severity + owner**, **matches earlier tickets** (merges/links them), **tags the owning team**, **drafts a first response** for an agent.
- Standing instruction: **only a P1 mentions a person**; add severity levels, owners and the P1 contact if the channel history doesn't show them.

Example: four escalations one Tuesday. Claude mentioned *Zoe* because **three related reports made it a P1**, tagged the account team, merged and linked tickets.

> ✅ Before an agent acts: **open the ticket Claude matched and read the draft**.

---

<a id="topic-2"></a>

## 2. [Follow-ups](#key-topics)

| Follow-up | How |
| --------- | --- |
| **Correct severity/owner** | Reply in the thread (e.g. *"ESC-4472 is a P2: customer can't onboard a new team"*); ask Claude to **remember it in channel memory** for future triage |
| **When to mention you** | Claude mentions people **only when instructions say so**; the P1 receiver can ask to be mentioned **only when a decision is needed** |
| **Queue on demand** | Ask for a summary over any period and **which escalations still need a person** |
| **Reply only when tagged** | Turn off `Respond automatically`; anyone in the channel can turn it back on |

---

<a id="topic-3"></a>

## 3. [Draft, don't send](#key-topics)

- Claude **writes** customer replies but **doesn't send** them. Each draft waits in the thread until an agent **reviews and sends** it from the support tool. A human stays the sender of customer communication.

```text
 escalation ─► Claude: severity + owner + matched tickets + draft reply ─► P1? ─► mention on-call person
                                                                       └─► else: owning team tagged, agent reviews draft → sends
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Auto-triage: severity, owner, ticket matching, team tag, draft | Removes manual watching |
| **Mention a human only for P1** (set in the instruction) | Alert fatigue control |
| Corrections in-thread → **channel memory** | Triage improves over time |
| Claude drafts; **a person sends** | Human owns customer comms |
| `Respond automatically` off → tag-only | Quieting |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Claude labels an escalation P3 that the team considers P2. How do you fix it for the future?
<details><summary>Answer</summary>Reply in the thread with the correction and reason, and ask Claude to remember it for the channel (channel memory).</details>

<br>

2. Does Claude send replies to customers?
<details><summary>Answer</summary>No. It drafts them in the thread; an agent reviews and sends from the support tool.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Standing triage: **severity · owner · related tickets · team tag · draft**.
- **Only P1 pings a person.** Corrections → channel memory.
- Claude drafts, humans send.
