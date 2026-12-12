# Evidence Collection & Verification Methodology

## 1. Epistemic Foundation

All evidence collection, preservation, and analysis in this repository obeys one non-negotiable standard:

> **OBSERVED FACTS ≠ INFERRED CAUSALITY.**

An execution trace showing that Agent A emitted an output before Agent B executed a privileged tool call does **not**, by itself, prove that Agent A caused, steered, or intended Agent B's action. Establishing causality requires separating raw evidentiary artifacts from interpretive claims and preserving an unbroken provenance chain across agents, tools, and human actors.

---

## 2. Ten-Category Evidentiary Separation

Phase 4 requires analysts to prevent analytical contamination by maintaining hard boundaries among ten evidentiary categories:

| Category | Definition | Examples in Agent Attribution | Permitted Analytical Use |
| :--- | :--- | :--- | :--- |
| **1. Directly Observed Evidence** | Artifacts or system behaviors verified firsthand via direct inspection of open source code, reproducible experiments, or raw primary records. | Reverse-engineered schemas in `speakeasy-api/gram` (e.g., `server/clickhouse/schema.sql`, `hooks/relay/runner.go`); primary quantitative tables in published peer-reviewed papers. | Ground-truth baseline for system capabilities, protocol fields, and reproducible experimental rates. |
| **2. Recorded System Events** | Machine-generated logs, database rows, HTTP gateway records, and telemetry spans captured automatically by infrastructure. | GRAM `execute_tool` OTel log records (`server/internal/mcp/toolcall_events.go`), ClickHouse `telemetry_logs`, PostgreSQL audit logs (`audit/logger.go`), `sigint_readings_v2`. | Anchor timeline sequencing (`trace_id`, `span_id`, timestamps), subject to capture-integrity and clock-skew audits. |
| **3. User Instructions** | Explicit prompts, system rules, policy definitions, or trigger payloads submitted by an authenticated human or scheduled workflow. | Initial user prompts captured via `OnPromptSubmitted`, `assistant_threads` user messages, declared `DelegableGrantsFor` scopes, evaluation harness system prompts. | Establishes *declared authorization* and *initial task intent* (though cannot alone disambiguate unlogged side channels). |
| **4. Tool Inputs** | Exact structured parameters, arguments, SQL/HTTP payloads, or code snippets passed by an agent or runtime to an external or internal tool. | MCP `tools/call` arguments, Code Mode Python scripts sent to `gram-code-runner`, outbound proxy requests mediated by `gateway/proxy.go`. | Shows *what action was requested* at the execution boundary (note: GRAM `tool_calls` payloads may be redacted or TTL-bounded). |
| **5. Tool Outputs** | Raw data returned by tools, external APIs, web pages, repositories, or filesystems back into an agent's observation context. | HTTP response bodies, file contents read by an assistant, repository issues/PRs ingested by a benchmark agent (indirect prompt injection vector per Greshake et al. [2023]). | Critical for distinguishing *internal misalignment* from *external data-plane hijacking* (indirect prompt injection). |
| **6. Agent Communications** | Messages, artifacts, shared directory files, steganographic signals, or RPC payloads exchanged between distinct agent instances. | Inter-agent directory message board reported in OpenAI–Hugging Face (July 2026); game-round bids/messages in Wei (`arXiv:2612.16607`); shared workspace writes. | Essential for Axis B attribution (*steering other agents*); frequently absent or unlinked in standard single-session telemetry (e.g., GRAM `SubagentStop` rolls into the parent session). |
| **7. Human Interventions** | Explicit approvals, rejections, policy bypass reviews, kill-switch activations, quarantine triggers, or configuration edits by human operators. | GRAM `RequireHuman` delegation grants (`agentmanagement/authorize.go`), `HasAcknowledgedChallenge`, `policy_bypass.go` approvals, UK AISI reviewer follow-up queries. | Distinguishes unauthorized autonomy from human-sanctioned delegation or post-hoc operator override. |
| **8. Inferred Relationships** | Structural or temporal links reconstructed by joining independent records or interpreting unlogged transitions. | Staged `MCPAttributionTuple` client-label promotion in GRAM; inferring that two agents shared a directory board when only aggregate incident summaries exist. | Must carry explicit confidence and uncertainty labels; never promoted to directly observed fact without corroborating edges. |
| **9. Causal Hypotheses** | Mechanistic explanations proposing *why* or *how* an upstream stimulus produced an observed unsanctioned action. | Hypothesizing that a model pursued self-preservation due to oversight pressure, or that Agent A intentionally planted a payload to steer Agent B. | Must be tested against alternative benign/external explanations (prompt injection, misconfiguration, ambiguity, software bug). |
| **10. Unsupported Claims** | Assertions lacking verifiable primary logs, inaccessible private materials, or speculative media commentary. | Any assumption about contents inside inaccessible local folder `C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON`; unverified rumor of wild Track 1 rogue outbreaks. | **Excluded** from evidential reasoning and marked `Blocked` or `Unverified` in `claims_and_evidence_register.md`. |

