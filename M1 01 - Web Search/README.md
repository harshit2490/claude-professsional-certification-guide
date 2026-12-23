<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-1) | Next → |
| :--------: | :------------------------------------: | :----: |
| — |  | [Lesson 2: CI/CD Integration and Deployment](../M1%2002%20-%20CI-CD%20Integration%20and%20Deployment/README.md) |

</div>

---

# Lesson 1 — Web Search: Answers from the Sites You Trust

> **Module 1** | Production Integration, Reliability & Knowledge Grounding · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/production-integration-reliability-and-knowledge-grounding/489366) · [▶️ YouTube](https://www.youtube.com/watch?v=JPDMo4M3kME)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [The problem: training data has a cutoff](#topic-1)
> 2. [Add the web search tool](#topic-2)
> 3. [Restrict sources with `allowed_domains`](#topic-3)
> 4. [Read the answer and its sources](#topic-4)
> 5. [The full program](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [The problem: training data has a cutoff](#key-topics)

> Claude answers from what it learned in training, so it knows nothing newer than its cutoff, or anything that was never in its training data. With the **web search tool**, Claude looks things up itself while it works on your request.

**Course scenario:** *Meridian*, a fictional engineering consultancy, cites four Canadian engineering standards by clause in a proposal. It carries professional liability if any reference is wrong, so every citation must be checked against **official sources** before the proposal goes out.

---

<a id="topic-2"></a>

## 2. [Add the web search tool](#key-topics)

> Web search is a **server tool**: it runs on Anthropic's infrastructure. You **don't write a handler** and you **don't send back a `tool_result`**.

| Field | Value | Note |
| ----- | ----- | ---- |
| `type` | e.g. `web_search_20260209` (the course's version) | Picks the tool version. **Copy the current value from the [tool reference](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-reference#anthropic-provided-tools)** |
| `name` | `web_search` | Always this |
| `allowed_domains` | List of bare domains | Optional; see next section |

- **Dynamic filtering:** on Claude 4.6+ models, `web_search_20260209` and later versions run code that **filters the results**, so only relevant content reaches the context window. Fewer tokens on search-heavy requests.
- Claude usually does **all its searching inside one request**, and your code gets back the finished answer.
- **`pause_turn`:** the API can pause a long-running turn and return `stop_reason: "pause_turn"`. Send the response's `content` back as an assistant message, with the **same `tools`**, and Claude continues.
- 💰 **Each search is billed on top of tokens.** ☁️ **Not every cloud platform offers web search** (check the platform's "features not supported" list).

```text
 your request ──► Claude ──► [server: search → filter results → search …] ──► finished answer
                     │
                     └─ stop_reason "pause_turn"? ──► resend content as assistant msg (same tools) ──► continues
```

---

<a id="topic-3"></a>

## 3. [Restrict sources with `allowed_domains`](#key-topics)

> The open web is full of forum posts and reseller sites. Meridian can stand behind **official sources only**.

- **`allowed_domains`** limits results to the sites you name.
- Write each as a **bare domain** (no `https://`). **Subdomains are included.**
- Meridian's list: the standards bodies `csagroup.org` and `cwbgroup.org`, and the governments `ontario.ca` and `canada.ca`.

```python
{"type": "web_search_20260209", "name": "web_search",
 "allowed_domains": ["csagroup.org", "cwbgroup.org", "ontario.ca", "canada.ca"]}
```

> 📚 From the docs (not the lesson): the tool also takes `blocked_domains` (use **either** it **or** `allowed_domains`, not both), `max_uses` to cap searches per request, and `user_location`.

---

<a id="topic-4"></a>

## 4. [Read the answer and its sources](#key-topics)

| Block in `response.content` | What it holds | What to do |
| --------------------------- | ------------- | ---------- |
| `text` (several of them) | Parts of the answer, with searches in between | **Join every `text` block** to get the whole answer |
| `web_search_tool_result` | One per search: the results list, each with a `title` and `url` | List them as the sources |

**Meridian's result:** of four references, **two checked out**, a **third was right except for its subclause number**, and the **fourth was wrong**.

> ⚠️ From the docs: a failed search does **not** raise an exception. The `web_search_tool_result` block's `content` becomes an error **object** (e.g. `max_uses_exceeded`) instead of a **list**, so check the type before looping.

---

<a id="topic-5"></a>

## 5. [The full program](#key-topics)

> The lesson builds this as an interactive exercise. Here is the same program written out (Python SDK).

```python
import anthropic

client = anthropic.Anthropic()

tools = [{
    "type": "web_search_20260209",           # copy the current version from the tool reference
    "name": "web_search",
    "allowed_domains": ["csagroup.org", "cwbgroup.org", "ontario.ca", "canada.ca"],
}]
messages = [{"role": "user", "content": f"{QUESTION}\n\n<excerpt>{excerpt}</excerpt>"}]

response = client.messages.create(model="claude-opus-5-5", max_tokens=16000,
                                  tools=tools, messages=messages)

while response.stop_reason == "pause_turn":   # long turn paused: hand it back to continue
    messages.append({"role": "assistant", "content": response.content})
    response = client.messages.create(model="claude-opus-5-5", max_tokens=16000,
                                      tools=tools, messages=messages)

answer = "".join(b.text for b in response.content if b.type == "text")
sources = [r for b in response.content if b.type == "web_search_tool_result"
           and isinstance(b.content, list) for r in b.content]

print(answer)
for r in sources:
    print("-", r.title, r.url)
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Web search is a **server tool** | No handler, no `tool_result` from you |
| `type` selects the version; `name` is always `web_search` | Copy `type` from the tool reference |
| Dynamic filtering (Claude 4.6+, `web_search_20260209`+) | Only relevant content enters context → fewer tokens |
| `allowed_domains`: bare domains, subdomains included | The way to ground answers in trusted sources |
| `pause_turn` → resend `content` as assistant message, same `tools` | Don't treat it as finished |
| Join **all** `text` blocks | The answer is split around the searches |
| `web_search_tool_result` → `title`, `url` per result | Your source list |
| Searches billed per use; not on every cloud platform | Cost and platform-availability questions |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Your code receives a `tool_use` for `web_search`. Should you run a search and return a `tool_result`?
<details><summary>Answer</summary>No. Web search is a server tool: it runs on Anthropic's side, and the results arrive as <code>web_search_tool_result</code> blocks in the same response.</details>

<br>

2. How do you make Claude answer only from a regulator's and a standards body's websites?
<details><summary>Answer</summary>List them in <code>allowed_domains</code> as bare domains (no <code>https://</code>). Subdomains are included.</details>

<br>

3. A response comes back with <code>stop_reason: "pause_turn"</code>. What next?
<details><summary>Answer</summary>Append the response's <code>content</code> as an assistant message and resend the request with the same <code>tools</code>. Claude continues where it paused.</details>

<br>

4. You print only <code>response.content[0].text</code> and the answer looks cut off. Why?
<details><summary>Answer</summary>The answer arrives in several <code>text</code> blocks with searches in between. Join every <code>text</code> block.</details>

<br>

5. What reduces token use on search-heavy requests, and when is it on?
<details><summary>Answer</summary>Dynamic filtering: Claude runs code that filters search results so only relevant content reaches the context window. It's on by default in <code>web_search_20260209</code> and later versions on Claude 4.6+ models.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- **One entry in `tools`**: `type` (version) + `name: "web_search"`. No handler.
- **`allowed_domains`** for trusted sources only.
- **Join all `text` blocks**; sources come from `web_search_tool_result` (`title`, `url`).
- **`pause_turn`** → resend content, same tools. Searches are billed; platform support varies.
