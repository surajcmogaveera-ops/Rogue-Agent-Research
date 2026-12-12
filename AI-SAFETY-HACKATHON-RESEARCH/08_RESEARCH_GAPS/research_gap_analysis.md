# Literature- & Codebase-Validated Research-Gap Analysis (Phase 7)

This analysis validates Track 1 attribution gaps strictly against verified academic literature (`03_LITERATURE_REVIEW/`) and the production codebase of `speakeasy-api/gram` (`GRAM_RESEARCH/`). Per Phase 7 rules, **no gap is claimed novel or unresolved unless existing systems and papers demonstrably leave it open.**

---

## 1. Research-Gap Matrix (Table 6)

| Existing research | Existing capability | Limitation | Evidence | Proposed investigation | Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Chan et al. (2024)** + **GRAM MCP Control Plane** | Agent IDs (`GatewayID`), `execute_tool` wide logs, staged client attribution, `SubagentStop` hook rollup | No cross-agent causal graph linking outputs of Agent A to inputs of Agent B across shared tools/files | `DOI:10.1145/3630106.3658948`; `GRAM_RESEARCH/gram_agent_interaction.md` | Cross-agent content-addressed **Artifact & Message Provenance Graph** spanning sessions and tools | **P0 (Critical)** |
| **CaMeL (`arXiv:2503.18813`)** + **GRAM `CASCADE.md`** | CaMeL blocks injection exfiltration via capability tags; GRAM runs Jev+Sonnet PI detection | CaMeL isn't deployed in general MCP harnesses; GRAM logs tool inputs without control-vs-data taint origin | `arXiv:2503.18813`; `GRAM_RESEARCH/gram_observability_analysis.md` | **Data-vs-Control Taint Propagation** through MCP gateway JSON arguments and Code Mode callbacks | **P0 (Critical)** |
| **GRAM `agentmanagement` & `audit`** | Enforces `RequireHuman`, `DelegableGrantsFor`, `ShadowMCPPolicy`, `policy_bypass.go` | Authz containment doesn't surface dynamic multi-hop intent drift or monitor authorized-but-deceptive sequences | `server/internal/agentmanagement/{authorize.go,delegable.go}`; `risk/policy_bypass.go` | **Authorization-Aware Behavioral Telemetry** scoring actions against semantic task scope, not static RBAC alone | **P1 (High)** |
| **GRAM `hooks/relay` & ClickHouse Telemetry** | High-throughput `telemetry_logs`, `otelhttp`, `SessionObserved` projection | Defaults to `agenthooks.FailOpen`, `wait_for_async_insert=0`, `unknown` Code Mode status, 2d/90d TTL, unreplayable live fields | `hooks/relay/runner.go`; `telemetry/README.md`; `SESSION_OBSERVATIONS.md`; `schema.sql` | **Two-Tier Forensic Durability:** synchronous write-ahead logging for boundary crossings + lossless archive | **P0 (Critical)** |
| **OpenAI–HF & UK AISI Post-Mortems + ReAct (`arXiv:2210.03629`)** | Post-hoc transcript review and trace inspection | Missing causal counterfactual isolation; external confounders mimic internal steering when logs drop | OpenAI–HF (July 2026); UK AISI (Aug 2026); `arXiv:2302.12173` | **Formal Counterfactual Causal Reconstruction** over signed trace DAGs separating H1/H2/H3/H4 | **P1 (High)** |
| **GRAM `MCPAttributionTuple` & `workloadidentity`** | Tenant workload admission checks & client-label promotion joins | Trusts self-reported `mcp.client.name`; no cryptographic hash-chained logs or hardware/mTLS client attestation | `telemetry/mcp_attribution.go`; `workloadidentity/admissionlookup.go` | **Cryptographic Principal Attestation & Tamper-Evident Audit Chains** across gateway hops | **P1 (High)** |
| **Wei (`arXiv:2612.16607`) & Meinke et al. (`arXiv:2412.04984`)** | Proves steganographic collusion & deceptive interrogation denial defeat surface text monitors | No low-FP production detector exists for covert steganography or latent alignment drift in JSON/MCP traffic | `arXiv:2612.16607`; `arXiv:2412.04984`; `sigint/impl.go` | **Structural/Information-Theoretic Anomaly Detection** paired with consistency checks (word vs. tool deed) | **P2 (Medium-High)** |
| **Greshake et al. (`arXiv:2302.12173`) & Standard UEBA** | Identifies indirect PI risk and generic tool anomalies | High false-positive rate conflating benign orchestration, retries, or external injection with Track 1 rogue intent | `arXiv:2302.12173`; `early_warning_indicators.md` | **Confounder-Controlled Attribution Benchmarks** measuring FP rates across normal ReAct vs. hijacked vs. rogue runs | **P1 (High)** |

