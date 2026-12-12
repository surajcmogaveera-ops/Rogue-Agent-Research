# GRAM Logging, Auditing, and Distributed Tracing

## 1. Dual-Store Audit & Telemetry Design

GRAM cleanly separates **immutable-style administrative/security audit logs** (stored transactionally in PostgreSQL) from **high-volume operational, behavioral, and tool-execution telemetry** (stored in ClickHouse and exported via OpenTelemetry).

---

## 2. PostgreSQL Audit Trail (`server/internal/audit/`)

### 2.1 Audit Log Tables & Categories
Migrations in `server/migrations/` and writers in `server/internal/audit/` establish three audit surfaces:
- `audit_logs` (configuration mutations, RBAC/role updates, access requests, agent lifecycle/policy changes)
- `security_audit_logs` (`20261029234124_security_audit_logs.sql`, `server/internal/audit/securityevent/`)
- `internal_audit_events` (`20261104224205_internal_audit_events.sql`)

### 2.2 Mandatory Request Attribution (`audit.StampRequest`)
Every audit write flows through `Logger.log` (`server/internal/audit/logger.go`), which calls `StampRequest(ctx, &entry.Params)` before inserting:
1. **`ActorID` / `ActorType`:** When an authenticated agent principal acts (`contextvalues.AuthenticatedActor`), `applyAuthenticatedActor` overwrites actor identity as `urn.PrincipalTypeAgent`.
2. **`ActingSurface`:** Explicitly stamped (`SurfaceUnknown` if unattributable; `NULL` strictly reserved for pre-attribution legacy rows).
3. **`ActingClientID`:** Records the OAuth client ID if acting via OAuth, or `NULL` when absent (explicitly distinguishing "no OAuth client" from blank string).
4. **Before/After Snapshots & Metadata:** Records `BeforeSnapshot`, `AfterSnapshot`, and structured `Metadata` (e.g., `SensitiveScopesAdded` in `audit/access.go`).
5. **Outbox Webhook Streaming:** Publishes `AuditLogCreatedPayloadV1` via transactional outbox (`svixrelay/`) to external SIEM/webhook consumers unless `WithoutOutbox()` is used for operator backfills.

---

## 3. Distributed Tracing (OpenTelemetry W3C Trace Context)

- **Server & Goa Middleware:** `middleware.TraceMethods` wraps Goa RPC endpoints; `otelhttp` propagates `W3C traceparent` across outbound HTTP proxy calls (`server/internal/gateway/security.go`).
- **Managed Assistant Span Parenting (`agents/runner/src/runtime.rs`):**
  - When a turn is admitted (`thread_turn` span), `QueuedTurn` captures `otel_parent: opentelemetry::Context`.
  - The asynchronous Tokio thread loop parents its `assistant.turn` span under `otel_parent` rather than keeping the HTTP admission span open, linking admission -> LLM completion -> `McpActor` tool calls (`mcp_trace_decorator`) into a single distributed trace (`runtime.rs:64-72`).
- **ClickHouse Span & Trace Linkage:** `telemetry_logs` stores `trace_id FixedString(32)` and `span_id FixedString(16)`, feeding `trace_summaries_mv` (`server/clickhouse/schema.sql:168-325`).

---

## 4. Tool Call & Agent Event Telemetry Records

### 4.1 Gateway Tool Call Records (`server/internal/mcp/toolcall_events.go`)
Every hosted/proxied MCP `tools/call` emits a GenAI semconv `execute_tool` OTel log record via `otelpub.Logger.Log` containing:
- **Call & Session Identifiers:** `gen_ai.tool.call.id`, `gen_ai.conversation.id`, `gram.mcp.session.id`, `gram.chat.id`
- **Tool & Server Coordinates:** `gen_ai.tool.name`, `gram.tool.urn`, `gram.toolset.slug`, `gram.mcp_server.id`, `gram.meta_mcp_server.id`, `gram.mcp.url`
- **Caller & Actor Attribution:**
  - `user.id` (`external_user_id`), `auth_user_id` (`payload.userID` if same org), `user.email`
  - `authorization.actor.type` (`agent`) & `authorization.actor.id` (`c.agentID`)
  - `gram.mcp.client.name` & `gram.mcp.client.version` (**explicitly documented in `schema.sql` as self-reported at `initialize` or `_meta` and untrusted—attribution hint only**)
- **Outcome & Timing:** `http.response.status_code`, `tool_call_duration`, `error.type` (`tool_error`, shareable error code, or HTTP status), `error.message`, and `gram.tool_call.interrupt_reason` (distinguishing server deploy shutdowns from tool failures).

### 4.2 Narrow Content-Free Success Signals (`server/internal/toolcallobserver/observer.go`)
For lightweight usage/efficacy tracking without payload retention, `SuccessObservation` records only `(OrganizationID, UserID, ProjectID, MCPServerID, ToolName, SucceededAt)`—explicitly excluding tool arguments, result content, headers, URLs, or session data.

### 4.3 Hook & Transcript Records (`server/internal/hooks/README.md`)
- `/rpc/hooks.ingest` writes telemetry rows and republishes them to `gram.otel.v1.InboundLogRecord` with `gram.hook.adapter`, `gram.hook.raw_event_name`, `gram.hook.canonical_event_type`, `gram.hook.permission_type`, `gram.hook.turn_id`, `gram.hook.decision`, `gram.session.id`, `user.id`, and `user.email`.
- Idempotency keys and `(chat_id, external_message_id)` unique indexes deduplicate retries from `hooks/relay/spool.go` and Cowork `/transcript` uploads.

---

## 5. Challenge & Bypass Auditability (`server/internal/risk/`, `schema.sql`)

- Warn-policy challenges mint short links (`<site>/ack#<token>`, 10-minute link TTL, 5-minute approval window for the exact `callFingerprint` and user) logged in `audit_logs` and ClickHouse `authz_challenges` (`server/internal/hooks/README.md`, `server/internal/risk/scanner.go`).
- Risk policy bypass requests (`policy_bypass.go`) track `requested -> approved | denied | revoked` state transitions in Postgres.
- Sensitive matched values (`match_redacted`, `match_fingerprint`) are redacted/hashed before exposure to Platform MCP tools so assistants investigating incidents cannot exfiltrate raw secrets (`managed_assistant_instructions.txt`).
