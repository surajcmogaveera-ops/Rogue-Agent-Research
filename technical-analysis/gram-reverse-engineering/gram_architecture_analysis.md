# GRAM Architecture Analysis

## 1. Architectural Pattern

GRAM (`speakeasy-api/gram`) implements a **five-plane distributed control and telemetry architecture** centered around a modular Go monolith (`server/cmd/gram/start.go`), Temporal background workers (`server/cmd/gram/worker.go`), isolated Rust execution sandboxes (`agents/runner/`, `agents/code-runner/`), device-side endpoint hooks (`hooks/relay/`), and dual persistence (PostgreSQL for relational control state; ClickHouse + Redis for high-volume telemetry, caching, and live routing).

```mermaid
flowchart TB
    subgraph DevicePlane["1. Endpoint / Client Plane"]
        ExtAgent["External Coding Agents\n(Claude Code, Cursor, Codex, OpenCode)"]
        HookBin["hooks/relay (agenthooks)\n& OTel Exporter"]
        MCPClient["External MCP Clients\n(IDE / CLI / Custom Agent)"]
        ExtAgent --> HookBin
    end

    subgraph DataPlane["2. Gateway & Mediation Plane (Go)"]
        HTTP["Goa + HTTP Router\n(server/cmd/gram/start.go)"]
        MCPServe["MCP Serve Endpoint\n(server/internal/mcp/serveendpoint.go)"]
        GWProxy["Gateway HTTP Proxy\n(server/internal/gateway/proxy.go)"]
        HooksIngest["Hooks / AHP / Transcript Ingest\n(/rpc/hooks.ingest, /ahp, /transcript)"]
        TunnelGW["Tunnel Gateway\n(tunnel/gateway)"]
        HTTP --> MCPServe
        HTTP --> HooksIngest
        MCPServe --> GWProxy
    end

    subgraph ExecPlane["3. Isolated Execution Plane (Rust / Node)"]
        Runner["gram-runner (agents/runner)\nManaged Assistant Loop"]
        CodeRunner["gram-code-runner (agents/code-runner)\nMonty Python Code Mode"]
        FnRunner["Functions Runtime\n(functions/, ts-framework)"]
        TunnelAgent["tunnel-agent (Customer Network)\n-> Local MCP"]
    end

    subgraph ControlPlane["4. Control, Authz & Risk Plane"]
        Authz["authz / agentmanagement\n/ workloadidentity"]
        Risk["risk.Scanner\n(Gitleaks, Presidio, Cascade PI, LLM)"]
        Temporal["Temporal Worker\n(server/internal/background)"]
        Audit["audit.Logger\n(Postgres + Outbox Webhooks)"]
    end

    subgraph ObsPlane["5. Telemetry & Storage Plane"]
        PG[("PostgreSQL 18\nControl & Audit State")]
        Redis[("Redis\nRoutes, Tuples, Rate Limits")]
        OTel["otelpub / otel-collector"]
        CH[("ClickHouse\ntelemetry_logs, agent_events, sigint")]
    end

    HookBin -->|"HTTPS / JSON-RPC"| HooksIngest
    MCPClient -->|"MCP Streamable HTTP / SSE"| MCPServe
    MCPServe -->|"yamux over HTTP upgrade"| CodeRunner
    GWProxy -->|"Function exec"| FnRunner
    GWProxy -->|"X-Gram-Tunnel-Id"| TunnelGW -->|"WS + yamux"| TunnelAgent
    HTTP <-->|"Turn dispatch / completions"| Runner
    Runner -->|"MCP + tool_search"| MCPServe

    HooksIngest --> Risk
    MCPServe --> Authz
    HooksIngest --> OTel --> CH
    MCPServe --> OTel
    ControlPlane <--> PG
    ControlPlane <--> Redis
    Temporal --> CH
```

---

## 2. Plane-by-Plane Analysis

