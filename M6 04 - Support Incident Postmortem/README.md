<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-6) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 3: Draft the Incident Postmortem](../M6%2003%20-%20Draft%20the%20Incident%20Postmortem/README.md) |  | [Module Review](../M6%2005%20-%20Module%20Review/README.md) |

</div>

---

# Lesson 4 — Support Incident Postmortem

> **Module 6** | Advanced Debugging & Incident Response · 📄 Article (Claude Cowork use case)
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-debugging-and-incident-response/489397)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Set up](#topic-1)
> 2. [The prompt and why it works](#topic-2)
> 3. [Better drafts, skill, schedule](#topic-3)
> 4. [Engineering vs customer postmortem](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Set up](#key-topics)

- **Plugin:** the **Operations plugin** ships `/runbook` and `/status-report` (walks a war room, frames customer impact); you'll save your own as **`/incident-review`**.
- **Connectors** in Cowork (war-room channel, ticketing, deploys).
- **Working folder:** customer-postmortem template, war-room export, ticket CSV. Cowork writes the **draft, impacted-customer list and remediation tracker** back. Make it a project so the **template, tone guide and SLA definitions** stay attached.

---

<a id="topic-2"></a>

## 2. [The prompt and why it works](#key-topics)

```text
Draft the customer-facing incident review for INC-4417. Pull the war-room thread, tickets from the
impact window, deploys from the prior 24 hours, and direct customer quotes. Reconstruct the timeline,
quantify how many customers were impacted and for how long, and write the first cut in our template
with recommended remediation owners.
```

| Technique | Why |
| --------- | --- |
| **Name the audience** (customer-facing) | Register changes: the doc CSMs forward, not the engineering retro |
| **Quantify impact** ("how many, for how long") | A number for the **SLA-credit** conversation |
| **Ask for direct quotes** | The customer voice is what leadership pays attention to |
| **Bound the time range** (impact window, prior 24h of deploys) | Keeps the suspect list **short and relevant** |

---

<a id="topic-3"></a>

## 3. [Better drafts, skill, schedule](#key-topics)

- **Separate internal from external:** *"write an internal appendix with the suspect deploys; keep the customer doc to impact and remediation"*: one run, both docs.
- **Add an example** of a past review (structure + your brand's apology tone).
- Save as **`/incident-review`**, then schedule: *"Every weekday at 9am, check for any #inc- channel marked resolved in the last 24 hours, run /incident-review on it, and write the draft to Support/Incidents/&lt;incident-id&gt;/customer-review.md."* Share or publish to org.
- Same approach covers **internal retros, status-page updates, SLA-credit summaries**.

---

<a id="topic-4"></a>

## 4. [Engineering vs customer postmortem](#key-topics)

| | Engineering postmortem ([M6 03](../M6%2003%20-%20Draft%20the%20Incident%20Postmortem/README.md)) | Customer incident review (this lesson) |
| - | ---------------------------------------- | -------------------------------------- |
| Audience | Engineers, review meeting | Customers via CSMs, leadership |
| Focus | Root cause + contributing factors, blameless | **Impact (how many, how long)**, remediation, customer quotes |
| Skill | `/incident-response` (Engineering plugin) | `/incident-review` (from Operations plugin) |
| Internal detail | Full causal chain | Suspect deploys in an **internal appendix** only |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Name the **audience** first | Different register and content |
| **Quantify** impact for SLA credits | Concrete numbers |
| **Bound** tickets/deploys to the incident window | Short, relevant suspects |
| Keep internal suspects in an **appendix** | Customer doc = impact + remediation |
| Skill + schedule on war-room close + share | Consistency across shifts |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Why bound deploys to "the prior 24 hours" in the prompt?
<details><summary>Answer</summary>It limits the suspect list to changes that could plausibly have caused the incident, keeping the analysis short and relevant.</details>

<br>

2. How do you produce both a customer-facing doc and an internal analysis in one run?
<details><summary>Answer</summary>Ask for an internal appendix with the suspect deploys while keeping the customer document to impact and remediation.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Customer-facing review: **audience · quantified impact · quotes · bounded window · owners**.
- Internal appendix for suspects. Skill `/incident-review` → schedule → share.
