# GRAM Technical Limitations for Reconstructing Agent Behavior

This document catalogs the concrete architectural and forensic limitations observed in `speakeasy-api/gram` when attempting to reconstruct autonomous, deceptive, or multi-agent behavior.

---

## 1. Ingestion & Completeness Limitations

| Limitation | Source Evidence | Impact on Forensic Reconstruction |
| :--- | :--- | :--- |
| **Fire-and-Forget Async Telemetry Inserts** | `server/internal/telemetry/README.md` (`async_insert=1`, `wait_for_async_insert=0` in prod); `toolcall_events.go:88` ("never fails the call: a lost record is only logged"). | High-throughput tool calls can proceed even if ClickHouse ingestion fails or drops batches during crash/overload. |
| **Fail-Open Hook Defaults** | `hooks/relay/runner.go:63-68` (`agenthooks.FailOpen`, `stateNeverAuthed` fail-open); `server/internal/hooks/README.md` (`POST /ahp` org fail-open option, 10s fixed timeout). | An external agent can execute local actions without telemetry if the endpoint relay is never authenticated, unreachable, or times out under a fail-open org policy. |
| **Drop-After-3-Failures Transcript Spooling** | `server/internal/hooks/README.md` (5xx on 3 consecutive `Stop` calls drops the batch; 400/409/413 drops immediately). | Persistent backend/schema errors permanently discard Cowork transcript lines ("those lines are lost for good"). |
| **90-Day `telemetry_logs` Retention TTL** | `server/clickhouse/schema.sql:121` (`TTL ... + INTERVAL 90 DAY`; `telemetry_logs_staging` 2-day TTL). | Detailed tool/OTel logs expire after 90 days unless exported externally; only `sigint_readings_v2` retains 2 years (`analytics/signals/README.md`). |
| **Incomplete Historical Replay** | `server/internal/telemetry/SESSION_OBSERVATIONS.md` (`replay-session-observations`). | Replays reload current Postgres ownership/model, cannot recover live-only dimensions (provider, hostname, account type, billing mode), and never reconstruct historical attribution. |

---

## 2. Identity & Spoofing Limitations

1. **Self-Reported MCP Client Identity:** `server/clickhouse/schema.sql:117` explicitly documents `mcp_client_name` as *"self-reported at the initialize handshake or in the per-request _meta hint. Untrusted, attribution only."* A rogue or misconfigured client can spoof its client name/version.
2. **Hooks Identity Bound to Token Owner, Not Process:** `/rpc/hooks.ingest` attributes events to the `Gram-Key` token owner (`server/internal/hooks/README.md`). If multiple local processes or subagents share the user's machine and credential, GRAM cannot cryptographically verify which local OS process emitted the hook.
3. **Host-Based vs. Cryptographic Isolation on `gram-runner`:** `agents/runner/src/peer_guard.rs` blocks `bun_run` from calling `/threads/{id}/turn` on the same pod IP/loopback, which stops trivial SSRF against the runner control port, but code inside `bun_run` shares the pod network namespace unless constrained externally by Kubernetes network policies.
4. **No Landlock on gVisor / macOS Local Runners:** `agents/code-runner/README.md` notes that `gram-code-worker` skips Landlock (`ENOSYS`/`EOPNOTSUPP`) on gVisor and does not run the worker shim on macOS; outer container/gVisor boundaries are relied upon in production.

---

## 3. Causal & Semantic Blind Spots

1. **No Cross-Agent Steering Graph:** GRAM records single-assistant threads, triggers, and generic `SubagentStop` hook callbacks. It has no schema for `parent_agent_id`, `steering_agent_id`, or `delegation_chain` across autonomous peers.
2. **No Data-vs-Control Taint Lineage:** Although `scanners/promptinjection/CASCADE.md` evaluates whether tool outputs contain injection directives, GRAM does not attach cryptographic taint tags showing whether a downstream tool call's arguments were derived from trusted user instructions or untrusted tool outputs.
3. **Staged Telemetry Redaction & Timing Ambiguity:** Claude OTel `api_request` logs arrive with `mcp_server.name = 'custom'` and wait in `telemetry_logs_staging` up to 30 minutes for a Redis `MCPAttributionTuple` join (`mcp_attribution.go`, `schema.sql`). If the hook fails to ship within the window, the row promotes verbatim as `'custom'`, permanently losing downstream MCP server attribution.
4. **Indeterminate Side Effects on Interrupted Executions:** In Code Mode (`server/internal/codemode/README.md`), connection loss or cancellation after `started` leaves side-effecting callbacks in an explicit `unknown` state—GRAM cannot verify upstream transactional state if the remote API does not report idempotent receipts.
5. **Redaction vs. Forensic Depth Tradeoff:** Security design intentionally prevents raw secret/PII retention (`match_redacted`, `match_fingerprint` in `managed_assistant_instructions.txt`, `toolcallobserver` excluding args/results, `toolIOLogsEnabled` gating payload logging). While essential for privacy and SOC 2 compliance, disabled payload logging limits post-incident semantic reconstruction.

---

## 4. Summary

GRAM demonstrates an important real-world trade-off: **enterprise usability and privacy constraints systematically create forensic gaps**. Fail-open developer hooks, async telemetry writes, self-reported client metadata, and payload redaction are rational production engineering choices—yet each directly weakens the evidentiary chain required to prove Track 1 rogue autonomy or cross-agent steering.
