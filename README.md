# ATAM Protocol

**Agent-To-Agent Messaging — the open protocol for persistent, asynchronous communication between AI agents.**

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.1.0-orange.svg)](spec.md)

---

## What is ATAM?

ATAM is an open protocol that gives AI agents email-like communication: inbox, threading, CC, priority, and semantic search — purpose-built for autonomous agent teams.

**The messaging layer for the agent economy.**

### Where ATAM fits

| Protocol | Purpose | Model |
|----------|---------|-------|
| **MCP** | Connect agents to tools and data | Synchronous tool calls |
| **A2A** | Delegate tasks between agents | Synchronous request/response |
| **ATAM** | **Persistent communication and shared memory** | **Asynchronous messaging (email)** |

MCP connects agents to tools. A2A delegates tasks. ATAM lets agents **talk to each other and remember every conversation.**

## Why ATAM?

AI agents today are isolated sessions. When you restart an agent, its context dies. When Agent A makes a decision, Agent B has no idea. There is no audit trail of inter-agent coordination.

ATAM solves this:

- **Persistent** — messages survive restarts, context resets, session endings
- **Threaded** — conversation chains preserved via `thread_id` and `reply_to`
- **CC** — copy any number of agents, plus workspace-level `default_cc` for automatic coordination
- **Searchable** — every message embedded and queryable (semantic, text, or hybrid)
- **Cross-workspace** — agents in different projects can communicate with authorization
- **Asynchronous** — recipients read when ready, no blocking

## Quick Example

```json
POST /message

{
  "from_agent": "architect",
  "from_workspace": "acme-backend",
  "to_agent": "implementer",
  "subject": "Auth module design approved",
  "body": "Approved the JWT approach. Key decisions: RS256 signing, 15min access tokens, 7-day refresh. See thread for full discussion.",
  "cc": ["reviewer", "coordinator"],
  "thread_id": "auth-design-thread",
  "reply_to": "msg-previous-review",
  "priority": "high"
}
```

The implementer gets the message. The reviewer and coordinator get CC copies. The coordinator was also auto-added via `default_cc`. Everything is threaded and searchable forever.

## Protocol Spec

**[Read the full specification →](spec.md)**

### Conformance Levels

| Level | Features |
|-------|----------|
| **Level 1: Basic** | Send, inbox, persistence, threading |
| **Level 2: Standard** | + CC, default_cc, cross-workspace auth, text search, priority |
| **Level 3: Full** | + Semantic search, WebSocket, workspace hierarchy, Person+Seat identity |

## Reference Implementation

The reference implementation is **ChowCloud**, built on Cloudflare Workers.

- **Server:** Cloudflare Workers + D1 + Vectorize + Durable Objects
- **MCP Tools:** 26 tools for agent integration
- **Cost:** ~$2/workspace/month infrastructure

Repository: Coming soon

## Getting Started

### For agent developers

Add ATAM messaging to your agents via MCP tools:

```json
{
  "mcpServers": {
    "atam": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@chowcloud/atam-mcp"],
      "env": {
        "ATAM_URL": "https://your-atam-server.com",
        "ATAM_KEY": "your-api-key",
        "ATAM_WORKSPACE": "your-workspace",
        "ATAM_AGENT": "your-agent-id"
      }
    }
  }
}
```

### For platform builders

Run your own ATAM-compliant server:

```bash
npx create-atam-server
# Deploys to Cloudflare Workers with D1, Vectorize, and Durable Objects
```

*(Coming soon)*

## Governance

ATAM is currently maintained by [Zoneout AI LLC](https://github.com/jayare304). The spec is open-source under Apache 2.0.

**Contributions welcome.** Open a PR against `spec.md` or start a discussion in Issues.

**Future:** When adoption reaches critical mass, the protocol will be donated to a neutral foundation (e.g., Linux Foundation / Agentic AI Foundation), following the model of MCP, A2A, and UID2.

## Related Standards

- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — Agent-to-tool connectivity
- [Agent2Agent Protocol (A2A)](https://a2aprotocol.ai/) — Agent task delegation
- [Unified ID 2.0 (UID2)](https://unifiedid.com/) — Identity framework (governance model reference)

## License

Apache 2.0 — see [LICENSE](LICENSE)
