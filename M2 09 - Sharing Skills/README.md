<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 8: How Context Affects Performance and Cost](../M2%2008%20-%20How%20Context%20Affects%20Performance%20and%20Cost/README.md) |  | [Lesson 10: Validating Skills for Plugins](../M2%2010%20-%20Validating%20Skills%20for%20Plugins/README.md) |

</div>

---

# Lesson 9 — Sharing Skills

> **Module 2** | Advanced Agent Architecture & Orchestration · 🎬 Video + article · ⏱ ~13 min
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489376) · [▶️ YouTube](https://www.youtube.com/watch?v=OCBi3eScNLk)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Three ways to distribute skills](#topic-1)
> 2. [Repository commits](#topic-2)
> 3. [Plugins and marketplaces](#topic-3)
> 4. [Enterprise managed settings](#topic-4)
> 5. [Skills and subagents](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Three ways to distribute skills](#key-topics)

> A PR-review skill only you use is helpful; the same skill shared across the team **standardizes review** organization-wide.

| Method | Where | Reaches | Best for |
| ------ | ----- | ------- | -------- |
| **Repository** | `.claude/skills/` in the repo | Anyone who clones; updates on next pull | Team standards, project workflows, skills that reference the codebase |
| **Plugin** | `skills/` dir in a plugin, via a **marketplace** | Across repos and the community | Skills that aren't too project-specific |
| **Enterprise managed settings** | `.claude/skills/` in the managed settings dir (e.g. `/etc/claude-code/.claude/skills/` on Linux) | Whole org, **highest priority** | **Mandatory** standards, security, compliance ("must") |

---

<a id="topic-2"></a>

## 2. [Repository commits](#key-topics)

- Simplest method: put skills in `.claude/skills/`; anyone who clones gets them, **no install**.
- The `.claude/` directory holds agents, hooks, skills and settings, all **version-controlled** through normal Git.

---

<a id="topic-3"></a>

## 3. [Plugins and marketplaces](#key-topics)

- A plugin project has a `skills/` directory shaped like `.claude/`: **one folder per skill with a `SKILL.md`**.
- Publish the plugin to a **marketplace**; others discover and install it (more in [M2 12 Plugins](../M2%2012%20-%20Plugins/README.md)).

---

<a id="topic-4"></a>

## 4. [Enterprise managed settings](#key-topics)

- **Enterprise skills override personal and project skills with the same name.**
- Managed settings also control plugins, e.g. **`strictKnownMarketplaces`** limits which marketplaces people can add and install from:

```json
"strictKnownMarketplaces": [
  { "source": "github", "repo": "acme-corp/approved-plugins" },
  { "source": "url", "url": "https://plugins.example.com/marketplace.json" }
]
```

---

<a id="topic-5"></a>

## 5. [Skills and subagents](#key-topics)

> ⚠️ Gotcha: **a subagent doesn't see the skills you've already invoked.** It starts with a fresh context (unless it's a **fork**, which starts with a copy of your conversation).

| Agent | Skills behaviour |
| ----- | ---------------- |
| Any subagent **with the `Skill` tool** | Can still **find and invoke** skills itself |
| **Built-in** (Explore, Plan) | **Don't preload** skills |
| **Custom subagent** | Preloads skills listed in its **`skills` field**, **loaded in full at startup** (not on demand). If you set a `tools` list, **keep `Skill` in it** so it can invoke unlisted skills |

`.claude/agents/frontend-reviewer.md`:

```markdown
---
name: frontend-security-accessibility-reviewer
description: "Use this agent when you need to review frontend code for accessibility..."
tools: Bash, Glob, Grep, Read, WebFetch, WebSearch, Skill
model: sonnet
skills: accessibility-audit, performance-check
---
```

- Make sure the skills exist in `.claude/skills/` first. If `.claude/agents/` didn't exist when the session started, **restart Claude Code** to load the new subagent.
- Good for: isolated delegation with specific expertise, different skills per subagent (frontend vs backend reviewer), enforcing standards in delegated work **without relying on prompts**.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Repo (`.claude/skills`) · plugin/marketplace · enterprise managed settings | Pick by audience and "must" |
| Enterprise skills **override** same-name personal/project skills | Highest priority |
| `strictKnownMarketplaces` restricts plugin sources | Org governance |
| Subagents **don't inherit** invoked skills (fresh context; forks excepted) | Common surprise |
| Built-ins don't preload skills; custom subagents preload via `skills:` (full, at startup) | Configure explicitly |
| Keep `Skill` in a custom subagent's `tools` list | Otherwise it can't invoke other skills |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Security requires every engineer to use the same secret-scanning skill, overriding local versions. How do you deploy it?
<details><summary>Answer</summary>Through enterprise managed settings (<code>.claude/skills/</code> in the managed settings directory). Enterprise skills have the highest priority and override same-name personal and project skills.</details>

<br>

2. You invoked a skill in the main thread, then delegated to the Explore subagent. Does Explore apply the skill?
<details><summary>Answer</summary>No. Subagents start with a fresh context and don't see skills you've invoked, and built-in agents don't preload skills.</details>

<br>

3. How do you make a custom reviewer subagent always apply two skills?
<details><summary>Answer</summary>List them in the <code>skills</code> field of its <code>.claude/agents/*.md</code> frontmatter. They load in full at startup. Keep <code>Skill</code> in its tools list if you restrict tools.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Repo** (team) · **plugin** (cross-repo/community) · **managed settings** (mandatory, highest priority).
- `strictKnownMarketplaces` → approved plugin sources only.
- Subagents don't inherit skills; custom ones preload via `skills:`; keep `Skill` in `tools`.
