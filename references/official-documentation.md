# Official Documentation & Inspected Codebases

## 1. Hackathon Sprint Specification

- **[7] Apart Research — Agent Attribution Hackathon (2026):**
  - *Title:* *Rogue AI: Early Warning & Attribution Hackathon* (`agent-attribution-2026`)
  - *URL:* https://apartresearch.com/sprints/agent-attribution-2026
  - *Tracks:* **Collect**, **Simulate**, **Attribute**
  - *Type 1 Constraint:* Official listing records zero confirmed examples for *"Rogue agent, acting on its own or steering other agents."*

---

## 2. Production Control-Plane Codebase (`speakeasy-api/gram`)

- **[10] Speakeasy API — GRAM / Speakeasy Control Plane (`speakeasy-api/gram`):**
  - *Repository URL:* https://github.com/speakeasy-api/gram
  - *Inspected Commit:* `3a92a442` (static read-only inspection, December 2026)
  - *Verified Documentation & Source Files Inspected:*
    - Top-level docs & orchestration: `README.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `compose.yml`, `pitchfork.toml`, `otel-collector/config.yaml`
    - Go gateway & workers: `server/main.go`, `server/cmd/gram/{start.go, replaysessions.go}`, `server/internal/mcp/{impl.go, serveendpoint.go, serving_attribution.go, toolcall_events.go, workload_session.go}`, `server/internal/gateway/{proxy.go, security.go}`, `server/internal/metamcp/`
    - Authorization & assistants: `server/internal/agentmanagement/{authorize.go, delegable.go, policy.go, service.go}`, `server/internal/agentownership/ownership.go`, `server/internal/agentgateway/gatewayid.go`, `server/internal/assistants/{execution_credentials.go, infer_intent.go, managed_assistant_instructions.txt}`, `server/internal/workloadidentity/admissionlookup.go`, `server/internal/background/triggers/app.go`
    - Sandboxes & Hooks: `server/internal/codemode/README.md`, `agents/code-runner/{README.md, src/wire.rs}`, `agents/runner/{README.md, src/runtime.rs, src/wire.rs, src/mcp_actor.rs, src/peer_guard.rs}`, `server/internal/hooks/README.md`, `hooks/relay/runner.go`, `tunnel/README.md`, `ts-framework/functions/src/framework.ts`
    - Telemetry, Audit & Risk: `server/clickhouse/schema.sql`, `server/internal/wide/{design.md, context.go}`, `server/internal/telemetry/{README.md, SESSION_OBSERVATIONS.md, event_urn.go, mcp_attribution.go, tool_usage_authorizer.go, analytics/signals/README.md}`, `server/internal/toolcallobserver/observer.go`, `server/internal/audit/{logger.go, access.go}`, `server/internal/risk/{scanner.go, policy_bypass.go}`, `server/internal/scanners/promptinjection/CASCADE.md`, `server/internal/sigint/impl.go`, `server/internal/guardian/`
  - *Complete File-Level Source Index:* See `../technical-analysis/gram-reverse-engineering/gram_reference_sources.md`.
