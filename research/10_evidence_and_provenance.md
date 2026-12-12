# 10. Evidence, Provenance, and Forensic Integrity

## 1. Research Objective
Specify the evidentiary taxonomy, cryptographic integrity controls, timestamp requirements, and replay guarantees necessary to support high-confidence causal attribution across distributed AI agent pipelines.

---

## 2. Background and Context
Operational observability systems are built to answer *"why did this HTTP request fail?"* with low latency and bounded storage cost. Forensic attribution must answer *"did Agent A covertly steer Agent B, or did an untrusted external webpage inject that URL, and can a compromised agent forge the answer?"* Meeting that bar requires hardened provenance semantics (`../evidence/verified-evidence.md`).

---

## 3. Scope & Methodology
Synthesizes our ten-category evidence split (`../evidence/verified-evidence.md`), seven-tier source hierarchy (`../evidence/sources.md`), and GRAM telemetry audit (`../technical-analysis/gram-reverse-engineering/gram_logging_and_tracing.md`, `gram_observability_analysis.md`).

---

## 4. Technical Analysis: Four Forensic Provenance Primitives

1. **Control-vs-Data Lineage Tags (CaMeL Model [5]):** Every retrieved tool output, file read, or inter-agent message must carry an immutable origin capability tag separating `authenticated_user` instructions from `untrusted_external_data` and `peer_agent_artifact` payloads into downstream tool arguments.
2. **Distributed Causal Ordering & URN Linking:**
   - GRAM emits structured URNs (`urn:telemetry:<origin>:<kind>:<type>`, `event_urn.go`), wide-event context pointers (`wide/context.go`), and `otel_parent` links inside `gram-runner`.
   - **Upgrade Needed:** Add monotonic causal sequence numbers (`Lamport`/vector clocks) and `causal_parent_urn` edges spanning shared workspace artifacts via SHA-256 digests (`Agent A write digest == Agent B read digest`).
3. **Fail-Closed Durable Boundary Ledgers:**
   - Current telemetry defaults (`hooks/relay/runner.go` `agenthooks.FailOpen = true`; ClickHouse `async_insert=1, wait_for_async_insert=0`; 2-day staging / 90-day raw TTLs; lossy `replay-session-observations`) permit silent middle-hop erasure.
   - **Upgrade Needed:** Split cheap high-volume operational debugging logs from a synchronous, append-only, >=1-year **Boundary Ledger** recording grants, delegations, policy bypasses, `Code Mode` unknown transitions, and external writes.
4. **Cryptographic Principal Attestation & Anti-Tampering:**
   - Replace self-reported `mcp.client.name` strings (`MCPAttributionTuple`) with verifiable mTLS / SPIFFE / signed OIDC workload credentials linked to gateway admission (`workloadidentity/admissionlookup.go`), backed by hash-chained log digests.

---

## 5. Evidence, Findings, Limitations & Gaps
- **Findings:** Verified directly in `speakeasy-api/gram` (`CLM-11`, `CLM-12`) that telemetry exists for tool debugging (`execute_tool`, `audit_logs`, `toolcallobserver`) without cryptographic anti-spoofing, cross-agent edges, or data taint lineage.
- **Limitations & Gaps:** Latency and storage cost of synchronous boundary ledgers across high-concurrency MCP clusters require empirical benchmarking (`./11_research_gaps_and_open_questions.md`).

---

## 6. References
- `[3]` Chan et al. (2024); `[4]` Meinke et al. (2024); `[5]` CaMeL (2025); `[10]` `speakeasy-api/gram` (`../technical-analysis/gram-reverse-engineering/gram_logging_and_tracing.md`).
