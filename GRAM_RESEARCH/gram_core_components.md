# GRAM Core Components Inventory

This document catalogs GRAM's major software components, their responsibilities, implementation languages, and verified source file locations.

---

## 1. Backend Server & Workflow Components (`server/`)

| Component | Package / Path | Responsibility | Key Files Verified |
| :--- | :--- | :--- | :--- |
| **Server Entrypoint & Wiring** | `server/cmd/gram/` | Boots HTTP/Goa mux, Temporal workers, stream consumers, private ingress, and replay CLI commands (`replay-session-observations`). | `server/main.go`, `server/cmd/gram/start.go`, `server/cmd/gram/worker.go`, `server/cmd/gram/replaysessions.go` |
| **MCP Endpoint Router** | `server/internal/mcp/` | Serves `/mcp/<slug>` (`ServePublic`), resolves hosted/remote/tunneled/meta servers, enforces custom-domain IP lockdown, resolves serving attribution, and emits `execute_tool` telemetry. | `server/internal/mcp/impl.go`, `serveendpoint.go`, `serving_attribution.go`, `toolcall_events.go`, `workload_session.go` |
| **OpenAPI HTTP Gateway Proxy** | `server/internal/gateway/` | Translates MCP tool calls into outbound HTTP requests, applies security schemes (API key, Bearer, Basic, OAuth), redacts headers, and records request/response metadata. | `server/internal/gateway/proxy.go`, `security.go`, `filtering.go`, `healing.go` |
| **MetaMCP & Project Gateways** | `server/internal/metamcp/`, `server/internal/agentgateway/` | Combines multiple MCP servers into virtual gateways with progressive discovery or Code Mode; derives synthetic `GatewayID` per agent (`uuid.NewSHA1`). | `server/internal/metamcp/impl.go`, `membership.go`, `server/internal/agentgateway/gatewayid.go` |
| **Gateway Code Mode Host** | `server/internal/codemode/` | Manages `yamux` connection pool to `gram-code-runner`, admission semaphores, tool catalog search/describe/call callbacks, and per-callback issuer/grant re-verification. | `server/internal/codemode/coordinator.go`, `execution.go`, `host.go`, `transport.go`, `provider_gke.go` |
| **Managed Assistants Service** | `server/internal/assistants/` | Manages assistant definitions, threads, chats, per-turn workload/agent credential minting, intent inference (`InferIntent`), and dispatch to `agents/runner`. | `server/internal/assistants/impl.go`, `execution_credentials.go`, `infer_intent.go`, `compaction_persist.go` |
| **Agent Identity & Management** | `server/internal/agents/`, `agentmanagement/`, `agentownership/` | Registers autonomous/owned agents, enforces human-only management (`RequireHuman`), computes intersection-bounded `DelegableGrantsFor`, and latches owner-loss states. | `server/internal/agentmanagement/authorize.go`, `delegable.go`, `policy.go`, `server/internal/agentownership/ownership.go` |
| **Workload Identity & Admission** | `server/internal/workloadidentity/`, `workloadpolicy/`, `workloadadmission/` | Verifies OIDC/workload assertions, enforces exact/wildcard subject admission (`IsAdmitted`) scoped by org/project/issuer, and binds agent assignments. | `server/internal/workloadidentity/admissionlookup.go`, `agentassignmentlookup.go`, `matchkind.go` |
| **Trigger Dispatcher** | `server/internal/background/triggers/` | Temporal-backed event router dispatching webhooks and schedules (Slack, MS Teams, GitHub, Linear, Cron, Wake) to managed assistants. | `server/internal/background/triggers/app.go`, `routing.go`, `wake_authority.go`, `webhook.go` |
| **Authorization Engine** | `server/internal/authz/` | Evaluates hierarchical RBAC/ABAC grants, resource selectors, role assignments, scope overrides, and policy precedence. | `server/internal/authz/precedence.go`, `principal.go`, `selector.go`, `resource_grants.go` |
| **Risk Scanning & Enforcement** | `server/internal/risk/`, `server/internal/scanners/` | Evaluates prompts, tool inputs, and outputs across Gitleaks (secrets), Presidio (PII), Prompt Injection (Jev + Sonnet cascade), LLM Analyzer, Destructive Tool, and Shadow MCP scanners. | `server/internal/risk/scanner.go`, `policy_bypass.go`, `policy_challenge.go`, `server/internal/scanners/promptinjection/CASCADE.md` |
| **Audit Logger** | `server/internal/audit/` | Writes immutable-style configuration and security audit rows in Postgres (`audit_logs`, `security_audit_logs`), stamps `ActingSurface` and `ActingClientID`, and publishes Svix webhooks via outbox. | `server/internal/audit/logger.go`, `access.go`, `server/internal/audit/securityevent/` |
| **Wide Context & Telemetry** | `server/internal/wide/`, `telemetry/`, `otelpub/`, `otel/` | Accumulates per-request attributes lock-free (`wide.Push`), normalizes events into `urn:telemetry:<origin>:<kind>:<type>`, promotes staged Claude rows, and queries ClickHouse. | `server/internal/wide/context.go`, `server/internal/telemetry/logger.go`, `event_urn.go`, `mcp_attribution.go` |
| **Signal Intelligence (`sigint`)** | `server/internal/sigint/`, `server/internal/telemetry/analytics/signals/` | Compiles multi-label, exclusive, and ordered behavioral sensors/signals over captured conversations and writes versioned `sigint_readings_v2` in ClickHouse. | `server/internal/sigint/impl.go`, `authoring.go`, `server/internal/telemetry/analytics/signals/README.md` |
| **HTTP Guardian** | `server/internal/guardian/` | Safe outbound HTTP client wrapper enforcing SSRF/URL policies, retry budgets, connection pooling, and credential redaction in errors. | `server/internal/guardian/` |
| **Hooks & AHP Backend** | `server/internal/hooks/` | Handles `/rpc/hooks.ingest`, `/ahp` (`hooks/configuration`), and `/transcript` uploads; deduplicates via `(chat_id, external_message_id)` and republishes to OTel. | `server/internal/hooks/README.md` |

