<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-7) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 4: GitHub Actions and Code Review](../M7%2004%20-%20GitHub%20Actions%20and%20Code%20Review/README.md) |  | [Lesson 6: Steering Long Sessions](../M7%2006%20-%20Steering%20Long%20Sessions/README.md) |

</div>

---

# Lesson 5 — Scheduled Tasks and Headless

> **Module 7** | Agent Fleet Operations for Software Delivery · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/agent-fleet-operations-for-software-delivery/489402) · [▶️ YouTube](https://www.youtube.com/watch?v=7u366zBuUTM)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The automation spectrum](#topic-1)
> 2. [Cloud scheduled tasks](#topic-2)
> 3. [Headless mode (`-p`)](#topic-3)
> 4. [`--bare` for CI and the Agent SDK](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [The automation spectrum](#key-topics)

> Once you trust Claude with a task, **stop doing it by hand**.

```text
 build least, Anthropic hosts ◄───────────────────────────────────────────► most control, you host
 CLOUD SCHEDULED TASKS ──── headless `claude -p` ──── `-p --bare` (CI) ──── AGENT SDK (in your product)
 (formerly "routines")
```

| Choose | When |
| ------ | ---- |
| **Cloud scheduled tasks** | **Default** for repeat work: nothing to host |
| **Headless `-p`** | The job needs **your pipeline/environment**; pipe data through scripts |
| **`--bare`** | CI needs the **same setup on every machine** |
| **Agent SDK** | The work belongs **inside your own product** |

---

<a id="topic-2"></a>

## 2. [Cloud scheduled tasks](#key-topics)

> A **saved prompt that runs in the cloud**: **prompt + repository + connectors + trigger**, on **Anthropic's infrastructure** (no machine on overnight, no workflow file).

| Trigger | Example |
| ------- | ------- |
| **Cron schedule** | Morning dependency audit at 9am |
| **HTTP POST** to its API endpoint | Your code kicks it off |
| **GitHub event** | PR triager on a new pull request |

- Create at **`claude.ai/code/routines`**, or in Claude Code: **`/schedule daily dependency audit at 9am`**.

⚠️ Three limits:
1. **Research preview**: behaviour and limits will change.
2. Recurring schedules run **at most hourly**.
3. Runs start from a **fresh clone of the default branch** and push to a **`claude/` branch** (unless the prompt names another). A **PR-event** trigger starts from the **PR's head commit** (if that repo is first in the task). Control pushes with GitHub **branch protection / rulesets**; a rule your connected access can **bypass won't block** it.

---

<a id="topic-3"></a>

## 3. [Headless mode (`-p`)](#key-topics)

> **`-p` / `--print`** (non-interactive mode): one-shot, no UI; reads stdin, writes stdout, **pipes like any shell tool**.

```bash
claude -p "summarize the changes in this diff"
```

- By default `-p` loads the **same context as interactive**: hooks, skills, plugins, MCP servers, `CLAUDE.md`.

**Structured output:** `--output-format json` + `--json-schema` → the matching object lands in **`structured_output`**:

```bash
claude -p "Extract the exported function names from src/core/style.js" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}' \
  | jq '.structured_output.functions'
```

**Multi-step with sessions:** capture `session_id` from the JSON, resume later with full context:

```bash
claude -p "Plan the migration" --output-format json > /tmp/plan.json
claude --resume "$(jq -r .session_id /tmp/plan.json)" -p "Now carry out the plan"
```

---

<a id="topic-4"></a>

## 4. [`--bare` for CI and the Agent SDK](#key-topics)

- **`--bare`** **skips auto-discovery** of hooks, skills, plugins, MCP servers and `CLAUDE.md`. You get Bash + file read + file edit, plus whatever you pass (`--settings`, `--mcp-config`). Same setup on every machine, **faster startup**.
- `--bare` **doesn't use your subscription login**: set **`ANTHROPIC_API_KEY`**.
- ⚠️ Don't use `--bare` when the run must **test or rely on** your CLAUDE.md, skills or hooks (e.g. config evals, [M4 01](../M4%2001%20-%20Continuous%20Evals%20in%20CI/README.md)).
- **Agent SDK** (TypeScript/Python): a `query` function with the CLI's primitives (`allowedTools`, system prompt, permission mode); iterate the streamed messages in your app. **Same engine as the CLI.**

```python
from claude_agent_sdk import query, ClaudeAgentOptions

async for message in query(prompt="Triage open issues labeled bug",
                           options=ClaudeAgentOptions(allowed_tools=["Read", "Grep"])):
    print(message)   # sketch only: check the Agent SDK docs for current option names
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Scheduled task = prompt + repo + connectors + trigger (cron / HTTP POST / GitHub event) | Default for repeat work |
| Research preview; **min hourly**; fresh clone → `claude/` branch | Limits |
| Use branch protection/rulesets to control pushes | Bypassable rules won't block |
| `-p` loads full context (hooks, skills, CLAUDE.md) by default | Not bare |
| JSON output + `--json-schema` → `structured_output` | Structured automation |
| `--resume <session_id>` for multi-step | Keep context across steps |
| `--bare` = no auto-discovery, API key needed; **not for config testing** | CI consistency |
| Agent SDK = Claude Code engine in your app | In-product agents |

---

<a id="self-check"></a>

## ✅ Self-Check

1. You need a check every 15 minutes. Cloud scheduled task?
<details><summary>Answer</summary>No. Recurring cloud scheduled tasks run at most hourly. Use another mechanism (e.g. your own scheduler running <code>claude -p</code>).</details>

<br>

2. Where does the schema-matching object appear when using <code>--json-schema</code> with <code>--output-format json</code>?
<details><summary>Answer</summary>In the <code>structured_output</code> field of the JSON response.</details>

<br>

3. Why might a CI job use <code>--bare</code>, and what must it set?
<details><summary>Answer</summary>To skip auto-discovered hooks, skills, plugins, MCP and CLAUDE.md so every machine starts identical (and faster). It must set <code>ANTHROPIC_API_KEY</code> since bare mode doesn't use the subscription login.</details>

<br>

4. Where does a cloud scheduled task push its changes by default?
<details><summary>Answer</summary>To a <code>claude/</code> branch, from a fresh clone of the default branch, unless the prompt names another branch.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Spectrum: **scheduled tasks → `-p` → `--bare` → Agent SDK** (more control, more hosting).
- Scheduled: cron/HTTP/GitHub triggers; preview; ≥ hourly; `claude/` branches.
- `-p`: full context; JSON + schema → `structured_output`; `--resume` session_id.
- `--bare`: no discovery, API key; Agent SDK: `query()` in your app.
