<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 6: MCP](../M5%2006%20-%20MCP/README.md) |  | [Lesson 8: Claude Tag Admin Guide](../M5%2008%20-%20Claude%20Tag%20Admin%20Guide/README.md) |

</div>

---

# Lesson 7 — Connectors

> **Module 5** | Runtime Guardrails & Production Security · 📄 Article · ⏱ ~10 min
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security/489391)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What a connector is](#topic-1)
> 2. [The three gates](#topic-2)
> 3. [What admins control](#topic-3)
> 4. [Enterprise-managed authorization (EMA)](#topic-4)
> 5. [Read vs write access](#topic-5)
> 6. [The decision](#topic-6)
> 7. [🎯 Exam Focus](#exam-focus)
> 8. [✅ Self-Check](#self-check)
> 9. [📌 Quick Revision](#quick-revision)

---

> Enterprise rollout course, decision 2: *Access*: which tools and data sources Claude can reach.

<a id="topic-1"></a>

## 1. [What a connector is](#key-topics)

- A **connector** gives Claude access to another application (drive, wiki, ticket tracker) so members bring **live work context** into a conversation instead of pasting it. Connectors are built on **MCP**.
- That reach is **the value and the risk at once**, so access passes **three gates**. Enabling a first connector for a group is a **high-leverage adoption move**.

---

<a id="topic-2"></a>

## 2. [The three gates](#key-topics)

> **All three must be open** for Claude to reach the connector's data.

| Gate | Controls | Set by | If closed |
| ---- | -------- | ------ | --------- |
| **Organization** | Is the connector available at all? | Owner / Primary Owner | Nobody sees it |
| **Role** | Does this group's role include it? | Owner / Primary Owner | This member's group doesn't have it |
| **Member** | Has the member **connected their own account** (authorizing Claude to act as them)? | **The member** | Granted but **not usable** yet |

- Set per group on the custom role's **Connectors** tab.
- ⚠️ **Pre-existing custom roles** were set to **"Always allow"** on every connector; **new roles start at "Needs approval"** (members confirm each call). Check each role's tab.

---

<a id="topic-3"></a>

## 3. [What admins control](#key-topics)

- Which connectors are **added to the org**.
- **Per-group scoping**.
- **Access depth** where offered: each **write and delete tool** set to **Always allow / Needs approval / Blocked**; blocking them keeps the connector **read-only**.
- 🔐 **Claude inherits the member's own permissions** in the source system: if they can't see a file, channel or record, neither can Claude through the connector.
- Claude Code's **network reach** (allowed domains in managed settings) is the same question for the network; decide it in the same conversation.

---

<a id="topic-4"></a>

## 4. [Enterprise-managed authorization (EMA)](#key-topics)

- By default the **member gate is the member's**: you can't connect for them, so you **can't guarantee** a scoped connector is live.
- **EMA** provisions access **centrally through your identity provider (IdP)**: once enabled, everyone in scope gets it **on first login**, with permissions inherited from **IdP groups/roles**. **Offboarding runs through the IdP.**
- Only for connectors whose **provider supports EMA**; others still use the member gate.

```text
 default:  org gate ✓ ─► role gate ✓ ─► member connects own account? ─► usable
 EMA:      org gate ✓ ─► role gate ✓ ─► IdP provisions on first login ─► usable (offboard via IdP)
```

---

<a id="topic-5"></a>

## 5. [Read vs write access](#key-topics)

| Level | Lets Claude | Risk | Sign-off |
| ----- | ----------- | ---- | -------- |
| **Read** | Fetch docs, search the tracker, read dashboards | Lower | Access owner |
| **Write** | File tickets, edit pages, create entries, **as the member** | Higher (can change/overwrite data) | **Data-risk owner** approves write grants |

- In Cowork and the unified experience, members **confirm each write** unless "Always allow" for connector tools is on.
- **Announce** each connector as it arrives: it's available, and each member still chooses whether to connect. Route new-connector requests through the access owner.

---

<a id="topic-6"></a>

## 6. [The decision](#key-topics)

> **Which connectors does each group get, at what depth (per tool)?** Ask: *which group's work needs write access every week?*

| Choice | When | Impact |
| ------ | ---- | ------ |
| **Read-only, scoped to groups whose work lives there** | Most orgs | Immediate value; defers "what may Claude change?" while you learn usage |
| **Write, phased in with sign-off** | A workflow clearly needs writes and the risk owner agrees | Starts read-only; write once the need shows and is signed off |

- **Pluto:** drive + wiki **read-only for all**; ticket tracker **read-write for Engineering** (risk owner signed off); Payments-eng stays read-only; out-of-remit connectors left off entirely.
- **Reversible**, but **narrowing breaks workflows** built on it, so announce changes.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Three gates: **org · role · member**, all must be open | Diagnose "why can't X use it?" |
| Old roles default "Always allow"; new roles "Needs approval" | Audit legacy roles |
| Write/delete tools: Always allow / Needs approval / **Blocked** (= read-only) | Depth control |
| Claude inherits the **member's permissions** in the source | No privilege escalation |
| **EMA**: IdP provisions on first login; offboarding via IdP; provider must support it | Central control of the member gate |
| Start **read-only**; write phased in with **risk-owner sign-off** | Least privilege |
| Narrowing access breaks workflows | Change management |

---

<a id="self-check"></a>

## ✅ Self-Check

1. A connector is enabled for the org and the member's role, but the member can't use it. Why?
<details><summary>Answer</summary>The member gate: they haven't connected their own account yet (unless EMA provisions it centrally).</details>

<br>

2. How do you guarantee a connector is live for everyone in a group on day one?
<details><summary>Answer</summary>Enterprise-managed authorization: provision through the IdP so access arrives on first login, if the connector's provider supports EMA.</details>

<br>

3. Can Claude see a wiki page through the connector that the member can't access?
<details><summary>Answer</summary>No. Claude inherits the member's own permissions from the connected service.</details>

<br>

4. How do you keep a connector read-only?
<details><summary>Answer</summary>Set its write and delete tools to "Blocked" for that role.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Org · role · member** gates, all open to use.
- Depth per tool: allow / needs approval / blocked. Claude = member's permissions.
- **EMA** = IdP-provisioned member gate.
- Default **read-only**; write with risk-owner sign-off; announce changes.
