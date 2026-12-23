<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 12: Plugins](../M2%2012%20-%20Plugins/README.md) |  | [Module 3 · Lesson 1: Visibility](../M3%2001%20-%20Visibility%20-%20What%20You%20Can%20Measure/README.md) |

</div>

---

# Module 2 Review — Advanced Agent Architecture & Orchestration

> 📝 Exam-prep review (my summary, not a course lesson). Lesson questions are answered from the lessons; the others summarize the linked Anthropic articles and docs, so read those for detail.

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Domain study questions, answered](#questions)
> 2. [Choosing an architecture](#architecture)
> 3. [One-page cheat sheet](#cheat-sheet)
> 4. [Further reading](#reading)

---

<a id="questions"></a>

## [Domain study questions, answered](#key-topics)

| Question | Answer |
| -------- | ------ |
| How does a **lead agent delegate** to other agents? | Its subagents' **name + description** sit in its system prompt; the description decides when to launch **and** shapes the task prompt it writes. Give each subagent an **output format**, an **obstacles** section and **limited tools** ([M2 02](../M2%2002%20-%20Designing%20Effective%20Subagents/README.md)). Managed Agents: a **coordinator** delegates to specialists in their own contexts on a shared file system ([M2 05](../M2%2005%20-%20What%20Are%20Managed%20Agents/README.md)). Anthropic's research system uses a lead that plans and spawns parallel subagents, then synthesizes (📰 article) |
| How does an agent keep working **across context windows**? | **Compaction** (summarize to continue one conversation), **memory** (memory tool / written notes reloaded next session), **just-in-time** loading, **clearing old tool results**, and a harness that leaves **progress notes and state files** for the next window to pick up (📰 harnesses article) ([M2 07](../M2%2007%20-%20Context%20Management/README.md), [M2 08](../M2%2008%20-%20How%20Context%20Affects%20Performance%20and%20Cost/README.md)) |
| What are **Managed Agents**, how do you build one? | Agent loop hosted by Anthropic. **Agent → environment → session → events**; open the stream before the kickoff; watch `session.status_idle` + `stop_reason` ([M2 05](../M2%2005%20-%20What%20Are%20Managed%20Agents/README.md), [M2 06](../M2%2006%20-%20Building%20Your%20First%20Managed%20Agent/README.md)) |
| How do you **share a skill** across a team? | Repo `.claude/skills` · plugin + marketplace · enterprise managed settings (highest priority) ([M2 09](../M2%2009%20-%20Sharing%20Skills/README.md)) |
| When should you use a **subagent**? | When the **intermediate work doesn't matter**: research, review, custom system prompts. Not for expert personas, dependent pipelines, or test runs ([M2 03](../M2%2003%20-%20Using%20Subagents%20Effectively/README.md)) |
| How does Claude use **tools, MCP and web search**? | Client tools: Claude requests, **you execute** ([M2 04](../M2%2004%20-%20What%20Is%20Tool%20Use/README.md)). MCP: tools from a reusable server ([M5 06](../M5%2006%20-%20MCP/README.md)). Web search: **server tool**, Anthropic executes ([M1 01](../M1%2001%20-%20Web%20Search/README.md)) |
| How do you get Claude to **pick the right tool**? | Detailed descriptions, merge overlapping tools, measure with an eval ([M4 02](../M4%2002%20-%20Creating%20Tools%20That%20Claude%20Picks/README.md)) |
| How do you **check a skill** before sharing it? | skill-creator evals: with-skill vs without-skill pairs, specific feedback, iterate ([M2 10](../M2%2010%20-%20Validating%20Skills%20for%20Plugins/README.md)) |

---

<a id="architecture"></a>

## [Choosing an architecture](#key-topics)

```text
                         Who should run the agent loop?
        ┌─────────────────────────┼──────────────────────────────┐
   YOU (full control)        SDK helps                    ANTHROPIC (hosted)
   manual loop               tool runner (beta)           Managed Agents
   approvals, custom         less code, Zod/typed         long-running, file-heavy, resumable,
   logging, odd flows        schemas, still your infra    sandbox, memory, outcomes, multi-agent

   Inside any agent:  delegate exploration → SUBAGENTS │ repeatable know-how → SKILLS │ distribution → PLUGINS
   Context: just-in-time · compaction · caching · memory
```

---

<a id="cheat-sheet"></a>

## [One-page cheat sheet](#key-topics)

```text
 SUBAGENTS ──► own context, summary back │ start = system prompt + parent's task │ built-ins: general, Explore, Plan
               description → when launched + input prompt │ OUTPUT FORMAT (#1) │ Obstacles section │ least tools
               use: research, review, custom prompt │ avoid: expert personas, dependent pipelines, test runners
 TOOL USE ───► Claude requests, you execute │ name + DESCRIPTION + input_schema │ tool_use → tool_result (same id)
               tool runner (beta, all SDKs): no loop, Zod validates │ manual → runner → managed
 MANAGED ────► agent (reusable) → environment (limited net + allowed_hosts) → session → events
               STREAM BEFORE KICKOFF │ idle + stop_reason: end_turn / requires_action │ server history → reconnect
               outcomes (rubric + separate grader) │ memory store │ custom tools │ permission policies │ coordinator+specialists
 CONTEXT ────► everything per turn, full = fail │ just-in-time │ compaction (compact_20260112) │ caching │ memory tool
               re-sent every turn │ compaction = lossy, one convo │ written memory = across convos
 SKILLS ─────► repo .claude/skills │ plugin │ managed settings (override) │ strictKnownMarketplaces
               subagents don't inherit; custom preload via skills: │ skill-creator evals vs baseline
               skill advisory → hook deterministic → PR check │ exit 2 → stderr to Claude
 PLUGINS ────► one versioned install │ READ BEFORE INSTALL (your privileges) │ hooks stack, rest namespaced
               settings: agent (replaces main thread!) + status line │ manifest optional, name → /plugin:skill
```

---

<a id="reading"></a>

## [Further reading](#key-topics)

| Resource | Type |
| -------- | ---- |
| [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) | 📰 Article |
| [Multiagent orchestration](https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration) | 📄 Docs |
| [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | 📰 Article |
| [Context engineering: memory, compaction, tool clearing](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools) | 📄 Cookbook |
| [Memory and dreaming for self-learning agents](https://claude.com/code-with-claude/session/sf-memory-and-dreaming-for-self-learning-agents) | 🎤 Talk |
| [Building with Claude Managed Agents](https://claude.com/blog/building-with-claude-managed-agents) | 📰 Blog |
| [Equipping agents with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills) | 📰 Article |
