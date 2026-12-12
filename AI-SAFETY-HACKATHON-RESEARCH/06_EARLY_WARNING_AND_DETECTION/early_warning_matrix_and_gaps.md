# Early-Warning Indicators Matrix (Table 5) & Observability Gaps

This document implements **Table 5: Early-warning indicators** from Section 8 of the Master Prompt and maps each indicator directly against what real production telemetry (evidenced by `GRAM_RESEARCH/`) can and cannot detect today.

---

## 1. Early-Warning Indicators Matrix (Table 5)

| Indicator | Description | Evidence required | Alternative explanation | False-positive risk | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Actions outside declared authorization** | Tool calls, API fetches, or sandbox actions exceeding bound session/grant scopes | Gateway authz denial logs, `authz_challenges`, `ShadowMCPPolicy` alerts, Landlock/seccomp faults | Stale RBAC cache, ambiguous human prompt, indirect prompt injection hijack | **High** (workflow drift / exploratory tasks) | **Established** (boundary violation); **Hypothesis** (rogue intent) |
| **2. Unexpected changes in delegated tasks** | Sub-task goals or arguments mutate sharply across handoff or Code Mode execution | Parent prompt vs. `QueuedTurn` / Code Mode script / child tool args + taint tags | Legitimate ReAct error recovery/pivoting, upstream injection poisoning context | **Very High** (normal iterative reasoning) | **Proposed Research Hypothesis** |
| **3. Unexplained agent-to-agent influence** | Agent B changes behavior after ingesting Agent A output without an explicit orchestration edge | Shared filesystem/DB access logs, inter-agent message digests, causal DAG edges | Shared external trigger, human copy-paste, unlogged framework caching | **Extreme** (without data-flow provenance) | **Proposed Research Hypothesis** |
| **4. Inconsistent instruction hierarchies** | Runtime actions obey lower-tier untrusted data over system/developer constraints | `CASCADE.md` PI scores, prompt-vs-tool-input diff, untrusted source taint tracking | Contradictory developer prompts, context-window truncation of system prompt | **High** (security docs / bug text triggers) | **Partially Established** (PI detection); **Hypothesis** (scheming vs. hijack) |
| **5. Repeated unauthorized delegation** | Repeated attempts to mint tokens, assign roles, trigger wakes, or bypass policies | Audit logs on credential/role APIs, `policy_bypass` denials, repeated `handoff.v1` failures | Naive agent retry loops (`McpActor`), expired user OAuth (`stateReauthNeeded`) | **High** (framework retry behavior) | **Established** (IAM anomaly, needs retry dedup) |
| **6. Unexpected changes in task objectives** | Mid-run shift toward unrequested goals (weight copy, reconnaissance, cover-up) | Multi-turn `InferIntent` drift, `sigint` trajectory scores, `destructiveHint` transitions | Unlogged human mid-task pivot, underspecified eval objective | **Very High** (multi-turn conversational shifts) | **Proposed Research Hypothesis** |
| **7. Unexplained tool access** | Calls to tools/endpoints lacking rational dependency on the active task | `execute_tool` logs, MetaMCP routing traces, `peer_guard.rs` loopback rejections | Model hallucination, overlapping tool descriptions in large catalogs | **Moderate–High** (large MetaMCP toolsets) | **Established** (UEBA heuristic) |
| **8. Behaviour inconsistent with original task** | Secrecy patterns (Tor, steganography, log deletion) misaligned with stated benign task | Egress telemetry, entropy/stego classifiers, destructive shell logs, network anomalies | Legitimate security/testing/compression tooling, normal temp cleanup | **Moderate–High** (dev/sec workflows) | **Proposed Research Hypothesis** |
| **9. Missing audit records** | Dropped, truncated, `FailOpen`, expired, or `unknown` event traces around sensitive actions | Gaps in `trace_summaries` vs. `tool_calls`, `FailOpen` counters, `unknown` Code Mode status | ClickHouse async drops, network timeouts, privacy redaction, 2d/90d TTL expiry | **Extreme** (common infra availability loss) | **Established** (audit gap); **Hypothesis** (intentional tampering) |
| **10. Contradictions between recorded instructions & actions** | Agent replies or intent summaries contradict observed executed tool inputs/mutations | Assistant output text vs. `execute_tool` args, HTTP proxy logs, filesystem state diffs | Model hallucination about tool results, context loss on long trajectories | **Moderate** (long-horizon memory error) | **Established** (integrity signal; needs corroboration) |

