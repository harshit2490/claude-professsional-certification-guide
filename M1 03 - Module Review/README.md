<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-1) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 2: CI/CD Integration and Deployment](../M1%2002%20-%20CI-CD%20Integration%20and%20Deployment/README.md) |  | [Module 2 · Lesson 1: What Are Subagents?](../M2%2001%20-%20What%20Are%20Subagents/README.md) |

</div>

---

# Module 1 Review — Production Integration, Reliability & Knowledge Grounding

> 📝 Exam-prep review (my summary, not a course lesson). Answers for the lesson questions come from the lessons; the others come from the official docs and articles the course links, so read those for full detail.

---

<a id="key-topics"></a>

### Topics Covering

> 1. [Domain study questions, answered](#questions)
> 2. [One-page cheat sheet](#cheat-sheet)
> 3. [Further reading](#reading)

---

<a id="questions"></a>

## [Domain study questions, answered](#key-topics)

### 1. Why can you get a **429** when you're under your limit?

> 📄 Source: [Rate limits](https://platform.claude.com/docs/en/api/rate-limits) · [API errors](https://platform.claude.com/docs/en/api/errors)

- Limits are enforced **continuously** (a token-bucket style), not as a fixed per-minute counter. A burst can hit the limit even if your per-minute average is under it.
- There are **separate limits** for requests, input tokens and output tokens; you can exceed one while under the others.
- Sudden traffic **ramps** can be limited too, so increase load gradually.
- Fix: honor the **`retry-after`** header, back off exponentially with jitter, and smooth bursts (or use **Batches** for offline work). Don't confuse **429** (your rate limit) with **529** (service overloaded).

### 2. How do you recover from an **interrupted stream**?

> 📄 Source: [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming)

- A stream ending isn't a message completing: only **`message_stop`** means the turn is whole (Foundations M2).
- Never act on, or save to history, a **partial `tool_use` block**. Discard the partial turn and retry from the last complete one.
- For partial text, the streaming docs describe how to resume from what you already received; check the page for the current method on your model.

### 3. How do you **stream a tool call**?

> 📘 See [M8 06 Streaming Tool Calls](../M8%2006%20-%20Streaming%20Tool%20Calls/README.md).

### 4. How do you **improve retrieval** in a RAG system?

> 📰 Source: [Contextual retrieval](https://www.anthropic.com/engineering/contextual-retrieval) · [Contextual embeddings cookbook](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide)

- **Problem:** a chunk loses its document context ("revenue grew 3%" — which company? which quarter?).
- **Contextual retrieval:** have Claude write a short **chunk-specific context** and **prepend it to each chunk** before embedding it and indexing it for **BM25** (contextual embeddings + contextual BM25).
- Combine semantic and lexical search, then **rerank**. The article reports large drops in failed retrievals from each step.
- Use **prompt caching** on the full document so generating context for every chunk stays cheap.

```text
 doc ─► chunks ─► Claude: "context for this chunk" ─► [context + chunk] ─► embeddings + BM25 index ─► hybrid search ─► rerank ─► top-k
```

### 5. How do you get Claude to **cite your own content**?

> 📄 Source: [Search results](https://platform.claude.com/docs/en/build-with-claude/search-results) · [Citations](https://platform.claude.com/docs/en/build-with-claude/citations) · [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)

- **Documents:** set `citations: {enabled: true}` on `document` content blocks; the answer comes back as several `text` blocks, the cited ones carrying a `citations` array (`cited_text`, location).
- **RAG results:** pass your retrieved passages as **search result** content blocks (with source and title), so Claude cites them like web results.
- **Reduce hallucinations:** let Claude say "I don't know", ask it to quote the source before answering, and verify claims against citations.
- **Web sources:** the web search tool with `allowed_domains` ([M1 01](../M1%2001%20-%20Web%20Search/README.md)).

---

<a id="cheat-sheet"></a>

## [One-page cheat sheet](#key-topics)

```text
 WEB SEARCH ──► server tool (no handler, no tool_result) │ type = version, name = web_search
                allowed_domains (bare, subdomains in) │ dynamic filtering on 4.6+ │ join all text blocks
                sources = web_search_tool_result (title, url) │ pause_turn → resend content, same tools
                billed per search │ not on every cloud │ error = object, not list
 CI/CD ───────► gates first │ read-only claude -p → writes as PRs (never push to main)
                sandbox: containers, network policy, short-lived scoped tokens, no prod creds
                deploy as MCP tools, ONE SERVER PER ENV (rules see server+tool, not args)
                --allowedTools + --permission-mode dontAsk (off-list = denied, never waits)
                prod release only via PreToolUse hook allow → fails closed │ rollback pre-approved + rehearsed
                agent's own identity in logs │ leading: triaged w/o paging │ lagging: DORA
 RELIABILITY ─► 429 under limit: bursts/continuous enforcement, separate RPM/ITPM/OTPM → retry-after + backoff
                interrupted stream: only message_stop = complete; discard partial tool_use
 GROUNDING ───► contextual retrieval (context + chunk → embeddings + BM25 → rerank)
                citations on documents │ search result blocks for RAG │ allow "I don't know", quote first
```

---

<a id="reading"></a>

## [Further reading](#key-topics)

| Resource | Type |
| -------- | ---- |
| [Rate limits](https://platform.claude.com/docs/en/api/rate-limits) · [API errors](https://platform.claude.com/docs/en/api/errors) | 📄 Docs |
| [Streaming messages](https://platform.claude.com/docs/en/build-with-claude/streaming) | 📄 Docs |
| [Contextual retrieval in AI systems](https://www.anthropic.com/engineering/contextual-retrieval) | 📰 Article |
| [Enhancing RAG with contextual retrieval](https://platform.claude.com/cookbook/capabilities-contextual-embeddings-guide) · [RAG guide](https://platform.claude.com/cookbook/capabilities-retrieval-augmented-generation-guide) | 📄 Cookbook |
| [Search results](https://platform.claude.com/docs/en/build-with-claude/search-results) · [Citations](https://platform.claude.com/docs/en/build-with-claude/citations) · [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) | 📄 Docs |
