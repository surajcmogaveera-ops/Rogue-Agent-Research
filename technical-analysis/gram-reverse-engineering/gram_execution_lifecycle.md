# GRAM Execution Lifecycle Analysis

GRAM executes AI-related operations through **four distinct execution lifecycles**. Tracing each lifecycle reveals where GRAM exercises direct runtime control versus where it merely observes an external harness.

---

## 1. Lifecycle A: Hosted / Gateway MCP Tool Call (`ServePublic`)

When an external MCP client (IDE, CLI, or custom agent) or GRAM's own assistant calls an MCP endpoint (`/mcp/<slug>` or a MetaMCP/Project/Agent Gateway):

```mermaid
sequenceDiagram
    participant Client as External Agent / MCP Client
    participant MCP as server/internal/mcp (ServePublic)
    participant Auth as Authz / Workload / Lockdown
    participant GW as gateway.Proxy / Remote / Tunnel / Fn
    participant Upstream as Downstream API / MCP Server
    participant Obs as otelpub / wide -> ClickHouse

    Client->>MCP: JSON-RPC tools/call (Bearer / Gram-Key / OAuth)
    MCP->>Auth: Resolve endpoint, custom-domain IP lockdown, RBAC/agent policy
    Auth-->>MCP: AuthContext + ServingAttribution (mcp_server_id)
    MCP->>MCP: Tool filtering + schema / approval checks
    MCP->>GW: Dispatch tool call (inject server-side env/OAuth credentials)
    GW->>Upstream: Outbound HTTP / MCP / yamux tunnel / Function call
    Upstream-->>GW: Response payload + status
    GW-->>MCP: Redacted headers + ToolResult + ToolCallMetrics
    MCP-->>Client: MCP JSON-RPC result
    MCP->>Obs: publishToolCallRecord (execute_tool OTel log) + SuccessRecorder
```

### Step-by-Step Mechanics (Observed in Code)
1. **Ingress & Domain Lockdown (`server/internal/mcp/serveendpoint.go`):** `ServePublic` resolves the target MCP server or MetaMCP/Agent Gateway. `enforceCustomDomainLockdown` returns `403` on the public host if the organization configured a custom domain IP allowlist (unless arriving via custom domain or `SurfacePrivateNetwork`).
2. **Authentication & Policy Admission (`server/internal/mcp/workload_session.go`, `server/internal/agentmanagement/authorize.go`):** Validates user session, API key, OAuth 2.1 access token, or workload admission token. For agent/workload sessions, GRAM checks live agent policy intersected with the agent owner's live grants (`DelegableGrantsFor`).
3. **Serving Attribution (`server/internal/mcp/serving_attribution.go`):** `resolveServingAttribution` stamps `gram.mcp_server.id` onto `wide.Push` and the active OTel span **without altering authorization markers**.
4. **Tool Dispatch & Credential Injection (`server/internal/gateway/proxy.go`, `security.go`):**
   - For OpenAPI tools, `processSecurity` reads declared security schemes (`apiKey`, `http` bearer/basic, OAuth) from merged user/saved/system environments, injects headers/query params, and records `AppliedCredential` metadata (`attrRecorder.RecordRequestHeaders(..., true)` with redaction).
   - For tunneled servers (`tunnel/README.md`), `gram-server` overwrites any caller-supplied `X-Gram-Tunnel-Id` and forwards over `yamux` via `tunnel-gateway`.
5. **Telemetry Emission (`server/internal/mcp/toolcall_events.go`):** `publishToolCallRecord` emits a GenAI semconv `execute_tool` OTel log record via `otelpub.Logger.Log` carrying `gen_ai.tool.call.id`, `gen_ai.tool.name`, `http.response.status_code`, `tool_call_duration`, `authorization.actor.type`/`id` (if agent), and `auth_user_id`. Telemetry failure is logged as a warning and **never fails the tool response**.

---

## 2. Lifecycle B: Gateway Code Mode (`codemode` + `gram-code-runner`)

When a MetaMCP/Project Gateway operates in **Code Mode**, the agent does not invoke tools one-by-one over MCP; instead, it submits Python code to a sandboxed interpreter:

```mermaid
sequenceDiagram
    participant Client as Agent Calling MetaMCP
    participant Coord as server/internal/codemode (Coordinator)
    participant Runner as gram-code-runner (Rust, port 8081)
    participant Worker as gram-code-worker (Monty Python)
    participant Host as Code Mode Host Callbacks

    Client->>Coord: tools/call execute_code(code)
    Coord->>Coord: Acquire local concurrency slot (<=3s wait)
    Coord->>Runner: yamux stream: frame{version:2, execution_id, code, wall_ms}
    Runner->>Worker: Checkout 1 fresh idle worker (Landlock+seccomp+2s CPU)
    Runner-->>Coord: frame{started}
    loop Up to 64 helper attempts / 8 concurrent
        Worker->>Runner: Python calls call()/search()/describe()/servers()/connect()
        Runner->>Coord: frame{callback{id, method, args}}
        Coord->>Host: Re-run issuer admission + refresh grants + intersect boundary
        Host-->>Coord: JSON value or bounded RuntimeError
        Coord-->>Runner: frame{callback_result{id, value|error}}
    end
    Worker-->>Runner: Result / Exception / Captured stdout (<=16 KiB)
    Runner-->>Coord: frame{complete | error} (Worker process killed immediately)
    Coord-->>Client: Structured tool result (with dispatch outcome)
```

