<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 10: Validating Skills for Plugins](../M2%2010%20-%20Validating%20Skills%20for%20Plugins/README.md) |  | [Lesson 12: Plugins](../M2%2012%20-%20Plugins/README.md) |

</div>

---

# Lesson 11 — Skills as Institutional Knowledge

> **Module 2** | Advanced Agent Architecture & Orchestration · 📄 Article
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489378)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Skills make policy operational](#topic-1)
> 2. [How to execute it](#topic-2)
> 3. [Example: secure-api-review](#topic-3)
> 4. [Governance: advisory skill + deterministic hook](#topic-4)
> 5. [Hooks as build-time guardrails](#topic-5)
> 6. [Measurement](#topic-6)
> 7. [🎯 Exam Focus](#exam-focus)
> 8. [✅ Self-Check](#self-check)
> 9. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Skills make policy operational](#key-topics)

> Skills turn institutional knowledge into instructions that are **explicit, version-controlled, applied broadly, and updated centrally** when policy changes.

- ✅ Write a skill for **institutional knowledge that must be applied consistently**.
- ❌ Don't write a skill for things that belong in **`CLAUDE.md`** or a prompt.
- **Prerequisites:** none (a `CLAUDE.md` helps). **Infrastructure:** one policy with a **named owner** and a **written source of truth**.

---

<a id="topic-2"></a>

## 2. [How to execute it](#key-topics)

1. Pick **one** piece of knowledge enforced **inconsistently** today (security standard, API convention, brand rule).
2. Write it as a skill: a folder with **`SKILL.md`** whose **frontmatter says when it triggers** and whose **body says what to do**. An engineer writes it from the owner's source of truth, with Claude's help.
3. Ship it in the repo at `.claude/skills/<name>/`, or org-wide via a **plugin**.
4. **Test that it triggers**: ask for the task in different ways; confirm it loads every time.
5. Policy changes → change the skill → **policy owner signs off**.
6. Engineers get the new version **automatically next session**.

---

<a id="topic-3"></a>

## 3. [Example: secure-api-review](#key-topics)

`.claude/skills/secure-api-review/SKILL.md`:

```markdown
---
name: secure-api-review
description: Apply the API security standard. Use whenever creating or
  modifying an external-facing endpoint, reviewing API code, or
  generating an OpenAPI spec.
---
# Secure API review
When you create or change an API endpoint:
1. Authentication: every endpoint requires the gateway JWT; no anonymous routes outside /health.
2. Input validation: validate request bodies against the OpenAPI schema and reject unknown fields.
3. Audit: every state-changing endpoint emits an audit event with actor, action, entity and timestamp.
4. Data classification: fields tagged pii in the schema must never appear in logs or error messages.
Run scripts/check-endpoints.sh and include its output in your summary.
```

---

<a id="topic-4"></a>

## 4. [Governance: advisory skill + deterministic hook](#key-topics)

> A skill is a control, but an **advisory** one: it makes Claude **likely** to apply the policy; nothing forces compliance.

```text
 SKILL (advisory)  ──► violations become RARE           (applied while code is written)
 HOOK (deterministic) ─► violations near IMPOSSIBLE     (catches it at the edit)
 PR CHECK (required) ──► catches anything that reached the branch another way
```

- Skill invocations are logged in **session traces**; the policy owner **reviews skill changes like code**.

---

<a id="topic-5"></a>

## 5. [Hooks as build-time guardrails](#key-topics)

> Most of Claude's actions are **file edits and shell commands**, so the build phase is where hooks fire most. Keep build hooks **fast and scoped to the changed file**; heavier checks (full test suite) belong at commit or PR.

Build-phase hooks can: block edits to **protected paths** (generated code, frozen packages) · run **formatter/linter** after edits · keep **credentials out of the diff** · back any skill whose policy must hold **without exception**.

**Backing rule 4** (insurer repo, endpoints in `claims-api/routes/`). `.claude/settings.json`, where an empty `args` list runs the script directly, not through a shell:

```json
{ "hooks": { "PostToolUse": [ { "matcher": "Edit|Write",
    "hooks": [ { "type": "command",
                 "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/api-policy.sh", "args": [] } ] } ] } }
```

`.claude/hooks/api-policy.sh`:

```bash
#!/bin/bash
file=$(jq -r '.tool_input.file_path')
case "$file" in
  "$CLAUDE_PROJECT_DIR"/claims-api/routes/*.py) ;;
  *) exit 0 ;;                                   # not an endpoint
esac
cd "$CLAUDE_PROJECT_DIR" || exit 2
if ! found=$(scripts/check-endpoints.sh "${file#"$CLAUDE_PROJECT_DIR"/}"); then
  echo "secure-api-review rule 4: a pii field reaches a log or an error message." >&2
  echo "$found" >&2
  exit 2
fi
```

- A **PostToolUse hook can't undo** an edit; **exit code 2 puts the stderr message in front of Claude**, which then fixes the line (e.g. `claims-api/routes/status.py:10: policy_holder_name`).
- ⚠️ An `Edit|Write` hook **doesn't fire when a shell command rewrites the file**, so the same script also runs as a **required PR check**:

```yaml
name: API policy
on: pull_request
jobs:
  check-endpoints:          # required check in branch protection
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: scripts/check-endpoints.sh claims-api/routes/*.py
```

- A hook that **asks a human for approval** belongs at **deploy** (Stage 5), not the build: during the build it puts a person on the critical path of every parallel session.

---

<a id="topic-6"></a>

## 6. [Measurement](#key-topics)

| Indicator | Metric |
| --------- | ------ |
| **Leading** | Time from policy owner approving a change → updated skill merged (PR on the skill folder) |
| **Lagging** | **PR review findings citing the policy** → should fall toward zero. If not, the skill **isn't triggering** or its text has **drifted** from the official policy |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Skill for consistently-applied institutional knowledge; not for CLAUDE.md content | Scope rule |
| Named policy owner + source of truth; owner signs off changes | Governance |
| **Test triggering** with varied phrasings | A skill that doesn't load does nothing |
| Skill = **advisory**; hook = **deterministic**; PR check = backstop | Layered controls |
| PostToolUse can't undo; **exit 2 → stderr shown to Claude** | It fixes the issue |
| `Edit|Write` hooks miss shell rewrites → also a required PR check | Gap to cover |
| Build hooks fast + scoped; approval hooks at deploy | Don't block parallel sessions |
| Lagging metric: policy-citing review findings → 0 | Else not triggering / drifted |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Your "no PII in logs" policy must hold without exception. Is a skill enough?
<details><summary>Answer</summary>No. A skill is advisory. Back it with a deterministic hook (e.g. a PostToolUse check that exits 2) and a required PR check.</details>

<br>

2. Why does the same check also run as a PR check if a hook already runs after every edit?
<details><summary>Answer</summary>An <code>Edit|Write</code> hook doesn't fire when a shell command rewrites the file, so the PR check catches changes that reached the branch another way.</details>

<br>

3. PR findings citing the API policy aren't falling after the skill shipped. What are the two likely causes?
<details><summary>Answer</summary>The skill isn't triggering, or its text has drifted from the official policy.</details>

<br>

4. Why not put a human-approval hook in the build phase?
<details><summary>Answer</summary>It puts a person on the critical path of every parallel session. Approval gates belong at deploy.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Skills = operational policy: explicit, versioned, central, owned.
- **Skill (advisory) → hook (deterministic) → PR check (backstop).**
- Build hooks fast and scoped; exit 2 shows stderr to Claude; approvals at deploy.
- Measure: approval→merge time; policy findings → 0.
