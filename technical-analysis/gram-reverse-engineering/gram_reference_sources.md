# GRAM Reference Sources & Verified Code Citations

All claims in `technical-analysis/gram-reverse-engineering/` are derived strictly from static inspection of the `speakeasy-api/gram` repository (`https://github.com/speakeasy-api/gram`, commit `3a92a442c01f...`, inspected read-only) and are indexed below by component.

---

## 1. Top-Level Documentation & Configuration

| Reference Path | Description |
| :--- | :--- |
| `README.md` | Product overview, Speakeasy Control Plane rebranding note, supported AI providers, tech stack. |
| `CLAUDE.md` | Monorepo structure guide, local stack tooling (`./zero`, `mise`, `pitchfork`), Platform/Admin MCP rules. |
| `CONTRIBUTING.md` | Local auth (`dev-idp`), WorkOS emulation, `assistant-relay`, and `mise seed` workflows. |
| `compose.yml` | Local infrastructure containers: PostgreSQL 18, Redis, Temporal, ClickHouse `26.6.8.7-distroless`. |
| `pitchfork.toml` | Process daemon topology (`server`, `worker`, `streams`, `dashboard`, `assistant-runtime`, `code-runtime`, `tunnel-gateway`, `dev-idp`). |

---

## 2. Server Core, MCP Gateway & Code Mode

| Reference Path | Key Symbols / Contents Verified |
| :--- | :--- |
| `server/main.go` | Server CLI entrypoint. |
| `server/cmd/gram/start.go` | HTTP/Goa mux wiring and service initialization. |
| `server/cmd/gram/replaysessions.go` | Bounded historical session observation replay CLI. |
| `server/internal/mcp/impl.go` | `ServePublic` (line 1342) public MCP HTTP endpoint handler. |
| `server/internal/mcp/serveendpoint.go` | `enforceCustomDomainLockdown`, `attributeMCPBandwidthServer`, endpoint resolution. |
| `server/internal/mcp/serving_attribution.go` | `resolveServingAttribution`, `servingServerID` (separating attribution from authz). |
| `server/internal/mcp/toolcall_events.go` | `toolCall`, `record`, `publishToolCallRecord`, `toolCallCaller` (`execute_tool` OTel log records). |
| `server/internal/mcp/workload_session.go` | `workloadSessionReach`, `workloadSessionCredential`, issuer- vs resource-bound ceilings. |
| `server/internal/gateway/proxy.go` | OpenAPI HTTP tool execution proxy. |
| `server/internal/gateway/security.go` | `processSecurity`, `AppliedCredential`, header redaction, `otelhttp` propagation. |
| `server/internal/metamcp/impl.go`, `membership.go` | MetaMCP virtual gateway aggregation and member binding. |
| `server/internal/agentgateway/gatewayid.go` | `GatewayID` synthetic deterministic agent gateway UUID (`uuid.NewSHA1`). |
| `server/internal/codemode/README.md` | Code Mode architecture, `yamux` protocol 2, per-callback re-authorization, `unknown` outcome semantics, GKE sandbox pooling. |
| `agents/code-runner/README.md`, `src/wire.rs` | `gram-code-runner` and `gram-code-worker` (Monty runtime, `max_checkouts_per_worker=1`, Landlock, seccomp, `RLIMIT_CPU=2s`). |

---

## 3. Assistants, Agents, Workload Identity & Triggers

| Reference Path | Key Symbols / Contents Verified |
| :--- | :--- |
| `server/internal/assistants/execution_credentials.go` | User-backed vs. userless turn credential minting (`AuthorizerUserID`, `SelectionProfileVersionID`). |
| `server/internal/assistants/infer_intent.go` | `InferIntent` using `anthropic/claude-haiku-4.5` via OpenRouter. |
| `server/internal/assistants/managed_assistant_instructions.txt` | System instructions for managed assistants (including `match_redacted` rules and telemetry querying). |
| `agents/runner/README.md`, `src/runtime.rs`, `src/wire.rs` | `RuntimeHost`, `QueuedTurn`, `otel_parent` propagation, `ConfiguredThread`. |
| `agents/runner/src/mcp_actor.rs` | `McpActor`, `McpCmd` (`EnsureConnected`, `ConnectForTool`, `ReconnectTool`), retry cooldowns. |
| `agents/runner/src/peer_guard.rs` | `reject_same_host`, `is_same_host` blocking `bun_run` from hitting runner control endpoints. |
| `server/internal/agentmanagement/authorize.go` | `RequireHuman`, `ordinaryHumanAuth`, `HumanContext.LiveGrants`. |
| `server/internal/agentmanagement/delegable.go` | `ListDelegableGrants`, `DelegableGrantsFor` intersection ceiling. |
| `server/internal/agentmanagement/service.go` | Platform MCP omission rationale for agent credential issuance and role assignment. |
| `server/internal/agentownership/ownership.go` | `LatchOwnerLossByUser`, `LatchOwnerLossByMembership`. |
| `server/internal/workloadidentity/admissionlookup.go` | `IsAdmitted`, `AdmissionParams` tenant-scoped workload admission. |
| `server/internal/background/triggers/app.go` | Trigger definitions (`slack`, `msteams`, `linear`, `github`, `cron`, `wake`, `speakeasy_slack`). |

