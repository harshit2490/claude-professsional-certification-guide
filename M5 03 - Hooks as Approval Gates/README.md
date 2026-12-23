<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 2: Hooks](../M5%2002%20-%20Hooks/README.md) |  | [Lesson 4: Permission Modes](../M5%2004%20-%20Permission%20Modes/README.md) |

</div>

---

# Lesson 3 — Hooks as Approval Gates

> **Module 5** | Runtime Guardrails & Production Security · 📄 Article (Stage 5: Deploy)
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security/489387)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Guardrails vs approval gates](#topic-1)
> 2. [How to execute it](#topic-2)
> 3. [The release gate script](#topic-3)
> 4. [Who sees the reason](#topic-4)
> 5. [Managed settings for a regulated enterprise](#topic-5)
> 6. [Governance and measurement](#topic-6)
> 7. [🎯 Exam Focus](#exam-focus)
> 8. [✅ Self-Check](#self-check)
> 9. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Guardrails vs approval gates](#key-topics)

- In the **build** phase, hooks are **guardrails**: allow or block with **no human**.
- A hook can also **ask** (pause until the person running the session confirms) or, when the approver is **someone else** (a release manager), **look for their recorded approval and block until it exists**.
- Not deploy-specific: block edits to migrations/infra without a change ticket (build), stop edits to test files during a fix (test).
- **Prerequisites:** none. **Infrastructure:** a **written list of approvals** the change process requires.

---

<a id="topic-2"></a>

## 2. [How to execute it](#key-topics)

1. Engineering leadership + change management + compliance **list the human gates that must survive** (change sign-off, release authorization, protected-path edits).
2. The platform engineer expresses each as a **hook** that can **allow, ask or block**.
3. **Team hooks** → `.claude/settings.json` in Git. **Non-negotiable hooks** → **managed settings** owned by platform/IT, which **engineers can't switch off**.
4. **A block explains itself**: the reason **and the route to approval** appear in Claude's output.

---

<a id="topic-3"></a>

## 3. [The release gate script](#key-topics)

> Insurer portal; deployment via MCP, one server per env, each with a `release` tool ([M1 02](../M1%2002%20-%20CI-CD%20Integration%20and%20Deployment/README.md)).

```json
{ "hooks": { "PreToolUse": [ { "matcher": "mcp__deploy-.*__release",
    "hooks": [ { "type": "command",
                 "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/release-gate.sh", "args": [] } ] } ] } }
```

```bash
#!/bin/bash
# dev: allow. staging: ask. production: an approved change ticket for this version, or block.
input=$(cat)
tool=$(jq -r '.tool_name' <<<"$input")
version=$(jq -r '.tool_input.version' <<<"$input")
ticket=$(jq -r '.tool_input.ticket // empty' <<<"$input")

decide() { jq -n --arg d "$1" --arg r "$2" '{hookSpecificOutput: {hookEventName: "PreToolUse",
             permissionDecision: $d, permissionDecisionReason: $r}}'; exit 0; }

case "$tool" in
  mcp__deploy-dev__release)     decide allow "dev needs no approval" ;;
  mcp__deploy-staging__release)
    [ "$GITHUB_REF" = "refs/heads/main" ] && decide allow "pipeline release from main"
    decide ask "This ships $version to staging. Approve only if you own this release." ;;
  mcp__deploy-prod__release)
    route="Open a change ticket at https://change.example.com/new for version $version, wait for the release manager to approve it, then call release again with that ticket number."
    [[ "$ticket" =~ ^CHG-[0-9]+$ && "$version" =~ ^[0-9a-f]{7,40}$ ]] || decide deny "Production needs an approved change ticket. $route"
    if approver=$(/usr/local/bin/change-ticket show --ticket "$ticket" --format json |
        jq -er --arg v "$version" 'select(.state == "approved" and .version == $v) | .approver' 2>/dev/null); then
      decide allow "$ticket approved by $approver"
    fi
    decide deny "$ticket is not approved for version $version. $route" ;;
  *) decide deny "No release rule for $tool. Add one to release-gate.sh first." ;;   # unknown = deny
esac
```

| Detail | Why |
| ------ | --- |
| Unknown tool → **deny** | Fail closed |
| Validates ticket and version formats | No injection through inputs |
| Checks the ticket is **approved for this exact version** | Approval can't be reused |
| **Agent must have no way to write the records it reads** | Otherwise it could approve itself |
| Non-interactive run: an `ask` **can't be answered → denied** | Hence staging is allowed from the pipeline on `main` (the approved merge is the approval) |
| Limit: an engineer could set `GITHUB_REF` by hand | Only skips the prompt they'd answer themselves |

---

<a id="topic-4"></a>

## 4. [Who sees the reason](#key-topics)

| Decision | Reason shown to | So write it… |
| -------- | --------------- | ------------ |
| `ask` | **The person** | As a question for the approver |
| `deny` | **Claude** | Naming the **route to approval** for Claude to pass on |

```json
{ "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "deny",
  "permissionDecisionReason": "Production needs an approved change ticket. Open a change ticket at https://change.example.com/new for version 4f2c9e1, wait for the release manager to approve it, then call release again with that ticket number." } }
```

---

<a id="topic-5"></a>

## 5. [Managed settings for a regulated enterprise](#key-topics)

> Deployed by the platform team via **MDM or the admin console**; **engineers can't edit or override** them.

```json
{
  "permissions": {
    "deny":  ["Read(.env*)", "Read(./secrets/**)", "WebFetch", "Bash(curl *)", "Bash(wget *)"],
    "allow": ["Bash(git *)", "Bash(make build)", "Bash(make test)", "Bash(make lint)"],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true,
  "sandbox": {
    "enabled": true, "failIfUnavailable": true, "allowUnsandboxedCommands": false,
    "network": { "allowedDomains": ["git.internal.example.com", "registry.npmjs.org"] },
    "credentials": {
      "files": [ { "path": "~/.ssh", "mode": "deny" }, { "path": "~/.aws/credentials", "mode": "deny" } ],
      "envVars": [ { "name": "GITHUB_TOKEN", "mode": "deny" } ] }
  },
  "allowManagedHooksOnly": true,
  "disableSideloadFlags": true,
  "allowManagedMcpServersOnly": true,
  "strictKnownMarketplaces": [ { "source": "github", "repo": "example-corp/approved-plugins" } ],
  "requiredMinimumVersion": "2.1.193"
}
```

| Setting | Control it provides |
| ------- | ------------------- |
| `permissions.deny` | Secrets out of context; blocks network egress **through tools** |
| `permissions.allow` | Pre-approves the safe inner loop → **no prompt fatigue** |
| `disableBypassPermissionsMode` + `allowManagedPermissionRulesOnly` | **No one** (engineer, project file, CLI flag) can widen rules |
| `sandbox` + `network.allowedDomains` | **OS-level** egress allowlist: a tool-level WebFetch deny doesn't stop `curl` in a shell; the sandbox does. **Two layers, one objective** |
| `failIfUnavailable`, `allowUnsandboxedCommands: false` | Sandbox is a **precondition**: no start without it; failed commands **can't retry outside** it |
| `sandbox.credentials` | `permissions.deny` covers Claude's **file tools**, not shell reads; this blocks `~/.ssh`, `~/.aws/credentials` and strips env secrets from sandboxed commands |
| `allowManagedHooksOnly` | **Only managed hooks run**; user/project/local hooks blocked (so put the release gate **in the managed file**) |
| `disableSideloadFlags` + `strictKnownMarketplaces` | Every skill/agent/hook/MCP server came through the **approved marketplace**; sideload flags rejected |
| `allowManagedMcpServersOnly` | Tool surface = platform-owned allowlist |
| `requiredMinimumVersion` | Only an **assessed build** runs |

Treat it as a starting point: **each deny removes capability**; balance against the repo's data classification ([settings reference](https://code.claude.com/docs/en/settings)).

---

<a id="topic-6"></a>

## 6. [Governance and measurement](#key-topics)

- **Hooks are the approval gates**: enforced every time, for everyone; decisions **logged with timestamps**; the gate **defines what counts as approval**.

| Indicator | Metric |
| --------- | ------ |
| **Leading** | **Time waiting on each gate**: every hook decision goes to the **OpenTelemetry** export with timestamp + verdict |
| **Lagging** | **Gate violations reaching production**, before vs after hooks |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Hooks can allow / **ask** / deny; external approver → check a recorded approval | Approval gates |
| Team hooks in repo; **non-negotiable hooks in managed settings** | Engineers can't disable |
| `ask` reason → person; `deny` reason → Claude (include the route) | Write reasons for the reader |
| Non-interactive: unanswerable `ask` = **deny** | Design pipeline paths |
| Agent must not be able to write the approval records | Self-approval risk |
| Unknown tool → deny (fail closed) | Default |
| Tool deny ≠ shell egress block → **sandbox** network allowlist | Layered enforcement |
| `credentials` block covers shell reads of secrets | Gap in `permissions.deny` |
| `allowManagedHooksOnly` blocks project hooks too | Put gates in the managed file |
| Leading: gate wait time (OTel) · Lagging: violations in prod | Measurement |

---

<a id="self-check"></a>

## ✅ Self-Check

1. A non-interactive pipeline hits a hook that returns <code>ask</code>. What happens?
<details><summary>Answer</summary>Nobody can answer, so Claude Code denies the call. Design pipeline paths to allow or deny explicitly (e.g. allow staging from <code>main</code>).</details>

<br>

2. You deny <code>WebFetch</code> in permissions. Can Claude still reach the internet?
<details><summary>Answer</summary>Yes, through a shell command like <code>curl</code>, unless those are also denied. The OS-level sandbox network allowlist blocks egress outright.</details>

<br>

3. With <code>allowManagedHooksOnly: true</code>, does the project's <code>.claude/settings.json</code> release gate run?
<details><summary>Answer</summary>No. Only hooks defined in managed settings run, so the gate must be defined in the managed file's <code>hooks</code> block.</details>

<br>

4. Why must the production deny reason contain the route to approval?
<details><summary>Answer</summary>A deny reason is shown to Claude, which can then tell the user exactly how to get approval and retry with the ticket number.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Hooks as gates: dev **allow**, staging **ask**, prod **approved ticket or deny**; unknown → deny.
- `ask` → person; `deny` → Claude (with the route); headless `ask` = deny.
- Managed settings: locked rules, **sandbox** (network + credentials), managed hooks/MCP/marketplace only, minimum version.
- Measure gate wait time (OTel) and prod violations.
