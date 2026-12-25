# Changelog

## 1.3.4

### Patch Changes

- [#19](https://github.com/Seungwoo321/agent-devtools/pull/19) [`1b8185f`](https://github.com/Seungwoo321/agent-devtools/commit/1b8185f6a15c9ae0e4de458bae8ae20a6eb2289b) Thanks [@Seungwoo321](https://github.com/Seungwoo321)! - fix(deps): require dependency versions without known vulnerabilities, so consumers no longer need overrides
  - `@agent-devtools/core` moves to `@agentclientprotocol/claude-agent-acp` 0.118.1, `@agentclientprotocol/sdk` 2.15.0 and `@anthropic-ai/claude-agent-sdk` 0.3.347. It now declares `@anthropic-ai/sdk`, `@modelcontextprotocol/sdk` (`^1.32.0`) and `zod` (`^4.6.6`) itself, because the Claude Agent SDK expects them as peers. The public API and the server's behaviour are unchanged.
  - `@agent-devtools/widget-core` requires `dompurify` `^3.5.0`. If you test code that renders the widget's markdown under happy-dom, note that DOMPurify 3.5 does not sanitise there (happy-dom's `Node.prototype.nodeName` returns an empty string); use jsdom or a real browser. Browsers are unaffected.
  - `@agent-devtools/harness-core` raises its optional `@anthropic-ai/claude-agent-sdk` peer range to `^0.2.141 || ^0.3.143`. **If you pin `@anthropic-ai/claude-agent-sdk` to exactly 0.2.140, update it to 0.2.141 or later**, otherwise the install reports a peer conflict. 0.2.140 pulls in a vulnerable `@anthropic-ai/sdk`.

## 1.3.4-beta.0

### Patch Changes

- [#19](https://github.com/Seungwoo321/agent-devtools/pull/19) [`1b8185f`](https://github.com/Seungwoo321/agent-devtools/commit/1b8185f6a15c9ae0e4de458bae8ae20a6eb2289b) Thanks [@Seungwoo321](https://github.com/Seungwoo321)! - fix(deps): require dependency versions without known vulnerabilities, so consumers no longer need overrides
  - `@agent-devtools/core` moves to `@agentclientprotocol/claude-agent-acp` 0.118.1, `@agentclientprotocol/sdk` 2.15.0 and `@anthropic-ai/claude-agent-sdk` 0.3.347. It now declares `@anthropic-ai/sdk`, `@modelcontextprotocol/sdk` (`^1.32.0`) and `zod` (`^4.6.6`) itself, because the Claude Agent SDK expects them as peers. The public API and the server's behaviour are unchanged.
  - `@agent-devtools/widget-core` requires `dompurify` `^3.5.0`. If you test code that renders the widget's markdown under happy-dom, note that DOMPurify 3.5 does not sanitise there (happy-dom's `Node.prototype.nodeName` returns an empty string); use jsdom or a real browser. Browsers are unaffected.
  - `@agent-devtools/harness-core` raises its optional `@anthropic-ai/claude-agent-sdk` peer range to `^0.2.141 || ^0.3.143`. **If you pin `@anthropic-ai/claude-agent-sdk` to exactly 0.2.140, update it to 0.2.141 or later**, otherwise the install reports a peer conflict. 0.2.140 pulls in a vulnerable `@anthropic-ai/sdk`.

## 1.3.3

## 1.3.3-beta.0

## 1.3.2

## 1.3.2-beta.0

## 1.3.1

## 1.3.1-beta.0

## 1.3.0

## 1.3.0-beta.0

## 1.2.1

## 1.2.1-beta.0

## 1.2.0

## 1.2.0-beta.0

## 1.1.0

## 1.1.0-beta.0

## 1.0.0

## 1.0.0-beta.1

## 0.7.0-beta.0

## 0.6.0

### Minor Changes

- [#8](https://github.com/Seungwoo321/agent-devtools/pull/8) [`a7e5ed5`](https://github.com/Seungwoo321/agent-devtools/commit/a7e5ed5fec27895545f511e21f0b9f0f7a51488b) Thanks [@Seungwoo321](https://github.com/Seungwoo321)! - Publish the resumable handoff flow and per-action permission controls that
  landed on the repository after the 0.5.0 release. The terminal handoff modal
  now offers a `claude --resume <session>` command beside the append system
  prompt file, resolved from the client session through the ACP session store.
  The agent runtime gates file edits, shell, web fetch, and MCP tool calls
  through an action-aware permission policy instead of a single mode switch.
  The Vite plugin hardens its enrichment endpoints and ships safer defaults,
  the launcher gains visibility controls, and the picked-context preamble and
  stream renderer carry richer evidence and pending placeholders. These
  changes were merged but never reached npm because the merging pull request
  carried no changeset; this changeset closes that gap.

## 0.5.0

### Minor Changes

- [#6](https://github.com/Seungwoo321/agent-devtools/pull/6) [`19bd25a`](https://github.com/Seungwoo321/agent-devtools/commit/19bd25acb4a4470d56a5c313e01edbe75ee329bb) Thanks [@Seungwoo321](https://github.com/Seungwoo321)! - Release the fixed-mode 0.5.0 line so the npm registry catches up to the
  repository state. This bumps Node engines to `>=22.13.0` to match the
  pnpm 11.x minimum, ships the new `@agent-devtools/widget-core` package
  as the framework-agnostic widget shell, and publishes the first stable
  versions of the new adapters: `@agent-devtools/vue2`,
  `@agent-devtools/next-pages`, `@agent-devtools/nuxt2`,
  `@agent-devtools/angular`, `@agent-devtools/svelte`, and
  `@agent-devtools/sveltekit`. Existing packages move onto the same
  version line, eliminating the dual-core drift that affected end-user
  installs of `@agent-devtools/vite` with older `@agent-devtools/core`
  servers.

## [0.2.0](https://github.com/Seungwoo321/agent-devtools/compare/harness-core-v0.2.0-beta.2...harness-core-v0.2.0) (2026-05-24)

## [0.2.0-beta.2](https://github.com/Seungwoo321/agent-devtools/compare/harness-core-v0.2.0-beta.1...harness-core-v0.2.0-beta.2) (2026-05-23)

## [0.2.0-beta.1](https://github.com/Seungwoo321/agent-devtools/compare/harness-core-v0.2.0-beta.0...harness-core-v0.2.0-beta.1) (2026-05-23)

## 0.2.0-beta.0 (2026-05-23)
