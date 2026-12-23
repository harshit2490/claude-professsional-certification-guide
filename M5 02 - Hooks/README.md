<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 1: Hooks (Claude Code 101)](../M5%2001%20-%20Hooks%20-%20Claude%20Code%20101/README.md) |  | [Lesson 3: Hooks as Approval Gates](../M5%2003%20-%20Hooks%20as%20Approval%20Gates/README.md) |

</div>

---

# Lesson 2 — Hooks

> **Module 5** | Runtime Guardrails & Production Security · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security/489386) · [▶️ YouTube](https://www.youtube.com/watch?v=1m0huCacWPs)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The hook events worth knowing](#topic-1)
> 2. [PreToolUse: decisions as JSON](#topic-2)
> 3. [Exit codes in detail](#topic-3)
> 4. [Redact instead of block](#topic-4)
> 5. [Preserving state across compaction](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

> A `CLAUDE.md` rule is **a request, not a guarantee**. On a long unwatched run, "usually" isn't enough. A hook turns *"Claude usually listens"* into ***"Claude can't skip it."***

<a id="topic-1"></a>

## 1. [The hook events worth knowing](#key-topics)

~30 events fire over a session; a handful map to points in the agent loop:

```text
 SessionStart ──► UserPromptSubmit ──► [ PreToolUse ─► tool ─► PostToolUse ]* ──► Stop
     ▲                                                                              │
     └── (source: startup / compact)        PreCompact ─► compaction ─► PostCompact  │
                                            InstructionsLoaded (CLAUDE.md/rules)   SubagentStop
```

| Event | Use |
| ----- | --- |
| **PreToolUse** | **The enforcement primitive**: can stop a call before it happens |
| **PostToolUse** | After a **successful** call: auto-format, auto-lint |
| **Stop** / **SubagentStop** | Claude (or a subagent) wants to end; **refuse** ("you're not done") if a condition fails |
| **PreCompact** / **PostCompact** | Before/after compaction |
| **InstructionsLoaded** | When a CLAUDE.md or rule file loads: **audit what reached context** |
| **SessionStart** | Prime the environment; source **`startup`** = fresh starts only |

> ⚠️ To **re-inject context after compaction**, use **SessionStart with the `compact` matcher**, **not PostCompact**. That's the one whose output goes back into the conversation.

---

<a id="topic-2"></a>

## 2. [PreToolUse: decisions as JSON](#key-topics)

> Print JSON and **exit 0**. Key field: **`permissionDecision`**.

| Value | Effect |
| ----- | ------ |
| `allow` | Let the call through |
| `deny` | Stop it |
| `ask` | Hand it to the user to decide |
| `defer` | Only for non-interactive `-p` runs, where a calling process pauses and resumes the tool (rare) |

```json
{ "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "...",
    "updatedInput": { "command": "..." } } }
```

- **`updatedInput`** rewrites the call instead of blocking it. ⚠️ It **replaces the whole input object**: echo back the fields you aren't changing, or you'll lose them.

---

<a id="topic-3"></a>

## 3. [Exit codes in detail](#key-topics)

| Exit | Meaning |
| ---- | ------- |
| **0** | Success. JSON on stdout is parsed. Plain text is ignored on most events, but on **SessionStart, UserPromptSubmit, UserPromptExpansion** it's **added to context** |
| **2** | **Blocking error**: stderr fed back to Claude. Blocks almost everywhere, **including Stop** (that's how you say "not done") |
| **Other (incl. 1)** | **Non-blocking**: stderr logged, Claude carries on |

- ⚠️ **Exit 1 does NOT block**; the command runs anyway. Meant to stop it? **Exit 2.**
- **PostToolUse** runs after the tool, so blocking is **too late to stop the call** (it can still feed text back).
- Some events **ignore blocking**: **SessionStart** shows stderr to you only; **Notification** ignores it.

---

<a id="topic-4"></a>

## 4. [Redact instead of block](#key-topics)

> A PreToolUse guardrail on **Bash** (matcher picks the tool; an optional **`if`** clause narrows to a specific command). Instead of `deny`, return **`updatedInput`** to strip a secret and **still run** the command.

```bash
#!/bin/bash
input=$(cat)
cmd=$(jq -r '.tool_input.command' <<<"$input")
if [[ "$cmd" =~ sk_live_[A-Za-z0-9]+ ]]; then
  safe=$(sed -E 's/sk_live_[A-Za-z0-9]+/<REDACTED>/g' <<<"$cmd")
  jq -n --arg c "$safe" --argjson orig "$(jq '.tool_input' <<<"$input")" \
    '{hookSpecificOutput: {hookEventName: "PreToolUse", permissionDecision: "allow",
      updatedInput: ($orig + {command: $c})}}'      # echo back the other fields
fi
exit 0
```

The work still gets done; **the secret never makes it through**.

---

<a id="topic-5"></a>

## 5. [Preserving state across compaction](#key-topics)

- Compaction drops detail. A **SessionStart hook with the `compact` matcher** runs right after: have it print a short summary of the files you've been working on. Its stdout goes **back into context**, so Claude resumes instead of starting cold.

```json
{ "hooks": { "SessionStart": [ { "matcher": "compact",
    "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/working-set.sh" } ] } ] } }
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| PreToolUse = enforcement; PostToolUse = after (too late to block) | Event choice |
| Stop / SubagentStop can refuse to end the turn (exit 2) | Gate "done" on tests |
| `permissionDecision`: allow / deny / ask (/ defer for `-p`) | JSON decisions |
| `updatedInput` **replaces the entire input** | Echo unchanged fields |
| **Exit 1 doesn't block**; exit 2 does | Most common bug |
| Plain stdout added to context only on SessionStart / UserPromptSubmit / UserPromptExpansion | State-preserver hooks |
| Re-inject after compaction: **SessionStart `compact`**, not PostCompact | Trap |
| InstructionsLoaded audits what loaded | Debugging context |

---

<a id="self-check"></a>

## ✅ Self-Check

1. You want Claude to keep working until tests pass. Which event and mechanism?
<details><summary>Answer</summary>A Stop hook that runs the tests and exits 2 (stderr explains the failures) when they fail, so Claude can't end its turn.</details>

<br>

2. Your hook returns <code>updatedInput: {"command": "..."}</code> for a tool with several input fields, and the call breaks. Why?
<details><summary>Answer</summary><code>updatedInput</code> replaces the whole input object. You must echo back the fields you didn't change.</details>

<br>

3. After compaction Claude forgets which files it was editing. Which hook restores that?
<details><summary>Answer</summary>A SessionStart hook with the <code>compact</code> matcher that prints a summary; its stdout is added to context. PostCompact doesn't put output back into the conversation.</details>

<br>

4. Can a PostToolUse hook prevent a dangerous command?
<details><summary>Answer</summary>No. It runs after the tool already ran. Use PreToolUse to block or rewrite.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Pre (enforce) · Post (format) · Stop (gate done) · SessionStart `compact` (restore state) · InstructionsLoaded (audit).
- JSON `permissionDecision` allow/deny/ask; **`updatedInput` = whole input**, use it to **redact**.
- **Exit 2 blocks; exit 1 doesn't.**
