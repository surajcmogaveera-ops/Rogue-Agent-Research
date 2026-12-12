# Technical System Study: GRAM / Speakeasy Control Plane (`speakeasy-api/gram`)

*(Structured using the 22-point format to integrate the `technical-analysis/gram-reverse-engineering/` reports into the hackathon baseline.)*

1. **Case Identification:** GRAM (Speakeasy Control Plane) — Production MCP Gateway, Agent Runtime, and Telemetry Architecture (`https://github.com/speakeasy-api/gram`, commit `3a92a442`).
2. **Original Source:** Direct static inspection of source code, SQL/ClickHouse schemas, Goa API designs, and internal markdown docs (`../../technical-analysis/gram-reverse-engineering/gram_reference_sources.md`).
3. **Background:** Investigated as a real-world enterprise control-plane case study to determine what agent actions, authorization boundaries, and causal evidence modern production platforms actually capture versus miss.
4. **System Architecture:** Five-plane platform: Goa/Go API & MCP Gateway (`server/`), Temporal Workers (`server/internal/background/`), Rust Assistant & Monty Code-Mode Sandboxes (`agents/runner/`, `agents/code-runner/`), Endpoint Hook Relay (`hooks/relay/`), and Postgres + ClickHouse + Redis persistence (`../../technical-analysis/gram-reverse-engineering/gram_architecture_analysis.md`).
5. **Agents Involved:** Supports (a) Managed Assistants (`gram-runner`), (b) Registered Autonomous/Workload Agent Principals (`agentmanagement/`, `workloadidentity/`), and (c) External Coding Agents (Claude Code, Cowork VM, Cursor, Codex, OpenCode, Pi, Vibe, OpenClaw).
6. **Original Instruction:** User chat prompts, Slack/Teams/GitHub/Linear/Cron triggers (`background/triggers/`), or local developer prompts captured via `hooks/relay/`.
7. **Authorization Boundaries:** Enforced via `RequireHuman` (`agentmanagement/authorize.go`), intersection-bounded `DelegableGrantsFor` (`delegable.go`), owner-loss latching (`agentownership/ownership.go`), tenant-scoped `IsAdmitted` (`workloadidentity/`), custom-domain IP lockdown (`mcp/serveendpoint.go`), and per-callback re-authorization in `codemode/`.
8. **Timeline of Documented Events:** Static codebase audit (commit `3a92a442`, inspected December 12, 2026); includes `20261212035031_organization_lifecycle.sql` and `20261210*` migrations.
9. **Observed Actions (In Codebase):**
   - Mediated MCP `tools/call` emits `execute_tool` OTel records with `authorization.actor.id`, `auth_user_id`, `gram.tool.urn`, and redacted headers (`toolcall_events.go`, `gateway/security.go`).
   - Ephemeral Code Mode runs Python in single-checkout Monty workers with Landlock/seccomp/2s CPU limit (`agents/code-runner/README.md`).
   - Endpoint hooks enforce Gitleaks, Presidio, Cascade Prompt Injection (`CASCADE.md`), Destructive Tool, and Shadow MCP policies (`risk/scanner.go`).
10. **External Influences:** Untrusted upstream MCP responses, OpenAPI endpoints, local workspace files, and external webhooks (`github`, `linear`, `slack`)—partially scanned by `risk/scanner.go` (`PromptInjection` cascade).
11. **Inter-Agent Interactions:** **No native peer-to-peer agent delegation primitive exists in `agents/runner/`.** External harness `SubagentStop` events roll into the same session (`hooks/relay/runner.go`). Indirect agent-to-agent interaction is only possible via shared external channels or triggers.
12. **Human Supervision:** Explicit via `AuthorizerUserID` on user-backed turns (`execution_credentials.go`), `RequireHuman` for agent administration, and time-bounded `/ack#<token>` policy challenge approvals (`hooks/README.md`).
13. **Available Logs and Evidence:** Directly inspected Go/Rust/TS source files, Postgres `audit_logs` / `security_audit_logs`, ClickHouse `telemetry_logs` / `agent_events` / `sigint_readings_v2` / `risk_findings` (`../../technical-analysis/gram-reverse-engineering/gram_logging_and_tracing.md`).
14. **What Is Directly Established:** GRAM rigorously models **permission containment** and **tool/usage observability** for single agents and human-owned workloads, including explicit separation of user-backed vs. userless workload credentials.
15. **What Is Inferred:** That even a well-engineered enterprise MCP control plane cannot natively establish Track 1 causal attribution across agents or prove whether a tool call was driven by user intent versus poisoned upstream tool output.
16. **What Remains Unknown:** Production drop rates of `async_insert=1, wait_for_async_insert=0`, frequency of fail-open hook bypasses, and proprietary behavior of connected external harnesses.
17. **Attribution Assessment:** Strong on **Execution** and **Authorization**; weak on **Influence** (no taint tags) and **Inter-Agent Steering** (no cross-agent causal edges).
18. **Actor-Type Classification:** **Production Infrastructure Baseline (System Architecture Study — Not an Incident).**
19. **Confidence Level:** **High** (100% code-verified static analysis).
20. **Relevance to the Hackathon:** Anchors the hackathon's observability and research-gap claims in real production engineering rather than speculation (`../../technical-analysis/gram-reverse-engineering/gram_attribution_relevance.md`).
21. **Lessons Learned:** (1) Self-reported `mcp.client.name` is explicitly untrusted (`schema.sql`); (2) Usability constraints (fail-open hooks, fire-and-forget ClickHouse inserts, payload redaction) create systematic forensic gaps; (3) Staged telemetry joins (`MCPAttributionTuple`) show how brittle cross-channel attribution is today.
22. **Research Limitations:** Static reverse engineering only; no live cloud runtime stress testing was performed.