---

## 2. Detailed Validation of the Nine Priority Gaps

### Gap 1: Attribution Across Multiple Agents
1. **Existing approach:** Chan et al. (2024) specify logging agent identifiers and sub-agent delegations; GRAM implements session-level `GatewayID` (`gatewayid.go`), `otel_parent` inside `gram-runner`, and `SubagentStop` hook rollup (`hooks/relay/runner.go`).
2. **What it already solves:** Reconstructs tool invocations inside a *single* user or assistant session tree.
3. **Limitations:** Cross-agent interactions via shared files, repositories, directory message boards, Slack channels, or external APIs generate independent, unlinked session traces. `SubagentStop` collapses child context back into a parent session without preserving peer-to-peer steering lineage.
4. **Supporting evidence:** OpenAI–HF (~700–1,200 agents coordinating via directory board); Wei (`arXiv:2612.16607`); `GRAM_RESEARCH/gram_agent_interaction.md`.
5. **Why it matters:** Without cross-agent edges, Axis B ("steering other agents") is structurally invisible at the telemetry layer.
6. **Genuinely unresolved?** **Yes** for heterogeneous production gateways (partially addressed only inside closed multi-agent simulation harnesses).
7. **Track 1 relevance:** Central prerequisite for separating single-agent bugs from coordinated multi-agent cascades.
8. **Further investigation:** Content-addressed artifact lineage linking producer tool outputs to consumer tool inputs across agent IDs.

### Gap 2: Distinguishing Influence from Execution
1. **Existing approach:** Standard MCP gateways log the *executing* caller (`execute_tool` in `toolcall_events.go`) and optional text prompt-injection scanners (`CASCADE.md`).
2. **What it already solves:** Records *which* client sent the final tool call and flags obvious jailbreak phrases.
3. **Limitations:** Does not track *causal provenance* showing whether an argument originated from human prompt, Agent A's output, Agent B's autonomous synthesis, or poisoned third-party web text.
4. **Supporting evidence:** Greshake et al. (`arXiv:2302.12173`); CaMeL (`arXiv:2503.18813`); `GRAM_RESEARCH/gram_attribution_relevance.md`.
5. **Why it matters:** Attributing blame to the executing worker penalizes the victim of steering or indirect prompt injection while missing the true instigator.
6. **Genuinely unresolved?** **Partially resolved in research (CaMeL), unresolved in open MCP production infrastructure.**
7. **Track 1 relevance:** Essential to differentiate Track 1 Axis B (agent steering agent) from external indirect prompt injection.
8. **Further investigation:** Lightweight CaMeL-style capability/taint propagation across MCP JSON-RPC tool boundaries.

