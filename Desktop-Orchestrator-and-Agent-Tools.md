# Tamma Desktop: Orchestrator & Agent Tools

Tamma Desktop (`Tam-ma/tamma-desktop`) exposes a governed set of built-in Orchestrator tools and `tamma-mcp` agent tools so the Orchestrator and project-scoped agents can inspect live provider models and limits, switch providers/models safely with structured handoffs, read own-project chat and thread history, and ask the Orchestrator questions mid-work.

All seven capabilities are enforced end-to-end across `tamma-decide` (`action-matrix-v2.toml`), `tamma-providers`, `tamma-threads`, `tamma-workflows`, `tamma-mcp`, and `tammad`.

## Capability Matrix

| # | Capability | Orchestrator Tool | MCP Tool(s) | Action Catalog ID & Level | Shipped PR |
|---|---|---|---|---|---|
| 1 | List available models per provider/account (live discovery with fallback catalog) | `providers.models` | `tamma_providers_models` | `data.read` (`tool:providers.models`) — **Level 1** | [tamma-desktop#405](https://github.com/Tam-ma/tamma-desktop/pull/405) |
| 2 | Read usage & quota limits across all drivers (API, CLI, Antigravity, ACP registry agents) | `providers.limits` | `tamma_providers_limits` | `data.read` (`tool:providers.limits`) — **Level 1** | [tamma-desktop#405](https://github.com/Tam-ma/tamma-desktop/pull/405) |
| 3 | Switch providers/models mid-work (ranked fallback vs. outside fallback) | `provider.switch` | Desktop / Orchestrator governed tool | `account.switch` (`tool:provider.switch`) — **Level 40** (inside fallback)<br>`account.switch.outside_fallback` (`tool:provider.switch.outside_fallback`) — **Level 65** (outside fallback once ranked entries are unavailable) | [tamma-desktop#406](https://github.com/Tam-ma/tamma-desktop/pull/406) |
| 4 | Assemble redacted `ContextHandoff` on switch | Hub & Orchestrator handoff builder | Automatic on switch (`ProviderHub`) | Governed with switch | [tamma-desktop#406](https://github.com/Tam-ma/tamma-desktop/pull/406) |
| 5 | Accept Orchestrator-supplied context when starting/resuming/delegating agents | `SuppliedContext` (`workflow.start`, `workflow.resume`, `thread.delegate`, stage/work/cloud inputs) | Injected via framed user turn | Read/delegation governed | [tamma-desktop#406](https://github.com/Tam-ma/tamma-desktop/pull/406) |
| 6 | Read own-project chat & full thread/predecessor history (strict project isolation) | `chat.history`, `thread.history` | `tamma_chat_history`, `tamma_thread_history`, `tamma_thread_messages`, `tamma_thread_read`, `tamma_thread_list` | `data.read` (`tool:chat.history`, `tool:thread.history`) — **Level 1** | [tamma-desktop#407](https://github.com/Tam-ma/tamma-desktop/pull/407) |
| 7 | Agents ask the Orchestrator mid-work (and wait for reply / Needs-you escalation) | `orc.ask` (handler in `orc/agent.rs`) | `tamma_ask_orchestrator`, `tamma_ask_orchestrator_reply` | `orc.ask` (`tool:orc.ask`) — **Level 15** | [tamma-desktop#407](https://github.com/Tam-ma/tamma-desktop/pull/407) |

---

## Details by Capability

### 1. Live Model Discovery (`providers.models` / `tamma_providers_models`)
- Governed by `data.read` (level 1).
- Accepts case-insensitive `account_id` and `provider` filters (matching provider label or driver key).
- Calls live catalog discovery (`models_refresh`) by default for active, enabled accounts in the project's or global chains plus enabled unranked accounts. Accounts ranked exclusively for other projects are hidden.
- `refresh: false` returns the saved catalog. A failed probe falls back to the saved catalog with a normalized `discoveryError`.
- Each entry includes `driver` and `inFallbackList`.

### 2. Universal Usage & Limits (`providers.limits` / `tamma_providers_limits`)
- Governed by `data.read` (level 1).
- Covers HTTP APIs, official CLI harnesses (Claude Code, Codex), Antigravity, and ACP registry agents (e.g., Kimi Code, GLM).
- Reports binding window, usage percentage, reset timestamp and confidence (`exact` / `estimated` / `unknown`), staleness, recovery checkability, `driver`, and `inFallbackList`.

### 3. Governed Provider Switching (`provider.switch`)
- Targets the active workflow stage, a same-project sub-agent, or the project's own Orchestrator chat (`orc-<project_id>`).
- **Inside fallback list (`account.switch`, level 40):** `next_fallback` or an explicit ranked entry in the role's chain.
- **Outside fallback list (`account.switch.outside_fallback`, level 65):** explicitly requested eligible account outside the ranked list; only allowed once all ranked entries are unavailable.
- Enforces project scope, cross-model reviewer independence, stale `PendingSwitch` cleanup, and non-retryable `outcome_unknown` handling. The raw `thread.switch_provider` RPC remains Desktop-only.

### 4 & 5. Structured Handoffs (`ContextHandoff`) & Supplied Context (`SuppliedContext`)
- On provider switches, the Orchestrator and `ProviderHub` assemble a bounded, secret-scrubbed `ContextHandoff` (never blindly replaying raw tool transcripts) and deliver it framed as untrusted user-turn data rather than a system prompt.
- Workflow start/resume, thread delegation, stage turns, cloud turns, and non-devrun implementation turns accept redacted `SuppliedContext`.

### 6. Project-Scoped Chat & Thread History (`chat.history`, `thread.history`)
- Governed by `data.read` (level 1).
- `project_id` is always derived from the caller's agent credential (`agent_token`) and cannot be passed as an argument; cross-project `thread_id`, `workflow_id`, or provider lineage reads fail with `THREAD.SCOPE_MISMATCH`.
- `tamma_chat_history` returns paged, newest-first (`seq DESC`), redacted `orc_messages` (`channel = 'chat'`) with `next_before_seq` cursors (`16 KiB`/message, `192 KiB`/page).
- `tamma_thread_history` returns paged thread messages, attempt outputs, metadata, and project-scoped provider switch lineage; sub-agents can omit `thread_id` or set `predecessor: true` to read their own parent/fork predecessor in the same project.
- `McpServer` also injects `agent_token` automatically into `tamma_thread_messages`, `tamma_thread_read`, and `tamma_thread_list` whenever an agent credential is present.

### 7. Agents Ask the Orchestrator Mid-Work (`orc.ask` / `tamma_ask_orchestrator`)
- Governed by `orc.ask` (level 15).
- Running workflow turns and delegated sub-agents authenticate via config-only private credentials (`TAMMA_AGENT_CONFIG`, mode `0600` under `<profile>/run/`, deleted on drop) carrying `TAMMA_AGENT_TOKEN` and `TAMMA_TURN_ID` / `TAMMA_TURN_TOKEN`.
- Supports `question`, optional `request_id`, up to 8 closed `options`, redacted/fenced `context`, and `needs_user_intent: true` (always escalates to **Needs you**).
- When within the project's autonomy dial and no user intent is required, the Orchestrator answers from a bounded, redacted excerpt of recent project chat plus the fenced context.
- When escalated (`state: "needs_you"`), the person answers in Tamma Desktop and the agent retrieves or long-polls the reply via `tamma_ask_orchestrator_reply`.

---

## Source Documentation in `Tam-ma/tamma-desktop`
- [STREAMING-PROVIDER-RUNTIME-AND-MCP.md](https://github.com/Tam-ma/tamma-desktop/blob/main/docs/architecture/STREAMING-PROVIDER-RUNTIME-AND-MCP.md)
- [ORCHESTRATOR-THREADS-AND-CONFIG-SYSTEM.md](https://github.com/Tam-ma/tamma-desktop/blob/main/docs/architecture/ORCHESTRATOR-THREADS-AND-CONFIG-SYSTEM.md)
- [AGENT-THREAD-MESSAGING.md](https://github.com/Tam-ma/tamma-desktop/blob/main/docs/guides/AGENT-THREAD-MESSAGING.md)
- [action-matrix-v2.toml](https://github.com/Tam-ma/tamma-desktop/blob/main/crates/tamma-decide/src/matrix/action-matrix-v2.toml)
