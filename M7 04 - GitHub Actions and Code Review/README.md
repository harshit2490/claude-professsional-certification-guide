<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-7) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 3: AI in the PR Review Loop](../M7%2003%20-%20AI%20in%20the%20PR%20Review%20Loop/README.md) |  | [Lesson 5: Scheduled Tasks and Headless](../M7%2005%20-%20Scheduled%20Tasks%20and%20Headless/README.md) |

</div>

---

# Lesson 4 — GitHub Actions and Code Review

> **Module 7** | Agent Fleet Operations for Software Delivery · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/agent-fleet-operations-for-software-delivery/489401) · [▶️ YouTube](https://www.youtube.com/watch?v=nVGcWczH8fk)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The managed path: Code Review](#topic-1)
> 2. [The DIY path: claude-code-action](#topic-2)
> 3. [Workflows: @claude and scheduled](#topic-3)
> 4. [Tuning with claude_args; which to use](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [The managed path: Code Review](#key-topics)

> An **Anthropic-hosted** service that reviews PRs through the **Claude GitHub app**. Nothing to build or host.

- A Claude org **Owner** enables it (Claude Code admin settings › Code review › **Allow code review**), installs the GitHub app (a GitHub org owner may need to install/link it first), **picks repos** and **when it runs**:
  - once when a PR opens · on every push · only on **`@claude review`**
- **Review agents analyze the diff against the full codebase**, then post **inline comments tagged by severity** + a **summary table in the check run**; findings are **deduplicated and ranked**.

| Will | Won't |
| ---- | ----- |
| Post ranked, deduplicated inline findings | **Approve or block** the PR (a human decides) |
| Run on Team and Enterprise plans | **Push fixes** |

- To check your fix before pushing: run **`/code-review`** locally; **`--fix`** applies its findings to your working tree.

---

<a id="topic-2"></a>

## 2. [The DIY path: claude-code-action](#key-topics)

> For jobs **beyond review**: implement changes from a comment, scheduled reports, any GitHub event.

- Setup: **`/install-github-app`** in Claude Code (needs **repo admin**): installs the app and sets the API key secret.
- Action: **`anthropics/claude-code-action@v1`**

| Input | Purpose |
| ----- | ------- |
| `anthropic_api_key` | Required for Claude API calls, unless using `claude_code_oauth_token` (subscription) or **workload identity federation** (no stored secret) |
| `github_token` | Optional; default authenticates as the installed Claude GitHub app |
| `trigger_phrase` | Listens for it in comments; default **`@claude`** |
| `use_bedrock` / `use_vertex` / `use_foundry` | Route through your cloud provider with your cloud account |
| `prompt` | Set it → **runs on the event automatically**; omit → waits for the trigger phrase |
| `claude_args` | CLI arguments passed straight to Claude Code |

---

<a id="topic-3"></a>

## 3. [Workflows: @claude and scheduled](#key-topics)

`.github/workflows/claude.yaml` (grant `id-token: write` under the job's `permissions` so the action can sign in as the app):

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    trigger_phrase: "@claude"
    claude_args: "--max-turns 5 --model claude-sonnet-5"
```

- `@claude implement the spec in the linked Linear issue` on a PR → Claude **pushes commits** and comments on what it did.
- **Scheduled rollup:** `cron` (e.g. 9:00 UTC) + a `prompt`; read the result in the **run log** (a scheduled run **doesn't post a comment** by itself). Add **`workflow_dispatch`** to trigger manually.

---

<a id="topic-4"></a>

## 4. [Tuning with claude_args; which to use](#key-topics)

| Knob | Why |
| ---- | --- |
| `--max-turns 5` | **Hard cap** on the agent loop |
| Permission mode (e.g. don't ask) | Unattended: nobody to answer prompts |
| Allowed tools | Exactly what the job needs (a report = **read-only**) |

```text
 Need PR REVIEW only?                 ──► managed Code Review (enable, inline findings, you fix + push)
 Need Claude to DO something in CI?   ──► claude-code-action (/install-github-app, @claude workflow + cron workflow, tune claude_args)
```

Start with the managed service; move to the action **the moment you need Claude to act in CI, not just comment**.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Code Review: hosted, Owner enables, picks repos + timing, full-codebase analysis | Managed path |
| Code Review **never approves/blocks, never pushes fixes** | Human decides; you fix |
| `/code-review --fix` locally | Pre-push check |
| Action for doing work in CI; `/install-github-app` (repo admin) | DIY path |
| `prompt` set = auto-run; unset = wait for `trigger_phrase` | Trigger behaviour |
| Auth: API key / OAuth token / **WIF** / cloud providers | Secrets options |
| `--max-turns`, non-prompting permission mode, minimal tools | Unattended safety |
| Scheduled runs log to the Actions run, no comment | Where results land |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Your team wants PRs reviewed automatically with no infrastructure. Which option?
<details><summary>Answer</summary>The managed Code Review service, enabled by a Claude org Owner, running on Anthropic's infrastructure via the Claude GitHub app.</details>

<br>

2. You want Claude to implement a change when someone comments on a PR. Which option, and how is it triggered?
<details><summary>Answer</summary>claude-code-action with a workflow listening for the trigger phrase (default <code>@claude</code>); with no <code>prompt</code> set it waits for the mention.</details>

<br>

3. How do you stop an unattended action run from looping too long?
<details><summary>Answer</summary>Set <code>--max-turns</code> in <code>claude_args</code> (and use a non-prompting permission mode with minimal allowed tools).</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Code Review** (managed): inline ranked findings; never approves, blocks or fixes.
- **claude-code-action** (DIY): `@claude` + cron workflows; `prompt` = auto-run; tune `claude_args` (max-turns, mode, tools).
- Start managed; switch to the action when Claude must **act**.
