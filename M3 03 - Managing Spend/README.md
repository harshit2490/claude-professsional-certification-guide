<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-3) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 2: Closing the Loop on Metrics](../M3%2002%20-%20Closing%20the%20Loop%20on%20Metrics/README.md) |  | [Module Review](../M3%2004%20-%20Module%20Review/README.md) |

</div>

---

# Lesson 3 — Managing Spend

> **Module 3** | Observability & Production Monitoring · 📄 Article · ⏱ ~11 min
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/observability-and-production-monitoring/489382)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [How Claude Enterprise bills](#topic-1)
> 2. [Settings that move spend (before any cap)](#topic-2)
> 3. [Reviewing before you raise](#topic-3)
> 4. [Reading your spend](#topic-4)
> 5. [The decision](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

> Goal: a **cap-increase request becomes a prompt to look, not an automatic yes**. (Enterprise rollout course, decision 4: *Spend*.)

<a id="topic-1"></a>

## 1. [How Claude Enterprise bills](#key-topics)

- Typical agreement: **per-member platform fee + pooled consumption measured in tokens**.
- Longer prompts and conversations cost more; **agentic surfaces (Cowork, Claude Code) consume more per task** than a chat exchange.
- **Sales-assisted** contract: billed monthly in arrears. **Self-serve Enterprise:** prepaid credits; usage **pauses** when they run out.
- **Consumption, not headcount, drives the bill**, and the pool is **organization-wide**: one group's heavy month draws from everyone. Caps are optional; an uncapped level is unlimited.

---

<a id="topic-2"></a>

## 2. [Settings that move spend (before any cap)](#key-topics)

> Caps set ceilings; these decide **how fast** groups approach them.

| Lever | How it moves spend |
| ----- | ------------------ |
| **Default model + effort** | Most members never touch the picker. A top model at high effort as default = your **most expensive config, on most usage**. A **mid-range default**, moderate effort, and **effort caps** (org-wide or per role) move more spend than most cap changes |
| **Organization instructions** | Soft steering **at the point of use**: short answers unless asked, use only needed files, reserve top effort for work that needs it |
| **Customizations** | A **skill loads only when needed**: cheaper and more consistent than re-pasting prompts. Projects persist instructions and files (present in every project conversation) |
| **Agentic habits** | Tasks left running (e.g. **Cowork scheduled tasks**) keep drawing from the pool. Admin levers: **"Run Cowork in the cloud"** (off by default on Enterprise; members on the unified experience run in the cloud anyway) and **member spend caps**. Member habit: scope tasks, point at the right files, **delete unneeded scheduled tasks** |

---

<a id="topic-3"></a>

## 3. [Reviewing before you raise](#key-topics)

1. **Question every increase**: is the extra spend justified, or a **symptom**?
2. **Question every repeat**: growing usage, or a **cap set below real need**? Adjust **settings** when usage is the symptom; **re-base the cap** when the cap is.
3. **Review caps on a cadence, both directions**: who's hitting caps and who's **underutilizing**, so you pre-empt requests.

**Pluto, month two:** Platform hit its cap. Review showed most spend was the **top model on routine PR summaries** → lowered the **default model on the Engineering role**, **left the cap**. Next month: same work, under the cap.

---

<a id="topic-4"></a>

## 4. [Reading your spend](#key-topics)

| Surface | Answers | Use for |
| ------- | ------- | ------- |
| **Analytics dashboard** | Trends: spend by model, top consumers, rising usage (has a **Groups** view) | Regular review |
| **Analytics chat** | Plain-language ad-hoc questions ("who spent most this month, on which model?") | One-off questions |
| **Analytics API** | Usage and cost data, programmatic, broken down by group | Reconciliation, **chargeback** (Primary Owner generates the key) |

- The spend CSV is **per member**: join it to your group mapping for other group views.
- **Analytics API reads usage; the Spend Limits API sets per-member caps.**

---

<a id="topic-5"></a>

## 5. [The decision](#key-topics)

> **Your spend-governance posture:** where defaults sit, how often you review, what happens before a cap moves.

- **Review cadence:** start **monthly**; tighten to weekly/biweekly while the picture forms (early rollout, new surface or group, no budget headroom); relax when changes plateau.
- **Regulated group** needing separate oversight → its **own review and owners** on top.
- Defaults, effort caps and cadence are all adjustable; changes apply from then on.
- Bring the budget owner: proposed defaults, cadence + who runs it, **the rule you apply before approving any increase**.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Platform fee + **pooled token consumption**; agentic surfaces cost more per task | Consumption drives the bill |
| Pool is org-wide; caps optional | One group can drain it |
| **Default model/effort is the biggest lever**; effort caps per role | Beats raising caps |
| Org instructions = soft steering at point of use | Not a hard limit |
| Skills load on demand (cheaper than re-pasting prompts) | Reuse lever |
| Scheduled agentic tasks keep consuming | Delete unused ones |
| Cap request → investigate symptom vs mis-set cap | Not an automatic yes |
| Dashboard / chat / Analytics API; Spend Limits API sets caps | Right tool per question |

---

<a id="self-check"></a>

## ✅ Self-Check

1. A team hits its cap two months in a row. What do you check first?
<details><summary>Answer</summary>Whether usage is a symptom (e.g. the top model at high effort running routine tasks → change the default model or effort for that role) or the cap is set below real need (→ re-base the cap).</details>

<br>

2. Which setting usually moves the most spend?
<details><summary>Answer</summary>The default model and effort level (org-wide or per role), because most members never change the picker.</details>

<br>

3. Finance wants monthly chargeback per department. Which surface?
<details><summary>Answer</summary>The Analytics API, which pulls usage and cost by group into finance tooling. A Primary Owner generates its key.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Bill = fee + **pooled tokens**; agentic costs more; pool is shared.
- Levers before caps: **default model/effort**, org instructions, skills, agentic habits.
- Cap requests → **investigate**; review both directions on a cadence (start monthly).
- Dashboard (trends) · chat (ad hoc) · Analytics API (chargeback); Spend Limits API sets caps.