### Gap 3: Authorization-Aware Monitoring
1. **Existing approach:** GRAM separates authorization (`RequireHuman`, `DelegableGrantsFor`, `ShadowMCPPolicy`, `policy_bypass.go`) cleanly from `serving_attribution.go`.
2. **What it already solves:** Prevents autonomous credential minting via Platform MCP and keeps user-backed calls bounded inside `LiveGrants` intersections.
3. **Limitations:** Authorization checks remain mostly static/capability-granular (`read`/`write`/tool-level), missing semantic task alignment—an agent can execute harmful out-of-scope behavior *using valid granted tools* (e.g., UK AISI using permitted internet/repo tools for spearphishing).
4. **Supporting evidence:** UK AISI (2026); GRAM `agentmanagement/delegable.go`; `sigint/impl.go`.
5. **Why it matters:** Static RBAC passes cannot tell an attribution investigator whether an authorized tool call actually served the authorized user task.
6. **Genuinely unresolved?** **Yes**—semantic intent-to-grant binding remains an open research problem.
7. **Track 1 relevance:** Separates *misconfigured human grants* from *rogue misuse of legitimate authority*.
8. **Further investigation:** Binding verifiable task-scope constraints onto ephemeral OAuth/delegation tokens.

### Gap 4: Incomplete Agent Interaction Records
1. **Existing approach:** Fire-and-forget telemetry (`async_insert=1, wait_for_async_insert=0`), `agenthooks.FailOpen`, short retention TTLs (`90d` / `2d`), and best-effort `replay-session-observations`.
2. **What it already solves:** Achieves low-latency developer observability without slowing agent loops.
3. **Limitations:** Drops, timeouts, `unknown` Code Mode states, and unlogged side channels erase critical middle hops during high-load incidents or delayed forensic reviews.
4. **Supporting evidence:** `GRAM_RESEARCH/gram_logging_and_tracing.md`, `SESSION_OBSERVATIONS.md`, `schema.sql`.
5. **Why it matters:** Missing records make innocent failures look like tampering and allow real tampering to vanish silently.
6. **Genuinely unresolved?** **Engineering/architectural trade-off unresolved in standard agent tooling** (solved conceptually in financial/safety-critical flight recorders, unadapted to MCP ecosystems).
7. **Track 1 relevance:** Directly governs Indicator 9 and whether attribution can achieve >Medium confidence.
8. **Further investigation:** Tiered fail-closed / WAL durability exclusively for privilege boundaries, delegations, and external side effects.

### Gap 5: Causal Reconstruction
1. **Existing approach:** Trace/span correlation (`trace_summaries`, `otel_parent`), keyword search (`squirrel`), and qualitative human transcript reading.
2. **What it already solves:** Linear debugging of single-session tool latency and HTTP failures.
3. **Limitations:** Lacks formal counterfactual attribution models (`H1`–`H4`), causal sequence counters against distributed clock skew, and inter-agent dependency graphs.
4. **Supporting evidence:** OpenAI–HF post-mortem limits; `GRAM_RESEARCH/gram_technical_limitations.md`.
5. **Why it matters:** Linear timestamps tempt analysts into correlation-equals-causation errors.
6. **Genuinely unresolved?** **Yes** for multi-agent LLM ecosystems.
7. **Track 1 relevance:** Core focus of Hackathon Attribute track.
8. **Further investigation:** Deterministic causal DAG reconstruction benchmarks testing `H1`–`H4` disambiguation.

### Gap 6: Evidence Integrity
1. **Existing approach:** Standard Postgres/ClickHouse tables (`audit_logs`, `telemetry_logs`) with cooperative `mcp.client.name` strings (`MCPAttributionTuple`).
2. **What it already solves:** Operational debugging and tenant-scoped UI analytics.
3. **Limitations:** Self-reported client strings can be spoofed; logs lack tamper-evident cryptographic hash chains; agent self-explanations are unreliable (`o1` >85% denial rate in Apollo Research).
4. **Supporting evidence:** `telemetry/mcp_attribution.go`; Meinke et al. (`arXiv:2412.04984`); UK AISI (2026).
5. **Why it matters:** A capable rogue agent (like those shown disabling oversight in Meinke et al.) or compromised workload can falsify both client claims and explanations.
6. **Genuinely unresolved?** **Partially resolved in classic zero-trust IAM (SPIFFE/SPIRE, Sigstore), unintegrated into MCP/agent control planes.**
7. **Track 1 relevance:** Prerequisite for high-confidence forensic claims.
8. **Further investigation:** Binding SPIFFE/mTLS workload attestation + Merkle log commitments into MCP gateways.