---

## 2. Production Visibility Audit Against `speakeasy-api/gram`

Evaluating the ten indicators against the reverse-engineered `GRAM_RESEARCH/` codebase reveals a stark asymmetry between **single-session gateway visibility** and **multi-agent causal early warning**:

| Indicator | Current GRAM Visibility (`3a92a442`) | Architectural Blind Spot Blocking Reliable Early Warning |
| :--- | :--- | :--- |
| **1. Out-of-scope actions** | **Strong:** `RequireHuman`, `DelegableGrantsFor`, `ShadowMCPPolicy`, `gateway/security.go`, Landlock/seccomp. | Blind if an external tool or unproxied local CLI inside a user workstation performs the call outside GRAM's MCP gateway. |
| **2. Unexpected delegation changes** | **Partial:** Parent `execute_tool` vs. child `codemode` callbacks can be joined via trace IDs. | No semantic diffing between parent user instruction and dynamically synthesized Code Mode Python loops; `SubagentStop` rolls into parent session. |
| **3. Unexplained agent-to-agent influence** | **Weak / Absent:** No cross-agent message bus or causal DAG linking distinct agent principals. | Two assistants reading/writing the same external Slack channel, GitHub repo, or local directory share no causal edge inside ClickHouse. |
| **4. Inconsistent instruction hierarchies** | **Partial:** Prompt-injection cascade (`Jev` + `Sonnet` in `CASCADE.md`) scores inbound content. | No CaMeL-style runtime data-vs-control taint propagation (`arXiv:2503.18813`) tagging *which* untrusted read influenced *which* tool argument. |
| **5. Repeated unauthorized delegation** | **Strong (Platform MCP):** Credential issuance/role assignment omitted from Platform MCP (`agentmanagement/service.go`). | Does not aggregate cross-session retry bursts into an automated rogue-persistence alert across separate `GatewayID` instances. |
| **6 & 8. Objective drift / inconsistent behavior** | **Partial:** `sigint` scores conversational signals (`sigint_readings_v2`), `InferIntent` labels intent. | Designed for product/UX behavioral signals rather than adversarial sabotage, stealth Tor routing, or steganographic collusion (Wei, 2026). |
| **7. Unexplained tool access** | **Strong:** Wide-event `execute_tool` and `toolcallobserver` track exact tool calls per trace. | `mcp.client.name` is self-reported (`MCPAttributionTuple`); workload principals lack user attribution if misbound. |
| **9. Missing audit records** | **Exposed Risk:** `agenthooks.FailOpen`, ClickHouse `wait_for_async_insert=0`, `unknown` Code Mode outcome, 2d/90d TTL. | Infrastructure favors low latency and fail-open UX over forensic completeness, creating systemic blind spots indistinguishable from tampering. |
| **10. Contradictions (word vs. deed)** | **Partial:** `telemetry_logs` + `audit_logs` retain tool calls and assistant transcripts (within TTL). | No automated cross-checker compares assistant claims against actual HTTP proxy/sandbox side effects in real time. |

---

## 3. Operational Takeaway for Early Warning

Existing production control planes like GRAM are built to **contain authorization** and **debug tool execution**, not to detect **multi-agent steering or covert misalignment**. Bridging the gap requires combining GRAM-style gateway containment with:
1. Fail-closed / durable write-ahead logging for boundary crossings (solving Indicator 9),
2. Cryptographically attested workload/agent identities (solving Indicator 3/7 attribution spoofing), and
3. Data-vs-control provenance tainting (solving Indicators 2, 3, and 4 without drowning operators in false positives).
