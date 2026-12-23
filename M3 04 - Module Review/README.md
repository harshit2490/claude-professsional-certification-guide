<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-3) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 3: Managing Spend](../M3%2003%20-%20Managing%20Spend/README.md) |  | [Module 4 · Lesson 1: Continuous Evals in CI](../M4%2001%20-%20Continuous%20Evals%20in%20CI/README.md) |

</div>

---

# Module 3 Review — Observability & Production Monitoring

> 📝 Exam-prep review (my summary, not a course lesson). Tracing answers summarize the linked official docs; read them for exact setup.

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Domain study questions, answered](#questions)
> 2. [One-page cheat sheet](#cheat-sheet)
> 3. [Further reading](#reading)

---

<a id="questions"></a>

## [Domain study questions, answered](#key-topics)

### 1. How do you **trace** requests and agent runs?

> 📄 Source: [OTel for the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry) · [Tracing cookbook](https://platform.claude.com/cookbook/observability-opentelemetry-tracing) · [Agent SDK observability](https://code.claude.com/docs/en/agent-sdk/observability)

- **OpenTelemetry** is the standard: the SDKs emit spans for API calls (model, token counts, latency); **Managed Agents sessions** can be traced too, and trace destinations can be configured for your organization.
- Propagate a **`traceparent`** so Claude calls join your app's existing traces.
- For Managed Agents, the **Console session viewer** needs no setup; use OTel when you already run an observability backend.
- The **Agent SDK** has its own OTel observability support for agents you host.

### 2. How do you **monitor Claude Code usage**?

> 📄 Source: [Monitoring](https://code.claude.com/docs/en/monitoring-usage)

- Claude Code exports **OpenTelemetry metrics and events** (usage, cost, sessions, tool decisions) to your collector, configured via env vars / managed settings. Prompt logging is **opt-in** ([M3 01](../M3%2001%20-%20Visibility%20-%20What%20You%20Can%20Measure/README.md)).

### 3. What **records** can a Claude Enterprise admin keep?

> 📘 [M3 01](../M3%2001%20-%20Visibility%20-%20What%20You%20Can%20Measure/README.md): Compliance API (content + audit events), audit logs (metadata), full data export, OTel, retention settings.

### 4. How do you use **production metrics** to decide what to work on next?

> 📘 [M3 02](../M3%2002%20-%20Closing%20the%20Loop%20on%20Metrics/README.md): control bands + deterministic detection → tiered Claude response → `intent.md` → triage → fix → eval.

### 5. (D8) How do you **cap and track spend**?

> 📘 [M3 03](../M3%2003%20-%20Managing%20Spend/README.md): spend caps + default model/effort + review cadence; dashboard, analytics chat, Analytics API, Spend Limits API.

---

<a id="cheat-sheet"></a>

## [One-page cheat sheet](#key-topics)

```text
 VISIBILITY ──► Compliance API = content + audit events (enable BEFORE rollout; route to a named SIEM reviewer)
                audit logs = metadata only │ full export = Primary Owner │ keys scoped per key at creation
                OTel = how it runs (optional) │ Cowork content via otlpContentCapture │ filter emails/paths
                retention: default indefinite │ min 30 days │ no zero │ org-wide │ deletes irreversible
                activity feed + remote transcripts 6 yrs │ local transcripts 30 days w/ HIPAA readiness
                inference hooks = allow/deny before Claude answers
 METRICS ─────► deterministic detection: 30-day hourly mean ± σ + Western Electric (4/5 > 1σ, 8 > mean)
                1σ log │ 2σ/drift read-only diagnose │ 3σ PR or pre-approved runbook only
                intent.md → triage (fix/schedule/dismiss) → fix → EVAL │ Claude Tag = on-call first responder
                leading: breach→intent.md │ lagging: merged fixes, repeat incidents
 SPEND ───────► fee + pooled tokens │ agentic costs more │ default model/effort = biggest lever
                org instructions │ skills on demand │ delete idle scheduled tasks
                cap request → symptom or mis-set cap? │ monthly review both directions
                dashboard │ analytics chat │ Analytics API (chargeback) │ Spend Limits API (sets caps)
 TRACING ─────► OpenTelemetry spans (API + Managed Agents) │ traceparent │ Agent SDK OTel │ Claude Code OTel
```

---

<a id="reading"></a>

## [Further reading](#key-topics)

| Resource | Type |
| -------- | ---- |
| [OpenTelemetry tracing for the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry) | 📄 Docs |
| [Trace Claude API requests and Managed Agents sessions](https://platform.claude.com/cookbook/observability-opentelemetry-tracing) | 📄 Cookbook |
| [Trace agents with OpenTelemetry on the Claude Platform](https://claude.com/resources/articles/agent-observability-on-the-claude-platform) | 📰 Article |
| [Observability with OpenTelemetry (Agent SDK)](https://code.claude.com/docs/en/agent-sdk/observability) | 📄 Docs |
| [Monitoring Claude Code](https://code.claude.com/docs/en/monitoring-usage) | 📄 Docs |
