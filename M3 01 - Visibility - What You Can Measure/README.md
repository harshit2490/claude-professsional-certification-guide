<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-3) | Next → |
| :--------: | :------------------------------------: | :----: |
| [M2 · Module Review](../M2%2013%20-%20Module%20Review/README.md) |  | [Lesson 2: Closing the Loop on Metrics](../M3%2002%20-%20Closing%20the%20Loop%20on%20Metrics/README.md) |

</div>

---

# Lesson 1 — Visibility: What You Can Measure

> **Module 3** | Observability & Production Monitoring · 📄 Article · ⏱ ~11 min
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/observability-and-production-monitoring/489380)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What visibility is for](#topic-1)
> 2. [The Compliance API](#topic-2)
> 3. [OpenTelemetry](#topic-3)
> 4. [Retention](#topic-4)
> 5. [The decision and its choices](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

> Context: this lesson comes from a **Claude Enterprise rollout** course (decision 5 of 5, *Visibility*). The running example is a fictional company, **Pluto**.

<a id="topic-1"></a>

## 1. [What visibility is for](#key-topics)

- The other rollout decisions configure what Claude does; **visibility shows whether they work** and answers after-the-fact questions with evidence: *Who touched this account? What did Claude produce in that conversation? How long is it kept?*
- Those answers come only from **records you were already keeping**, so **set visibility up before members get access**. Gaps between first access and turning recording on **can't be filled later**.
- Some records exist **only while the Compliance API is on**: **activity feed events** and **transcripts of local sessions** (Cowork, Claude Code).

| Piece | Answers |
| ----- | ------- |
| **Compliance API** | **What was said / shared** (content + audit events) |
| **OpenTelemetry** | **How it's running** (operational telemetry) |
| **Retention** | **How long** content is kept |

---

<a id="topic-2"></a>

## 2. [The Compliance API](#key-topics)

> The **content-carrying record**: chat, extended to Cowork and Claude Code sessions on the same Compliance Access Key. Carries **activity feed events, chat data and file content**.

| Record | Contains | Note |
| ------ | -------- | ---- |
| **Compliance API** | Content (prompts, outputs, files) **+ audit log events** | "What was said and shared" |
| **Audit logs** | **Metadata only**: who did what when, no prompts or completions | Wrong answer when someone asks for content |
| **Full data export** | Everything, wholesale | Separate **Primary Owner** capability |

- **Primary Owner enables** it. **Key scope is chosen per key at creation**: parent-wide (Primary Owner), a single child org, or an Owner's own org.
- Integrate with existing **CASB, DLP, eDiscovery, SIEM** tools (many vendors already have integrations).
- ⭐ **A record no one reviews isn't a control.** Route it to where security logs already go (SIEM), with an **existing owner who reviews** them.
- Whether it meets a legal requirement is **legal/compliance's call**.

---

<a id="topic-3"></a>

## 3. [OpenTelemetry](#key-topics)

> Sends **operational telemetry** (usage patterns, performance, on some surfaces content) to your **observability stack**. "How it's running", **optional**, complementary to the Compliance API.

- **Claude Code:** operational by default; **opt-in** for logging prompts.
- **Cowork (current Claude Desktop):** **metadata only** by default; the **`otlpContentCapture`** device policy turns on prompts, responses and tool inputs. Some **older versions send content** unless set to metadata-only.
- Metadata always includes **member emails and connected folder paths**, so filter them in your collector if required.
- **Rely on the Compliance API, not telemetry, for content.** Routing OTel is a task for the platform team.

---

<a id="topic-4"></a>

## 4. [Retention](#key-topics)

| Setting | Behaviour |
| ------- | --------- |
| **Default** | Kept **indefinitely** until deleted |
| **Custom window** | Auto-deleted on schedule; **minimum 30 days**; **no zero-retention option**; a chat in a **project** follows the **project's** window |

Compliance API records follow **their own** retention:

| Record | Kept |
| ------ | ---- |
| Activity feed | **6 years**, regardless of your window |
| Remote session transcripts (cloud Cowork, cloud scheduled tasks) | **6 years** unless the member deletes sooner |
| Local session transcripts (Cowork, Claude Code) | Your finite window, else **6 years**; with **HIPAA readiness: 30 days** from capture |
| Chat, file, project content | **Your window**, so a short window limits what the Compliance API can return |

- Retention is **organization-wide**: choose it against your existing data-governance policy with its owner. **If a regulated function needs a shorter window, everyone gets it.**
- **Inference hooks:** every prompt (chat, Cowork, Claude Code) goes to a server your security team runs for an **allow/deny decision before Claude answers**. Content that shouldn't reach Claude is **blocked at the door** instead of governed by retention afterwards.

---

<a id="topic-5"></a>

## 5. [The decision and its choices](#key-topics)

> **Decision:** what retention window, and is the Compliance API on and routed to a reviewer?

| Choice | When | Impact |
| ------ | ---- | ------ |
| **Match existing data policy, Compliance API on** (default) | You have a policy and a named reviewer process | Retention = your policy; Compliance API → existing review |
| **Regulated posture** | Regulated data | Compliance API **expected**; window set by risk owner against regulatory obligations; **whole org gets it** |
| **Compliance API off, condition documented** | No review process exists or is planned | Write down what turns it on; **no activity feed or local transcripts for that period** |

- Full data separation isn't retention: that's a **separate organization**.
- **Changing later:** Compliance API and OTel are toggles; **retention deletions are permanent**, and shortening the window erases history. Agree it **once, before** members accumulate work.
- **Pluto:** enabled the Compliance API before rollout, routed to the existing security review; OTel to Platform's stack; retention set org-wide to Payments & Trust's **shorter** window; the reviewer archives what must outlive it.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Turn visibility on **before** rollout | Gaps can't be backfilled |
| Compliance API = content + audit events; audit logs = metadata only | "Content request" → Compliance API |
| Full export = separate Primary Owner capability | Not the Compliance API |
| Unreviewed record ≠ control → route to existing SIEM owner | Governance |
| OTel = how it's running, optional; `otlpContentCapture` for Cowork content | Not the content record |
| Retention: default indefinite, min 30 days, **no zero**, org-wide | Shortest needed window applies to all |
| Activity feed & remote transcripts 6 years; local transcripts 30 days with HIPAA readiness | Separate retention model |
| Retention deletes are **irreversible** | Decide once |
| Inference hooks block content before Claude sees it | vs retention after the fact |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Legal asks what Claude produced in a specific conversation last month. Audit logs or Compliance API?
<details><summary>Answer</summary>The Compliance API. Audit logs are metadata only (who did what when), with no prompts or completions.</details>

<br>

2. Can you set a 7-day or zero-day retention window?
<details><summary>Answer</summary>No. The shortest custom window is 30 days, and there's no zero-retention option. To keep content away from Claude entirely, propose inference hooks.</details>

<br>

3. Why turn on the Compliance API before members get access?
<details><summary>Answer</summary>Some records (activity feed events, local session transcripts) exist only while it's on, and the gap before it's enabled can't be filled later.</details>

<br>

4. One regulated team needs a 90-day window; everyone else wants 2 years. What happens?
<details><summary>Answer</summary>Retention is organization-wide, so everyone gets the shorter window. Name the trade-off to the affected teams, and archive what must be kept longer before it's deleted.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Compliance API** (what was said, + audit events) · **OTel** (how it runs) · **Retention** (how long).
- Enable **before** rollout; route to a **named reviewer**.
- Retention: indefinite default, ≥ 30 days, org-wide, **irreversible deletes**.
- Inference hooks = allow/deny before Claude answers.
