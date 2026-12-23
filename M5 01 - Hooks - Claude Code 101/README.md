<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [M4 · Module Review](../M4%2003%20-%20Module%20Review/README.md) |  | [Lesson 2: Hooks](../M5%2002%20-%20Hooks/README.md) |

</div>

---

# Lesson 1 — Hooks (Claude Code 101)

> **Module 5** | Runtime Guardrails & Production Security · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security/489385) · [▶️ YouTube](https://www.youtube.com/watch?v=IkaPHiMDazM)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Why hooks: deterministic vs "usually"](#topic-1)
> 2. [How hooks work](#topic-2)
> 3. [Blocking with PreToolUse](#topic-3)
> 4. [Sharing hooks with the team](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Why hooks: deterministic vs "usually"](#key-topics)

> Hooks run commands at fixed points in Claude Code's lifecycle. Unlike everything else, **hooks are deterministic: they always run.**

- `CLAUDE.md` says "run Prettier after every edit" → Claude **usually** does. A hook → **every time**.
- Uses: auto-formatting after edits · **logging every command for compliance** · **blocking dangerous operations** · notifications when Claude finishes.

> 💡 *If something must happen every time without fail, don't put it in a prompt. Put it in a hook.*

---

<a id="topic-2"></a>

## 2. [How hooks work](#key-topics)

Configured in **`settings.json`**: an **event** + optional **matcher** (which tools) + a **command**. `/hooks` shows a **read-only list** to confirm a new hook loaded.

| Event | Fires |
| ----- | ----- |
| **PreToolUse** | Before a tool call |
| **PostToolUse** | After a tool call completes |
| **UserPromptSubmit** | When you submit a prompt, before Claude processes it |
| **Stop** | When Claude finishes responding |
| **Notification** | When Claude sends a notification |

(Many more exist; see the [hooks reference](https://code.claude.com/docs/en/hooks).)

Auto-format example: **PostToolUse**, matcher `"Edit|Write"`, command picks the formatter by file extension:

```json
{ "hooks": { "PostToolUse": [ { "matcher": "Edit|Write",
    "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/format.sh" } ] } ] } }
```

---

<a id="topic-3"></a>

## 3. [Blocking with PreToolUse](#key-topics)

> The hook gets the **tool name and input as JSON on stdin**; the **exit code** decides.

| Exit code | Effect |
| --------- | ------ |
| **0** | Proceed normally |
| **2** | **Block**; **stderr is fed back to Claude** so it knows why and can adjust |
| Anything else | Non-blocking error, shown to you; **doesn't stop anything** |

```bash
#!/bin/bash
cmd=$(jq -r '.tool_input.command // empty')
if [[ "$cmd" == *"rm -rf"* ]]; then
  echo "Blocked: rm -rf is not allowed in this repo." >&2
  exit 2
fi
```

Enforce hard rules: block writes to a prod config directory, `rm -rf`, commits to main.

---

<a id="topic-4"></a>

## 4. [Sharing hooks with the team](#key-topics)

- Hooks in **`.claude/settings.json`** are **project-level**: check them into the repo and everyone gets them.
- Use **`CLAUDE_PROJECT_DIR`** to reference scripts so they work **from any working directory**.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Hooks = **deterministic**; CLAUDE.md = a request | Guarantee vs suggestion |
| event + matcher + command in `settings.json`; `/hooks` is read-only | Configuration |
| PostToolUse → format/log; PreToolUse → block | Pick the right event |
| **Exit 2 blocks** and sends stderr to Claude; other non-zero codes don't block | Classic trap |
| `.claude/settings.json` in Git + `$CLAUDE_PROJECT_DIR` | Team-wide, path-safe |

---

<a id="self-check"></a>

## ✅ Self-Check

1. A PreToolUse script exits with code 1 when it sees a forbidden command. Is the command blocked?
<details><summary>Answer</summary>No. Only exit code 2 blocks (and sends stderr to Claude). Exit 1 is a non-blocking error.</details>

<br>

2. Which event should auto-format files after Claude edits them?
<details><summary>Answer</summary>PostToolUse with a matcher like <code>Edit|Write</code>.</details>

<br>

3. How do you make sure every teammate gets the same hooks?
<details><summary>Answer</summary>Put them in the project's <code>.claude/settings.json</code>, commit it, and reference scripts via <code>$CLAUDE_PROJECT_DIR</code>.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Hooks always run; prompts "usually" work.
- Pre (block) · Post (format/log) · UserPromptSubmit · Stop · Notification.
- **Exit 0 proceed · 2 block (stderr → Claude) · other = non-blocking.**
- Commit `.claude/settings.json`; use `$CLAUDE_PROJECT_DIR`.