### 2.1 Control & API Plane (`server/design/`, `server/internal/`)
- **API Definition:** Defined declaratively using **Goa v3** (`server/design/gram.go` and ~60 domain design files). Every RPC endpoint (`/rpc/...`), REST endpoint, and authentication scheme is generated into `server/gen/`.
- **Transactional Control State:** Stored in **PostgreSQL 18** (organizations, projects, users, roles, RBAC grants, agents, workload issuers, MCP servers, toolsets, deployments, risk policies, audit logs).
- **Asynchronous Orchestration:** Powered by **Temporal** (`server/internal/background/worker.go`), running background workflows for triggers (Slack, Teams, GitHub, Linear, Cron), risk analysis coordination (`risk_analysis_coordinator.go`), staged telemetry promotion (`promote_staged_telemetry.go`), skill efficacy/suggestions, and memory digests.

### 2.2 Gateway & Mediation Plane (`server/internal/mcp/`, `server/internal/gateway/`, `server/internal/metamcp/`)
- **Unified MCP Surface:** Exposes `/mcp/<slug>` (and MetaMCP/Project Gateway/Agent Gateway virtual surfaces) via `ServePublic` (`server/internal/mcp/impl.go:1342`).
- **Four Downstream Tool Backends:**
  1. **Hosted OpenAPI / Functions (`toolsets`, `functions`):** OpenAPI specs compiled into tool descriptors executed via `gateway.Proxy` (`server/internal/gateway/proxy.go`), or TypeScript functions executed in the serverless `functions/` runner.
  2. **Remote MCP (`remotemcp/proxy/`):** Proxies MCP JSON-RPC calls to external SaaS or customer-hosted MCP endpoints with OAuth/header mediation.
  3. **Tunneled MCP (`tunnel/gateway`, `server/internal/tunneledmcp/`):** Routes traffic to private customer networks over outbound WebSocket + `yamux` streams using server-derived `X-Gram-Tunnel-Id` headers (`tunnel/README.md`).
  4. **Platform & Admin MCP (`platformmcp/`, `adminmcp/`):** First-party MCP servers enabling agents or admins to inspect telemetry, risk findings, skills, and configurations programmatically.

### 2.3 Isolated Execution Plane (`agents/runner/`, `agents/code-runner/`)
GRAM deliberately separates **credential-holding host logic** (in the Go server) from **untrusted LLM or generated-code execution** (in Rust sandboxes):
- **Managed Assistants (`agents/runner/`):** Runs per-thread Tokio loops using `agentkit` (`agentkit_loop`, `agentkit_mcp`). The Go server mints per-turn bearer credentials (`execution_credentials.go`) and sends turns to `/threads/{thread_id}/turn`. The runner calls back to the Go server for LLM completions (`/chat/completions` proxy) and MCP tool calls (`McpActor`). A network guard (`peer_guard.rs`) rejects requests to the runner API originating from inside the runner's own pod (`bun_run` shares the pod network namespace).
- **Gateway Code Mode (`agents/code-runner/`, `server/internal/codemode/`):** When a MetaMCP gateway operates in Code Mode, an LLM writes Python snippets executed by `gram-code-runner` using the OSS **Monty** Python interpreter (`max_checkouts_per_worker = 1`, ephemeral worker killed after each snippet). In GKE deployments, `gram-code-worker` enforces Landlock filesystem restrictions, a `seccomp` filter blocking cross-process/child-process syscalls, and `RLIMIT_CPU = 2s` (`agents/code-runner/README.md`). Python code cannot touch disk, network, or credentials; it only invokes bounded host callbacks (`search`, `describe`, `call`, `servers`, `connect`) back over `yamux` to the Go server.

### 2.4 Endpoint / Device Observation Plane (`hooks/`, `server/internal/hooks/`)
To govern agents running *outside* GRAM's hosted runtime (e.g., local developer laptops or Claude Cowork VMs), GRAM deploys `hooks/relay/` wrapped around `github.com/speakeasy-api/agenthooks`:
- **Three Ingestion Channels:**
  1. `/rpc/hooks.ingest` (`hook.ingest.v1`): Canonical feature-event protocol translating Claude Code, Cursor, Codex, OpenCode, Pi, OpenClaw, and Vibe events into `prompt.submitted`, `tool.requested`, `skill.activated`, etc.
  2. `POST /ahp` (Agent Hooks Protocol): JSON-RPC discovery (`hooks/configuration`) and event interception (`turn.start`, `user.message.inbound`, `tool.before`) or observation (`session.start`, `turn.end`, `model.response.after`, `tool.after`).
  3. `POST /transcript` (`claude.transcript.v1`): Raw Claude Code JSONL transcript shipping on `Stop` to backfill messages missed by hooks in Cowork VMs (`server/internal/hooks/README.md`).

