# GRAM Observability Architecture Analysis

## 1. Core Observability Philosophy

GRAM's observability stack is built on **OpenTelemetry (OTel) Semantic Conventions** extended with Speakeasy-namespaced attributes (`gram.*`), unified into a **wide-event** storage model in ClickHouse (`telemetry_logs`) alongside domain-specific ClickHouse analytics tables (`agent_events`, `tool_calls`, `trace_summaries`, `risk_findings`, `sigint_readings_v2`).

---

## 2. Wide-Event Context Propagation (`server/internal/wide/`)

As documented in `server/internal/wide/design.md`, GRAM avoids thread-unsafe mutable maps and high-allocation `context.WithValue` chains by using a **lock-free intrusive linked list** (`wide.Push(ctx, attrs...)`):
- Concurrent goroutines within a request safely append key-value attributes via atomic CAS (`context.go`).
- Benchmarks reported in `design.md` (~2,850 ns/op, 2,264 B/op for 10 pushes + 1 emit on arm64) allow request handlers (such as `serving_attribution.go` stamping `gram.mcp_server.id`) to enrich a single wide log event across middleware, auth, and proxy boundaries without passing mutable structs everywhere.

---

## 3. Canonical Telemetry Normalization (`server/internal/telemetry/event_urn.go`)

Every telemetry record written via `telemetry.Logger.CreateLog` (`server/internal/telemetry/logger.go`) is classified using a canonical URN scheme:

```text
urn:telemetry:<origin>:<kind>:<type>
```

| `origin` | `kind` | Source Channel | Code Reference |
| :--- | :--- | :--- | :--- |
| `gram_service` | `log` | Direct server events: `tool_call`, `resource_read`, `chat_completion`, `assistant`, `trigger`, `meta_discovery`, `evaluation`. | `event_urn.go:46-54` |
| `provider_api` | `metric` | Polling external admin APIs (Cursor Admin API, Anthropic Analytics, OpenAI compliance COSTS import). | `event_urn.go:55-60` |
| `provider_otel` | `log` / `metric` | Native OTel logs/metrics shipped by Claude Code (`claude-code:otel:logs`) or Codex (`codex:otel:logs`, `codex:otel:metrics`). | `event_urn.go:71-101` |
| `agent_hook` | `log` / `metric` | Device-side hook relays (`PreToolUse`, `afterAgentResponse`, `skill.activated`, `client.delivery_failed`). | `event_urn.go:63-66, 102-111` |
| `unknown` | `log` | Unrecognized combinations—intentionally preserved rather than guessed "so gaps stay visible." | `event_urn.go:39-40, 67-68` |

---

## 4. ClickHouse Storage & Materialized Pipeline (`server/clickhouse/schema.sql`)

### 4.1 `telemetry_logs` Table
- **Engine & Partitioning:** `MergeTree`, `PARTITION BY toYYYYMMDD(...)`, `ORDER BY (gram_project_id, time_unix_nano, id)`, **90-day TTL**.
- **Tenant Isolation by Sort Key:** Every query must scope to `gram_project_id` first in the primary key (`server/internal/telemetry/README.md`).
- **JSON + Materialized Columns:** Stores arbitrary attributes in ClickHouse `JSON` (`attributes`, `resource_attributes`) while auto-extracting indexed columns at insert time (e.g., `chat_id`, `user_id`, `external_user_id`, `api_key_id`, `tool_name`, `tool_source`, `event_source`, `hook_source`, `mcp_server_id`, `meta_mcp_server_id`, `mcp_client_name`, `event_urn`).
- **Async Insert Posture:** Production writes use `async_insert=1` with `wait_for_async_insert=0` (fire-and-forget); tests override `wait_for_async_insert=1` (`server/internal/telemetry/README.md`).

### 4.2 Staged Attribution Join (`telemetry_logs_staging` + Redis)
A notable engineering solution to upstream telemetry redaction exists in `server/internal/telemetry/mcp_attribution.go` and `server/clickhouse/schema.sql`:
- Claude Code's native OTel `api_request` logs redact custom MCP server/tool names to `mcp_server.name = 'custom'`.
- GRAM parks those OTel rows in `telemetry_logs_staging` (2-day TTL).
- Separately, `hooks/relay/` extracts the unredacted `(server, tool)` pair from the local Claude transcript on `Stop`/`SubagentStop`/`SessionEnd` and writes `MCPAttributionTuple` to Redis under `mcp-attr:tuple:<orgID>:<requestID>` (2-hour TTL; org-scoped because hooks and OTel keys may resolve different projects).
- A scheduled Temporal sweep (`promote_staged_telemetry.go`) joins staged rows against Redis, rewrites `mcp_server.name` / `mcp_tool.name`, acquires an idempotent Redis `SET NX` claim (`MCPPromotionClaimKey`), inserts into `telemetry_logs`, and deletes from staging (with a 30-minute timeout fallback promoting stragglers verbatim).

### 4.3 Downstream Analytics Tables & Materialized Views
- **`trace_summaries` / `trace_summaries_mv`:** Aggregates W3C `trace_id` spans/logs.
- **`tool_calls` / `tool_calls_mv`:** Extracts structured tool-call views from `telemetry_logs`.
- **`agent_events`:** Unified analytics catalog populated from `otel/dialect` (`HookLog`, `GenAI`, etc.) and `SessionObserved` subscribers (`SESSION_OBSERVATIONS.md`).
- **`sigint_readings_v2` & `chat_analysis_scores`:** Stores asynchronous behavioral/efficacy evaluations over captured conversations (`server/internal/telemetry/analytics/signals/README.md`).

---

## 5. Signal Intelligence (`sigint`) & Risk Telemetry

- **`sigint` (`server/internal/sigint/`, `analytics/signals/`):** Compiles declared behavioral sensors (`multi_label`, `exclusive`, `ordered_score`) into ClickHouse `FINAL` queries over `sigint_readings_v2` (2-year TTL). Enforces strict measurement contracts: distinguishing `unmeasured` vs. negative readings, requiring original capture provenance, enforcing 5-second / 25M-row / 4GB physical read budgets, and flagging unsettled 5-minute trailing windows (`signals/README.md`).
- **Risk Findings (`risk_findings`, `risk_finding_states`):** Stores rule-level alerts with `match_redacted` (never raw secrets/PII in LLM-readable Platform MCP responses; `managed_assistant_instructions.txt`).

---

## 6. Observability Coverage Assessment

GRAM provides **exceptionally high visibility** into:
1. Tool calls mediated through GRAM's MCP gateway (`execute_tool`, status, duration, actor, authorizer, downstream target).
2. Prompt/tool/skill events emitted by supported local coding harnesses via `hooks/relay` or `/ahp`.
3. Token usage, cost, model selection, and session counts across both hosted assistants and external providers.

However, observability coverage depends heavily on **ingestion channel completeness** (fail-open hooks, collector availability, 90-day `telemetry_logs` retention, and whether an external agent routes through GRAM vs. bypassing it).
