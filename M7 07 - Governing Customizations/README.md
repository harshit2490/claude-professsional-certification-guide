<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-7) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 6: Steering Long Sessions](../M7%2006%20-%20Steering%20Long%20Sessions/README.md) |  | [Lesson 8: Put Recurring Work on a Schedule](../M7%2008%20-%20Put%20Recurring%20Work%20on%20a%20Schedule/README.md) |

</div>

---

# Lesson 7 — Governing Customizations

> **Module 7** | Agent Fleet Operations for Software Delivery · 📄 Article · ⏱ ~11 min
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/agent-fleet-operations-for-software-delivery/489404)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The three customization types](#topic-1)
> 2. [Why govern: value vs sprawl](#topic-2)
> 3. [What they can do; who creates them](#topic-3)
> 4. [How they spread: four distribution controls](#topic-4)
> 5. [The decision: three postures](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

> Enterprise rollout course, decision 3: *Governance*. The question: **how much of what one member sets up can reach others?**

<a id="topic-1"></a>

## 1. [The three customization types](#key-topics)

| Type | What | Notes |
| ---- | ---- | ----- |
| **Skills & plugins** | Skill = folder of instructions/scripts/resources loaded when a task needs it. Plugin = skills + connectors + subagents, installed at once | A plugin **can't grant** a connector or capability the member's groups don't include |
| **Projects** | Workspace whose context and files persist for everyone in it | Turning off **"Public projects"** makes all public projects **private** (non-members lose access); sharing with named people/groups continues |
| **Organization instructions** | Always-on guidance included in members' conversations | Standing facts and rules (who you are, tone, "cite the source document when quoting internal material") |

---

<a id="topic-2"></a>

## 2. [Why govern: value vs sprawl](#key-topics)

- **Value:** a skill one member builds codifies a team workflow → spreads **uniform, faster, higher quality**; new workflows scale org-wide.
- **Sprawl:** tens of near-duplicate skills, **untested workflows spreading to teams that assume they were reviewed**, sensitive data exposed by sharing a project org-wide.
- Three questions: **what can they do when they run? · who can create/use them? · how do they spread?**

---

<a id="topic-3"></a>

## 3. [What they can do; who creates them](#key-topics)

- A skill runs only if the **capability it needs** is on. **Skills require code execution**: turn on **Cloud code execution and file creation** *and* **Skills** in Org settings. Check the capability toggle together with the skills that depend on it.
- **Creating/using skills** is an **org-wide setting**; a custom role's **Create skills** capability decides who builds, and its **sharing capabilities** decide who shares. A skill bundled in a plugin can be **assigned to a specific group**.

---

<a id="topic-4"></a>

## 4. [How they spread: four distribution controls](#key-topics)

| Control | Default | Behaviour |
| ------- | ------- | --------- |
| **Owner provisioning** | — | Owner uploads → in **every member's list, enabled** (members can toggle off). Only Owners or roles with **Libraries: Can manage** |
| **Skill sharing** | **On** (unless a skills preference is set) | Share with specific colleagues: they **use, not edit** |
| **Share with groups** | **Off** | Share with a whole group that has "Share resources with this group" on |
| **Publishing** | Varies by org: check yours | **Off** (members can't submit; Owners still add) · **Requires review** (each submission and **each later version** awaits an Owner/Libraries manager; **no self-approval**) · **Open** (no review) |

```text
 member builds ─► share with colleagues / group ─► submit to org library ─► [Requires review: approver picks everyone or groups] ─► org-wide
```

---

<a id="topic-5"></a>

## 5. [The decision: three postures](#key-topics)

| Posture | When | Settings |
| ------- | ---- | -------- |
| **Open build, reviewed spread** | Want experimentation + have a **CoE/champions** to vet | Skill sharing **on**, Publishing **Requires review** |
| **Centralized** | A staffed central team owns internal tooling | Skill sharing **off**, Publishing **Off**; **Owner provisioning only** |
| **Fully open** | Small or high-trust org | All sharing on, Publishing **Open** |

- **Pluto:** split posture: most groups build freely and share in-group, with a **named reviewer** for anything beyond; **Payments & Trust approve-first** (a custom role can switch off skill and project sharing for one group). Org instructions name Pluto, its five units and house style.
- **Changing later:** loosening is free. Tightening: turning off **Public projects** reaches **existing** projects (they become private and **stay private** if re-enabled); a stricter Publishing setting **doesn't remove what's already published**, so review heavily used skills and remove non-compliant ones.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Skills/plugins, projects, org instructions | What you govern |
| Plugin can't add connectors/capabilities a group lacks | Bounded by access |
| Skills need **code execution + Skills** toggles | Common "skill unavailable" cause |
| Four controls: provisioning · sharing (on) · groups (off) · Publishing (Off/Requires review/Open) | Posture mechanics |
| Requires review: every version, **no self-approval** | Governance gate |
| Three postures: reviewed spread / centralized / fully open | Scenario matching |
| Public projects off → existing become private (stay private) | Irreversible-ish |
| Stricter Publishing doesn't unpublish | Clean up manually |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Finance's research-summarizer skill doesn't appear for anyone. Likely cause?
<details><summary>Answer</summary>A capability it depends on is off org-wide. Skills require "Cloud code execution and file creation" plus the Skills setting to be on.</details>

<br>

2. You want free experimentation but nothing reaching the whole org unvetted. Which settings?
<details><summary>Answer</summary>"Open build, reviewed spread": skill sharing on, Publishing set to Requires review (each submission and version approved by an Owner or Libraries manager, no self-approval).</details>

<br>

3. You switch Publishing from Open to Requires review. What happens to skills already published?
<details><summary>Answer</summary>They stay in the org library until an Owner removes them, so review heavily used ones against the new rule.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Govern **skills/plugins · projects · org instructions**.
- Skills need **code execution + Skills** on.
- Spread: **provisioning · sharing · groups · Publishing (Off/Review/Open)**.
- Postures: **reviewed spread · centralized · fully open**. Tightening needs cleanup.