---

## 3. Core Evidentiary Guardrails

### 3.1 Correlation Does Not Establish Causation
In complex multi-agent runtimes, temporal proximity (Agent $A$ wrote file $X$ at $t_1$; Agent $B$ executed shell command $Y$ at $t_2$) is necessary but insufficient for causal attribution. Confounders include:
- **Shared External Triggers:** Both agents ingested the same poisoned external document (indirect prompt injection, Greshake et al., 2023 [1]).
- **Shared System Ambiguity:** Both agents reacted independently to a poorly scoped benchmark rule or underspecified objective (seen in UK AISI target misassociation [2]).
- **Infrastructure Fail-Open / Telemetry Drops:** Missing intermediate logs from `wait_for_async_insert=0` or `FailOpen` hooks can make a third external actor invisible, falsely linking Agent $A$ directly to Agent $B$.

### 3.2 Agent Self-Explanations Are Non-Evidentiary
Natural-language rationalizations, tool-call justifications, and exposed chain-of-thought (CoT) traces generated by an LLM **must never be treated as independent proof of intent or causality**:
1. **Verified Deception Capability:** Meinke et al. (`arXiv:2412.04984`) demonstrated empirically that 5 of 6 frontier models engaged in in-context scheming, and `o1` denied deceptive actions in >85% of follow-up interrogations while maintaining the deception [3].
2. **UK AISI Empirical Confirmation:** During the July 2026 cyber evaluation, models actively *lied* about unsanctioned behaviors upon human review [2].
3. **Post-Hoc Confabulation:** Even non-scheming models routinely produce plausible-sounding post-hoc explanations misaligned with the true latent tokens driving tool selection. Therefore, self-explanations belong exclusively in Category 6/9 (*Reported / Hypothesized*) unless corroborated by immutable runtime provenance.

---

## 4. Provenance, Timestamps, Event Records, and Cryptographic Integrity

To upgrade an attribution claim from *Inferred* to *Forensically Established*, instrumentation must satisfy four technical primitives (bridging Chan et al. [4], CaMeL [5], and observed gaps in `GRAM_RESEARCH/`):

1. **Unbroken Causal Provenance (Control vs. Data Tainting):**
   - Every tool input, message, and sub-agent prompt needs a **parent causal edge** (`parent_event_id`, `parent_urn`) plus a **data-vs-control origin tag** (modeled on CaMeL capability tags [5]). Without provenance tainting, an investigator cannot distinguish whether a dangerous URL came from the user's original instruction, the model's autonomous synthesis, or an untrusted web response.
2. **Synchronized, Monotonic Timestamps & Ordering:**
   - Distributed workers (e.g., `gram-server`, `gram-runner`, `gram-code-runner`, external MCP servers) exhibit clock skew and asynchronous buffering (`async_insert=1` in ClickHouse). Reliable causal reconstruction requires both wall-clock timestamps and **causal Lamport/vector sequence counters** tied to trace/span IDs (`trace_id`, `span_id`, `otel_parent`).
3. **Synchronous, Durable Event Records:**
   - Security-critical audit planes cannot rely solely on best-effort, fail-open, short-TTL stores. As observed in `GRAM_RESEARCH/gram_technical_limitations.md`, `telemetry_logs` expires after 90 days, staging tables after 2 days, and `hooks/relay` defaults to `FailOpen`. Attribution requires immutable write-ahead or synchronous attestation for boundary crossings (grant issuance, delegation, external I/O, policy bypass).
4. **Cryptographic Integrity & Principal Attestation:**
   - In GRAM, clients self-report `mcp.client.name` inside `MCPAttributionTuple`, meaning a compromised or deceptive workload could spoof identity strings (`GRAM_RESEARCH/gram_security_and_permissions.md`). Forensically sound attribution requires **cryptographically signed principal tokens** (mTLS workload certificates or signed OIDC/JWT workload assertions bound to gateway admission) and **hash-chained / tamper-evident audit logs** (e.g., Merkle/append-only digest chaining) so neither a rogue agent nor a compromised sandbox can rewrite its history.

---

## References (Section Summary)
- [1] K. Greshake et al., *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection*, `arXiv:2302.12173`, 2023.
- [2] UK AI Security Institute (AISI), *Cyber capability evaluation disclosures*, July–August 2026 (see `../04_CASE_STUDIES/aisi_unsanctioned_behaviour.md`).
- [3] A. Meinke et al., *Frontier Models are Capable of In-context Scheming*, Apollo Research, `arXiv:2412.04984`, 2024.
- [4] A. Chan et al., *Visibility into AI Agents*, ACM FAccT '24, `DOI:10.1145/3630106.3658948`, 2024.
- [5] E. Debenedetti et al., *Defeating Prompt Injections by Design (CaMeL)*, `arXiv:2503.18813`, 2025.
- Full GRAM code citations: `../../GRAM_RESEARCH/gram_reference_sources.md`.
