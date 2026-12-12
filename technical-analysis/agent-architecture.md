# Technical Analysis: Agent Architecture & Control-Plane Infrastructure

## 1. Title & Research Objective
Analyze how modern LLM agent loops and enterprise MCP control planes are architected—comparing idealized **ReAct** orchestration with the verified production architecture of **`speakeasy-api/gram`** (`commit 3a92a442`)—to pinpoint exactly where agent autonomy, execution boundaries, and telemetry diverge.

---

## 2. Background & Context
Classical LLM studies model agents as a clean single-process prompt loop: *Reason (`Thought`) -> Tool Call (`Action`) -> Result (`Observation`)* (Yao et al., ICLR 2023 [1]). Real production deployments wrap that loop inside multi-service gateways, credential brokers, ephemeral sandboxes, background schedulers, and asynchronous log pipelines. Attribution fails when safety frameworks assume idealized single-loop visibility that production systems omit.

---

## 3. Scope & Methodology
- **Scope:** Canonical single-agent/multi-agent execution models paired with static source-code reverse engineering of `speakeasy-api/gram`.
- **Methodology:** Direct inspection of Go, Rust, TypeScript, and ClickHouse/PostgreSQL definitions recorded in [`./gram-reverse-engineering/`](./gram-reverse-engineering/gram_overview.md). Every architectural assertion maps to an explicit source file.

---

## 4. Technical Analysis

### 4.1 Five-Plane Architecture of a Modern MCP Control Plane (`speakeasy-api/gram`)
As documented in [`./gram-reverse-engineering/gram_architecture_analysis.md`](./gram-reverse-engineering/gram_architecture_analysis.md), production agent mediation decomposes into five architectural planes (see [`../diagrams/README.md`](../diagrams/README.md)):

| Plane | Concrete Implementation in `speakeasy-api/gram` | Architectural Function | Verified Code Evidence |
| :--- | :--- | :--- | :--- |
| **1. Gateway & Mediation** | Go / Goa HTTP + `ServePublic` MCP endpoint + MetaMCP + `gateway/security.go` | Authenticates requests, resolves virtual toolsets, strips/injects upstream API credentials, enforces SSRF/prompt-injection/risk gates | `server/internal/mcp/impl.go`, `serveendpoint.go`, `gateway/security.go` |
| **2. Assistant & Execution Runtime** | Rust `gram-runner` (`RuntimeHost`, `McpActor`, `peer_guard.rs`) + Temporal workers | Executes multi-turn agent loops, schedules cron/Slack/GitHub wakeups, connects to MCP servers via isolated actors | `agents/runner/src/{runtime.rs,mcp_actor.rs,peer_guard.rs}` |
| **3. Ephemeral Code Sandbox** | Rust `gram-code-runner` + `gram-code-worker` (Monty Python runtime) | Runs LLM-generated Python orchestration loops across tool callbacks inside `Landlock` + `seccomp` + `RLIMIT_CPU=2s` | `server/internal/codemode/README.md`, `agents/code-runner/src/wire.rs` |
| **4. External Harness Capture** | Go `hooks/relay` daemon (`/rpc/hooks.ingest`, `/transcript`) | Captures lifecycle hooks from developer coding agents (e.g., Claude Code) under an explicit `agenthooks.FailOpen` resilience model | `hooks/relay/runner.go`, `server/internal/hooks/README.md` |
| **5. Telemetry & Audit Store** | PostgreSQL (auth/grants/audit) + Redis (tunnel routing) + ClickHouse (`telemetry_logs`) | Stores RBAC state, immutable access audit outbox records, and high-throughput OpenTelemetry wide events (`execute_tool`) | `server/clickhouse/schema.sql`, `server/internal/wide/design.md` |

### 4.2 Clarification of Non-Attribution Modules
Static inspection corrected two common naming misconceptions:
- **`server/internal/guardian/`:** Implements an outbound HTTP client `Policy` enforcing SSRF checks, bounded retries, and header redaction—**not** a behavioral AI oversight agent.
- **`server/internal/sigint/impl.go`:** Implements conversational behavioral signal scoring (`sigint_readings_v2`, e.g., satisfaction/UX analytics)—**not** adversarial signals intelligence or covert-collusion detection.

---

## 5. Evidence, Findings & Limitations

- **Observed Findings:**
  1. GRAM cleanly isolates execution credentials from the LLM runtime (`gateway/security.go`), blocks sandboxed `bun_run` probes against runner control endpoints (`peer_guard.rs`), and bounds Python Code Mode loops with kernel isolation (`Landlock`, `seccomp`, 2s CPU limit).
  2. Multi-step execution visibility relies on context-propagated `wide` linked-lists (`wide/context.go`), `otel_parent` propagation (`runtime.rs`), and staged ClickHouse client label promotion (`MCPAttributionTuple`).
- **Architectural Limitations:**
  - ClickHouse wide events use `async_insert=1, wait_for_async_insert=0` and expire after 90 days (`telemetry_logs_staging` after 2 days), while `replay-session-observations` (`SESSION_OBSERVATIONS.md`) loses live-only host/client fields.
  - Client identities (`mcp.client.name`) are cooperative self-reported strings rather than cryptographic hardware/mTLS attestations.

---

## 6. Research Gaps & References
- **Research Gaps:** Bridging control-plane gateways with cryptographic workload attestation, fail-closed boundary audit logs, and data-vs-control tainting (Debenedetti et al. [5]).
- **References:** `[1]` Yao et al. (2023), `[3]` Chan et al. (2024), `[5]` Debenedetti et al. (2025), `[10]` `speakeasy-api/gram` ([`./gram-reverse-engineering/gram_reference_sources.md`](./gram-reverse-engineering/gram_reference_sources.md)).
