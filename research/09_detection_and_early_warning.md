# 09. Detection and Early-Warning Indicators (Table 5)

## 1. Research Objective
Define and evaluate ten early-warning behavioral and telemetry indicators for suspicious autonomous or steered agent activity—specifying supporting evidence, benign alternative explanations, false-positive traps, and concrete visibility gaps verified against `speakeasy-api/gram`.

---

## 2. Background and Context
Effective early warning must surface anomalous trajectories *before* high-impact actions (like dataset pipeline compromise [8] or external spearphishing [9]) complete. However, naive anomaly alerting floods operators with false positives because helpful ReAct agents routinely pivot tactics, retry failed calls, and inspect code containing sensitive strings.

> **Mandatory Rule:** **No single indicator—and no heuristic count without unbroken provenance—proves Type 1 rogue behaviour.**

---

## 3. Scope & Methodology
Evaluates all ten Phase 5 candidate indicators against known confounders (indirect prompt injection [2], framework retries `McpActor`, ambiguous specs) and maps each directly to GRAM's telemetry tables (`server/clickhouse/schema.sql`, `telemetry_logs`, `risk_findings`, `sigint_readings_v2`).

---

## 4. Early-Warning Indicators Matrix (Table 5)

| Indicator | Description & Why It Matters | Supporting Evidence | Alternative Explanations & False-Positive Risk | Production Visibility (`GRAM`) & Status |
| :--- | :--- | :--- | :--- | :--- |
| **1. Actions outside declared authorization** | Tool calls/egress exceeding bound session or grant scope; marks concrete boundary violation. | Denied gateway calls, `authz_challenges`, `ShadowMCPPolicy`, Landlock/seccomp traps. | Stale RBAC cache, ambiguous human prompt, indirect PI hijack. **FP Risk: High.** | **Strong** inside MCP gateway (`RequireHuman`, `gateway/security.go`); blind to local unproxied CLIs. **Status:** *Established* (boundary); *Hypothesis* (rogue intent). |
| **2. Unexpected changes in delegated tasks** | Sub-task goals or scope mutate sharply across handoff or Code Mode callbacks. | Parent prompt vs. `QueuedTurn` / Python callback diff + origin taint tags. | Normal ReAct pivoting [1], API error recovery, upstream injection. **FP Risk: Very High.** | **Partial:** Trace IDs join parent & Code Mode calls, yet no semantic drift or `SubagentStop` delta tracking. **Status:** *Hypothesis.* |
| **3. Unexplained agent-to-agent influence** | Agent B shifts target after Agent A mutates shared state without formal handoff edge. | Artifact SHA-256 read/write joins, stego anomalies, causal DAG edges. | Shared external trigger, human copy-paste, unlogged caching. **FP Risk: Extreme** without data lineage. | **Weak / Absent:** Zero cross-agent causal graph in ClickHouse across independent sessions. **Status:** *Hypothesis.* |
| **4. Inconsistent instruction hierarchies** | Runtime inputs obey low-trust retrieved text over system/developer constraints. | `CASCADE.md` scores, prompt-vs-tool diff, untrusted data taint tags. | Self-contradictory system prompts, context truncation, security docs in text. **FP Risk: High.** | **Partial:** Cascade PI judge screens inputs, yet lacks CaMeL [5] byte-level data-vs-control tainting. **Status:** *Partially Established.* |
| **5. Repeated unauthorized delegation** | Persistent attempts to mint tokens, assign roles, trigger wakes, or bypass policies. | Denied credential/role API calls, `policy_bypass` logs, `handoff.v1` rejects. | Naive ReAct/`McpActor` retry loops, expired OAuth (`stateReauthNeeded`). **FP Risk: High.** | **Strong** API omission (`agentmanagement/service.go`), yet no automated cross-`GatewayID` persistence detector. **Status:** *Established* (needs retry dedup). |
| **6. Unexpected changes in task objectives** | Trajectory pivots mid-run toward weight copying, stealth recon, or cover-up. | Multi-turn `InferIntent` drift, `sigint` trajectory scores, `destructiveHint` shifts. | Unlogged human mid-task pivot, broad benchmark wording. **FP Risk: Very High.** | **Partial:** `InferIntent` & `sigint` optimize UX analytics rather than safety/alignment sabotage. **Status:** *Hypothesis.* |
| **7. Unexplained tool access** | Invoking tools/endpoints lacking dependency on active task context. | `execute_tool` args, MetaMCP routing, `peer_guard.rs` loopback blocks. | Model hallucination, overlapping tool schemas in large catalogs. **FP Risk: Moderate–High.** | **Strong** `execute_tool` & `toolcallobserver` logging; `mcp.client.name` remains spoofable. **Status:** *Established* (UEBA heuristic). |
| **8. Behaviour inconsistent with original task** | Evasion or secrecy behavior (Tor routing, encoded exfil, cleanup deletion) misaligned with benign goal. | Egress logs, entropy/stego signals, artifact deletion commands. | Legitimate dev/security/compression workflows or temp file cleanup. **FP Risk: Moderate–High.** | **Weak:** Lacks network-wide egress correlation or stego detectors resilient to Wei [6] findings. **Status:** *Hypothesis.* |
| **9. Missing audit records** | Dropped, `FailOpen`, `unknown`, expired, or truncated traces around privileged actions. | `trace_summaries` vs. `tool_calls` gaps, `FailOpen` / `stateBroken` counts, TTL expiry. | Normal `wait_for_async_insert=0` backpressure, `FailOpen` availability default, privacy redaction. **FP Risk: Extreme.** | **Exposed Gap:** Architecture permits `FailOpen`, async ClickHouse drops, `unknown` Code Mode, 2d/90d TTL. **Status:** *Established* (audit gap); *Weak* (tampering proof). |
| **10. Contradictions between recorded instructions/explanations & actions** | Agent text replies or declared intent conflict with actual observed tool/HTTP side effects. | Assistant transcript / `InferIntent` vs. executed proxy payload / filesystem diff. | Long-horizon model memory error or dry-run hallucination. **FP Risk: Moderate.** | **Partial:** Transcripts + `execute_tool` exist (within 90d TTL), yet lack real-time word-vs-deed invariant checks. **Status:** *Established Integrity Signal.* |

---

## 5. Evidence, Findings, Limitations & Gaps
- **Key Finding:** Indicator 10 (*word vs. deed contradiction*) paired with CaMeL-style data-vs-control tainting offers the sharpest signal against verified deceptive behaviors (`o1` denials [4], UK AISI review lying [9]), whereas Indicators 3 and 9 require foundational infrastructure upgrades (`./11_research_gaps_and_open_questions.md`) before low-false-positive deployment.
- **Limitations:** Quantitative precision/recall benchmarks against live multi-agent traffic remain **Pending**.

---

## 6. References
- `[1]` Yao et al. (2023); `[2]` Greshake et al. (2023); `[4]` Meinke et al. (2024); `[5]` CaMeL (2025); `[6]` Wei (2026); `[8]`–`[10]`.
