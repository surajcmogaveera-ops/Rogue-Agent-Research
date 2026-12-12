# GRAM Repository Structure Analysis

## 1. Overview

The `speakeasy-api/gram` repository is a polyglot monorepo written primarily in **Go** (control plane, API server, Temporal workers, CLI, hooks relay, secure tunnel), **TypeScript/React** (dashboard, admin UI, serverless functions SDK), **Rust** (managed assistant runtime and ephemeral Python Code Mode runner), and **Python** (stream/risk helpers such as `pystreams`). Local orchestration is managed via `mise.toml`, `pitchfork.toml`, `compose.yml`, and `./zero`.

---

## 2. Top-Level Directory Map

| Path | Language / Tech | Architectural Role | Verification Source |
| :--- | :--- | :--- | :--- |
| `server/` | Go, SQL, Goa | Core backend API server, MCP gateway, authz/RBAC, Temporal workflows, risk scanners, OTel/telemetry ingestion, Postgres & ClickHouse schemas. | `server/main.go`, `CLAUDE.md` |
| `agents/runner/` | Rust (`axum`, `agentkit`) | Managed assistant runtime (`gram-runner`) executing multi-turn LLM loops, tool search, `bun_run`, and MCP actor connections. | `agents/runner/README.md`, `agents/runner/Cargo.toml` |
| `agents/code-runner/` | Rust + Monty Python | Ephemeral sandboxed Python interpreter (`gram-code-runner`, `gram-code-worker`) for Gateway Code Mode over yamux. | `agents/code-runner/README.md`, `agents/code-runner/src/` |
| `agents/runtime-image/` | Docker, JS/Shell | Container image packaging `agents/runner` and sandbox runtime tooling (e.g., Lightpanda browser supervision, CA bundles). | `agents/runtime-image/Dockerfile`, `agents/runtime-image/init.sh` |
| `hooks/` | Go, Shell, PowerShell | Endpoint hook relay binary (`hooks/relay/`), wire types (`hooks/wire/`), generated Go SDK (`hooks/sdk/`), and installers (`install.sh`, `install.ps1`). | `hooks/relay/runner.go`, `server/internal/hooks/README.md` |
| `cli/` | Go | User-facing CLI (`gram`) for deploying functions/toolsets, auth, MCP interactions, and local workflows. | `cli/main.go`, `cli/internal/` |
| `client/dashboard/` | TypeScript, React, Vite | Primary web console, including Speakeasy Elements chat UI (`client/dashboard/src/elements/`) and consent pages. | `CLAUDE.md`, `client/dashboard/package.json` |
| `client/admin/` | TypeScript, React | Internal staff administration UI. | `client/admin/package.json` |
| `functions/` | TypeScript / Node | Serverless function execution runtime powering GRAM Functions. | `CLAUDE.md`, `functions/` |
| `ts-framework/` | TypeScript | Authoring SDK (`@gram-ai/functions`, `create-function`, `functions-compat`) exposing `Gram.tool()` and manifest compilation. | `ts-framework/functions/src/framework.ts` |
| `tunnel/` | Go | Speakeasy Secure Tunnel (`tunnel/agent`, `tunnel/gateway`, `tunnel/wire`, `tunnel/route`) bridging private MCP servers over WebSocket + yamux. | `tunnel/README.md` |
| `otel-collector/` | YAML / OTel | OpenTelemetry collector configuration routing spans/logs/metrics to backend ingestion. | `otel-collector/config.yaml` |
| `dev-idp/` & `dev-idp-dashboard/` | Go, SQLite, React | Local OAuth 2.1 + WorkOS emulator for credential-less local development and testing. | `CONTRIBUTING.md`, `dev-idp/design/` |
| `mock-oidc/` | Go | Mock OIDC provider for testing admin/workload authentication flows. | `pitchfork.toml`, `mock-oidc/` |
| `plog/` | Go | Structured log parser/formatter utility for `slog` JSON logs. | `plog/README.md` |
| `pystreams/` | Python | Python streaming & Presidio false-positive analysis utilities. | `pystreams/README.md` |
| `seed/` | SQL / Scripts | Idempotent local and demo organization seed data (tools, ~180 sessions, telemetry, risk findings). | `CONTRIBUTING.md`, `seed/demo/README.md` |
| `infra/` | Protobuf / Buf | Shared protobuf contracts (e.g., `gram.risk.v1`) and infrastructure definitions. | `buf.yaml`, `infra/` |

