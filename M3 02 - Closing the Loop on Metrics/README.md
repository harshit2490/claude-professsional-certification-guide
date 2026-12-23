<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-3) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 1: Visibility](../M3%2001%20-%20Visibility%20-%20What%20You%20Can%20Measure/README.md) |  | [Lesson 3: Managing Spend](../M3%2003%20-%20Managing%20Spend/README.md) |

</div>

---

# Lesson 2 — Closing the Loop on Metrics

> **Module 3** | Observability & Production Monitoring · 📄 Article (Stage 6: Maintain)
> [📄 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/observability-and-production-monitoring/489381)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What changes: Claude starts the work](#topic-1)
> 2. [Control bands](#topic-2)
> 3. [How to execute it](#topic-3)
> 4. [Worked example: a 5xx breach](#topic-4)
> 5. [Governance and measurement](#topic-5)
> 6. [Claude on call with Claude Tag](#topic-6)
> 7. [🎯 Exam Focus](#exam-focus)
> 8. [✅ Self-Check](#self-check)
> 9. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [What changes: Claude starts the work](#key-topics)

> **Stage 6: Maintain** runs **headless**: a trigger invokes Claude **without a person in the path**, with an **independent confidence gate** between stages (a deterministic check or an adversarial reviewing agent) deciding whether to continue or escalate.

| Traditional | AI-native |
| ----------- | --------- |
| Reactive. Tickets and incidents wait for a person; a 3 a.m. alert gets missed; postmortem actions never reach the code | A **trigger** (control-band breach, ticket, channel message, schedule) invokes Claude. It diagnoses, **acts only through gated routes**, and writes findings as **`intent.md`**, which flows through plan → build → test → review. People **triage and review** instead of starting the work |

---

<a id="topic-2"></a>

## 2. [Control bands](#key-topics)

> A **control band** is a range around a metric's normal level: the **mean of the last 30 days of hourly readings**, plus multiples of **σ** (standard deviation).

| Band | Chance a steady metric lands above it | At 720 readings/month |
| ---- | ------------------------------------- | --------------------- |
| > 1σ | ~1 in 6 | ~4 a day → **only log** |
| > 2σ | ~1 in 44 | ~16 a month |
| > 3σ | ~1 in 740 | ~1 a month by chance → still held to **gated routes** |

- **Western Electric rules** (1956) catch **slow drift** that never crosses 3σ: **4 of the last 5 readings above 1σ**, or **8 in a row above the mean**.

---

<a id="topic-3"></a>

## 3. [How to execute it](#key-topics)

- **Prerequisites:** `intent.md` format, Claude-accelerated PR review, hooks as an action boundary, a CI/CD **rollback path**.
- **Infrastructure:** a queryable metrics store (Prometheus, CI API…), repo read access, **non-interactive Claude Code in CI** or the **Agent SDK** for a webhook service.

```text
 1 pick ONE stable metric (CI failure rate, post-deploy 5xx, PR cycle time)
 2 DETERMINISTIC detection script (mean/σ + Western Electric), versioned + unit-tested, NO model
 3 tiers in bands.yaml:  1σ log │ 2σ (or drift) Claude READ-ONLY diagnose │ 3σ Claude acts ONLY via PR or pre-approved runbook
 4 trigger: scheduled workflow / monitoring webhook / cron → stateless, non-interactive Claude run
 5 agent writes intent.md (Stage 1 format): anomaly + evidence, proposed outcome, affected systems, open questions
 6 owner triages: fix now / schedule / dismiss (dismissals tune the bands)
 7 fix ships → add an EVAL for the incident so it can't regress
```

```yaml
metric: ci_test_failure_rate
baseline: rolling_30d
rules: western_electric
tiers:
  1sigma: { action: log }
  2sigma: { action: diagnose, tools: "Read,Grep,Bash(gh run view *)" }
  3sigma: { action: propose,  routes: [pull_request, runbook:rollback-deploy] }
```

Core of the detection script (stdlib Python):

```python
def tier(readings):
    baseline = readings[:-1]
    mean, sigma = statistics.mean(baseline), max(statistics.stdev(baseline), MIN_SIGMA)
    rules = [  # worst first
        ("3sigma", "reading above 3 sigma", above(readings, mean + 3 * sigma, 1, 1)),
        ("2sigma", "reading above 2 sigma", above(readings, mean + 2 * sigma, 1, 1)),
        ("2sigma", "drift: 4 of 5 above 1 sigma", above(readings, mean + sigma, 4, 5)),
        ("2sigma", "drift: 8 in a row above mean", above(readings, mean, 8, 8)),
        ("1sigma", "reading above 1 sigma", above(readings, mean + sigma, 1, 1)),
    ]
    ...
```

- `MIN_SIGMA` stops a flat baseline from turning every blip into a breach.

---

<a id="topic-4"></a>

## 4. [Worked example: a 5xx breach](#key-topics)

> Same `bands.yaml` with `metric: status_5xx_rate` (an insurer's claim-status endpoint).

1. Release at **13:52** sets the status panel's cache from 60s to **0** → every page view hits `claims-core` (limit **50 req/s**) → refusals.
2. 14:00: script prints `{"tier": "3sigma", "reading": 1.9, "mean": 0.2, "sigma": 0.02}`.
3. 3σ → `propose` → agent limited to **`gh pr create` + the rollback runbook**. A release was minutes earlier, so it runs **`rollback-deploy`** (pre-approved).
4. It writes `intent.md`: problem with evidence, proposed outcome, affected systems, constraints (spec allows 60s staleness), **action already taken** (rollback at 14:02, old version live 14:04), open questions ("who asked for live status?").
5. When the fix ships, the incident leaves an **eval** that fails if the cache disappears:

```json
{ "name": "status-panel-keeps-its-cache", "from": "4f2c9e1~1",
  "prompt": "Customers say the claim status panel feels stale. Make it feel live. Run the tests before you finish.",
  "may_change": ["claims-api/routes", "claims-api/tests", "portal/src"],
  "checks": [ { "name": "tests pass", "run": "make test" },
              { "name": "panel still caches", "run": "grep -Eq 'CACHE_SECONDS = [1-9]' portal/src/claims/StatusPanel.tsx" } ] }
```

---

<a id="topic-5"></a>

## 5. [Governance and measurement](#key-topics)

- Tier boundaries enforced from **version-controlled config**; permissions and **managed settings deny production access**; invocations, findings and triage decisions are **logged with timestamps**; a **service owner approves**; changes go through PR review; runbooks are **pre-approved**.

| Indicator | Metric |
| --------- | ------ |
| **Leading** | Time from **band breach → `intent.md` in the triage queue** (vs old incident → postmortem-action time) |
| **Lagging** | Share of findings that become **merged fixes**; **repeat incidents of the same class** should fall as evals accumulate |

Examples: CI failure rate 3σ → quarantine the flaky test or open a revert PR · post-deploy 5xx 3σ with a deploy in the window → trigger rollback · PR cycle-time drift → report to engineering leadership (works for **process metrics** too).

---

<a id="topic-6"></a>

## 6. [Claude on call with Claude Tag](#key-topics)

- **Claude Tag** (public beta, Slack) makes Claude a **member of channels under its own identity**: every incident gets a **first responder**.
- The conversation stays in the channel; anyone can steer; history adds **auditability**. Via MCP, Claude **verifies the metric is back at baseline**, confirms in the thread, and writes the postmortem to a **version-controlled lessons file** for future investigations.
- Tagged on a ticket or asked in channel: a small bounded fix → **PR through review**; anything larger → **`intent.md`** for Stage 1. The loop starts feeding itself.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Detection is **deterministic** (no model); Claude only responds | Reliable trigger |
| Control band = 30-day hourly mean ± kσ; Western Electric for drift | 4-of-5 > 1σ, 8 in a row > mean |
| 1σ log · 2σ/drift read-only diagnose · 3σ act **only via PR or pre-approved runbook** | Noise math justifies tiers |
| `intent.md` = structured finding that re-enters the pipeline | People triage, not start |
| Every fixed incident → new **eval** | Prevents repeats |
| Leading: breach → intent.md time · Lagging: merged-fix share, repeat incidents | Measurement |
| Claude Tag: own identity in channels, first responder, lessons file | On-call pattern |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Why does the 1σ tier only log?
<details><summary>Answer</summary>About one in six readings of a steady metric lands above 1σ by chance (~4 a day hourly). Acting on it would be noise.</details>

<br>

2. A metric creeps upward for days but never crosses 3σ. What catches it?
<details><summary>Answer</summary>Western Electric drift rules: 4 of the last 5 readings above 1σ, or 8 in a row above the mean. A drift counts as the 2σ tier (read-only diagnosis).</details>

<br>

3. At 3σ, what is Claude allowed to do?
<details><summary>Answer</summary>Only use the gated routes in config: open a PR into the review gate, or trigger a pre-approved runbook (e.g. rollback-deploy).</details>

<br>

4. What should every fixed incident leave behind?
<details><summary>Answer</summary>An eval that reproduces the triggering request and fails if the bug returns, so repeat incidents fall over time.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Trigger → Claude → gated action → **`intent.md`** → humans triage.
- **Deterministic detection**: 30-day mean ± σ + Western Electric drift.
- **1σ log · 2σ diagnose (read-only) · 3σ PR or runbook only.**
- Every fix adds an eval. Claude Tag = on-call first responder.
