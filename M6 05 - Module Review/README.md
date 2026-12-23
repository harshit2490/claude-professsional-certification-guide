<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-6) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 4: Support Incident Postmortem](../M6%2004%20-%20Support%20Incident%20Postmortem/README.md) |  | [Module 7 · Lesson 1: Parallel Sessions](../M7%2001%20-%20Parallel%20Sessions%20and%20Subagents/README.md) |

</div>

---

# Module 6 Review — Advanced Debugging & Incident Response

> 📝 Exam-prep review (my summary, not a course lesson). The domain also covers **isolating root causes in multi-agent failures**; the course teaches that through Anthropic's published postmortems and the tool-use troubleshooting docs, summarized below. Read them for detail.

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Domain study questions, answered](#questions)
> 2. [A debugging playbook for Claude systems](#playbook)
> 3. [One-page cheat sheet](#cheat-sheet)
> 4. [Further reading](#reading)

---

<a id="questions"></a>

## [Domain study questions, answered](#key-topics)

| Question | Answer |
| -------- | ------ |
| How do you find the **root cause of a quality problem**? | Anthropic's published postmortems show quality regressions often come from **infrastructure and harness changes**, not the model weights: routing, configuration, context/caching or default changes, and bugs that hit only some requests. Lessons: **reproduce on real traffic**, slice by platform/model/config, check **what changed and when** (deploys, defaults), keep **evals that run continuously in production**, and treat user reports as signal. 📰 *Claude Code quality reports update*, *Postmortem of three recent issues* |
| How do you use Claude to **triage alerts**? | Claude Tag in the alert/escalation channel with a **standing instruction**, proactive replies, connected tools; it diagnoses and proposes, **humans approve actions** ([M6 01](../M6%2001%20-%20Triage%20On-Call%20Alerts%20and%20Diagnose%20Incidents/README.md), [M6 02](../M6%2002%20-%20Triage%20Escalations%20and%20Alert%20Only%20for%20P1/README.md)) |
| How do you write an **incident postmortem**? | Timestamped reconstruction, root cause vs contributing factors, blameless, owners on actions; customer version quantifies impact ([M6 03](../M6%2003%20-%20Draft%20the%20Incident%20Postmortem/README.md), [M6 04](../M6%2004%20-%20Support%20Incident%20Postmortem/README.md)) |
| How do you **troubleshoot a tool call**? | Start with the **definition** (Claude sees only it and the results): wrong tool → description/overlap; wrong format → schema + `input_examples`; check **`stop_reason`** (`max_tokens` can truncate a tool call, `pause_turn`, `refusal`); verify **`tool_use_id` pairing** and that **all results return in one user message**; return failures with **`is_error: true`** ([M4 02](../M4%2002%20-%20Creating%20Tools%20That%20Claude%20Picks/README.md), [M8 05](../M8%2005%20-%20Parallel%20Tool%20Calling/README.md)). 📄 *Troubleshooting tool use* |

---

<a id="playbook"></a>

## [A debugging playbook for Claude systems](#key-topics)

```text
 1 SCOPE      which surface/model/config/route? all traffic or a slice? since when?
 2 CHANGES    what deployed or changed (prompt, CLAUDE.md, skills, hooks, model, effort, caching, infra)?
 3 TRACE      per-call OTel spans / session transcript: which step failed? (model, tool, handoff, context)
 4 ISOLATE    subagent/multi-agent: did the lead's delegation prompt carry what the worker needed?
              did the worker's summary drop obstacles? was context full or compacted?
 5 REPRODUCE  rerun the failing case (fixed `from` commit / same inputs), several times (non-determinism)
 6 FIX + GATE fix the faulty part only → add the case to the eval suite → gate future changes on it
 7 COMMUNICATE blameless postmortem (engineering) + quantified review (customers)
```

Multi-agent specifics (Module 2): lost information at **handoffs** in sequential pipelines, subagents returning **summaries that hide failure output**, vague **descriptions** producing vague delegations, and runaway subagents with **no output format**.

---

<a id="cheat-sheet"></a>

## [One-page cheat sheet](#key-topics)

```text
 ON-CALL ─────► Claude Tag in channel │ connect monitoring + paging + code host │ standing instruction once
                proactive replies │ thread: what broke, why, fix │ mention on-call │ HUMAN approves rollback
                draft PR after │ routines: dashboard diff (slow problems), Monday handoff │ filter noisy feeds
 ESCALATIONS ─► severity + owner + matched tickets + team tag + draft │ ONLY P1 pings a person
                corrections → channel memory │ Claude drafts, human sends
 POSTMORTEM ──► timestamped reconstruction │ root cause vs contributing │ blameless │ owners on actions
                template + example as context │ flag uncertainty │ skill → /schedule → share
                customer review: audience, quantified impact, quotes, bounded window, internal appendix
 ROOT CAUSE ──► what changed? slice traffic │ trace steps │ check handoffs/context │ reproduce N times
                harness/infra changes cause regressions too │ fix one part → add eval
 TOOL CALLS ──► definition first │ stop_reason │ tool_use_id pairing │ all results in ONE message │ is_error
```

---

<a id="reading"></a>

## [Further reading](#key-topics)

| Resource | Type |
| -------- | ---- |
| [An update on Claude Code quality reports](https://www.anthropic.com/engineering/april-23-postmortem) | 📰 Article |
| [A postmortem of three recent issues](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues) | 📰 Article |
| [Troubleshooting tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use) | 📄 Docs |
| [Claude on call: Claude Tag as first responder for CI/CD failures](https://claude.com/blog/ai-ci-cd-on-call) | 📰 Blog |
