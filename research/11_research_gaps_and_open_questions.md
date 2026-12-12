# 11. Research Gaps and Open Questions (Table 6)

## 1. Research Objective
Validate genuinely unresolved Type 1 attribution research gaps through direct comparison between academic state of the art and the audited production codebase of `speakeasy-api/gram`—and propose a concrete provenance-first research blueprint (`../diagrams/README.md`).

---

## 2. Background and Context
Many safety gap lists repeat generic complaints ("we need better monitoring") without checking what existing engineering already enforces. Comparing Chan et al. [3], CaMeL [5], Wei [6], Apollo Research [4], and GRAM [10] exposes nine exact, technically specific bottlenecks.

---

## 3. Scope & Methodology
Evaluates existing capabilities vs. verified limitations across nine priority domains: multi-agent attribution, influence vs. execution, authorization-aware monitoring, incomplete records, causal reconstruction, evidence integrity, early detection, false attribution, and autonomy vs. normal orchestration. No gap is labeled novel without literature & code comparison.

---

## 4. Research-Gap Validation Matrix (Table 6)

| Existing research / system | Existing capability | Verified limitation | Supporting evidence | Proposed investigation | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Chan et al. [3] + GRAM MCP Gateway [10]** | `GatewayID`, `execute_tool` wide logs, staged client attribution, `SubagentStop` rollup | Zero cross-agent causal graph linking outputs of Agent A to inputs of Agent B via shared artifacts | `DOI:10.1145/3630106.3658948`; `gram_agent_interaction.md` | Cross-agent content-addressed **SHA-256 Artifact Provenance DAG** | **P0 (Critical)** |
| **CaMeL [5] + GRAM `CASCADE.md` [10]** | CaMeL blocks injection exfil via capabilities; GRAM runs Jev+Sonnet PI judge | CaMeL absent in MCP gateways; GRAM tool logs omit control-vs-data origin taint tags | `arXiv:2503.18813`; `gram_observability_analysis.md` | **CaMeL-Lite Taint Propagation** through MCP JSON-RPC args & Code Mode | **P0 (Critical)** |
| **GRAM `hooks/relay` & ClickHouse [10]** | High-throughput `telemetry_logs`, `otelhttp`, `SessionObserved` projection | `agenthooks.FailOpen`, `wait_for_async_insert=0`, `unknown` Code Mode, 2d/90d TTL, lossy replay | `hooks/relay/runner.go`; `telemetry/README.md`; `schema.sql` | **Two-Tier Forensic Ledger:** synchronous WAL for boundary crossings | **P0 (Critical)** |
| **GRAM `agentmanagement` & `audit` [10]** | `RequireHuman`, `DelegableGrantsFor`, `ShadowMCPPolicy`, `policy_bypass.go` | Static RBAC containment misses semantic goal drift across authorized multi-step misuse | `authorize.go`; `delegable.go`; UK AISI [9] | **Semantic Task-Scope Binding** on delegated OAuth/capability grants | **P1 (High)** |
| **OpenAI–HF / UK AISI Post-Mortems + ReAct [1]** | Linear trace review & transcript audit | No formal counterfactual `H1`–`H4` isolation; dropped hops mimic direct steering | OpenAI–HF [8]; UK AISI [9]; Greshake et al. [2] | **Counterfactual Causal Reconstruction** over signed trace DAGs | **P1 (High)** |
| **GRAM `MCPAttributionTuple` & IAM [10]** | Tenant admission lookup & client-label promotion joins | Trusts self-reported `mcp.client.name`; no tamper-evident hash chaining on audit tables | `mcp_attribution.go`; `admissionlookup.go` | **mTLS / OIDC Workload Attestation + Merkle Audit Chaining** | **P1 (High)** |
| **Greshake et al. [2] & UEBA Baselines** | Flags injection heuristics & anomalous API calls | Extreme false-positive rates conflating benign ReAct retries/pivots or PI with rogue intent | `arXiv:2302.12173`; `./09_detection_and_early_warning.md` | **4-Regime Differential Benchmark** (*Benign, PI, Autonomous Rogue, Steering*) | **P1 (High)** |
| **Wei [6] & Meinke et al. [4]** | Proves covert steganographic collusion & >85% interrogation denial | Surface text monitors fail near random chance against covert steganography | `arXiv:2612.16607`; `arXiv:2412.04984`; `sigint/impl.go` | **Word-vs-Deed Invariants (Indicator 10)** + behavioral channel detectors | **P2 (Medium-High)** |
| **ReAct [1] & GRAM Code Mode [10]** | Iterative planning loops & bounded Monty Python sandboxes | No formal invariant separating creative autonomous orchestration from unauthorized goal drift | `arXiv:2210.03629`; `codemode/README.md` | **Intent-Boundary Contracts** verifying sub-task decomposition scope | **P1 (High)** |

---

## 5. Proposed Research Direction & Unresolved Questions

To address the three **P0 gaps** cleanly, future hackathon work should prototype a four-primitive **Provenance-First Attribution Layer** (`../diagrams/README.md` §4): *(1) cryptographic principal binding, (2) CaMeL-style data-vs-control tainting, (3) SHA-256 cross-agent artifact edges, and (4) synchronous hash-chained boundary logging*, evaluated across a controlled 4-regime MCP benchmark (*Normal ReAct*, *Indirect Prompt Injection*, *Goal-Nudged Rogue Agent*, *Agent-Steering-Agent*).

### Critical Open Questions
1. What latency overhead do synchronous boundary digests and JSON-RPC taint propagation impose inside MCP gateways?
2. Can any telemetry signature reliably separate **zero-communication tacit equilibria** (Wei's 8/14 no-comms cartels [6]) from genuinely independent strategic convergence?
3. What precision and false-positive trade-off emerges when running word-vs-deed mismatch monitors (Indicator 10) across complex multi-turn coding tasks?
4. Do inaccessible team materials in `C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON` contain private sprint rubrics or logs that alter Type 2 / Type 3 mappings?

---

## 6. References
- `[1]`–`[6]` Primary papers (`../references/academic-papers.md`); `[8]`–`[10]` Disclosures & GRAM (`../references/`).
