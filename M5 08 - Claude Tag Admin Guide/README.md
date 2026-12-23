<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 7: Connectors](../M5%2007%20-%20Connectors/README.md) |  | [Lesson 9: Multiplayer Agents](../M5%2009%20-%20Multiplayer%20Agents%20vs%20Traditional%20AI%20Tools/README.md) |

</div>

---

# Lesson 8 — Claude Tag Admin Guide

> **Module 5** | Runtime Guardrails & Production Security · 📄 Article (long reference guide) · Claude Tag is in **public beta**
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security/489392) · [Claude Tag docs](https://claude.com/docs/claude-tag/overview)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What Claude Tag is](#topic-1)
> 2. [Before you start](#topic-2)
> 3. [Six decisions, five surfaces, three scopes](#topic-3)
> 4. [Setup flow](#topic-4)
> 5. [Access: who, where, what](#topic-5)
> 6. [Identity model and credentials](#topic-6)
> 7. [PHI and data handling](#topic-7)
> 8. [Behaviour, quieting, hard boundaries, memory](#topic-8)
> 9. [Cost and limits](#topic-9)
> 10. [Audit and rollout](#topic-10)
> 11. [🎯 Exam Focus](#exam-focus)
> 12. [✅ Self-Check](#self-check)
> 13. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [What Claude Tag is](#key-topics)

> **Claude working in your team's Slack channels, with its own accounts in your tools.** People tag it like a colleague; it follows through in the thread; standing work (e.g. a Monday report) runs on its own.

- Out of the box, **anyone in the Slack workspace** can tag Claude, **with or without a Claude account**, and it answers using the team's connected tools (Drive, BigQuery, GitHub…).

---

<a id="topic-2"></a>

## 2. [Before you start](#key-topics)

| Requirement | Note |
| ----------- | ---- |
| **Team or Enterprise plan** | Not individual plans or third-party deployments |
| **Owner / Primary Owner** of the Claude org holding the pairing | Pairing is Owner-only |
| **Slack workspace admin** | Installs the app; pairing code is **single-use, expires in 15 min** |
| **Funded usage balance** | On Team, Claude Tag is silent until funded |
| **IP allowlist entry, filed early** | Services that restrict by IP need Anthropic's egress range; every service must be internet-reachable |
| **No ZDR, CMEK, or HIPAA config** (Claude Code/Cowork local) in that org | None permits Claude Tag → use a **separate Claude org** for the pairing |
| **`Scheduled tasks (Was Routines)` enabled** | Otherwise every mention gets "unavailable" |
| **One Claude org per Slack workspace/Grid** | Decide which org holds it |

---

<a id="topic-3"></a>

## 3. [Six decisions, five surfaces, three scopes](#key-topics)

**Six decisions you own:** **where** it lives (workspace, channels) · **who steers** it · **what it can touch** (repos, credentials, plugins via access bundles) · **how it behaves** (ambient vs mention-only, instructions) · **what it remembers** · **what it costs**.

| Surface | Who | Controls |
| ------- | --- | -------- |
| **Claude Tag admin page** (Org settings › Products) | Owner (Enterprise: Claude Tag admin) | Access, instructions, default model, where it operates, per-channel `Respond automatically` |
| **Usage page** (Org settings › Usage) | Owner or Admin | Org spend limit, per-channel limits, spend breakdown |
| **`Configure` link** in reply footers | Channel members in your org | That channel's switch, instructions, plugins (can be blocked) |
| **Personal connectors** (Customize › Connectors) | Each user | Their tools for their own DMs (and their own channel tasks, once allowed) |
| **Analytics page** | Dashboard viewers | Read-only spend: to date, projected, by channel, by kind of work |

**Access bundles** (connections, repo grants, domains, plugins, instructions) attach to **three scopes that inherit downward**:

```text
 Slack page (org-wide root) ─► Workspace ─► Channel      a channel sees the UNION of everything above + its own
```

| Rule | Detail |
| ---- | ------ |
| Narrower scopes **only add** | Detaching a channel bundle removes only the channel's additions |
| Same host, two credentials | **Narrowest scope's credential wins, no fallback**: a 401/403 isn't retried with a broader one |
| Instructions **concatenate** top-down | Slack → workspace → channel |
| A running thread **keeps** its skills/plugins/instructions | Connections and domain rules apply per request; **test changes in a new top-level thread** |
| Bundle on a **public channel** = open to anyone who joins | Keep **elevated credentials on private-channel scopes**; watch Slack Connect and guests |

---

<a id="topic-4"></a>

## 4. [Setup flow](#key-topics)

```text
 1 PAIR: Slack admin installs app → /invite @Claude in a guest-free channel → "@Claude connect" → paste one-time code → Pair
 2 CONNECT GITHUB: install the Claude GitHub App → choose repos (a FLOOR; the real ceiling is the app's repo selection on github.com)
 3 BUY USAGE CREDITS ($5+)   (invoiced/non-USD orgs: pick a monthly spend limit at Launch; "Unlimited" must be chosen on purpose)
 4 LAUNCH: select public channels; "Let members know" DM toggle (on by default; turn off until the pilot is solid)
 after launch: create Claude Tag's OWN accounts in other tools → API keys → add under Claude's access › Connectors
```

- **Pairing grants no one's existing access**: it creates a new Slack participant with **no access to external systems** until connections are added.
- Enterprise Grid: `@Claude connect` by an Org Owner/Admin returns a `workspace_…` code and an `enterprise_…` (whole grid) code.
- **Connection vs connector:** a **connection** is **Claude Tag's** sign-in (shared, audited under its name); a **connector** is **yours** (private, used in your DMs, and in your own channel tasks once you allow it).
- For each tool: create an email for Claude Tag, **invite it like a new hire scoped to only what it needs**, create an API key as Claude Tag, add the key. A service's first key is **on in every channel** once saved.

---

<a id="topic-5"></a>

## 5. [Access: who, where, what](#key-topics)

| # | Setting | Controls | Where |
| - | ------- | -------- | ----- |
| 1 | **Who can invoke it** | Which people | Restriction toggle: `Restrict to your organization` (Team) / `Restrict to roles with Claude Tag access` (Enterprise). **Off by default** = anyone in the workspace, incl. Slack Connect partners |
| 2 | **Where it answers** | Channels/workspaces | Each scope's enable switch, `Claude Tag version` (New/Inherit), guest setting |
| 3 | **What it can touch** | **Credentials and repos** | **Access bundles** (the only one of the three that controls credentials) |

- **Guests / Slack Connect** (`How should Claude work in channels with guests`): **`Restrict`** (default: silent) · **`Channel only`** (only what's set directly on the channel; no memory, skills, inherited access) · **`Full access`** (everything; **Owner-only**). Treat whatever it can use there as **visible to the guests / other company**.
- Grid-shared channels: answers only if **every** workspace is paired, with Slack-page settings only.
- **Reading access:** a channel's **`Claude's access` table** is the resolved answer (with an Inheritance column). Bind **one credential per host per scope** to keep it legible.
- **Advanced tab:** auto-mode **allow rules** (inherit, keep narrow) · **Environment** (network level) · **channel name rules** (blocked / auto-join patterns) · guest setting · **Channel member edits** (`Block` makes `Configure` read-only).

**Who can do what:**

| Role | Can |
| ---- | --- |
| **Owner** | Everything. **Owner-only:** org-wide switch, `Allow direct messages`, member-access restriction, pairing/disconnecting, channel name rules, `Channels Claude can search`, guest `Full access`/`Inherit` |
| **Built-in Admin** | **Can't** pair, manage bundles, or open Activity/memory; **can** set spend limits |
| **Claude Tag admin** (Enterprise custom role) | Most of the admin page: bundles, scope settings, switches, guest `Restrict`/`Channel only` |
| **Channel manager** (Enterprise) | Bundle for an assigned channel (connections/plugins only), its instructions and model |
| **Channel members** | Memory, routines, `Configure` page |

---

<a id="topic-6"></a>

## 6. [Identity model and credentials](#key-topics)

> **In channels, Claude Tag acts as itself**: the Claude app (Slack), the **Claude GitHub App** (code), and the **service accounts you provisioned** (everything else). It does **not** use the requester's access for shared work.

- ✅ Every action is **attributable to Claude Tag** (clean audit); **least privilege is decided when you connect each tool**.
- **Grant read broadly, write narrowly**: read-only across team tools on day one; write per team bundle as it earns trust.
- ⚠️ **Keep a human approver:** PRs are authored by the Claude GitHub App, so the **asker could approve their own request** (GitHub blocks only the author). **Require two approving reviews and dismiss stale approvals.**
- **DMs are the exception:** a 1:1 DM runs on the **person's own Claude account**, personal connectors, their seat. Someone without an account gets Claude Tag's identity **for a limited time** on the org's bill. **Group DMs work like a channel** (service identity, workspace + org access).
- Members' **own connectors** can serve **their own** channel requests once they allow it, recorded under **their name**.

**Credentials never reach the sandbox:**

```text
 thread task ─► isolated sandbox (one per thread, NO keys) ─► Agent Proxy (network boundary)
                                                               ├─ checks request against your rules
                                                               ├─ attaches the matching credential HERE
                                                               └─ no matching rule/domain/env setting → BLOCKED (HTTP/HTTPS only)
```

- Default environment network level: **`Trusted access`** (package registries, dev hosts). Broader access → an **organization-shared environment** from Org settings › Cloud environments (**not** claude.ai/code, which is personal).
- **Web search runs on Anthropic's servers**, outside these layers, so Claude Tag may quote a page it can't open.

---

<a id="topic-7"></a>

## 7. [PHI and data handling](#key-topics)

> ⚠️ Claude Tag (public beta) is **not HIPAA-eligible** under Anthropic's BAA. **Do not submit PHI.** Configure it so it **can't read, search or connect to** places that might hold PHI.

Recommended configuration:
- **Run as an allowlist:** turn off `Respond in all channels`, reset scopes to `Inherit`, enable only **approved channels** (per-scope switches are **Enterprise**; Team plans with possible PHI **shouldn't deploy** in that workspace). **Turn off `Allow direct messages`.**
- **Keep it out of PHI's path:** never invite it to PHI channels; it can **keyword-search public channels**, so the allowlist only works if policy keeps PHI out of public channels (else use a **separate PHI-free workspace**).
- **Never connect PHI-bearing systems** (EHR, clinical tools). **Block** risky connectors org-wide (that also blocks members' personal connectors in channels). Enterprise: `Require human review of every message` for personal connectors.
- **Review what accumulates:** memory files, Activity page, tool audit logs, published artifacts.

**Retention and deletion:** channel memory and transcripts **are retained**; deleting a memory file **doesn't delete transcripts**; no per-thread transcript deletion.

| Control | Deletes |
| ------- | ------- |
| **Disconnect workspace** | All its Claude Tag data: sessions, transcripts, memory, routines, artifacts, scopes, account links |
| **Remove a channel's scope** | That channel's transcripts, memory, routines, artifacts (not notes it saved to shared workspace memory) |
| Neither | Pages, tickets, PRs created **in your connected tools** |

---

<a id="topic-8"></a>

## 8. [Behaviour, quieting, hard boundaries, memory](#key-topics)

- **Ambient, multiplayer:** one Claude per channel, shared. A mention **guarantees** a reply but isn't required: it replies in DMs, threads it's in, and sometimes top-level when it judges it can help.
- **Quieting:** turn off **`Respond automatically`** (per channel, there's **no org-wide mention-only switch**); quiet a thread by saying so; `/remove @Claude`; commands `!mute` / `!unmute` (per thread), `!restart`, `!configure`, `!status`. A 👎 reaction **mutes that thread**; if lots of messages pile up, it **stops reading** that channel silently until mentioned.

**`Respond automatically` and muting are guidance.** Enforced boundaries:

| Enforced control | Stops |
| ---------------- | ----- |
| **Spend limit** | New work once the org or channel limit is hit |
| **Member-access toggle** | Who can use it at all |
| **Org-blocked connector** | That connector, even via members' personal connectors |
| **`Enable Claude Tag in Slack` off** | Everything, incl. DMs |
| **A scope's enable switch off** | That workspace/channel (child scopes with their own On stay on until `Inherit`) |

- **Channel instructions** (via `Configure`) outrank channel memory, e.g. *"Keep answers short and cite the dashboard you used. Only take on reporting questions for this team. Route anything about customer contracts to a human. Never touch production configs."*
- **Memory:** public channels can write to **shared workspace memory** (visible in other channels by design); a **private channel reads shared memory but writes only to its own store**. Owners can view/edit/delete memory files; members can ask Claude what it remembers.

---

<a id="topic-9"></a>

## 9. [Cost and limits](#key-topics)

- **Channel and group-DM work bill to the org's usage balance**; **1:1 DMs from connected users bill to their own seat**.
- Users **without** a Claude account get 1:1 DMs on the org bill until the first of: **7 days, $50** (or the channel default if lower), or **50 sessions**.
- Limits live on the **Usage page** (not the Claude Tag page): **org monthly limit**, **default per-channel limit**, per-channel rows. Channel spend counts toward **both**; Claude Tag **declines new work** when either is hit. Enforced at **list price**, reset monthly.
- A separate **throughput (rate) limit** can pause work; raising the spend limit doesn't clear it.
- Spend is **per channel, not per user** (Enterprise: per-user via Analytics API grouped by `claude_tag_user_id`). **Map each channel to a team** → channel limits become team budgets.
- High-volume, low-value channel? **Turn off `Respond automatically` first** (reading isn't billed; sessions are).

---

<a id="topic-10"></a>

## 10. [Audit and rollout](#key-topics)

**Activity page** (Owners): scheduled work, memory files, **hourly export of Agent Proxy network calls**. Each task's record lives in:
1. **The Slack thread** (plan, progress, result)
2. **The work itself** (posts from the Claude app; commits/PRs by the Claude GitHub App, linking back to the thread)
3. **Each tool's own audit log**, under Claude Tag's service account (personal-connector work under the member's name)
4. **Your Claude org audit log** via the **Compliance API** (admin changes, not tasks)

**Rollout in rings:** ① a pilot channel your admin team lives in → ② one team with real work and its own instructions → ③ everyone who asks. Widen only when the previous ring is **boring**.

Day-one checklist: pair → **limit to the pilot channel** (Team: blocked channel patterns) → connect GitHub + tools with **Claude Tag's own accounts** → fund + set pilot channel and org limits → decide who may use it → bind pilot access (**elevated creds on private scopes**) → write pilot instructions (maybe `Respond automatically` off) → **run one test task and confirm it in the tool's own audit log under Claude Tag's account**.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Prereqs: Team/Enterprise, Owner pairs, 15-min single-use code, funded balance, **no ZDR/CMEK/HIPAA config**, Scheduled tasks on | Separate org if needed |
| Bundles on **Slack → workspace → channel**, union downward; **narrowest credential wins, no fallback** | Inheritance questions |
| Public-channel bundle = anyone who joins → elevated creds on **private** scopes | Join policy = access control |
| Who / where / what: member toggle · scope switches · **bundles (only credentials control)** | Easy to mix up |
| **Acts as itself** (Claude app, GitHub App, service accounts); DMs use the person's account | Identity model |
| **Two approving reviews** on PRs (asker could self-approve otherwise) | Keep a human approver |
| Sandbox holds **no keys**; **Agent Proxy** attaches credentials; unmatched requests blocked | Credential isolation |
| Not HIPAA-eligible: allowlist channels, DMs off, never connect PHI systems | PHI questions |
| `Respond automatically` / mute = **guidance**; enforced = spend limit, member toggle, blocked connector, enable switches | Hard boundaries |
| Spend per **channel**; org + channel limits; Usage page; per-user only via Analytics API (Enterprise) | Cost |
| Built-in Admin can set spend limits but **can't pair or manage bundles** | Roles |
| Rollout in rings; verify first task in the tool's audit log | Adoption |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Your org uses ZDR for other Claude products. Can you pair Claude Tag?
<details><summary>Answer</summary>Not in that organization. ZDR, CMEK and the HIPAA configuration don't permit Claude Tag. Ask the account team for a separate Claude organization to hold the Slack pairing.</details>

<br>

2. The workspace bundle and a channel bundle both hold a GitHub credential. The channel one returns 403. What happens?
<details><summary>Answer</summary>The request fails. The narrowest scope's credential (the channel's) wins with no fallback to the workspace credential.</details>

<br>

3. How do you stop the person who asked Claude Tag for a PR from also approving it?
<details><summary>Answer</summary>Require two approving reviews in branch protection (and dismiss stale approvals), because GitHub only blocks the PR's author, which is the Claude GitHub App.</details>

<br>

4. Security wants a guaranteed "mention-only" posture across the org. Possible?
<details><summary>Answer</summary>Not directly: <code>Respond automatically</code> is per channel and is guidance. Enforced boundaries are the spend limit, the member-access toggle, blocked connectors and the enable switches.</details>

<br>

5. Does Claude Tag's sandbox hold API keys for connected services?
<details><summary>Answer</summary>No. Agent Proxy, at the network boundary, checks each request against your rules and attaches the credential there. Requests matching no rule are blocked.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Claude in Slack with **its own accounts**; anyone can tag it by default.
- Prereqs: Team/Enterprise, Owner, 15-min code, funded, no ZDR/CMEK/HIPAA, Scheduled tasks on.
- **Bundles** on Slack → workspace → channel; union; **narrowest credential, no fallback**; elevated creds on private scopes.
- Acts as itself; DMs = user's account; **2 PR approvals**; Agent Proxy holds keys.
- Not for PHI. Guidance vs **enforced** controls. Spend per channel on the Usage page. Roll out in rings.
