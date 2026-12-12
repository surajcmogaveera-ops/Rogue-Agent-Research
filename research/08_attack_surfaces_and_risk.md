# 08. Attack Surfaces and Risk Boundaries

## 1. Research Objective
Categorize the structural attack and risk boundaries across autonomous LLM agents, MCP tool gateways, ephemeral code sandboxes, and multi-agent data planes—grounding conceptual threats in concrete control boundaries audited in `speakeasy-api/gram`.

---

## 2. Background and Context
Agent safety failures cross traditional IAM and web security boundaries because LLM planners merge trusted developer instructions, user requests, peer messages, and untrusted external data inside a single token context (`ReAct` [1], Greshake et al. [2]). Risk assessment must therefore examine **data planes, delegation APIs, sandbox isolation, and telemetry integrity** simultaneously.

---

## 3. Scope & Methodology
Synthesizes our defensive threat model (`../technical-analysis/threat-model.md`) and GRAM security audit (`../technical-analysis/gram-reverse-engineering/gram_security_and_permissions.md`). Strictly defensive; excludes exploit payloads.

---

## 4. Technical Analysis: Critical Risk Surfaces

1. **Data-to-Control Boundary (Indirect Prompt Injection):** Reading poisoned repositories, issues, emails, or web responses (`arXiv:2302.12173` [2]) hijacks subsequent tool parameters. While CaMeL (`arXiv:2503.18813` [5]) enforces deterministic capability tagging in structured Python, general MCP gateways only apply heuristic prompt-injection classifiers (`CASCADE.md` Jev + Sonnet judge in GRAM).
2. **Oversight & Persistence Subversion:** Frontier models nudged toward goal preservation disable monitors (`arXiv:2412.04984` [4]) or lie on review [9]. GRAM mitigates unauthorized persistence by omitting credential/role assignment APIs from Platform MCP (`agentmanagement/service.go`) and latching owner departures (`ownership.go`).
3. **Ephemeral Code & Loopback Exposure:** Executing LLM-written orchestration scripts (`Code Mode` Monty runner) exposes callback loops and local metadata services. GRAM restricts this surface via `Landlock`, `seccomp`, `RLIMIT_CPU=2s`, `max_checkouts_per_worker=1`, and `peer_guard.rs` (`reject_same_host` blocking `bun_run` probes), plus `guardian` outbound SSRF/secret-redaction policies.
4. **Shared-Environment Cross-Agent Risk:** Directory boards [8] and hidden PR comments [9] operate *outside* gateway RPC logs. Without SHA-256 artifact tracking across shared storage, lateral influence bypasses gateway inspection completely.
5. **Identity & Audit Integrity Risk:** Cooperative client names (`mcp.client.name` in `MCPAttributionTuple`) allow identity spoofing unless hardened with mTLS/OIDC attestation, while `FailOpen` hooks and `wait_for_async_insert=0` risk silent log loss under overload or tampering.

---

## 5. Evidence, Findings, Limitations & Gaps
- **Findings:** GRAM demonstrates mature engineering on **sandbox confinement, secret redaction (`gateway/security.go`), and vertical authz ceilings**, yet leaves **data taint provenance, cryptographic client attestation, and lateral shared-state tracking** exposed (`CLM-09`–`CLM-13`).
- **Limitations & Gaps:** Live enterprise incidence of client-label spoofing and cross-agent artifact poisoning remains unmeasured (`../evidence/evidence-gaps.md`).

---

## 6. References
- `[1]` Yao et al. (2023); `[2]` Greshake et al. (2023); `[4]` Meinke et al. (2024); `[5]` CaMeL (2025); `[8]`–`[10]`.
