# GRAM Reverse-Engineering Research Findings

This document synthesizes the verified findings from inspecting `speakeasy-api/gram` (commit `3a92a442`) using the mandatory epistemic separation (**Observed**, **Reported**, **Inferred**, **Hypothesized**, **Unknown**).

---

## 1. Executive Synthesis

GRAM (Speakeasy Control Plane) is **not** a rogue-agent detection or multi-agent causal attribution platform. It is a production **enterprise AI/MCP control plane, runtime sandbox, endpoint hook collector, and telemetry/risk governance platform**. Studying its actual Go, Rust, TypeScript, and SQL implementation exposes concrete architectural patterns—and structural blind spots—that directly inform Track 1 (*Rogue agent, acting on its own or steering other agents*).

---

## 2. Epistemically Classified Findings

### A. Observed (Directly Verified in Repository Source & Schemas)

1. **Five-Plane Architecture:** GRAM consists of a Goa/Go API & MCP gateway (`server/`), Temporal workers (`server/internal/background/`), Rust execution sandboxes (`agents/runner/`, `agents/code-runner/`), Go device hook relays (`hooks/relay/`), and ClickHouse + PostgreSQL storage (`server/clickhouse/schema.sql`, `server/database/schema.sql`).
2. **Strict Human-Agent Identity Separation:**
   - `server/internal/agentmanagement/authorize.go` (`RequireHuman` / `ordinaryHumanAuth`) blocks API keys, agent credentials, assistant principals, OAuth clients, and support impersonation sessions from managing agents.
   - `server/internal/agentmanagement/delegable.go` (`DelegableGrantsFor`) bounds agent grants by the intersection of agent policy, owner live grants, and caller live grants.
   - `server/internal/agentownership/ownership.go` latches agents when an owner is deleted or loses org membership.
3. **User-Backed vs. Userless Turn Provenance:** `server/internal/assistants/execution_credentials.go` explicitly sets `AuthorizerUserID` on human-backed turns (`agent:<id>`) and leaves it empty on userless trigger turns (`workload:<issuer>:<subject>`).
4. **Ephemeral, Re-Authorized Code Execution:** `agents/code-runner/` executes one Monty Python snippet per ephemeral process (`max_checkouts_per_worker = 1`) with Landlock + seccomp + 2s CPU limit (`gram-code-worker`), while `server/internal/codemode/` re-runs issuer admission and grant intersection on every tool callback and models post-admission failures as `unknown`.
5. **Multi-Stage Prompt Injection & Risk Scanning:** `server/internal/risk/` and `server/internal/scanners/` implement Gitleaks, Presidio, Cascade Prompt Injection (`Jev` prefilter + `Sonnet` confirmation judge distinguishing user role-play from tool-result directives), LLM Analyzer, Destructive Tool, and Shadow MCP (`x-gram-toolset-id`) scanners.
6. **Unified Wide-Event + URN Telemetry:** `server/internal/wide/context.go` (lock-free attribute list), `server/internal/telemetry/event_urn.go` (`urn:telemetry:<origin>:<kind>:<type>`), and `server/internal/mcp/toolcall_events.go` (`execute_tool`) normalize gateway, hook, OTel, and provider API events into ClickHouse `telemetry_logs`.
7. **Staged Telemetry Attribution Join:** `server/internal/telemetry/mcp_attribution.go` and `telemetry_logs_staging` use Redis `MCPAttributionTuple` keys to recover Claude OTel redacted (`mcp_server.name='custom'`) MCP server/tool names from local transcripts.
8. **Fail-Open Hook & Async Insert Postures:** `hooks/relay/runner.go` uses `agenthooks.FailOpen` (hardened only by a local credential ratchet), and `server/internal/telemetry/README.md` confirms `async_insert=1, wait_for_async_insert=0` in production ClickHouse writes.

### B. Reported (Stated in GRAM Docs/READMEs, Not Runtime-Tested Here)

1. **Product Rebranding & Certifications:** `README.md` reports that Gram was renamed **Speakeasy Control Plane** and holds SOC 2 Type II and ISO 27001 certifications.
2. **Production GKE gVisor Isolation & Benchmark Metrics:** `server/internal/codemode/README.md`, `agents/code-runner/README.md`, and `CASCADE.md` report gVisor sandbox isolation and internal benchmark figures (e.g., `sigint-bench`, `riskjudgebench`). These were read in documentation, not independently executed in a live cloud environment during this static code audit.

### C. Inferred (Derived from Architectural Inspection)

1. **Strong Authorization-Boundary Auditability:** Because GRAM records `owner_user_id`, `authorizer_user_id`, `SelectionProfileVersionID`, `ActingSurface`, `ActingClientID`, `audit_logs` snapshots, and `authz_challenges`, investigators can reliably audit *static permission boundaries* and *mediated gateway calls*.
2. **Absence of Multi-Agent Causal Attribution:** Because GRAM models human-owned single assistants and external single-device hook sessions (`SubagentStop` rolls into the same session without a causal edge schema), GRAM cannot natively distinguish **agent-to-agent steering** from ordinary tool execution or independent triggered runs.
3. **Observability vs. Evidentiary Integrity Gap:** Production design choices optimized for developer ergonomics and availability (fail-open hooks, fire-and-forget ClickHouse inserts, self-reported `mcp.client.name`, optional tool I/O logging) mean GRAM telemetry is **diagnostic observability**, not **tamper-evident forensic provenance**.

### D. Hypothesized (Plausible Implications for Track 1 Research)

1. **Indirect Steering via Shared Surfaces:** If two GRAM-governed agents share a Slack channel, GitHub repo, Linear project, or `teammemory`, an unmonitored or prompt-injected Agent A could steer Agent B via `background/triggers/` while appearing in logs as two unrelated sessions.
2. **Attribution Uplift Hypothesis:** Extending GRAM's existing `execute_tool` + `wide` + `audit.StampRequest` architecture with signed per-turn provenance tokens and explicit `caused_by_event_id` / taint metadata could close the gap between enterprise MCP gateways and Track 1 causal attribution.

### E. Unknown (Cannot Be Determined from Static Repository Inspection)

1. **Live Production Drop Rates & Latency:** Exact rates of `async_insert` drops, 3-strike `/transcript` batch drops, or 30-minute `telemetry_logs_staging` join misses in production customer deployments.
2. **Closed-Source / External Dependencies:** Behavior of external proprietary harnesses (Claude Code, Codex, OpenRouter models) beyond the adapter code in `hooks/` and `server/internal/thirdparty/`.

---

## 3. Core Lessons for the Hackathon Research

1. **Enterprise Agent Platforms Already Solve "Permission Containment" Better Than "Causal Attribution":** GRAM's `RequireHuman` + `DelegableGrantsFor` + per-callback re-authorization in `codemode` is a strong real-world model for *preventing* rogue privilege escalation, even though its telemetry lacks causal DAG edges.
2. **Observed Tool Call != Proven Autonomous Intent:** Even with rich OTel `execute_tool` logs, knowing *Agent X called Tool Y* does not establish whether Agent X acted on its own, obeyed a human, or followed a directive injected by Agent Z inside an upstream tool output.
3. **Self-Reported Metadata Must Never Be Treated as Causal Proof:** GRAM's own schema warning (`mcp_client_name`: *"Untrusted, attribution only"*) validates the Track 1 principle that unauthenticated client claims cannot anchor forensic attribution.
