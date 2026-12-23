<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 9: Multiplayer Agents](../M5%2009%20-%20Multiplayer%20Agents%20vs%20Traditional%20AI%20Tools/README.md) |  | [Module 6 · Lesson 1: Triage On-Call Alerts](../M6%2001%20-%20Triage%20On-Call%20Alerts%20and%20Diagnose%20Incidents/README.md) |

</div>

---

# Module 5 Review — Runtime Guardrails & Production Security

> 📝 Exam-prep review (my summary, not a course lesson). Isolation and prompt-injection answers summarize the linked docs and articles; read them for detail.

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Domain study questions, answered](#questions)
> 2. [Layered defense model](#layers)
> 3. [One-page cheat sheet](#cheat-sheet)
> 4. [Further reading](#reading)

---

<a id="questions"></a>

## [Domain study questions, answered](#key-topics)

| Question | Answer |
| -------- | ------ |
| How do you **isolate** an agent in production? | Run it in a **sandbox/container** with **no standing credentials**, an **egress allowlist** (OS-level sandbox, network policy), short-lived scoped tokens, and least-privilege tools; keep secrets **outside** the sandbox (proxy-injected, like Claude Tag's **Agent Proxy** or Managed Agents vaults). Managed settings: `sandbox.enabled`, `failIfUnavailable`, `allowUnsandboxedCommands: false`, credential denies ([M5 03](../M5%2003%20-%20Hooks%20as%20Approval%20Gates/README.md), [M1 02](../M1%2002%20-%20CI-CD%20Integration%20and%20Deployment/README.md)). 📄 *Securely deploying AI agents*, *Hosting the Agent SDK*; 📰 *How we contain Claude* |
| How do you protect an agent from **prompt injection**? | Treat fetched/tool content as **data, not instructions**; **limit what a steered agent can do** (least privilege, read-only connectors, tool allowlists, blocked egress); **gate consequential actions** with hooks/human approval; screen inputs; log and review. The reliable boundary is the **action**, not the prompt wording (Foundations M4). 📄 *Mitigate jailbreaks*; 📰 *CISO's guide* |
| How do you require a **person's approval** before an action? | **PreToolUse hook** returning `ask` (session user) or checking a **recorded approval** (change ticket) and denying otherwise; put non-negotiable gates in **managed settings** ([M5 03](../M5%2003%20-%20Hooks%20as%20Approval%20Gates/README.md)); permission modes ([M5 04](../M5%2004%20-%20Permission%20Modes/README.md)); Managed Agents **permission policies** ([M2 05](../M2%2005%20-%20What%20Are%20Managed%20Agents/README.md)) |
| How do you control **connectors, skills and plugins** across an org? | Connector **three gates** + read/write depth + **EMA** ([M5 07](../M5%2007%20-%20Connectors/README.md)); customizations governance ([M7 07](../M7%2007%20-%20Governing%20Customizations/README.md)); `strictKnownMarketplaces`, `allowManagedMcpServersOnly`, `allowManagedHooksOnly`, `disableSideloadFlags` |
| What changes when an agent has its **own identity and access**? | Access becomes a **team decision**, actions are **attributable** to the agent, least privilege is set per connected tool; watch **self-approval** (require 2 reviews) ([M5 08](../M5%2008%20-%20Claude%20Tag%20Admin%20Guide/README.md), [M5 09](../M5%2009%20-%20Multiplayer%20Agents%20vs%20Traditional%20AI%20Tools/README.md)) |

---

<a id="layers"></a>

## [Layered defense model](#key-topics)

```text
 ADVISORY      CLAUDE.md, skills, org instructions ............ "usually" followed
 MODE          permission modes (auto classifier = intent) ..... hands-off safety net, not correctness
 ENFORCED      PreToolUse hooks (allow / ask / deny / rewrite) .. deterministic, every call
 GATED         approval hooks + change tickets + PR reviews ..... human decision on consequential actions
 LOCKED        managed settings (managed-only rules/hooks/MCP) .. engineers can't widen
 OS / NETWORK  sandbox: egress allowlist, credential denies ...... holds even if a rule is missing
 IDENTITY      agent's own scoped accounts, proxy-held secrets .. bounded blast radius, clean audit
 VERIFY        diff review, test Stop hook, cold reviewer ....... trust unsupervised output
```

---

<a id="cheat-sheet"></a>

## [One-page cheat sheet](#key-topics)

```text
 HOOKS ───────► deterministic │ Pre (enforce) Post (format, too late to block) Stop/SubagentStop (gate done)
                SessionStart `compact` (restore state, NOT PostCompact) │ InstructionsLoaded (audit)
                exit 0 ok │ exit 2 BLOCK (stderr → Claude) │ exit 1 = NOT blocking
                JSON permissionDecision allow/deny/ask(/defer) │ updatedInput replaces WHOLE input → redact
 GATES ───────► dev allow │ staging ask │ prod approved ticket or deny │ unknown → deny │ headless ask = deny
                ask reason → person │ deny reason → Claude (include route) │ agent can't write approval records
 MANAGED ─────► deny secrets + egress tools │ allow safe loop │ disableBypass + managedRulesOnly
                sandbox (network allowlist, failIfUnavailable, no unsandboxed, credential denies)
                allowManagedHooksOnly │ allowManagedMcpServersOnly │ disableSideloadFlags │ strictKnownMarketplaces │ min version
 MODES ───────► manual │ accept edits │ plan │ auto (intent classifier) │ dontAsk (unattended) │ bypass (VM only)
                auto + tests Stop hook │ verify ∝ unsupervised: diff > summary, JSON+exit code, cold reviewer
 MCP ─────────► provider maintains │ tools=yours skills=process MCP=theirs │ mcp_servers + mcp_toolset + beta
                default_config.enabled:false + configs allowlist (read-only)
 CONNECTORS ──► org · role · member gates │ write/delete tools allow/needs approval/blocked │ member's perms
                EMA via IdP │ read-only first, write with risk-owner sign-off
 CLAUDE TAG ──► own accounts │ bundles Slack→workspace→channel, narrowest cred no fallback │ private scopes for creds
                Agent Proxy holds keys │ 2 PR approvals │ not HIPAA │ guidance vs enforced │ spend per channel
```

---

<a id="reading"></a>

## [Further reading](#key-topics)

| Resource | Type |
| -------- | ---- |
| [Securely deploying AI agents](https://code.claude.com/docs/en/agent-sdk/secure-deployment) · [Hosting the Agent SDK](https://code.claude.com/docs/en/agent-sdk/hosting) | 📄 Docs |
| [How we contain Claude across products](https://www.anthropic.com/engineering/how-we-contain-claude) | 📰 Article |
| [Mitigate jailbreaks and prompt injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks) | 📄 Docs |
| [CISO's guide to agentic AI](https://claude.com/blog/ciso-guide-to-agentic-ai) | 📰 Blog |
| [Claude Code settings reference](https://code.claude.com/docs/en/settings) · [Hooks reference](https://code.claude.com/docs/en/hooks) | 📄 Docs |
