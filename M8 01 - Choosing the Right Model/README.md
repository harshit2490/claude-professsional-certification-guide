<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-8) | Next → |
| :--------: | :------------------------------------: | :----: |
| [M7 · Module Review](../M7%2009%20-%20Module%20Review/README.md) |  | [Lesson 2: Choosing the Right Effort Level](../M8%2002%20-%20Choosing%20the%20Right%20Effort%20Level/README.md) |

</div>

---

# Lesson 1 — Choosing the Right Model

> **Module 8** | Cost & Latency Optimization at Scale · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/cost-and-latency-optimization-at-scale/489406) · [▶️ YouTube](https://www.youtube.com/watch?v=UAeTSBsK71A)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The four tiers](#topic-1)
> 2. [Start with a simple evaluation](#topic-2)
> 3. [Comparing tiers side by side](#topic-3)
> 4. [Routing work to different models](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [The four tiers](#key-topics)

> Default to the smartest → **surprise bill**. Default to the cheapest → output may not hold up. Choose with the `model` parameter.

| Tier | Role | Course's current ID |
| ---- | ---- | ------------------- |
| **Fable** | Most capable, **above Opus**, higher cost: reserve for work where the extra capability pays | `claude-fable-5-1` |
| **Opus** | Most capable core family; slowest, highest cost: deep reasoning, complex analysis, multi-step coding, nuanced writing | `claude-opus-5-5` |
| **Sonnet** | **Sweet spot** of intelligence, speed, cost: most production work | `claude-sonnet-5` |
| **Haiku** | Fastest, cheapest: high-volume, low-complexity (**classification, extraction, routing**) | `claude-haiku-4-5` |

> ⚠️ IDs change often (newer versions may exist by exam time); check the models page.

---

<a id="topic-2"></a>

## 2. [Start with a simple evaluation](#key-topics)

> Before production code: **20–30 representative examples** from your real workload, scored against what "good" means for you.

```text
 run eval on HAIKU ──quality holds?──► done (big savings)
        │ no
        ▼
 run on SONNET ──holds?──► done
        │ no
        ▼
 OPUS (only when the task needs it)  → FABLE only if the extra capability is worth it
```

> 🔑 **The right model is the cheapest one whose output you'd actually ship.**

---

<a id="topic-3"></a>

## 3. [Comparing tiers side by side](#key-topics)

```python
models = ["claude-haiku-4-5", "claude-sonnet-5", "claude-opus-5-5"]
for model in models:
    response = client.messages.create(
        model=model, max_tokens=300,
        messages=[{"role": "user", "content": prompt}],
    )
    print(model, response.usage)      # input/output tokens = what you're billed on
```

- Same prompt, same `max_tokens`; only `model` changes. `response.usage` = **input and output tokens**, the basis of the bill.
- For a two-sentence definition: Opus is slowest and most polished (**wasted**); Haiku returns a competent answer, often in **under a second**. For a regulatory response, the same comparison would probably land on Opus.

---

<a id="topic-4"></a>

## 4. [Routing work to different models](#key-topics)

> In production, **route tasks to different models inside the same endpoint**.

```text
 incoming document ─► classify (HAIKU) ─┬─ client update ─► draft (SONNET)
                                        └─ RFP response ──► draft (OPUS)
 one queue, three models, picked per task
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Fable > Opus > Sonnet > Haiku: roles | Tier matching |
| Eval of **20–30 real examples** before production | Evidence, not defaults |
| Run **from Haiku upward**; stop at the cheapest shippable | Cost discipline |
| `response.usage` = billed tokens | Measure |
| **Route per task** (classify Haiku, draft Sonnet, hard cases Opus) | Not one model for everything |

---

<a id="self-check"></a>

## ✅ Self-Check

1. How do you pick a model for a new high-volume classification feature?
<details><summary>Answer</summary>Build a 20–30 example eval from real traffic, run it on Haiku first, and step up only if quality doesn't hold. Choose the cheapest model whose output you'd ship.</details>

<br>

2. One endpoint handles triage, routine drafts and complex RFPs. One model or several?
<details><summary>Answer</summary>Several: route per task (e.g. Haiku to classify, Sonnet for routine drafts, Opus only for RFPs).</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Fable · Opus · Sonnet · Haiku.** Cheapest shippable wins.
- 20–30 example eval, **Haiku upward**; read `response.usage`.
- Route tasks to models within one endpoint.