---

## 3. Internal Structure of `server/`

The `server/` directory follows a strict **design-first + generated-data-access** architecture (`CLAUDE.md`):

```text
server/
├── main.go                    # Entrypoint delegating to cmd/gram
├── cmd/
│   ├── gram/                  # Main server, worker, streams, private ingress, replay commands
│   ├── dev-mcp/               # Local development MCP harness
│   ├── riskjudgebench/        # Benchmark for LLM risk judges
│   ├── risk-pi-report/        # Prompt injection reporting tool
│   ├── sigint-bench/          # ClickHouse sigint benchmark
│   └── skillefficacybench/    # Skill efficacy evaluation benchmark
├── design/                    # Goa v3 API DSL definitions (~60+ service specs)
├── gen/                       # Auto-generated Goa HTTP handlers, transports, and types
├── database/                  # Canonical PostgreSQL schema (schema.sql) and sqlc.yaml
├── migrations/                # Atlas-managed PostgreSQL migrations
├── clickhouse/                # ClickHouse DDL (schema.sql) and migrations
└── internal/                  # ~150 Go packages implementing domain services
```

### Key `server/internal/` Package Groupings

1. **MCP & Gateway Mediation:** `mcp/`, `gateway/`, `metamcp/`, `hostedmcp/`, `remotemcp/`, `tunneledmcp/`, `unproxiedmcp/`, `platformmcp/`, `adminmcp/`, `agentgateway/`, `codemode/`.
2. **Tools, Skills & Functions:** `tools/`, `toolsets/`, `toolconfig/`, `toolparams/`, `toolref/`, `openapi/`, `functions/`, `deployments/`, `skills/`, `plugins/`.
3. **Assistants, Agents & Workload Identity:** `assistants/`, `agents/`, `agentmanagement/`, `agentownership/`, `agentsurface/`, `workloadidentity/`, `workloadpolicy/`, `workloadadmission/`, `chats/`, `chatsessions/`, `background/triggers/`.
4. **Telemetry, Observability & Signal Intelligence:** `telemetry/`, `wide/`, `attr/`, `otel/`, `otelpub/`, `otlp/`, `o11y/`, `toolcallobserver/`, `sigint/`, `audit/`, `auditapi/`.
5. **Security, Authz & Risk:** `auth/`, `authz/`, `mcpauthz/`, `mcpapproval/`, `usersessions/`, `remotesessions/`, `risk/`, `scanners/`, `intentpolicies/`, `guardian/`, `secretscanning/`, `secretmask/`, `contentmac/`, `orgencryption/`.

---

## 4. Code Generation, Data Stores, and Local Orchestration

- **PostgreSQL + SQLc + Atlas:** `server/database/schema.sql` and `**/queries.sql` compile into typed Go repository packages (`**/repo/`). Migrations are tracked in `server/migrations/atlas.sum`.
- **ClickHouse + Squirrel:** Because `sqlc` does not support ClickHouse, `server/internal/telemetry/repo/queries.sql.go` uses the `squirrel` query builder against `server/clickhouse/schema.sql` (`server/internal/telemetry/README.md`).
- **Goa v3:** `server/design/*.go` defines all RPC/REST endpoints, security schemes, and types, generating `server/gen/`.
- **Infrastructure Containers (`compose.yml`):** Local and development deployments depend on PostgreSQL 18 (with `pgvector`), Redis, Temporal, and ClickHouse (`26.6.8.7-distroless`).
- **Process Supervision (`pitchfork.toml`):** Coordinates `dev-idp`, `admin`, `mock-oidc`, `mock-mcp`, `server`, `worker`, `streams`, `dashboard`, `assistant-runtime`, `assistant-relay`, `tunnel-gateway`, and `code-runtime`.

---

## 5. Summary Observations on Repository Scope

- The codebase exhibits heavy active investment in **agent identity separation** (`agents`, `agentmanagement`, `workloadidentity`), **telemetry normalization** (`telemetry`, `wide`, `otelpub`, `event_urn.go`), **real-time guardrails** (`risk`, `scanners/promptinjection`, `hooks`), and **sandboxed execution** (`agents/runner`, `agents/code-runner`).
- Notably, benchmark and evaluation binaries exist directly inside `server/cmd/` (`riskjudgebench`, `sigint-bench`, `skillefficacybench`, `skillsuggestbench`), demonstrating empirical internal evaluation of risk judges and behavioral signal queries.
