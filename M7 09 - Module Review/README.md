<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-7) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 8: Put Recurring Work on a Schedule](../M7%2008%20-%20Put%20Recurring%20Work%20on%20a%20Schedule/README.md) |  | [Module 8 · Lesson 1: Choosing the Right Model](../M8%2001%20-%20Choosing%20the%20Right%20Model/README.md) |

</div>

---

# Module 7 Review — Agent Fleet Operations for Software Delivery

> 📝 Exam-prep review (my summary, not a course lesson). The cloud-session tutorial and dynamic-workflows cookbook answers summarize the linked resources.

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Domain study questions, answered](#questions)
> 2. [The AI-native delivery pipeline](#pipeline)
> 3. [One-page cheat sheet](#cheat-sheet)
> 4. [Further reading](#reading)

---

<a id="questions"></a>

## [Domain study questions, answered](#key-topics)

| Question | Answer |
| -------- | ------ |
| How do you run **several coding agents at once**? | **Parallel sessions in worktrees** (independent files), subagents for recurring jobs, permissions tuned, ceiling = review capacity ([M7 01](../M7%2001%20-%20Parallel%20Sessions%20and%20Subagents/README.md), [M7 06](../M7%2006%20-%20Steering%20Long%20Sessions/README.md)). At larger scale, **orchestrate subagents programmatically** (Agent SDK dynamic workflows) or use Managed Agents multi-agent workflows |
| How do you use agents in **code review and deployment**? | `REVIEW.md` passes + managed Code Review or claude-code-action; humans approve ([M7 03](../M7%2003%20-%20AI%20in%20the%20PR%20Review%20Loop/README.md), [M7 04](../M7%2004%20-%20GitHub%20Actions%20and%20Code%20Review/README.md)); `claude -p` in CI, deploy via per-env MCP servers behind a hook gate ([M1 02](../M1%2002%20-%20CI-CD%20Integration%20and%20Deployment/README.md)) |
| How do you **verify an unsupervised run**? | Diff over summary, tests as a Stop-hook gate, JSON result + exit code, cold reviewer ([M5 05](../M5%2005%20-%20Trust%20It%20-%20Verifying%20Unsupervised%20Runs/README.md)); feedback loop with protected tests ([M7 02](../M7%2002%20-%20Give%20Claude%20a%20Feedback%20Loop/README.md)) |
| Where should you run **long or scheduled tasks**? | **Cloud session** when it can run on Anthropic's infrastructure without your machine; **Remote Control** when it needs your local environment while you steer from elsewhere (📄 Academy tutorial). Repeat work → **cloud scheduled tasks**; your pipeline → `claude -p`; in-product → Agent SDK ([M7 05](../M7%2005%20-%20Scheduled%20Tasks%20and%20Headless/README.md)); team-channel recurring work → **Claude Tag routines** ([M7 08](../M7%2008%20-%20Put%20Recurring%20Work%20on%20a%20Schedule/README.md)) |
| How does a team **share plugins and skills**? | Plugins + team marketplace, repo `.claude/skills`, managed settings; org distribution controls and postures ([M2 12](../M2%2012%20-%20Plugins/README.md), [M2 11](../M2%2011%20-%20Skills%20as%20Institutional%20Knowledge/README.md), [M7 07](../M7%2007%20-%20Governing%20Customizations/README.md)) |
| How do you **steer a long** session? | Plan mode, directed `/compact`, rewind, `/goal`, `/loop`, worktrees ([M7 06](../M7%2006%20-%20Steering%20Long%20Sessions/README.md)) |

---

<a id="pipeline"></a>

## [The AI-native delivery pipeline](#key-topics)

```text
 Stage 1 PLAN ── intent.md / spec.md ─────────────────────────────────────────────────┐
 Stage 3 BUILD ─ plan mode → parallel sessions (worktrees) + subagents │ skills + build hooks
 Stage 4 TEST ── feedback loop (one-command checks, failing test first, test-edit block)
 REVIEW ──────── REVIEW.md passes (bugs/security/compliance) │ Code Review / claude-code-action │ human approves
 Stage 5 DEPLOY  claude -p in CI │ per-env MCP deploy tools │ PreToolUse approval gate │ rehearsed rollback
 Stage 6 MAINTAIN control bands → Claude diagnoses → intent.md → back to PLAN │ incidents → evals
 everywhere ──── CLAUDE.md + managed settings + OTel + evals on config changes
```

---

<a id="cheat-sheet"></a>

## [One-page cheat sheet](#key-topics)

```text
 PARALLEL ────► parallel sessions = full instances in WORKTREES (claude --worktree x) │ subagents = recurring helpers
                shared files → one session │ start 2–3 │ ceiling = review capacity │ tune permissions
                measure merged changes WITH rework rate
 FEEDBACK ────► one-command checks (exit non-zero) │ healthy output in CLAUDE.md │ quantifiable targets
                failing test first │ UI screenshot loop │ BLOCK TEST EDITS during fixes │ evidence = tool output
 PR REVIEW ───► REVIEW.md: bugs/security/compliance, Important vs Nit, nit cap, do-not-report
                findings don't approve/block; code owner does │ @claude fixes (action) │ repeat → CLAUDE.md
 GITHUB ──────► Code Review (managed, Owner enables, never approves/fixes) │ claude-code-action (/install-github-app)
                prompt set = auto-run │ trigger_phrase @claude │ claude_args: --max-turns, mode, tools
 AUTOMATION ──► scheduled tasks (cron/HTTP/GitHub; preview; ≥ hourly; claude/ branch) │ -p (full context)
                JSON + --json-schema → structured_output │ --resume session_id │ --bare (no discovery, API key)
                Agent SDK query()
 STEERING ────► plan mode │ /compact <focus> │ rewind (double-Esc) │ /goal (transcript-checkable) │ /loop │ .worktreeinclude
 GOVERNANCE ──► skills/plugins, projects, org instructions │ code execution + Skills toggles
                provisioning · sharing(on) · groups(off) · Publishing Off/Requires review/Open
                postures: reviewed spread · centralized · fully open
 ROUTINES ────► one message (read/look/post/when/format/empty) │ channel-owned │ !scheduled │ survive creator
```

---

<a id="reading"></a>

## [Further reading](#key-topics)

| Resource | Type |
| -------- | ---- |
| [Run agents in parallel](https://code.claude.com/docs/en/agents) | 📄 Docs |
| [Orchestrate subagents at scale with dynamic workflows](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows) | 📄 Cookbook |
| [Choose between a cloud session and Remote Control](https://academy.claude.com/tutorials/cloud-session-or-remote-control) | 📄 Academy tutorial |
| [Code Review](https://code.claude.com/docs/en/code-review) | 📄 Docs |
