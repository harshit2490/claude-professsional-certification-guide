# 🚀 Claude Certified Developer — Professional

> 💬 My study notes for the **Claude Certified Developer – Professional Prep Courses** (Anthropic Partner Academy). The course is about running Claude-powered applications and agents **in production at scale**: multi-agent orchestration, reliable integrations and retrieval, observability, evals that gate releases, runtime guardrails, incident response, coding-agent fleets, and cost and latency.
>
> 🔗 Course: [anthropic-partners.skilljar.com/path/claude-certified-developer-professional](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional)
>
> 📘 Foundations notes (assumed knowledge): [../claude-foundation/README.md](../claude-foundation/README.md)

![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Certification](https://img.shields.io/badge/Certification-Professional-4CAF50?style=for-the-badge)
![Modules](https://img.shields.io/badge/Modules-8-AD89EB?style=for-the-badge)
![Lessons](https://img.shields.io/badge/Lessons-46-FF6B6B?style=for-the-badge)
![Duration](https://img.shields.io/badge/Duration-~394_min/~6_hr_30_min_-078EFA?style=for-the-badge)

---

### The Learning Path

```mermaid
graph LR
    A["🔌 M1<br/>Integration, Reliability<br/>& Knowledge Grounding"] --> B["🧠 M2<br/>Agent Architecture<br/>& Orchestration"]
    B --> C["📈 M3<br/>Observability<br/>& Monitoring"]
    C --> D["✅ M4<br/>Evaluation<br/>Engineering"]
    D --> E["🛡️ M5<br/>Runtime Guardrails<br/>& Security"]
    E --> F["🚨 M6<br/>Debugging &<br/>Incident Response"]
    F --> G["🤖 M7<br/>Agent Fleet<br/>Operations"]
    G --> H["💰 M8<br/>Cost & Latency<br/>at Scale"]
    H --> I["🎓 Certification Exam"]
```

<a id="about-exam"></a>

### About the Exam

| | |
| - | - |
| **Format** | Realistic **production scenarios** that need **analysis and trade-off judgment, not recall**, anchored to Claude (not generic LLM ops) |
| **Domains** | 8, one per course module below |
| **Who it's for** | Senior/staff engineers, platform and SRE engineers, solutions engineers who own Claude systems in production |
| **Prerequisite** | Developer – Foundations recommended (not required); Foundations-level knowledge is assumed |

**What it validates.** You can:
1. Orchestrate durable multi-agent systems and evolve architectures from production evidence
2. Keep high-volume integrations and retrieval pipelines reliable through failures, migrations and model changes
3. Instrument Claude systems and monitor for regressions, drift and cost anomalies
4. Isolate the cause of complex multi-agent failures and lead incident response
5. Build evaluation systems, calibrate LLM-as-judge evaluators, and gate releases on them
6. Reduce cost and latency at fleet scale without sacrificing quality
7. Defend tool-using agents with layered guardrails, prompt-injection defenses and least-privilege identity
8. Choose the patterns and controls for operating fleets of coding agents

**Course learning objectives.** By the end you can: send an API request, choose a model and build the agent loop by hand · make tool use reliable, responsive and cheaper · delegate to subagents that finish on time and report back clearly · package procedures as Skills and share them · steer, configure, automate and verify long Claude Code sessions, with hooks for rules that can't be skipped · choose the settings for a Claude Enterprise rollout (structure, identity, access, governance, spend, visibility) · prepare a team to work with agents as teammates.

<a id="all-modules"></a>

### Module-by-Module Breakdown

| Module | Title | Duration | What You'll Learn |
| ------ | ----- | -------- | ----------------- |
| **M1** | [Production Integration, Reliability & Knowledge Grounding](#module-1) | 13 min | Grounding answers with web search and sources; Claude in CI/CD with sandboxed, gated deployment |
| **M2** | [Advanced Agent Architecture & Orchestration](#module-2) | 109 min | Subagents, tool use, Managed Agents, context management, Skills and plugins |
| **M3** | [Observability & Production Monitoring](#module-3) | 29 min | Compliance API, OpenTelemetry, retention, metric control bands, spend governance |
| **M4** | [Evaluation Engineering & Quality Assurance](#module-4) | 14 min | Evals as CI gates; designing and measuring tools Claude picks correctly |
| **M5** | [Runtime Guardrails & Production Security](#module-5) | 79 min | Hooks, approval gates, permission modes, verifying unsupervised runs, MCP, connectors, Claude Tag, agent identity |
| **M6** | [Advanced Debugging & Incident Response](#module-6) | 40 min | Alert and escalation triage with Claude, incident postmortems |
| **M7** | [Agent Fleet Operations for Software Delivery](#module-7) | 52 min | Parallel sessions, feedback loops, AI PR review, GitHub Actions, scheduled and headless runs, governance |
| **M8** | [Cost & Latency Optimization at Scale](#module-8) | 58 min | Model and effort choice, thinking, cutting tool-heavy cost, parallel tool calls, streaming tool calls |

> 🎬 = video lesson with an article version · 📄 = article lesson. Each module ends with a **Module Review** chapter: my exam-prep summary plus the course's study questions and extra resources for that exam domain (not a course lesson).

---

</br>

# 📑 Table of Contents

<a id="module-1"></a>

## 🎬 [Module 1 — Production Integration, Reliability & Knowledge Grounding](#all-modules)

> ⏱ 13 min · [🎬 Open Module 1](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/production-integration-reliability-and-knowledge-grounding)

| # | Lesson | Type | Key Concepts |
| - | ------ | ---- | ------------ |
| 1 | [Web Search: Answers from the sites you trust](./M1%2001%20-%20Web%20Search/README.md) | 🎬 | Web search server tool, Allowed domains, Sources and citations |
| 2 | [CI/CD Integration and Deployment](./M1%2002%20-%20CI-CD%20Integration%20and%20Deployment/README.md) | 📄 | `claude -p` in pipelines, Sandboxed agent jobs, Deploy via MCP, Rehearsed rollback, Per-environment gates |
| 3 | [Module Review](./M1%2003%20-%20Module%20Review/README.md) | 📝 | Rate limits & 429s, Interrupted streams, RAG and contextual retrieval, Citations |

---

<a id="module-2"></a>

## 🎬 [Module 2 — Advanced Agent Architecture & Orchestration](#all-modules)

> ⏱ 109 min · [🎬 Open Module 2](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration)

| # | Lesson | Type | Key Concepts |
| - | ------ | ---- | ------------ |
| 1 | [What Are Subagents?](./M2%2001%20-%20What%20Are%20Subagents/README.md) | 🎬 | Isolated context window, Summary back to main thread, Built-in vs custom subagents |
| 2 | [Designing Effective Subagents](./M2%2002%20-%20Designing%20Effective%20Subagents/README.md) | 🎬 | Description shapes the task prompt, Output format, Reporting obstacles, Limiting tool access |
| 3 | [Using Subagents Effectively](./M2%2003%20-%20Using%20Subagents%20Effectively/README.md) | 🎬 | Research and review wins, When subagents hurt, The decision rule |
| 4 | [What Is Tool Use?](./M2%2004%20-%20What%20Is%20Tool%20Use/README.md) | 🎬 | Tool definitions, Letting Claude pick, Tool runner, Wrapping existing code |
| 5 | [What Are Managed Agents?](./M2%2005%20-%20What%20Are%20Managed%20Agents/README.md) | 🎬 | Hosted agent loop, Three worked examples, Building blocks |
| 6 | [Building Your First Managed Agent](./M2%2006%20-%20Building%20Your%20First%20Managed%20Agent/README.md) | 🎬 | Four primitives (agent, environment, session, events), Stream-then-send, Trade-offs |
| 7 | [Context Management](./M2%2007%20-%20Context%20Management/README.md) | 🎬 | Just-in-time context, Server-side compaction, Prompt caching, Memory tool |
| 8 | [How Context Affects Performance and Cost](./M2%2008%20-%20How%20Context%20Affects%20Performance%20and%20Cost/README.md) | 📄 | Parametric memory vs context, Filling the window, Compaction, Written memory |
| 9 | [Sharing Skills](./M2%2009%20-%20Sharing%20Skills/README.md) | 🎬 | Repo-committed skills, Plugin distribution, Enterprise managed settings, Skills and subagents |
| 10 | [Validating Skills for Plugins](./M2%2010%20-%20Validating%20Skills%20for%20Plugins/README.md) | 📄 | Skill eval system, Iterating on a skill |
| 11 | [Skills as Institutional Knowledge](./M2%2011%20-%20Skills%20as%20Institutional%20Knowledge/README.md) | 📄 | Skill rollout, Governance, Measurement, Hooks as build-time guardrails |
| 12 | [Plugins](./M2%2012%20-%20Plugins/README.md) | 🎬 | Team marketplaces, Read before you install, Manifest and packaging |
| 13 | [Module Review](./M2%2013%20-%20Module%20Review/README.md) | 📝 | Multi-agent research system, Long-running harnesses, Orchestration patterns |

---

<a id="module-3"></a>

## 🎬 [Module 3 — Observability & Production Monitoring](#all-modules)

> ⏱ 29 min · [🎬 Open Module 3](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/observability-and-production-monitoring)

| # | Lesson | Type | Key Concepts |
| - | ------ | ---- | ------------ |
| 1 | [Visibility: What You Can Measure](./M3%2001%20-%20Visibility%20-%20What%20You%20Can%20Measure/README.md) | 📄 | Compliance API, OpenTelemetry, Retention |
| 2 | [Closing the Loop on Metrics](./M3%2002%20-%20Closing%20the%20Loop%20on%20Metrics/README.md) | 📄 | Control bands, Metrics that pick the next piece of work |
| 3 | [Managing Spend](./M3%2003%20-%20Managing%20Spend/README.md) | 📄 | Billing model, Spend settings, Review before raising limits, Reading spend |
| 4 | [Module Review](./M3%2004%20-%20Module%20Review/README.md) | 📝 | OTel tracing for the API and Agent SDK, Claude Code monitoring |

---

<a id="module-4"></a>

## 🎬 [Module 4 — Evaluation Engineering & Quality Assurance](#all-modules)

> ⏱ 14 min · [🎬 Open Module 4](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/evaluation-engineering-and-quality-assurance)

| # | Lesson | Type | Key Concepts |
| - | ------ | ---- | ------------ |
| 1 | [Continuous Evals in CI](./M4%2001%20-%20Continuous%20Evals%20in%20CI/README.md) | 📄 | Evals as release gates, Governance, Measurement |
| 2 | [Creating Tools That Claude Picks](./M4%2002%20-%20Creating%20Tools%20That%20Claude%20Picks/README.md) | 🎬 | Detailed descriptions, Merge overlapping tools, Measure with an eval, Fix only the part at fault |
| 3 | [Module Review](./M4%2003%20-%20Module%20Review/README.md) | 📝 | Drift in production, Non-deterministic agent evals, Tool evaluation |

---

<a id="module-5"></a>

## 🎬 [Module 5 — Runtime Guardrails & Production Security](#all-modules)

> ⏱ 79 min · [🎬 Open Module 5](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security)

| # | Lesson | Type | Key Concepts |
| - | ------ | ---- | ------------ |
| 1 | [Hooks (Claude Code 101)](./M5%2001%20-%20Hooks%20-%20Claude%20Code%20101/README.md) | 🎬 | Why hooks, How they work, Blocking with PreToolUse, Sharing hooks |
| 2 | [Hooks](./M5%2002%20-%20Hooks/README.md) | 🎬 | Hook events, JSON decisions, Exit codes, Redact instead of block, State across compaction |
| 3 | [Hooks as Approval Gates](./M5%2003%20-%20Hooks%20as%20Approval%20Gates/README.md) | 📄 | Approval gates, Managed settings for regulated enterprises |
| 4 | [Permission Modes](./M5%2004%20-%20Permission%20Modes/README.md) | 🎬 | Six modes, Auto-mode classifier, dontAsk for unattended runs |
| 5 | [Trust It: Verifying Unsupervised Runs](./M5%2005%20-%20Trust%20It%20-%20Verifying%20Unsupervised%20Runs/README.md) | 🎬 | Diff over summary, Tests as a gate, Cold second opinion |
| 6 | [MCP](./M5%2006%20-%20MCP/README.md) | 🎬 | Tools vs skills vs MCP, Connecting servers, Filtering tools |
| 7 | [Connectors](./M5%2007%20-%20Connectors/README.md) | 📄 | Three gates, Enterprise-managed authorization, Read vs write access |
| 8 | [Claude Tag Admin Guide](./M5%2008%20-%20Claude%20Tag%20Admin%20Guide/README.md) | 📄 | Six admin decisions, Five surfaces and three scopes, Slack + GitHub setup, Accounts for Claude |
| 9 | [Multiplayer Agents vs Traditional AI Tools](./M5%2009%20-%20Multiplayer%20Agents%20vs%20Traditional%20AI%20Tools/README.md) | 📄 | What a multiplayer agent is made of, Tool vs teammate |
| 10 | [Module Review](./M5%2010%20-%20Module%20Review/README.md) | 📝 | Agent isolation, Prompt-injection defense, Containment |

---

<a id="module-6"></a>

## 🎬 [Module 6 — Advanced Debugging & Incident Response](#all-modules)

> ⏱ 40 min · [🎬 Open Module 6](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-debugging-and-incident-response)

| # | Lesson | Type | Key Concepts |
| - | ------ | ---- | ------------ |
| 1 | [Triage On-Call Alerts and Diagnose Incidents](./M6%2001%20-%20Triage%20On-Call%20Alerts%20and%20Diagnose%20Incidents/README.md) | 📄 | Alert triage, Approve rollback from the thread, Scheduled dashboard checks, On-call handoff |
| 2 | [Triage Escalations, Alert a Person Only for a P1](./M6%2002%20-%20Triage%20Escalations%20and%20Alert%20Only%20for%20P1/README.md) | 📄 | Automatic triage, Correcting severity and owner, Mention only for P1 |
| 3 | [Draft the Incident Postmortem](./M6%2003%20-%20Draft%20the%20Incident%20Postmortem/README.md) | 📄 | Cowork + plugins + connectors, The postmortem prompt |
| 4 | [Support Incident Postmortem](./M6%2004%20-%20Support%20Incident%20Postmortem/README.md) | 📄 | Support-side postmortem prompt |
| 5 | [Module Review](./M6%2005%20-%20Module%20Review/README.md) | 📝 | Root-causing quality problems, Troubleshooting tool calls |

---

<a id="module-7"></a>

## 🎬 [Module 7 — Agent Fleet Operations for Software Delivery](#all-modules)

> ⏱ 52 min · [🎬 Open Module 7](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/agent-fleet-operations-for-software-delivery)

| # | Lesson | Type | Key Concepts |
| - | ------ | ---- | ------------ |
| 1 | [Parallel Sessions and Subagents](./M7%2001%20-%20Parallel%20Sessions%20and%20Subagents/README.md) | 📄 | Running agents in parallel, Governance, Measurement |
| 2 | [Give Claude a Feedback Loop](./M7%2002%20-%20Give%20Claude%20a%20Feedback%20Loop/README.md) | 📄 | Verification loops, Verifying your work |
| 3 | [AI in the PR Review Loop](./M7%2003%20-%20AI%20in%20the%20PR%20Review%20Loop/README.md) | 📄 | Review passes, "Important" findings, Cap the nits, Do-not-report list |
| 4 | [GitHub Actions and Code Review](./M7%2004%20-%20GitHub%20Actions%20and%20Code%20Review/README.md) | 🎬 | Managed Code Review vs claude-code-action, `@claude` and scheduled workflows, `claude_args` |
| 5 | [Scheduled Tasks and Headless](./M7%2005%20-%20Scheduled%20Tasks%20and%20Headless/README.md) | 🎬 | Scheduled tasks, `claude -p`, Structured output, Sessions, Agent SDK |
| 6 | [Steering Long Sessions](./M7%2006%20-%20Steering%20Long%20Sessions/README.md) | 🎬 | Plan mode, Steering, Compact, Rewind, Goal, Loop, Worktrees |
| 7 | [Governing Customizations](./M7%2007%20-%20Governing%20Customizations/README.md) | 📄 | User vs org customizations, What they can do, Who creates them, Distribution |
| 8 | [Put Recurring Work on a Schedule](./M7%2008%20-%20Put%20Recurring%20Work%20on%20a%20Schedule/README.md) | 📄 | Setting up and managing schedules |
| 9 | [Module Review](./M7%2009%20-%20Module%20Review/README.md) | 📝 | Cloud session vs Remote Control, Dynamic workflows |

---

<a id="module-8"></a>

## 🎬 [Module 8 — Cost & Latency Optimization at Scale](#all-modules)

> ⏱ 58 min · [🎬 Open Module 8](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/cost-and-latency-optimization-at-scale)

| # | Lesson | Type | Key Concepts |
| - | ------ | ---- | ------------ |
| 1 | [Choosing the Right Model](./M8%2001%20-%20Choosing%20the%20Right%20Model/README.md) | 🎬 | Model tiers, Simple evaluation, Side-by-side comparison, Routing |
| 2 | [Choosing the Right Effort Level in Claude Code](./M8%2002%20-%20Choosing%20the%20Right%20Effort%20Level/README.md) | 📄 | Effort ≠ knowledge, When to change effort, Effort vs model |
| 3 | [What Is Thinking?](./M8%2003%20-%20What%20Is%20Thinking/README.md) | 🎬 | Extended thinking, Adaptive thinking, When to use or skip it |
| 4 | [Cut the Cost of Tool-Heavy Workflows](./M8%2004%20-%20Cut%20the%20Cost%20of%20Tool-Heavy%20Workflows/README.md) | 🎬 | Measure input tokens, Keep tool results out of context, Cache tool definitions |
| 5 | [Parallel Tool Calling: Cut the Latency](./M8%2005%20-%20Parallel%20Tool%20Calling/README.md) | 🎬 | Several tool calls per response, Return all results in one message, Error results |
| 6 | [Streaming Tool Calls: No More Frozen Spinners](./M8%2006%20-%20Streaming%20Tool%20Calls/README.md) | 🎬 | Shape of a streamed tool call, Show the tool as soon as it starts |
| 7 | [Module Review](./M8%2007%20-%20Module%20Review/README.md) | 📝 | Prompt caching hit rate, Batch processing |

---

<a id="exam-domains"></a>

# 🎯 Exam Domain Study Guide

> From the course's **Exam domain** view: the questions each domain asks, and where to study them. 📘 = my notes chapter · 📄 = official doc / Cookbook · 📰 = Anthropic article · 🎤 = talk.

<details>
<summary><b>D1 · Production Integration, Reliability & Knowledge Grounding</b></summary>

| Question | Study |
| -------- | ----- |
| Why can you get a **429** when you're under your limit? | 📄 [Rate limits](https://platform.claude.com/docs/en/api/rate-limits) · 📄 [API errors](https://platform.claude.com/docs/en/api/errors) |
| How do you recover from an **interrupted stream**? | 📄 [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming) |
| How do you **stream a tool call**? | 📘 [M8 06 Streaming Tool Calls](./M8%2006%20-%20Streaming%20Tool%20Calls/README.md) |
| How do you **improve retrieval** in a RAG system? | 📰 [Contextual retrieval](https://www.anthropic.com/engineering/contextual-retrieval) · 📄 [Contextual embeddings cookbook](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide) · 📄 [RAG cookbook](https://platform.claude.com/cookbook/capabilities-retrieval-augmented-generation-guide) |
| How do you get Claude to **cite your own content**? | 📄 [Search results](https://platform.claude.com/docs/en/build-with-claude/search-results) · 📄 [Citations](https://platform.claude.com/docs/en/build-with-claude/citations) · 📄 [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) |

</details>

<details>
<summary><b>D2 · Advanced Agent Architecture & Orchestration</b></summary>

| Question | Study |
| -------- | ----- |
| How does a **lead agent delegate** to other agents? | 📘 [M2 02](./M2%2002%20-%20Designing%20Effective%20Subagents/README.md) · 📰 [Multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) · 📄 [Multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) |
| How does an agent keep working **across context windows**? | 📰 [Harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) · 📄 [Memory, compaction, tool clearing](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools) · 🎤 [Memory and dreaming](https://claude.com/code-with-claude/session/sf-memory-and-dreaming-for-self-learning-agents) |
| What are **Managed Agents**, and how do you build one? | 📘 [M2 05](./M2%2005%20-%20What%20Are%20Managed%20Agents/README.md) · 📘 [M2 06](./M2%2006%20-%20Building%20Your%20First%20Managed%20Agent/README.md) · 📰 [Building with Managed Agents](https://claude.com/blog/building-with-claude-managed-agents) |
| How do you **share a skill** across a team? | 📘 [M2 09](./M2%2009%20-%20Sharing%20Skills/README.md) · 📰 [Equipping agents with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) |
| When should you use a **subagent**? | 📘 [M2 01](./M2%2001%20-%20What%20Are%20Subagents/README.md) · 📘 [M2 03](./M2%2003%20-%20Using%20Subagents%20Effectively/README.md) |
| How does Claude use **tools, MCP and web search**? | 📘 [M2 04](./M2%2004%20-%20What%20Is%20Tool%20Use/README.md) · 📘 [M5 06](./M5%2006%20-%20MCP/README.md) · 📘 [M1 01](./M1%2001%20-%20Web%20Search/README.md) |
| How do you get Claude to **pick the right tool**? | 📘 [M4 02](./M4%2002%20-%20Creating%20Tools%20That%20Claude%20Picks/README.md) |
| How do you **check a skill** before you share it? | 📘 [M2 10](./M2%2010%20-%20Validating%20Skills%20for%20Plugins/README.md) |

</details>

<details>
<summary><b>D3 · Observability & Production Monitoring</b></summary>

| Question | Study |
| -------- | ----- |
| How do you **trace** requests and agent runs? | 📄 [OTel for the Claude API](https://platform.claude.com/docs/en/manage-claude/opentelemetry) · 📄 [OTel tracing cookbook](https://platform.claude.com/cookbook/observability-opentelemetry-tracing) · 📰 [Agent observability](https://claude.com/resources/articles/agent-observability-on-the-claude-platform) · 📄 [Agent SDK observability](https://code.claude.com/docs/en/agent-sdk/observability) |
| How do you **monitor Claude Code usage**? | 📄 [Monitoring](https://code.claude.com/docs/en/monitoring-usage) |
| What **records** can a Claude Enterprise admin keep? | 📘 [M3 01](./M3%2001%20-%20Visibility%20-%20What%20You%20Can%20Measure/README.md) |
| How do you use **production metrics** to decide what to work on next? | 📘 [M3 02](./M3%2002%20-%20Closing%20the%20Loop%20on%20Metrics/README.md) |

</details>

<details>
<summary><b>D4 · Evaluation Engineering & Quality Assurance</b></summary>

| Question | Study |
| -------- | ----- |
| How do you catch **drift** in production? | 📄 [Evals in production: CI, batch, drift](https://academy.claude.com/courses/introduction-to-evals/evals-in-production) |
| How do you run **evals in CI**? | 📘 [M4 01](./M4%2001%20-%20Continuous%20Evals%20in%20CI/README.md) |
| How do you evaluate an agent whose **results vary** between runs? | 📰 [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) · 📰 [Infrastructure noise](https://www.anthropic.com/engineering/infrastructure-noise) |
| How do you evaluate an agent's **tools**? | 📄 [Tool evaluation cookbook](https://platform.claude.com/cookbook/tool-evaluation-tool-evaluation) · 📰 [Writing effective tools](https://www.anthropic.com/engineering/writing-tools-for-agents) |

</details>

<details>
<summary><b>D5 · Runtime Guardrails & Production Security</b></summary>

| Question | Study |
| -------- | ----- |
| How do you **isolate** an agent in production? | 📄 [Secure deployment](https://code.claude.com/docs/en/agent-sdk/secure-deployment) · 📄 [Hosting the Agent SDK](https://code.claude.com/docs/en/agent-sdk/hosting) · 📰 [How we contain Claude](https://www.anthropic.com/engineering/how-we-contain-claude) |
| How do you protect an agent from **prompt injection**? | 📄 [Mitigate jailbreaks and injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks) · 📰 [CISO's guide to agentic AI](https://claude.com/blog/ciso-guide-to-agentic-ai) |
| How do you require a **person's approval** before an action? | 📘 [M5 03](./M5%2003%20-%20Hooks%20as%20Approval%20Gates/README.md) · 📘 [M5 02](./M5%2002%20-%20Hooks/README.md) · 📘 [M5 04](./M5%2004%20-%20Permission%20Modes/README.md) · 📘 [M5 01](./M5%2001%20-%20Hooks%20-%20Claude%20Code%20101/README.md) |
| How do you control **connectors, skills and plugins** across an org? | 📘 [M7 07](./M7%2007%20-%20Governing%20Customizations/README.md) · 📘 [M5 07](./M5%2007%20-%20Connectors/README.md) |
| What changes when an agent has its **own identity and access**? | 📘 [M5 09](./M5%2009%20-%20Multiplayer%20Agents%20vs%20Traditional%20AI%20Tools/README.md) |

</details>

<details>
<summary><b>D6 · Advanced Debugging & Incident Response</b></summary>

| Question | Study |
| -------- | ----- |
| How do you find the **root cause of a quality problem**? | 📰 [Claude Code quality reports update](https://www.anthropic.com/engineering/april-23-postmortem) · 📰 [Postmortem of three recent issues](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues) |
| How do you use Claude to **triage alerts**? | 📘 [M6 01](./M6%2001%20-%20Triage%20On-Call%20Alerts%20and%20Diagnose%20Incidents/README.md) · 📘 [M6 02](./M6%2002%20-%20Triage%20Escalations%20and%20Alert%20Only%20for%20P1/README.md) |
| How do you write an **incident postmortem**? | 📘 [M6 03](./M6%2003%20-%20Draft%20the%20Incident%20Postmortem/README.md) · 📘 [M6 04](./M6%2004%20-%20Support%20Incident%20Postmortem/README.md) |
| How do you **troubleshoot a tool call**? | 📄 [Troubleshooting tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use) |

</details>

<details>
<summary><b>D7 · Agent Fleet Operations for Software Delivery</b></summary>

| Question | Study |
| -------- | ----- |
| How do you run **several coding agents at once**? | 📘 [M7 01](./M7%2001%20-%20Parallel%20Sessions%20and%20Subagents/README.md) · 📄 [Run agents in parallel](https://code.claude.com/docs/en/agents) · 📄 [Dynamic workflows cookbook](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows) |
| How do you use agents in **code review and deployment**? | 📘 [M1 02](./M1%2002%20-%20CI-CD%20Integration%20and%20Deployment/README.md) · 📘 [M7 03](./M7%2003%20-%20AI%20in%20the%20PR%20Review%20Loop/README.md) · 📘 [M7 04](./M7%2004%20-%20GitHub%20Actions%20and%20Code%20Review/README.md) |
| How do you **verify an unsupervised run**? | 📘 [M5 05](./M5%2005%20-%20Trust%20It%20-%20Verifying%20Unsupervised%20Runs/README.md) · 📘 [M7 02](./M7%2002%20-%20Give%20Claude%20a%20Feedback%20Loop/README.md) |
| Where should you run **long or scheduled tasks**? | 📄 [Cloud session vs Remote Control](https://academy.claude.com/tutorials/cloud-session-or-remote-control) · 📘 [M7 05](./M7%2005%20-%20Scheduled%20Tasks%20and%20Headless/README.md) · 📘 [M7 08](./M7%2008%20-%20Put%20Recurring%20Work%20on%20a%20Schedule/README.md) · 📘 [M5 08](./M5%2008%20-%20Claude%20Tag%20Admin%20Guide/README.md) |
| How does a team **share plugins and skills**? | 📘 [M2 12](./M2%2012%20-%20Plugins/README.md) · 📘 [M2 11](./M2%2011%20-%20Skills%20as%20Institutional%20Knowledge/README.md) |
| How do you **steer a long** Claude Code session? | 📘 [M7 06](./M7%2006%20-%20Steering%20Long%20Sessions/README.md) |

</details>

<details>
<summary><b>D8 · Cost & Latency Optimization at Scale</b></summary>

| Question | Study |
| -------- | ----- |
| How do you **cut costs** in a tool-heavy app? | 📘 [M8 04](./M8%2004%20-%20Cut%20the%20Cost%20of%20Tool-Heavy%20Workflows/README.md) · 📄 [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) · 📄 [Cost optimization cookbook](https://platform.claude.com/cookbook/cost-optimization-cost-optimization) |
| How do you reduce latency with **parallel tool calls**? | 📘 [M8 05](./M8%2005%20-%20Parallel%20Tool%20Calling/README.md) |
| How do you raise the **cache hit rate**? | 📄 [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) · 📰 [Prompt caching is everything](https://claude.com/blog/lessons-from-building-claude-code-prompt-caching-is-everything) · 📰 [Reducing cost with Claude Platform](https://claude.com/blog/reducing-cost-and-improving-performance-with-claude-platform) · 🎤 [Caching at GitHub scale](https://claude.com/code-with-claude/session/sf-caching-harnesses-and-advisors-building-on-claude-at-github-scale) |
| When should you use **batch processing**? | 📄 [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) |
| How do you **cap and track spend**? | 📘 [M3 03](./M3%2003%20-%20Managing%20Spend/README.md) |
| How do you choose a **model and effort level**? | 📘 [M8 01](./M8%2001%20-%20Choosing%20the%20Right%20Model/README.md) · 📘 [M8 03](./M8%2003%20-%20What%20Is%20Thinking/README.md) · 📘 [M8 02](./M8%2002%20-%20Choosing%20the%20Right%20Effort%20Level/README.md) |
| How does **context** affect performance and cost? | 📘 [M2 07](./M2%2007%20-%20Context%20Management/README.md) · 📘 [M2 08](./M2%2008%20-%20How%20Context%20Affects%20Performance%20and%20Cost/README.md) |

</details>

---

<a id="exam-prep"></a>

## ✅ Exam Prep Tracker

| Module | Notes Done | Domain Questions Reviewed | Extra Resources Read | Revised |
| ------ | :--------: | :-----------------------: | :------------------: | :-----: |
| M1 | ⬜ | ⬜ | ⬜ | ⬜ |
| M2 | ⬜ | ⬜ | ⬜ | ⬜ |
| M3 | ⬜ | ⬜ | ⬜ | ⬜ |
| M4 | ⬜ | ⬜ | ⬜ | ⬜ |
| M5 | ⬜ | ⬜ | ⬜ | ⬜ |
| M6 | ⬜ | ⬜ | ⬜ | ⬜ |
| M7 | ⬜ | ⬜ | ⬜ | ⬜ |
| M8 | ⬜ | ⬜ | ⬜ | ⬜ |

> ⚠️ Claude products change quickly. Check model names, parameters, beta headers and limits against `platform.claude.com/docs` and `code.claude.com/docs` before the exam.

---

<div align="center">

### 🎓 Good luck with the Professional certification!

</div>
