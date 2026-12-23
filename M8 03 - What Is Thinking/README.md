<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-8) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 2: Choosing the Right Effort Level](../M8%2002%20-%20Choosing%20the%20Right%20Effort%20Level/README.md) |  | [Lesson 4: Cut the Cost of Tool-Heavy Workflows](../M8%2004%20-%20Cut%20the%20Cost%20of%20Tool-Heavy%20Workflows/README.md) |

</div>

---

# Lesson 3 — What Is Thinking?

> **Module 8** | Cost & Latency Optimization at Scale · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/cost-and-latency-optimization-at-scale/489408) · [▶️ YouTube](https://www.youtube.com/watch?v=4SunBsMGRwA)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Extended thinking](#topic-1)
> 2. [Adaptive thinking and effort](#topic-2)
> 3. [When to use it](#topic-3)
> 4. [Thinking in action](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [Extended thinking](#key-topics)

> Failure mode: ask a multi-step question, get an immediate answer, and it's **confidently wrong**. **Extended thinking** lets Claude reason step by step (a **chain of thought**) before the final response.

- On the newest models (the course uses **Claude Opus 5**), the thinking text is **hidden** unless `thinking` includes **`"display": "summarized"`**; then a **summary** of the reasoning comes back with the answer.

---

<a id="topic-2"></a>

## 2. [Adaptive thinking and effort](#key-topics)

- On Opus 5, thinking is **adaptive and on by default**: **no token budget**; Claude decides when and how much to think.
- Control depth with **`effort`**, and ⚠️ **it goes inside `output_config`**, not next to `thinking`.

| Level | |
| ----- | - |
| `low` · `medium` · **`high`** (default on Opus 5) · `xhigh` · `max` | Defaults differ by model; some newer models default to `medium`, so check yours |

---

<a id="topic-3"></a>

## 3. [When to use it](#key-topics)

| ✅ Helps | ❌ Skip |
| ------- | ------ |
| Math, multi-step logic | Simple classification |
| Code debugging | Extraction |
| Regulatory analysis | Boilerplate |
| Trade-offs, comparing options | (adds latency and cost, no gain) |

---

<a id="topic-4"></a>

## 4. [Thinking in action](#key-topics)

> Road-trip planner out of San Francisco: two stops, weighing **weather and drive time** (a real trade-off).

```python
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},   # return reasoning summary
    output_config={"effort": "high"},                          # low | medium | high | xhigh | max
    tools=[weather_tool],
    messages=[{"role": "user",
               "content": "Plan a road trip out of San Francisco with two stops, weighing weather and drive time."}],
)
```

Output: **thinking blocks** (working through trade-offs) → **tool calls** per city → **text** recommendation.

- Production: a compliance-review agent with adaptive thinking **connects problems across sections** (e.g. a wind-load spec in section 3 conflicting with a material spec elsewhere) instead of finding them one at a time.

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Extended thinking = reason before answering | Fixes confident multi-step errors |
| Adaptive: on by default on newest models, **no budget** | `budget_tokens` is the old way |
| `display: "summarized"` to see reasoning | Hidden by default |
| `effort` **inside `output_config`** | Placement trap |
| Use for math, debugging, regulatory, trade-offs; skip for classification/extraction | Cost/latency |
| Default effort differs per model | Check before tuning |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Where does the <code>effort</code> parameter go in a Messages API request?
<details><summary>Answer</summary>Inside <code>output_config</code>, e.g. <code>output_config={"effort": "high"}</code>, not next to the <code>thinking</code> block.</details>

<br>

2. You enabled thinking but see no reasoning in the response. Why?
<details><summary>Answer</summary>On the newest models thinking text is omitted by default; add <code>"display": "summarized"</code> to the <code>thinking</code> setting.</details>

<br>

3. Should you raise thinking effort for a high-volume ticket classifier?
<details><summary>Answer</summary>No. Classification doesn't benefit; extra thinking only adds latency and cost.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Thinking = reason first. **Adaptive**, no budget; `display: "summarized"` to see it.
- **`output_config.effort`**: low → max (default varies by model).
- Use for hard trade-offs; skip for simple tasks.