### 2.5 Telemetry, Signal & Analytics Plane (`server/internal/telemetry/`, `server/internal/wide/`, `server/internal/sigint/`)
- **Write Pipeline:** Requests accumulate wide-event context via lock-free linked lists (`server/internal/wide/context.go`), emit OTel records via `otelpub` (`server/internal/otelpub/`) or `telemetry.Logger.CreateLog`, and land asynchronously (`async_insert=1`) in ClickHouse `telemetry_logs`.
- **Staged Attribution Join:** Because Claude Code OTel `api_request` logs redact MCP server/tool names as `mcp_server.name = 'custom'`, GRAM parks them in `telemetry_logs_staging` while `hooks/relay/` extracts the true `(server, tool)` pair from the local transcript and caches `MCPAttributionTuple` in Redis (`mcp-attr:tuple:<orgID>:<requestID>`). A Temporal sweep promotes staged rows into `telemetry_logs` once joined (`server/internal/telemetry/mcp_attribution.go`, `server/clickhouse/schema.sql`).
- **Materialized & Derived Analytics:** ClickHouse materialized views populate `trace_summaries`, `metrics_summaries`, `attribute_metrics_summaries`, `tool_calls`, `agent_events`, `risk_findings`, and `sigint_readings_v2`.

---

## 3. Inter-System Communication Protocols

| Source -> Target | Protocol & Transport | Auth / Trust Mechanism | Reference |
| :--- | :--- | :--- | :--- |
| Dashboard / CLI -> Server | HTTPS JSON / Goa RPC | Session cookie, OAuth 2.1 JWT, or `Gram-Key` API key | `server/cmd/gram/start.go` |
| External Agent -> MCP Gateway | Streamable HTTP / SSE (JSON-RPC 2.0) | OAuth 2.1 Bearer, `Gram-Key`, workload token, or `customdomains` IP allowlist | `server/internal/mcp/serveendpoint.go` |
| Server -> `gram-code-runner` | HTTP Upgrade -> `yamux` (`Upgrade: gram-code-yamux`, Protocol 2) | `Authorization: Bearer <GRAM_CODE_RUNNER_TOKEN>` + 4-byte length-prefixed JSON frames | `agents/code-runner/README.md` |
| Server -> `gram-runner` | HTTPS REST (`/threads/{id}/turn`, `/interrupt`, `/state`) | Internal runtime auth + `peer_guard.rs` same-host rejection | `agents/runner/src/wire.rs`, `peer_guard.rs` |
| `tunnel-agent` -> `tunnel-gateway` | Outbound WebSocket -> `yamux` substreams | Tunnel key hash verified against Postgres; optional signed `X-Speakeasy-Identity` JWKS assertion | `tunnel/README.md` |
| `hooks/relay` -> Server | HTTPS (`/rpc/hooks.ingest`, `/ahp`, `/transcript`) | Hooks-scoped `Gram-Key` / Bearer + `Gram-Project`; `AuthContext` overrides source-claimed user fields | `server/internal/hooks/README.md` |
| Server -> ClickHouse / OTel | Native ClickHouse TLS (`async_insert=1`) / OTLP gRPC/HTTP | Service credentials; tenant-scoped `gram_project_id` primary key | `server/internal/telemetry/README.md` |

---

## 4. Architectural Synthesis for Attribution Research

GRAM's architecture demonstrates a clear separation between **mediated execution** (where GRAM sits inline on the network/MCP/assistant path and holds authoritative control over credentials, tool schemas, and policy decisions) and **observed execution** (where external coding harnesses run locally and self-report telemetry via hooks, OTel, and transcripts). This split is the single most important architectural factor governing what GRAM can prove versus what it must infer.