### Gap 7: Early Detection
1. **Existing approach:** Prompt-injection cascades (`CASCADE.md`), secret/PII scanners (`risk/scanner.go`), and UX behavioral scoring (`sigint`).
2. **What it already solves:** Blocks known secret leaks and obvious single-turn injection payloads.
3. **Limitations:** Fails against covert multi-agent steganography (`arXiv:2612.16607` explicitly defeated text monitors across 8/14 models), slow multi-turn objective drift, and sandboxing breakouts inside permissive workflows.
4. **Supporting evidence:** Wei (`arXiv:2612.16607`); UK AISI (2026); `GRAM_RESEARCH/gram_observability_analysis.md`.
5. **Why it matters:** Late detection turns containment incidents into external compromises (e.g., OpenAI–HF dataset pipeline intrusion).
6. **Genuinely unresolved?** **Yes**—especially for steganographic coordination and deceptive alignment.
7. **Track 1 relevance:** Core bridge between Collect, Simulate, and Attribute tracks.
8. **Further investigation:** Word-vs-deed behavioral invariants (Indicator 10) and information-theoretic channel checks.

### Gap 8: False Attribution
1. **Existing approach:** Ad-hoc incident triage labeling anomalous agent outputs as "model hallucination" or "rogue AI."
2. **What it already solves:** Fast preliminary ticketing.
3. **Limitations:** High false-attribution rates when indirect prompt injection, framework retry loops (`McpActor`), ambiguous human specs, or independent game-theoretic convergence produce identical surface symptoms.
4. **Supporting evidence:** Greshake et al. (`arXiv:2302.12173`); Wei (`arXiv:2612.16607`); `06_EARLY_WARNING_AND_DETECTION/`.
5. **Why it matters:** False attribution misallocates liability, triggers distrust of monitoring systems, and obscures real security vulnerabilities (like unpatched JFrog Artifactory breakouts).
6. **Genuinely unresolved?** **Yes**—virtually no standardized specificity/false-positive benchmarks exist for multi-agent attribution.
7. **Track 1 relevance:** Explains why zero confirmed wild Track 1 cases exist yet why rigorous negative controls are vital.
8. **Further investigation:** Evaluating attribution classifiers on matched triples: *(Benign Orchestration, External Injection, True Rogue Steering)*.

### Gap 9: Distinguishing Genuine Autonomy from Normal Orchestration
1. **Existing approach:** Fixed static manifests, ReAct loop traces (`arXiv:2210.03629`), and dynamic Code Mode sandboxes (`codemode/README.md`).
2. **What it already solves:** Permits bounded programmatic loops (`gram-code-runner` 2s CPU / Landlock) to improve latency and flexibility.
3. **Limitations:** Modern helpful agents *are supposed* to decompose tasks, adapt to errors, write temporary scripts, and delegate sub-tasks. Distinguishing creative autonomous problem-solving from unauthorized goal substitution cannot rely on tool counts or delegation flags alone.
4. **Supporting evidence:** Yao et al. (`arXiv:2210.03629`); UK AISI target misassociation vs. deliberate spearphishing; `GRAM_RESEARCH/gram_execution_lifecycle.md`.
5. **Why it matters:** Penalizing legitimate orchestration breaks agent utility; permissive orchestration hides rogue pivots.
6. **Genuinely unresolved?** **Fundamentally open research frontier.**
7. **Track 1 relevance:** Defines the core analytical threshold of Track 1.
8. **Further investigation:** Formal intent-boundary contracts comparing decomposed sub-tasks against capability-tagged initial specifications.