### Critical Execution Properties (`server/internal/codemode/README.md`, `agents/code-runner/README.md`)
- **Zero-Reuse Ephemeral Workers:** `max_checkouts_per_worker = 1`. Every execution runs in a fresh `monty` process killed upon completion or timeout.
- **Per-Callback Re-Authorization:** Host construction runs under a 30-second execution context, and **each callback helper re-runs issuer admission, bypasses the session-policy cache, refreshes grants, and intersects them with the admission boundary**.
- **Explicit Dispatch Uncertainty Modeling:** Only `admission_refused` and `capacity_exceeded` prove code never ran. Transport failure after `started` produces an explicit `unknown` outcome—never an automatic retry—because side-effecting callbacks may already have executed upstream.

---

## 3. Lifecycle C: Managed Assistant Turn (`assistants` + `agents/runner`)

Managed assistants run inside GRAM-orchestrated sandboxes (`agents/runner/README.md`, `server/internal/assistants/`):

1. **Trigger or User Input:** A turn begins via dashboard/Elements chat, Platform API, or a Temporal-dispatched trigger (`slack`, `msteams`, `github`, `linear`, `cron`, `wake` in `server/internal/background/triggers/app.go`).
2. **Identity & Credential Minting (`server/internal/assistants/execution_credentials.go`):**
   - Resolves workload identity (`assistantidentity.Active`).
   - Distinguishes user-backed turns (`identity.HumanKnown == true`, setting `credential.Principal = agent:<id>` and `AuthorizerUserID = identity.UserID`) from userless/scheduled turns (setting `Principal = workload:<issuer>:<subject>` and empty `AuthorizerUserID`).
   - Binds an immutable `SelectionProfileVersionID` and mints a short-lived turn credential (`assistantTokens.MintTurnCredential`).
3. **Turn Dispatch (`agents/runner/src/runtime.rs`, `wire.rs`):**
   - Server sends `POST /threads/{thread_id}/turn` with `input`, optional `input_parts`, `auth_token`, `mcp_servers`, and W3C OTel trace context (`otel_parent`).
   - Runner checks idempotency (`RuntimeHost.seen`), bootstraps the per-thread Tokio task if absent, and queues `QueuedTurn` (one active turn at a time per thread).
4. **ReAct-Style Loop (`agentkit_loop`):**
   - The runner streams completions from the Go server's `/chat/completions` proxy (which routes to OpenRouter/Anthropic/etc. and persists transcript messages).
   - Tool calls execute either locally inside the sandbox (`bun_run`, `inspect_asset`, `tool_search`) or over MCP via `McpActor` (`agents/runner/src/mcp_actor.rs`), using the turn's minted bearer token.
   - `peer_guard.rs` blocks any code inside `bun_run` from calling the runner's own `/state`, `/threads/{id}/turn`, or `/interrupt` HTTP endpoints on loopback or pod IP.

---

## 4. Lifecycle D: External Coding-Agent Hook Interception (`hooks/relay`)

When users run external agents (Claude Code, Cursor, Codex, OpenCode, Pi, Vibe, OpenClaw):

1. **Pre-Execution Interception (`hooks/relay/runner.go`):** `OnPromptSubmitted`, `OnToolPre`, and `OnPermission` post synchronously to `/rpc/hooks.ingest` (`hook.ingest.v1`) or `POST /ahp` (`turn.start`, `user.message.inbound`, `tool.before`).
2. **Real-Time Risk Scan (`server/internal/risk/scanner.go`):** Evaluates text against enabled blocking/warning policies (secrets, PII, prompt injection, destructive tools, shadow MCP). Returns `allow` or `deny` (`policy_denied`) or a Cowork/Claude challenge link (`/ack#<token>`).
3. **Resilience vs. Enforcement Tradeoff (`hooks/relay/runner.go`):**
   - `agenthooks.WithPolicy(Fail: agenthooks.FailOpen)` prevents broken hooks from bricking local developer tools.
   - A local **credential ratchet** (`stateNeverAuthed` -> fail-open; `stateBroken` / `stateReauthNeeded` -> tool events fail-closed) prevents silent bypass by deleting cached credentials.
4. **Post-Execution & Transcript Backfill (`OnToolPost`, `OnStop`, `OnSubagentStop`):** Reports outcomes, spools failed deliveries locally (`hooks/relay/spool.go`), and—in Claude Cowork VMs—ships raw JSONL transcripts to `POST /transcript` (`server/internal/hooks/README.md`).
