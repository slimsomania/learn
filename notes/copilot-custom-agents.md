# Copilot custom agents: notes

Machine: **work** (Copilot only). Related: [ROADMAP.md](../ROADMAP.md) §3 (parent ↔ child subagents) and [copilot-instructions.md](copilot-instructions.md).

## Nested subagents: a custom agent can call subagents

What I saw (2026-12-01): a custom agent running as a subagent was able to start its own subagents. So a coordinator → worker → sub-worker chain works in Copilot.

**Check against the docs (VS Code, read 2026-12-01):**
- The docs describe nesting only for the **Local** harness, which is deprecated and will be removed in February 2027. There it's **off by default**. Turn it on with `chat.subagents.allowInvocationsFromSubagents`; the maximum depth is **five**, and the worker's `tools` must include `agent`. ([Subagents](https://code.visualstudio.com/docs/copilot/agents/subagents))
- The **Copilot** harness uses its own `task` tool, and the docs don't say whether its subagents can nest. So nesting there works (going by what I saw) but isn't documented, and it could change without notice.
- The `agents:` allowlist in frontmatter (which subagents a coordinator may call) is **Local-only**. Copilot ignores it. In Copilot, use `disable-model-invocation: true` on an agent that must never be called as a subagent. ([Custom agent file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference))
- This is about VS Code. The Copilot CLI and the cloud coding agent have their own docs, which I haven't checked.

**How to use it:**
- Give every nested chain a clear stopping condition, and keep it shallow (2 levels is plenty). Each level adds latency and premium requests, and makes the chain harder to debug.
- Note which harness you're in (Copilot vs Local). The settings and frontmatter differ.
- To do: write down the setup where nesting worked (VS Code version, harness, agent files) so I can repeat it.