---

## 4. Hooks, Tunnel & Tools

| Reference Path | Key Symbols / Contents Verified |
| :--- | :--- |
| `server/internal/hooks/README.md` | `/rpc/hooks.ingest` (`hook.ingest.v1`), `/ahp` (`hooks/configuration`), `/transcript` (`claude.transcript.v1`), Cowork `/ack#<token>` warnings. |
| `hooks/relay/runner.go` | `NewRunner`, `agenthooks.FailOpen`, auth ratchet (`stateNeverAuthed`, `stateReady`, `stateBroken`, `stateReauthNeeded`), `OnPromptSubmitted`, `OnToolPre`, `OnToolPost`, `OnStop`, `OnSubagentStop`. |
| `tunnel/README.md` | `tunnel-agent`, `tunnel-gateway`, Redis `tunnel_routes:<id>`, `X-Gram-Tunnel-Id`, `X-Speakeasy-Identity`, `handoff.v1`. |
| `ts-framework/functions/src/framework.ts` | `Gram.tool()`, `ToolAnnotations` (`readOnlyHint`, `destructiveHint`, etc.), `ManifestTool`. |

---

## 5. Observability, Telemetry, Audit & Risk

| Reference Path | Key Symbols / Contents Verified |
| :--- | :--- |
| `server/internal/wide/design.md`, `context.go` | Lock-free linked-list wide-event context propagation (`wide.Push`). |
| `server/internal/telemetry/README.md` | ClickHouse wide-event model, `squirrel` queries, `async_insert=1` / `wait_for_async_insert=0` posture. |
| `server/internal/telemetry/SESSION_OBSERVATIONS.md` | `SessionObserved` projection and `replay-session-observations` limitations. |
| `server/internal/telemetry/event_urn.go` | `deriveEventURN`, `deriveHookEventURN` (`urn:telemetry:<origin>:<kind>:<type>`). |
| `server/internal/telemetry/mcp_attribution.go` | `MCPAttributionTuple`, `MCPAttributionTupleKey`, `MCPPromotionClaimKey`. |
| `server/internal/telemetry/tool_usage_authorizer.go` | `authorizerUserIDsForUserFilters`, `authorizerLabels` mapping agent calls back to authorizing humans. |
| `server/internal/telemetry/analytics/signals/README.md` | `sigint` measurement contracts, physical read budgets, and `sigint:benchmark`. |
| `server/clickhouse/schema.sql` | `telemetry_logs` (90-day TTL), `telemetry_logs_staging` (2-day TTL), `trace_summaries`, `agent_events`, `tool_calls`, `sigint_readings_v2`, `risk_findings`, `authz_challenges`. |
| `server/internal/toolcallobserver/observer.go` | `SuccessObservation` content-free tool-success signal. |
| `server/internal/audit/logger.go`, `access.go` | `Logger.log`, `StampRequest`, `ActingSurface`, `ActingClientID`, outbox webhook publishing. |
| `server/internal/risk/scanner.go`, `policy_bypass.go` | `RiskScanner`, `RealtimeScanRequest`, `ShadowMCPPolicy`, `HasAcknowledgedChallenge`, bypass request states. |
| `server/internal/scanners/promptinjection/CASCADE.md` | Jev prefilter + Sonnet confirmation judge prompt injection cascade. |
| `server/internal/sigint/impl.go` | `sigint` signal evaluation service (`multi_label`, `exclusive`, `ordered_score`). |
| `server/internal/guardian/` | Outbound HTTP `Policy` client with SSRF controls, retries, and secret redaction. |
| `otel-collector/config.yaml` | OpenTelemetry collector pipeline configuration. |
