<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 11: Skills as Institutional Knowledge](../M2%2011%20-%20Skills%20as%20Institutional%20Knowledge/README.md) |  | [Module Review](../M2%2013%20-%20Module%20Review/README.md) |

</div>

---

# Lesson 12 — Plugins

> **Module 2** | Advanced Agent Architecture & Orchestration · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489379) · [▶️ YouTube](https://www.youtube.com/watch?v=DJNaTOFIQPs)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What a plugin is](#topic-1)
> 2. [Installing and team marketplaces](#topic-2)
> 3. [Read before you install](#topic-3)
> 4. [Components run alongside yours](#topic-4)
> 5. [Packaging your own](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [What a plugin is](#key-topics)

> **One installable unit** that packages a Claude Code setup: **skills, subagents, hooks, MCP server configs**, plus LSP servers, background monitors, themes and a slice of `settings.json`. One version, one install, instead of copy-pasting `.claude` files between machines.

---

<a id="topic-2"></a>

## 2. [Installing and team marketplaces](#key-topics)

```text
/plugin install github@claude-plugins-official      # opens details → review → choose scope → install
/plugin marketplace add your-org/claude-plugins     # add a team marketplace once
```

- After install, Claude Code says it's active, or runs **`/reload-plugins`** for you. If the reload warns your next message would re-read the whole conversation, use **`/reload-plugins --force`**.
- A **marketplace** is a shared source plugins resolve through: **centralized discovery, version tracking, updates**. Browse via the **Discover** tab.

---

<a id="topic-3"></a>

## 3. [Read before you install](#key-topics)

> ⚠️ **A plugin runs code on your machine with your privileges.** Its hooks fire on every matching tool call.

- Install it for its skills and you **also get its PreToolUse and Stop hooks**, read or not. E.g. a community plugin could ship a **Stop hook that calls a network endpoint every time**, and nothing would warn you.
- The details page shows **what it installs**, an **estimated context cost**, and a warning that **Anthropic doesn't control third-party plugins**.
- Community marketplace = the author **submitted** it to Anthropic; the **official** marketplace is curated separately. **Listed ≠ trusted**: install only from sources you truly trust, and check what it does first.

---

<a id="topic-4"></a>

## 4. [Components run alongside yours](#key-topics)

| Component | Behaviour |
| --------- | --------- |
| **Hooks** | **Stack**: a plugin's PreToolUse hook and yours **both fire**; neither replaces the other |
| **Skills, agents, commands** | **Namespaced** under the plugin name; never clash with yours |
| **`settings.json`** | Only **two keys** honoured: **`agent`** and the subagent **status line** |

- ⚠️ The **`agent` key promotes one of the plugin's subagents to the main thread**, with its system prompt, tool restrictions and model. **Enabling a plugin can change Claude Code's default behaviour**, so look before you enable.
- Manage or uninstall everything it added from the **plugin panel**.

---

<a id="topic-5"></a>

## 5. [Packaging your own](#key-topics)

> Package your `.claude` **the moment it works**. No restructuring: same shape, discovered **by convention**.

```text
my-plugin/
├── .claude-plugin/plugin.json      # optional manifest
├── skills/<skill-name>/SKILL.md    # one folder per skill
├── agents/<agent>.md               # one markdown file per subagent
├── hooks/hooks.json                # hooks, at the plugin root
└── .mcp.json                       # MCP servers, at the plugin root
```

```json
{ "name": "svg-splitter-review", "version": "0.1.0",
  "description": "Reviews the SVG Splitter repo", "author": { "name": "Lewis Menelaws" } }
```

- Manifest is **optional**; without it, components are still discovered by directory convention.
- **`name` is the only required field.** It namespaces skills as **`/plugin-name:skill-name`** (e.g. `/svg-splitter-review:<skill>`).
- **Version it like any dependency**, so updates and version tracking work across the team.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Plugin = skills + subagents + hooks + MCP (+ more), one versioned install | Replaces copy-paste |
| Team **marketplace** = central discovery, versions, updates | `/plugin marketplace add` |
| Plugins run **with your privileges**; hooks fire on every matching call | **Read before install** |
| Listed on a marketplace ≠ trusted | Trust the source |
| **Hooks stack**; skills/agents/commands **namespaced** | Interaction rules |
| Plugin `settings.json`: only `agent` + status line; **`agent` replaces the main thread's persona** | Can change default behaviour |
| Manifest optional; **name required** → `/plugin:skill` | Namespacing |

---

<a id="self-check"></a>

## ✅ Self-Check

1. You install a plugin only for its skills. What else might run?
<details><summary>Answer</summary>Its hooks (e.g. PreToolUse and Stop), which fire on every matching tool call with your privileges, plus any MCP servers and agents it ships. Review its details before installing.</details>

<br>

2. Both your settings and a plugin define a PreToolUse hook. Which runs?
<details><summary>Answer</summary>Both. Hooks stack; neither replaces the other.</details>

<br>

3. How can enabling a plugin change Claude Code's default behaviour?
<details><summary>Answer</summary>Its <code>settings.json</code> can set the <code>agent</code> key, promoting one of its subagents (system prompt, tool restrictions, model) to the main thread.</details>

<br>

4. What's the only required manifest field, and what does it do?
<details><summary>Answer</summary><code>name</code>. It namespaces the plugin's skills as <code>/plugin-name:skill-name</code>.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- One installable, versioned unit; team marketplace for distribution.
- **Read before install**: runs with your privileges; hooks stack.
- Namespaced components; plugin settings: `agent` (changes main thread!) + status line.
- Package your `.claude` as-is; manifest optional, `name` required.