---

## 2. Execution & Runtime Binaries (`agents/`, `functions/`, `ts-framework/`)

| Component | Path | Language / Runtime | Responsibility |
| :--- | :--- | :--- | :--- |
| **Managed Assistant Runner** | `agents/runner/` | Rust (`agentkit`, `axum`, `tokio`) | Hosts per-thread agent loops, `McpActor` connection manager, `tool_search` / `bun_run` / `inspect_asset` tools, transcript compaction, and OTel span parenting (`QueuedTurn.otel_parent`). |
| **Code Mode Runner & Shim** | `agents/code-runner/` | Rust + Monty Python | Accepts `yamux` streams on port 8081, spawns one ephemeral Monty worker per execution via `gram-code-worker` (Landlock + seccomp + 2s CPU limit), and proxies tool callbacks to Go. |
| **Runtime Container Image** | `agents/runtime-image/` | Docker, Bun/Node, Shell | Packages assistant runtime environment, CA bundle injection, and headless browser (`lightpanda-supervise.sh`, `sandbox/browser.ts`). |
| **Functions SDK & Runtime** | `ts-framework/functions/`, `functions/` | TypeScript / Node | Provides `Gram.tool()` Zod-typed tool authoring, manifest generation, MCP annotations (`readOnlyHint`, `destructiveHint`), and serverless execution. |

---

## 3. Endpoint, Connectivity & Client Components (`hooks/`, `tunnel/`, `cli/`, `client/`)

| Component | Path | Responsibility |
| :--- | :--- | :--- |
| **Endpoint Hook Relay** | `hooks/relay/`, `hooks/wire/` | Client-side Go binary invoked by coding harnesses; manages local auth ratchet (`stateNeverAuthed`, `stateReady`, `stateBroken`, `stateReauthNeeded`), device spooling (`spool.go`), transcript shipping (`transcript_ship.go`), and block/warn verdicts. |
| **Secure Tunnel** | `tunnel/agent/`, `tunnel/gateway/`, `tunnel/route/` | Customer-side agent dials outbound WebSocket to `tunnel-gateway`; gateway maintains Redis `tunnel_routes:<id>` and `tunnel_connections:<id>` and supports zero-downtime `handoff.v1`. |
| **CLI** | `cli/` | Developer tool for deploying functions/OpenAPI toolsets, managing secrets/profiles, and running Claude Code/MCP helpers. |
| **Dashboard & Elements UI** | `client/dashboard/` | React SPA for configuring MCP servers, viewing telemetry traces/sessions, managing agents/roles/risk policies, and interacting with managed assistants (`src/elements/`). |
| **Local Auth & Observability** | `dev-idp/`, `otel-collector/` | `dev-idp` emulates OAuth 2.1 + WorkOS locally; `otel-collector/config.yaml` routes OTLP telemetry. |

---

## 4. Notable Structural Insight: `guardian` vs. `sigint` vs. `risk`

Reverse-engineering the actual source code prevents common terminology misconceptions:
- **`server/internal/guardian/`** is **not** a behavioral AI safety monitor; it is an outbound HTTP client library with retry/redaction and URL/SSRF policy enforcement.
- **`server/internal/risk/`** is the **real-time and asynchronous content/tool policy engine** (secrets, PII, prompt injection, destructive tools, shadow MCP, policy challenges/bypasses).
- **`server/internal/sigint/`** is **not** signals intelligence on network traffic; it is **conversational Signal Intelligence**—an analytics classifier/compiler evaluating user/assistant conversation transcripts for custom behavioral signals (e.g., frustration, efficacy, policy-relevant patterns) stored in `sigint_readings_v2`.
