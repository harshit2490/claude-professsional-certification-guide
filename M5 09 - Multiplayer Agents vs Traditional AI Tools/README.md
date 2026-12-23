<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 8: Claude Tag Admin Guide](../M5%2008%20-%20Claude%20Tag%20Admin%20Guide/README.md) |  | [Module Review](../M5%2010%20-%20Module%20Review/README.md) |

</div>

---

# Lesson 9 — How Is a Multiplayer Agent Different from Traditional AI Tools?

> **Module 5** | Runtime Guardrails & Production Security · 📄 Article (interactive) · ⏱ ~8 min
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security/489393)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Single-player vs multiplayer](#topic-1)
> 2. [The three capabilities](#topic-2)
> 3. [Tool or teammate?](#topic-3)
> 4. [🎯 Exam Focus](#exam-focus)
> 5. [✅ Self-Check](#self-check)
> 6. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Single-player vs multiplayer](#key-topics)

| | **Single-player agent** (traditional AI tool) | **Multiplayer agent** (e.g. Claude Tag) |
| - | --------------------------------------------- | --------------------------------------- |
| Identity | **An extension of you**: your credentials, what you know | **Operates as itself**, so the **team decides** its access and tools |
| Memory | Starts fresh, or per-person | **Grows from everyone** who works with it |
| Context | Only what you paste in | **Shared** team context keeps it current |
| Relationship | Tool | **Teammate** working with humans (and other agents) on a shared goal |

---

<a id="topic-2"></a>

## 2. [The three capabilities](#key-topics)

```text
 OWN IDENTITY + CREDENTIALS ─► team-scoped access, attributable actions, least privilege by design
 SHARED MEMORY ──────────────► learns from every teammate, persists goals and decisions
 SHARED CONTEXT ─────────────► reads the team's shared spaces, not just one person's paste
```

- Remove one and the week degrades: without its own identity it can only do what each asker can; without memory the team **re-explains** goals; without shared context it misses what the team wrote down.
- Security link: **own identity** is what makes **least privilege a team decision** and audit clean ([M5 08](../M5%2008%20-%20Claude%20Tag%20Admin%20Guide/README.md)).

---

<a id="topic-3"></a>

## 3. [Tool or teammate?](#key-topics)

Three questions to classify any AI tool your team uses:
1. Does it act under **its own name and sign-in**, or under mine?
2. Does it **remember our goals** between conversations, or start fresh?
3. Can it **read what my team writes** in shared spaces, or only what I paste?

Team norms that help: write decisions down (*"which recent decision was made out loud and never written?"*), keep shared instructions and context for recurring tasks.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Multiplayer agent = **own identity + shared memory + shared context** | Definition |
| Single-player = extension of the user's credentials | Contrast |
| Own identity → team decides access; actions attributable | Security implication (D5) |
| Memory grows from everyone; context stays current | Teammate behaviour |

---

<a id="self-check"></a>

## ✅ Self-Check

1. What changes for security when an agent has its own identity?
<details><summary>Answer</summary>Its access is a team decision rather than whatever the asker has, and its actions are attributable to the agent in each tool's audit log, enabling least privilege by design.</details>

<br>

2. Name the three capabilities of a multiplayer agent.
<details><summary>Answer</summary>Its own identity and credentials, shared memory, and shared context.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Single-player = you. Multiplayer = **itself**.
- **Own identity · shared memory · shared context.**
- Own identity → scoped access + clean audit.
