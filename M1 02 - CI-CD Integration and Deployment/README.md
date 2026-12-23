<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-1) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 1: Web Search](../M1%2001%20-%20Web%20Search/README.md) |  | [Module Review](../M1%2003%20-%20Module%20Review/README.md) |

</div>

---

# Lesson 2 — CI/CD Integration and Deployment

> **Module 1** | Production Integration, Reliability & Knowledge Grounding · 📄 Article
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/production-integration-reliability-and-knowledge-grounding/489367)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What changes](#topic-1)
> 2. [Getting started](#topic-2)
> 3. [How to execute it: six steps](#topic-3)
> 4. [Worked example: one MCP server per environment](#topic-4)
> 5. [The production gate](#topic-5)
> 6. [Governance and measurement](#topic-6)
> 7. [🎯 Exam Focus](#exam-focus)
> 8. [✅ Self-Check](#self-check)
> 9. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [What changes](#key-topics)

> Run Claude Code **non-interactively in the pipeline**, **sandbox** it, expose deployment through **MCP**, and **rehearse rollback** before the agent ever needs it.

| Traditional | AI-native |
| ----------- | --------- |
| Pipelines run deterministic scripts; anything needing judgment (flaky test triage, changelog, "why did the build break?") waits for a human | Claude runs **non-interactively** for the judgment steps, in a **sandbox with scoped credentials** |
| Deploy and rollback are runbooks a human follows under pressure | Deployment tooling is exposed to the agent **through MCP**, so the workflow that wrote and tested a change can ship and roll it back, **inside per-environment gates** |

---

<a id="topic-2"></a>

## 2. [Getting started](#key-topics)

- **Prerequisites:** *AI in the PR review loop* ([M7 03](../M7%2003%20-%20AI%20in%20the%20PR%20Review%20Loop/README.md)) and *hooks as approval gates* ([M5 03](../M5%2003%20-%20Hooks%20as%20Approval%20Gates/README.md)). **The gates must exist before automation speeds anything through them.**
- **Infrastructure:**
  - A CI platform with **`claude-code-action`**, or any runner that can call **`claude -p`**
  - Model access via the API, or **Bedrock / Foundry / Vertex AI** when traffic must stay on the org's cloud agreement
  - **MCP servers** for the deployment targets
  - A **sandbox profile** for agent jobs with **no standing production credentials**

---

<a id="topic-3"></a>

## 3. [How to execute it: six steps](#key-topics)

```text
 1 READ-ONLY JUDGMENT ─► 2 WRITES BEHIND GATES ─► 3 SANDBOX ─► 4 DEPLOY AS MCP TOOLS ─► 5 TIER BY ENVIRONMENT ─► 6 REHEARSE ROLLBACK
   triage, summarize,      fix lint, docs,          containers,   deploy/status/rollback,   dev: free · staging:       one command,
   draft changelog         @claude review fixes     network       scoped per env            middle · prod: human +     exercised in
   (claude -p)             → always a PR            policy, short (an allowlist, not a       hook gate                  staging regularly
                           (no push to main)        -lived tokens shell script with creds)
```

| Step | Detail |
| ---- | ------ |
| **1. Start read-only** | `claude -p` in a pipeline job to triage a failed build, summarize a flaky test, draft the changelog |
| **2. Add writes behind existing gates** | Fix lint, update generated docs, address review comments via `@claude`. Everything arrives as a **PR through branch protection**; the agent has **no route to push to main** |
| **3. Sandbox execution** | Containers under a **network policy**, **short-lived scoped tokens**, **no production credentials by default** |
| **4. Deployment through MCP** | Deploy, status and rollback become **tools scoped per environment**, so the agent's powers are an **allowlist** |
| **5. Tier autonomy by environment** | **Dev:** deploys freely · **Staging:** in between · **Production:** the agent prepares the release, the **release manager authorizes**, and a **hook enforces** the gate |
| **6. Rollback = most rehearsed path** | A **single command** the agent can run, exercised regularly in staging. *Closing the loop on metrics* ([M3 02](../M3%2002%20-%20Closing%20the%20Loop%20on%20Metrics/README.md), Stage 6: Maintain) calls it when a **control band is breached**, so it must be proven in advance |

Read-only triage step:

```yaml
- name: Triage failed build
  if: failure()
  run: >
    claude -p "Read the build log at out/build.log. Identify the most
    likely cause, say whether the failure looks flaky or real, and write a
    three-line summary for the PR thread." >> triage.md
```

---

<a id="topic-4"></a>

## 4. [Worked example: one MCP server per environment](#key-topics)

> An insurer's claims portal. **Why one server per environment?** A rule that allows an MCP tool names the **server and the tool, not its arguments**. So a separate server per environment is the only way an allowlist can tell staging from production.

`.mcp.json` (tokens come from env vars, never inline):

```json
{
  "mcpServers": {
    "deploy-dev":     { "type": "http", "url": "https://deploy.example.com/mcp/dev",
                        "headers": { "Authorization": "Bearer ${DEPLOY_DEV_TOKEN}" } },
    "deploy-staging": { "type": "http", "url": "https://deploy.example.com/mcp/staging",
                        "headers": { "Authorization": "Bearer ${DEPLOY_STAGING_TOKEN}" } },
    "deploy-prod":    { "type": "http", "url": "https://deploy.example.com/mcp/prod",
                        "headers": { "Authorization": "Bearer ${DEPLOY_PROD_TOKEN}" } }
  }
}
```

Every server offers the same three tools:

| Tool | Input | Returns |
| ---- | ----- | ------- |
| `release` | `version` (+ a `ticket` in production) | The release ID once rollout finishes |
| `status` | — | Waits 5 min after the last release, then each endpoint's **5xx rate** over that window |
| `rollback` | — | The version that's live again |

**Staging job** (runs on push to `main`): pre-approves the **staging server's three tools only** and holds **only the staging token**, so the other two servers refuse it.

```yaml
- name: Release to staging and roll back if it is unhealthy
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    DEPLOY_STAGING_TOKEN: ${{ secrets.DEPLOY_STAGING_TOKEN }}   # no other environment's token
  run: >
    claude -p "Release version ${{ github.sha }} of the claims portal to staging,
    then call status. If the 5xx rate on any endpoint is over 1%, roll back.
    Finish with three lines for the release notes: what you released, what status
    reported, and whether you rolled back."
    --allowedTools "mcp__deploy-staging__release,mcp__deploy-staging__status,mcp__deploy-staging__rollback"
    --permission-mode dontAsk >> release-notes.md
```

- **`--permission-mode dontAsk`:** any call that would otherwise prompt is **denied**, so a tool off the list is refused and **the job never hangs waiting for an answer**.
- Tool names follow `mcp__<server>__<tool>`.

---

<a id="topic-5"></a>

## 5. [The production gate](#key-topics)

> One **`PreToolUse` hook** on the `release` tools decides per environment (written out in [M5 03 Hooks as Approval Gates](../M5%2003%20-%20Hooks%20as%20Approval%20Gates/README.md)).

| Environment | On the allowlist | What happens to `release` | Who approves |
| ----------- | ---------------- | ------------------------- | ------------ |
| **Dev** | `release`, `status`, `rollback` | Hook **allows** | Nobody |
| **Staging** | `release`, `status`, `rollback` | Hook **asks**, or allows from the pipeline on `main` | The engineer, or the approved merge |
| **Production** | `status`, `rollback` only | **Denied unless the hook allows it** | Release manager, via the **change ticket** |

**Why production fails closed:**
- In `dontAsk` mode, Claude Code still runs a call that a `PreToolUse` hook **approves**.
- `release` is **off the allowlist** in prod, so the hook's `allow` is the **only way through**.
- If the hook **fails to run**, the release is **denied**. ✅ Fail closed.
- `rollback` **stays on the allowlist**: it's a runbook approved in advance.

**Managed settings on the runner:**
- `allowManagedHooksOnly` → the hook must be defined in **managed settings**.
- `allowManagedMcpServersOnly` → the deploy servers must be on the **managed allowlist**.

---

<a id="topic-6"></a>

## 6. [Governance and measurement](#key-topics)

> **Principle: the agent may act up to the production gate and cannot pass it.**

| Control | Enforces |
| ------- | -------- |
| **Branch protection** | Anything the agent writes becomes a PR; no direct path to main |
| **Production deploy hook** | Blocks release until a **named release manager** authorizes it. Each non-interactive run uses the **agent's own identity**, so logs separate what the agent did from what the triggering engineer did |
| **Per-environment permission tiers** | How much the agent may do on the way to the gate |

| Indicator | Metric | Source |
| --------- | ------ | ------ |
| **Leading** | Share of pipeline failures **triaged without paging a human** | CI/CD pipeline logs |
| **Lagging** | **DORA** measures (deploy frequency, lead time, change failure rate, time to restore) | CI system + deployment tooling |

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Gates (PR review, approval hooks) come **before** automation | Automation accelerates whatever passes the gates |
| Start **read-only** (`claude -p` triage), then writes as PRs | Never a direct push to main |
| Sandbox: containers, network policy, short-lived scoped tokens, **no standing prod creds** | Least privilege for agent jobs |
| Deployment as **MCP tools per environment** | Allowlist rules match server + tool, **not arguments** → one server per env |
| `--allowedTools` + `--permission-mode dontAsk` | Off-list calls denied; job never waits |
| Prod: `release` off allowlist + `PreToolUse` hook allow = only path → **fails closed** | Hook failure = deny |
| `rollback` pre-approved and **rehearsed** in staging | Called automatically on control-band breach |
| Agent runs under **its own identity** | Audit separates agent actions from human trigger |
| `allowManagedHooksOnly`, `allowManagedMcpServersOnly` | Hooks and servers must come from managed settings |
| Leading: triaged-without-paging share · Lagging: DORA | Measurement questions |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Why does the example use three separate MCP servers instead of one deploy server with an `environment` argument?
<details><summary>Answer</summary>Allowlist rules name the server and the tool, not the tool's arguments. Separate servers let the permission rules (and the per-environment tokens) tell staging from production.</details>

<br>

2. A pipeline job calls a deployment tool that isn't in <code>--allowedTools</code>, with <code>--permission-mode dontAsk</code>. What happens?
<details><summary>Answer</summary>The call is denied immediately. <code>dontAsk</code> denies anything that would otherwise prompt, so the job never waits for an answer.</details>

<br>

3. How does the production gate "fail closed"?
<details><summary>Answer</summary><code>release</code> is off the production allowlist, so the only way through is a <code>PreToolUse</code> hook returning allow (after the release manager's authorization). If the hook doesn't run, the release is denied.</details>

<br>

4. Why does <code>rollback</code> stay on the production allowlist?
<details><summary>Answer</summary>It's a runbook approved in advance, rehearsed regularly in staging, and must be runnable immediately when a control band is breached.</details>

<br>

5. What's the first CI/CD job you should give Claude, and why?
<details><summary>Answer</summary>A read-only judgment step, such as triaging a failed build, summarizing a flaky test or drafting a changelog with <code>claude -p</code>. It adds value without write access; writes come later, as PRs behind existing gates.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Gates first**, then automation. Read-only `claude -p` → writes as PRs → never push to main.
- **Sandbox**: containers, network policy, short-lived scoped tokens, no prod creds.
- **Deploy via MCP, one server per environment** (rules don't see arguments).
- `--allowedTools` + **`dontAsk`**; prod `release` only via **`PreToolUse` hook** → fails closed.
- **Rollback**: pre-approved, rehearsed, one command. Measure: triaged-without-paging + **DORA**.
