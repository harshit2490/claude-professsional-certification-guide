<div align="center">

| ← Previous | [⬆ Back to TOC](../README.md#module-2) | Next → |
| :--------: | :------------------------------------: | :----: |
| [Lesson 3: Using Subagents Effectively](../M2%2003%20-%20Using%20Subagents%20Effectively/README.md) |  | [Lesson 5: What Are Managed Agents?](../M2%2005%20-%20What%20Are%20Managed%20Agents/README.md) |

</div>

---

# Lesson 4 — What Is Tool Use?

> **Module 2** | Advanced Agent Architecture & Orchestration · 🎬 Video + article
> [🎬 Lesson](https://anthropic-partners.skilljar.com/path/claude-certified-developer-professional/advanced-agent-architecture-and-orchestration/489371) · [▶️ YouTube](https://www.youtube.com/watch?v=Ao759wXbRc0)

---

<a id="key-topics"></a>

### Topics Covering

> 1. [What a tool is](#topic-1)
> 2. [Defining a tool](#topic-2)
> 3. [Multiple tools: the manual loop](#topic-3)
> 4. [The tool runner](#topic-4)
> 5. [Real tools wrap existing code](#topic-5)
> 6. [🎯 Exam Focus](#exam-focus)
> 7. [✅ Self-Check](#self-check)
> 8. [📌 Quick Revision](#quick-revision)

---

<a id="topic-1"></a>

## 1. [What a tool is](#key-topics)

> A **tool** is a **function you define and expose to Claude**. Claude decides when to call it. **Claude doesn't execute it; your code does.**

```text
 Claude requests a tool call ──► your code executes the function ──► result back to Claude ──► Claude continues
```

---

<a id="topic-2"></a>

## 2. [Defining a tool](#key-topics)

A JSON schema with **name**, **description**, **input schema**, passed in the request's `tools` array.

```json
{
  "name": "lookup_building_code",
  "description": "Look up a specific building code section by its identifier. Returns the full text of that code section.",
  "input_schema": {
    "type": "object",
    "properties": { "section": { "type": "string", "description": "The building code section to look up" } },
    "required": ["section"]
  }
}
```

- ⭐ The **description** is what Claude reads to decide whether to call the tool. **Vague descriptions are the #1 reason agents misfire** or ignore available tools.
- Signal: **`stop_reason: "tool_use"`** → run the tool → send a user message with a **`tool_result`** block tied to the call's **`tool_use_id`** → Claude keeps going.

---

<a id="topic-3"></a>

## 3. [Multiple tools: the manual loop](#key-topics)

> Scenario: packing for 3 days in Denver. Two tools, `get_weather` (today) and `get_forecast` (next few days). Claude maps "today" and "the next few days" to the right tool **by reading the descriptions**.

```javascript
function runTool(name, input) {           // dispatch on the tool name
  switch (name) {
    case "get_weather":  return getWeather(input.city);
    case "get_forecast": return getForecast(input.city);
  }
}

while (true) {
  const response = await client.messages.create({ model, max_tokens: 1024, messages, tools });
  if (response.stop_reason !== "tool_use") break;            // final answer

  messages.push({ role: "assistant", content: response.content });
  const toolResults = response.content
    .filter((b) => b.type === "tool_use")
    .map((b) => ({ type: "tool_result", tool_use_id: b.id, content: runTool(b.name, b.input) }));
  messages.push({ role: "user", content: toolResults });     // all results in one user message
}
```

- Claude may call both tools **in the same turn** or one after the other.
- Adding a tool = add it to the array + add a `case`.

---

<a id="topic-4"></a>

## 4. [The tool runner](#key-topics)

> Problems with the manual loop: **lots of code**, and **handwriting JSON schemas** (writing your code twice). The **tool runner** (beta, in the TypeScript, Python, Ruby, C#, Go, Java and PHP SDKs) runs the whole loop for you.

```typescript
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { z } from "zod";                                          // Zod 3.25.0+

const weatherTool = betaZodTool({
  name: "get_weather",
  description: "Get today's current weather for a city.",
  inputSchema: z.object({ city: z.string().describe("The city to check") }),
  run: async ({ city }) => getWeather(city),
});
// forecastTool defined the same way

const runner = client.beta.messages.toolRunner({
  model, max_tokens: 1024, tools: [weatherTool, forecastTool],
  messages: [{ role: "user", content: "Packing for 3 days in Denver. Weather today and the next few days?" }],
});
const finalMessage = await runner;                               // resolves after all tool calls settle
```

| Manual loop | Tool runner |
| ----------- | ----------- |
| `while` loop, stop-reason checks, push results yourself | Handled for you |
| Handwritten JSON schemas | A short **Zod** schema per tool, which also **validates Claude's input** |
| Full control (custom logging, approvals) | Less code |

---

<a id="topic-5"></a>

## 5. [Real tools wrap existing code](#key-topics)

- Production tools are **thin wrappers around functions you already have** (e.g. a compliance agent wrapping `lookup_building_code` and `search_building_code`), so the agent can cite specific code sections in each finding.

```text
 control spectrum:  manual loop (you run everything) ──► tool runner (SDK runs the loop) ──► managed agents (Anthropic runs the whole agent)
```

---

<a id="exam-focus"></a>

## 🎯 Exam Focus

| Must Know | Why It Matters / Common Trap |
| --------- | ---------------------------- |
| Claude **requests**; **your code executes** | Core mental model |
| Tool = name + description + input_schema in `tools` | Definition |
| **Description quality = #1 cause of misfires** | Fix descriptions first |
| `stop_reason: "tool_use"` → `tool_result` with matching `tool_use_id` | The loop |
| Multiple tools: dispatch on name | Adding a tool = array entry + case |
| Tool runner (beta, all SDKs): no loop, Zod schemas validate input | Less code, less control |
| Spectrum: manual → tool runner → managed agents | Who runs the loop |

---

<a id="self-check"></a>

## ✅ Self-Check

1. Claude returns <code>stop_reason: "tool_use"</code>. What does your code do?
<details><summary>Answer</summary>Append the assistant turn, run each requested tool, and send back a user message with <code>tool_result</code> blocks (each with the matching <code>tool_use_id</code>). Then call the API again.</details>

<br>

2. An agent keeps ignoring a tool that would solve the task. Most likely cause?
<details><summary>Answer</summary>A vague tool description. Claude reads the description to decide whether to call a tool.</details>

<br>

3. What does the TypeScript tool runner's Zod schema give you besides less code?
<details><summary>Answer</summary>It replaces handwritten JSON schemas and validates the input Claude sends to the tool.</details>

<br>

---

<a id="quick-revision"></a>

## 📌 Quick Revision

- Tool = **your function**, Claude picks, **you run it**.
- **name + description + input_schema**; the description drives selection.
- `tool_use` → `tool_result` (same id) → loop. Or use the **tool runner** (beta).
- Manual loop → tool runner → managed agents.
