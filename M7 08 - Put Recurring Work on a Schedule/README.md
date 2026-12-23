<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-7) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 7: Governing Customizations](../M7%2007%20-%20Governing%20Customizations/README.md) |  | [Module Review](../M7%2009%20-%20Module%20Review/README.md) |

</div>

---

# Lesson 8 — Put Recurring Work on a Schedule

> **Module 7** | Agent Fleet Operations for Software Delivery · 📄 Article (Claude Tag routines) · ⏱ ~10 min
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/agent-fleet-operations-for-software-delivery/489405)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Routines in Claude Tag](#topic-1)
> 2. [Set one up in one message](#topic-2)
> 3. [Check, change, stop](#topic-3)
> 4. [🎯 Exam Focus](#exam-focus)
> 5. [✅ Self-Check](#self-check)
> 6. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Routines in Claude Tag](#key-topics)

> Tell Claude **once** what the work is and when; instead of waiting for a mention, it runs on that schedule and posts results **in the channel**.

| Type | Example |
| ---- | ------- |
| **Reports** | Weekly status digest, decisions made, what's blocked |
| **Continuous monitoring** | Watch a channel or repo for specific changes; alert when found |
| **Regular checks** | Review what's pending, flag overdue/at-risk items, surface patterns |

---

<a id="topic-2"></a>

## 2. [Set one up in one message](#key-topics)

> Say **what to read · what to look for · what to post · when · the format · what to do when there's nothing**. It runs with the **tools connected to the channel**.

```text
@Claude every weekday at 9am, compare the onboarding tracker with what was said in this channel
yesterday, and post only what needs attention: anything overdue, and anything the thread says has
slipped that the tracker still shows on time. Name the owner, link the message, and suggest a next
step. If nothing needs attention, post nothing.
```

- **"Post nothing" on quiet days** → any post from it **always means something to look at**.
- **Treat the first post as a draft:** reply in its thread with what you want different; Claude applies the feedback to **every later run**.

---

<a id="topic-3"></a>

## 3. [Check, change, stop](#key-topics)

> **Routines belong to the channel**: they post there for everyone, and **anyone in the channel** can list or change them.

| Action | How |
| ------ | --- |
| **List** | `@Claude what routines do you have set up in this channel?` or `@Claude !scheduled` |
| **Change / pause** | Describe it: *"pause the Monday digest until I say I'm back"* |
| **Stop** | Name it: *"stop the Friday status"* |

- A routine **keeps running if its creator leaves** the channel or the org; anyone still in the channel can pause or stop it.
- (Org admins: routines need the **`Scheduled tasks (Was Routines)`** feature enabled; Owners see them on the Activity page, [M5 08](../M5%2008%20-%20Claude%20Tag%20Admin%20Guide/README.md).)

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| One message: what to read, look for, post, when, format, empty case | Good routine spec |
| "Post nothing if nothing needs attention" | Signal, not noise |
| Shape via replies to the first post | Learns for later runs |
| Routines belong to the **channel**; anyone can list/change/stop | Shared ownership |
| Survive the creator leaving | Plan for ownership |
| `!scheduled` lists them | Command |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Why include "if nothing needs attention, post nothing"?
<details><summary>Answer</summary>So quiet days produce no posts, and every post from the routine signals something worth looking at, avoiding channel noise.</details>

<br>

2. The person who created a routine left the company. Does it stop?
<details><summary>Answer</summary>No. Routines belong to the channel and keep running; anyone still in the channel can pause or stop it.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Routine = one message: **read · look for · post · when · format · empty case**.
- First post is a draft: reply to shape it.
- Channel-owned; `!scheduled` to list; anyone can change/stop; survives creator leaving.
