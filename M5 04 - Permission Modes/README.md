<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-5) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 3: Hooks as Approval Gates](../M5%2003%20-%20Hooks%20as%20Approval%20Gates/README.md) |  | [Lesson 5: Trust It](../M5%2005%20-%20Trust%20It%20-%20Verifying%20Unsupervised%20Runs/README.md) |

</div>

---

# Lesson 4 — Permission Modes

> **Module 5** | Runtime Guardrails & Production Security · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/runtime-guardrails-and-production-security/489388) · [▶️ YouTube](https://www.youtube.com/watch?v=IS6larFJBK8)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The six modes](#topic-1)
> 2. [How auto mode works](#topic-2)
> 3. [What the classifier can't do](#topic-3)
> 4. [Don't ask, for unattended runs](#topic-4)
> 5. [🎯 Exam Focus](#exam-focus)
> 6. [✅ Self-Check](#self-check)
> 7. [📌 Quick Revision](#quick-revision)

---

> Permission modes let you decide **once** what Claude may run without asking, instead of approving every action.

<a id="topic-1"></a>

## 1. [The six modes](#key-topics)

| Mode | Runs without asking | Use for |
| ---- | ------------------- | ------- |
| **Manual** | Reads only; everything else asks | Hands-on work |
| **Accept edits** | Reads, file edits, common file-system bash commands | Iterating on code you review afterwards |
| **Plan** | Reads; proposes changes, **edits nothing** (with auto mode available, auto's classifier can approve exploration commands) | Research and planning |
| **Auto** | **Everything**, with a **separate classifier model reviewing most actions** first | **Hands-off** work |
| **Don't ask** | File reads in working dirs + **pre-approved tools**; anything that would prompt is **auto-denied** | **Unattended**: CI, scheduled jobs, overnight batches |
| **Bypass permissions** | **All**, no checks (= `--dangerously-skip-permissions`) | **Only in an isolated container or VM** |

- **Shift-Tab** cycles the everyday modes: manual → accept edits → plan → auto. The **status bar** shows the current one.

---

<a id="topic-2"></a>

## 2. [How auto mode works](#key-topics)

> The classifier **guards intent**: it watches for moves that **escalate beyond what you asked for**.

| Blocks | Waves through |
| ------ | ------------- |
| Production deploys and migrations | Local edits in your project |
| Force pushes; piping downloaded code into a shell | Installing deps from your **lock file** |
| Sending sensitive data to external endpoints | Read-only requests |
| Irreversibly destroying files that **existed before the session** | Pushing to **your own branch** |

(Guardrails are evolving; check the docs for current lists.)

---

<a id="topic-3"></a>

## 3. [What the classifier can't do](#key-topics)

> It checks **intent, not correctness**. Broken auth isn't *dangerous*, so it's waved through.

```text
 AUTO MODE  ─► guards INTENT  before most actions   (is this dangerous / beyond the ask?)
 STOP HOOK  ─► guards CORRECTNESS after Claude finishes (do the tests pass? exit 2 if not)
 → pair them for hands-off work
```

---

<a id="topic-4"></a>

## 4. [Don't ask, for unattended runs](#key-topics)

- When **no human is around** (CI, scheduled jobs, batches): Claude runs only what needs no approval (reads in working dirs) **plus pre-approved tools**; anything else is **auto-denied**.
- The pipeline **keeps moving** instead of hanging on an approval nobody will give.

```bash
claude -p "Triage the failed build in out/build.log" \
  --allowedTools "Read,Grep,Bash(gh run view *)" --permission-mode dontAsk
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Six modes and what each auto-runs | Matching questions |
| **Auto** = classifier on most actions; hands-off | Interactive or supervised-hands-off |
| Classifier checks **intent, not correctness** | Pair with a **Stop hook running tests** |
| **Don't ask** = pre-approved only, rest auto-denied | CI / scheduled / unattended |
| **Bypass** only in isolated containers/VMs | Never on a workstation |
| Shift-Tab cycles manual/accept edits/plan/auto | Everyday switching |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Which mode for a nightly CI job with no human present?
<details><summary>Answer</summary>Don't ask: it runs pre-approved tools and reads, and auto-denies anything that would prompt, so the job never hangs.</details>

<br>

2. In auto mode, Claude writes a broken refactor. Does the classifier stop it?
<details><summary>Answer</summary>No. It checks intent (danger, escalation), not correctness. Add a Stop hook that runs the tests and blocks the turn on failure.</details>

<br>

3. When is bypass permissions acceptable?
<details><summary>Answer</summary>Only inside an isolated container or virtual machine.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **Manual · Accept edits · Plan · Auto · Don't ask · Bypass.**
- Auto = intent classifier → pair with a **tests Stop hook** (correctness).
- Don't ask = unattended; bypass = sandbox only.
