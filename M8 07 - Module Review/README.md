<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-8) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 6: Streaming Tool Calls](../M8%2006%20-%20Streaming%20Tool%20Calls/README.md) |  | — |

</div>

---

# Module 8 Review — Cost & Latency Optimization at Scale

> 📝 Exam-prep review (my summary, not a course lesson). Caching and batch answers summarize the linked docs and articles; read them for detail.

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Domain study questions, answered](#questions)
> 2. [Cost and latency lever map](#levers)
> 3. [One-page cheat sheet](#cheat-sheet)
> 4. [🎓 Whole-course arc](#course-arc)
> 5. [Further reading](#reading)

---

<a id="questions"></a>

## [Domain study questions, answered](#key-topics)

| Question | Answer |
| -------- | ------ |
| How do you **cut costs** in a tool-heavy app? | Measure `usage.input_tokens`; **cache** repeated prefixes; **programmatic tool calling** for accumulated results ([M8 04](../M8%2004%20-%20Cut%20the%20Cost%20of%20Tool-Heavy%20Workflows/README.md)); right model and effort ([M8 01](../M8%2001%20-%20Choosing%20the%20Right%20Model/README.md), [M8 02](../M8%2002%20-%20Choosing%20the%20Right%20Effort%20Level/README.md)); context hygiene ([M2 07](../M2%2007%20-%20Context%20Management/README.md)). Judge **cost per completed task**, not per request |
| How do you reduce latency with **parallel tool calls**? | Handle all `tool_use` blocks, run independent ones concurrently, return all results in **one** message ([M8 05](../M8%2005%20-%20Parallel%20Tool%20Calling/README.md)) |
| How do you raise the **cache hit rate**? | Keep the prefix **byte-stable**: stable content first (tools → system → messages), volatile content (timestamps, IDs, per-user text) **after** the last breakpoint; don't reorder or edit tools mid-session; stay above the minimum length; pick **TTL** to match request spacing (5 min vs 1 h); avoid switching models/settings that split caches; verify with **`cache_read_input_tokens`**. 📰 *Prompt caching is everything* |
| When should you use **batch processing**? | **Non-urgent, high-volume** work (evals, backfills, nightly classification): Message Batches API is **asynchronous** (results within 24 h) at a **discount**; match results by **`custom_id`**. Not for anything a user is waiting on. 📄 *Batch processing* |
| How do you **cap and track spend**? | Spend caps, default model/effort, cap-request reviews, analytics ([M3 03](../M3%2003%20-%20Managing%20Spend/README.md)); Claude Tag org + channel limits ([M5 08](../M5%2008%20-%20Claude%20Tag%20Admin%20Guide/README.md)) |
| How do you choose a **model and effort level**? | Eval from Haiku up; cheapest shippable; effort from default ±1; effort before model; reset effort when switching ([M8 01](../M8%2001%20-%20Choosing%20the%20Right%20Model/README.md)–[03](../M8%2003%20-%20What%20Is%20Thinking/README.md)) |
| How does **context** affect performance and cost? | Everything is re-sent per turn; most tokens are context you didn't write; JIT, compaction, caching, memory ([M2 07](../M2%2007%20-%20Context%20Management/README.md), [M2 08](../M2%2008%20-%20How%20Context%20Affects%20Performance%20and%20Cost/README.md)) |

---

<a id="levers"></a>

## [Cost and latency lever map](#key-topics)

| Symptom | Lever | Kind |
| ------- | ----- | ---- |
| Same big prefix re-sent | **Prompt caching** | Free win |
| Tool results pile up | **Programmatic tool calling**, clear old results | Free-ish |
| Over-thinking / over-working | **Lower effort** | Trade-off |
| Simple task on a big model | **Smaller model** / routing | Trade-off |
| Offline bulk work | **Batches** | Latency for cost |
| Serial independent tools | **Parallel tool calls** | Latency |
| Frozen spinner | **Streaming** | Perceived latency |
| Long sessions | Compaction, JIT context, new session | Context |

```text
 order: measure (usage tokens) → caching → context/tool-result hygiene → effort → model/routing → batch (if offline)
```

---

<a id="cheat-sheet"></a>

## [One-page cheat sheet](#key-topics)

```text
 MODEL ───────► Fable > Opus > Sonnet > Haiku │ 20–30 example eval │ Haiku upward │ cheapest shippable │ route per task
 EFFORT ──────► effort = work, model = capability │ default ±1 level │ effort before model │ reset on model switch
                --effort (one run) │ /effort (persists) │ effortLevel / CLAUDE_CODE_EFFORT_LEVEL │ frontmatter │ max session-only
                ultracode ≠ effort │ enterprise per-model caps
 THINKING ────► adaptive, no budget │ display:"summarized" │ output_config.effort │ use for trade-offs, skip classification
 TOOL COST ───► print usage.input_tokens │ cache_control on last tool (read 0.1×, write 1.25×, 1h 2×, ≥1,024 tok)
                true input = input + cache_read + cache_creation │ programmatic: code execution + allowed_callers + container id
                (no strict / disable_parallel / forced tool_choice; not Haiku 4.5) │ caching first
 PARALLEL ────► handle ALL tool_use │ run independent concurrently │ ALL results in ONE message │ is_error results
 STREAMING ───► messages.stream │ name in content_block_start │ input_json_delta │ get_final_message()
 BATCH ───────► async, discounted, ≤24h, custom_id │ offline only
```

---

<a id="course-arc"></a>

## [🎓 Whole-course arc](#key-topics)

```mermaid
graph LR
    M1["M1 · Integrate & ground<br/>web search · CI/CD"] --> M2["M2 · Architect<br/>subagents · tools · managed agents · skills"]
    M2 --> M3["M3 · Observe<br/>compliance · OTel · control bands · spend"]
    M3 --> M4["M4 · Evaluate<br/>CI evals · tool evals"]
    M4 --> M5["M5 · Guard<br/>hooks · modes · MCP · connectors · Claude Tag"]
    M5 --> M6["M6 · Respond<br/>triage · postmortems"]
    M6 --> M7["M7 · Operate fleets<br/>parallel · review · automation · governance"]
    M7 --> M8["M8 · Optimize<br/>model · effort · caching · parallel · streaming"]
```

> **The throughline:** run Claude in production like any critical system: deterministic gates around probabilistic work, evidence over impressions, least privilege by design, and every incident turned into an eval.

[⬆ Back to the Table of Contents](../README.md)

---

<a id="reading"></a>

## [Further reading](#key-topics)

| Resource | Type |
| -------- | ---- |
| [Optimizing for cost and intelligence](https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence) | 📄 Docs |
| [Cost optimization on the Claude API](https://platform.claude.com/cookbook/cost-optimization-cost-optimization) | 📄 Cookbook |
| [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | 📄 Docs |
| [Lessons from building Claude Code: Prompt caching is everything](https://claude.com/blog/lessons-from-building-claude-code-prompt-caching-is-everything) | 📰 Blog |
| [Reducing cost and improving performance with Claude Platform](https://claude.com/blog/reducing-cost-and-improving-performance-with-claude-platform) | 📰 Blog |
| [Caching, harnesses, and advisors at GitHub scale](https://claude.com/code-with-claude/session/sf-caching-harnesses-and-advisors-building-on-claude-at-github-scale) | 🎤 Talk |
| [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing) | 📄 Docs |
| [Choosing a Claude model and effort level in Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code) · [Model configuration](https://code.claude.com/docs/en/model-config) | 📰 Blog · 📄 Docs |
