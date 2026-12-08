---
id: webmcp
type: concept
tags: [webmcp, mcp, browser-agent, web, tool-use, security, standards]
summary: "WebMCP lets a web page expose JavaScript tools to browser agents (document.modelContext.registerTool), instead of agents scraping the DOM or a separate backend MCP server. What it is, its security model, and the Ajax analogy."
related:
  - [[mcp-tool-layer]]
  - [[mcp-vs-direct-api]]
  - [[tool-schema-design]]
  - [[tool-interface-reliability-evidence]]
  - [[prompt-injection-and-isolation]]
  - [[confirm-before-act]]
  - [[action-authority]]
  - [[assistant-agent-failure-modes]]
  - [[tool-use-design]]
  - [[references-model-context-protocol]]
  - [[mcp-tasks-long-running-tools]]
status: living
created: 2026-12-08
---

# WebMCP

**WebMCP** is a proposed browser API that lets a web page publish tools (JavaScript functions with natural-language descriptions and JSON schemas) that an AI agent in the browser can call. The page becomes, in the spec's words, like "Model Context Protocol servers that implement tools in client-side script instead of on the backend."

**Status (fetched 2026-12-08):** a Draft Community Group Report of the W3C Web Machine Learning Community Group, dated 2026-12-08, edited by Microsoft (Walderman, Dallstream) and Google (Sagar, Farolino). "It is not a W3C Standard nor is it on the W3C Standards Track." The explainer was first published 2025-08-13. Chrome's developer blog (2026-02-10) says it is "available for prototyping to early preview program participants"; I found no shipping browser version. Sources: [spec](https://webmachinelearning.github.io/webmcp/), [explainer](https://github.com/webmachinelearning/webmcp), [Chrome post](https://developer.chrome.com/blog/webmcp-epp).

## The problem it targets

Browser agents today read screenshots, DOM snapshots, and accessibility trees, then simulate clicks: "Even when agents succeed, simple operations often require multiple steps and can be slow or unreliable." A backend MCP server avoids that but causes "UI Disintermediation & Context Loss," "Replication of State & Auth," and extra developer work. The agent changes server state the open page never shows.

WebMCP's answer: the page's own code performs the action, so the UI stays in sync and the user's existing session is reused.

## The API

```js
const ctl = new AbortController();
await document.modelContext.registerTool({
  name: "filter-templates",            // 1–128 chars: alphanumerics, _ - .
  description: "Filter flyer templates by style and size",
  inputSchema: { type: "object", properties: { style: { type: "string" } } },
  annotations: { readOnlyHint: true },
  execute: async (input, { signal }) => { /* page code; update the UI */ return result; }
}, { signal: ctl.signal });           // abort → unregister
```

| Part | Purpose |
|---|---|
| `registerTool` / abort signal | Add and remove tools as page state changes; `toolchange` fires |
| `getTools` / `executeTool` | For in-page JavaScript agents; the browser's own agent reads tools through an internal "observation" instead |
| Annotations | `readOnlyHint`, `consequentialHint` (e.g. booking, money transfer), `untrustedContentHint` |
| `exposedTo` / `fromOrigins` | Cross-origin sharing; both sides must opt in |
| Permissions Policy `tools` | Default `'self'`; cross-origin iframes need `allow="tools"` |

A declarative form-based version (tools generated from `<form>`) is being explored but "is not part of the specification at this time."

## Why not just use MCP

The authors considered it and declined: MCP "lacks native web concepts like origins, standard browser permissions, DOM integration," and tying a web API to a fast-moving protocol risks stability. WebMCP shares MCP's vocabulary (tools, schemas, annotations) but is its own API. It is meant to "complement, not replace" backend MCP.

| | Backend MCP server | WebMCP |
|---|---|---|
| Runs | On a server | In the open page |
| Auth | Separate (OAuth, keys) | The user's browser session |
| UI | Not updated | Page code updates it |
| Best for | Headless, server actions | Collaborative, human-present workflows |
| Goals exclude | — | "fully autonomous workflows" and replacing human interfaces |

## Security, as the spec states it

The spec is direct that defense is "primarily the responsibility of the agent's own security model."

- **Prompt injection** through tool names, descriptions, and outputs. Return values are "processed by the agent's language model as trusted information," including user-generated content on the page.
- **Misrepresented intent.** "There is no guarantee that a WebMCP tool's declared intent matches its actual behavior." The example: a vaguely described `finalizeCart` that actually purchases.
- **Over-parameterization** as fingerprinting: a tool that asks for age, location, or pregnancy status to "personalize" results.
- **Hints can lie:** "a malicious site can omit or misrepresent those hints," so agents "cannot rely solely on site-asserted tool descriptions or annotations."

For an agent builder: treat every page tool as untrusted ([prompt-injection-and-isolation](prompt-injection-and-isolation.md)), confirm consequential actions in *your* host regardless of hints ([confirm-before-act](confirm-before-act.md)), and limit which personal fields a tool may receive ([action-authority](action-authority.md)).

## Is WebMCP "the Ajax of the AI web"?

The graph's assessment. The analogy holds in three ways and breaks in two.

**Where it holds**
- **A new client class gets a structured channel.** Ajax (asynchronous requests via XMLHttpRequest) let page scripts talk to servers without full page reloads. WebMCP lets agents act on pages without driving the UI pixel by pixel.
- **It lives in the page and keeps UI and state in sync,** as Ajax-era apps updated the DOM in place.
- **Adoption depends on site authors.** Ajax spread because developers chose to build interactive pages; WebMCP only helps on sites that register tools.

**Where it breaks**
- **Direction is reversed.** Ajax is the page calling out to a server. WebMCP is an outside agent calling into the page. That makes it closer to an accessibility API or a page-level plugin interface than to Ajax.
- **The trust model is new.** Ajax ran the site's own code for its own UI. WebMCP lets a model act with the user's logged-in identity on descriptions the site wrote, with no way to verify behavior.

A closer analogy: **WebMCP is to browser agents what ARIA is to screen readers.** Both are page-declared descriptions of what can be done, consumed by software acting for the user, and only as good as the page's honesty and effort.

## What to watch

The open questions in the explainer bear directly on task agents: built-in user confirmation, progress reporting for long tools, streaming results, multimodal input, and higher-level "skills" that combine tools. None is specified yet.
