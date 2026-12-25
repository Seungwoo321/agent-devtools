---
'@agent-devtools/core': patch
'@agent-devtools/widget-core': patch
'@agent-devtools/harness-core': patch
---

fix(deps): require dependency versions without known vulnerabilities, so consumers no longer need overrides

- `@agent-devtools/core` moves to `@agentclientprotocol/claude-agent-acp` 0.118.1, `@agentclientprotocol/sdk` 2.15.0 and `@anthropic-ai/claude-agent-sdk` 0.3.347. It now declares `@anthropic-ai/sdk`, `@modelcontextprotocol/sdk` (`^1.32.0`) and `zod` (`^4.6.6`) itself, because the Claude Agent SDK expects them as peers. The public API and the server's behaviour are unchanged.
- `@agent-devtools/widget-core` requires `dompurify` `^3.5.0`. If you test code that renders the widget's markdown under happy-dom, note that DOMPurify 3.5 does not sanitise there (happy-dom's `Node.prototype.nodeName` returns an empty string); use jsdom or a real browser. Browsers are unaffected.
- `@agent-devtools/harness-core` raises its optional `@anthropic-ai/claude-agent-sdk` peer range to `^0.2.141 || ^0.3.143`. **If you pin `@anthropic-ai/claude-agent-sdk` to exactly 0.2.140, update it to 0.2.141 or later**, otherwise the install reports a peer conflict. 0.2.140 pulls in a vulnerable `@anthropic-ai/sdk`.
