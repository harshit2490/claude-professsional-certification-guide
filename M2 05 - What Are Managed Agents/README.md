<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 4: What Is Tool Use?](../M2%2004%20-%20What%20Is%20Tool%20Use/README.md) |  | [Lesson 6: Building Your First Managed Agent](../M2%2006%20-%20Building%20Your%20First%20Managed%20Agent/README.md) |

</div>

---

# Lesson 5 — What Are Managed Agents?

> **Module 2** | Advanced Agent Architecture & Orchestration · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489372) · [▶️ YouTube](https://www.youtube.com/watch?v=haeslvB0zpg)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The agent loop, hosted for you](#topic-1)
> 2. [Example 1: Kanban board + rubric grader](#topic-2)
> 3. [Example 2: Recurring research agent with memory](#topic-3)
> 4. [Example 3: Multi-agent incident response](#topic-4)
> 5. [The building blocks](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [The agent loop, hosted for you](#key-topics)

> **Claude Managed Agents** is a suite of APIs for building and deploying agents at scale. You define agents, configure sandbox environments, and fire off sessions from your app; Claude works in an **isolated container** with file system access, bash and web search.

- It's the familiar **agent loop** (reason → call a tool → read the result → repeat), **hosted on Anthropic's infrastructure**.
- Found in its own section of the **Claude Console**.

---

<a id="topic-2"></a>

## 2. [Example 1: Kanban board + rubric grader](#key-topics)

> Drag a ticket ("optimize website performance") to *In progress* → a **session** starts.

```text
 ticket moved ─► backend creates SESSION ─► ENVIRONMENT (Lighthouse + Puppeteer) + GitHub repo mounted
                                             │
              Claude: audit → compress images, inline CSS, defer scripts   (every tool call streams to the board)
                                             │
              GRADER (separate context) checks the RUBRIC ──fail──► feedback ──► Claude fixes ──► resubmit
                                             └──pass──► done (demo: Lighthouse 96)
```

- **Rubric** = what done looks like: Lighthouse > 90, no render-blocking resources, all images lazy-loaded.
- The **grader runs in its own context window**.
- A second ticket = a second session in a second container, **in parallel**.

---

<a id="topic-3"></a>

## 3. [Example 2: Recurring research agent with memory](#key-topics)

Tracks prices and plan changes across every SaaS tool the company pays for, with a report ready before stand-up. Each run it:
- **Web-searches** pricing pages, plan-tier changes, new features
- Runs a **cost analysis in Python** in the sandbox
- Uses an **Excel skill** and writes an executive summary
- Posts to **Slack** and creates an **Asana** task via **MCP servers**
- Reads and writes a **memory store**: checks last week's findings first, stores changes after, so it can say *"compute costs are 15% lower since last week"*

---

<a id="topic-4"></a>

## 4. [Example 3: Multi-agent incident response](#key-topics)

- An alert payload enters a new session as a **user message**. Need more monitoring data? The agent calls a **custom tool**; **your backend runs it** and returns the result to the session.
- **Multi-agent coordination:** a **coordinator** delegates to **three specialists**, each in its **own context window on a shared file system**; the coordinator synthesizes one incident summary.
- **Permission policy:** before the summary is posted to Slack, a human **approves** the draft. Sensitive actions wait for a person.
- **Memory:** *"this looks like the DNS issue from two weeks ago, a misconfigured TTL"*, so the next similar alert starts with that context.

---

<a id="topic-5"></a>

## 5. [The building blocks](#key-topics)

| Block | What it is |
| ----- | ---------- |
| **Agents** | Definitions: tools, persona, capabilities |
| **Sessions** | Individual runs fired from your app |
| **Environments** | Sandboxes with packages and network controls |
| **Tools** | Built-ins plus **custom tools** run by your backend |
| **MCP** | Connections to Slack, Asana, etc. |
| **Memory** | A store read before starting and written when done |
| **Outcomes** | Rubrics + graders that define and check "done" |
| **Multi-agent coordination** | Coordinators delegating to specialists |
| **Permission policies** | Human approval for sensitive actions |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Managed Agents = agent loop **hosted by Anthropic** in an isolated container | vs running the loop yourself |
| Sessions run in parallel, stream tool calls live | Kanban example |
| **Outcomes**: rubric + **separate grader** (own context) → iterate until pass | "Done" defined by you |
| **Memory store** across runs | Recurring agents improve over time |
| **Custom tools** run on your backend | Access internal systems |
| Coordinator + specialists, own contexts, **shared file system** | Multi-agent pattern |
| **Permission policy** = human approval before sensitive actions | Guardrail |

---

<a id="self-check"></a>

## ✅ Self-Check

1. How does a managed agent know when a performance-optimization task is done?
<details><summary>Answer</summary>An outcome rubric (e.g. Lighthouse &gt; 90, no render-blocking resources) checked by a separate grader in its own context. Claude iterates on the grader's feedback until it passes.</details>

<br>

2. The incident agent needs data from your internal monitoring stack. How does it get it?
<details><summary>Answer</summary>Through a custom tool: the agent calls it, your backend runs it and returns the result to the same session.</details>

<br>

3. What stops the incident summary from going to Slack unreviewed?
<details><summary>Answer</summary>A permission policy that pauses the action for human approval.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Hosted agent loop in an isolated container.
- **Agents · Sessions · Environments · Tools · MCP · Memory · Outcomes · Multi-agent · Permission policies.**
- You define done (rubric); a grader checks; Claude iterates.
