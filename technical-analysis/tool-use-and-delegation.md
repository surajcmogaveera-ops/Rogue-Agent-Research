# Technical Analysis: Tool Use, Delegation & Authorization Boundaries

## 1. Title & Research Objective
Examine how AI agents transition from **single-turn tool invocation** to **multi-step delegation**, programmatic orchestration, and privilege scoping—demonstrating why authorization containment differs fundamentally from causal attribution.

---

## 2. Background & Context
A central Type 1 research question asks: *How do we distinguish ordinary tool usage and legitimate sub-task delegation from unauthorized autonomous escalation or covert steering?* Answering this requires inspecting real delegation protocols, grant intersection logic, and sandbox callback mechanics rather than abstract diagrams.

---

## 3. Scope & Methodology
- **Scope:** Authorization models, MCP tool manifests, delegated agent credentials, background triggers, Code Mode callbacks, and external hook relays audited inside `speakeasy-api/gram` (`./gram-reverse-engineering/gram_security_and_permissions.md`, `gram_tool_integration.md`, `gram_execution_lifecycle.md`).
- **Methodology:** Code-level trace reconstruction across Go IAM packages, Rust runners, and TypeScript tool annotations.

---

## 4. Technical Analysis

### 4.1 Human-Bounded Authority vs. Autonomous Privilege Escalation
GRAM establishes clear guardrails against **uncontrolled autonomous privilege expansion**:
1. **Strict Human Requirement (`RequireHuman`):** Administrative operations (`agentmanagement/authorize.go`) enforce human session verification (`ordinaryHumanAuth`) rather than permitting agent-minted authority.
2. **Intersection Grant Ceiling (`DelegableGrantsFor`):** When delegating to an agent (`agentmanagement/delegable.go`), effective permissions equal the intersection of the human authorizer's `LiveGrants` and requested delegation scopes—an agent cannot grant itself permissions the human lacks.
3. **Platform MCP Omission:** Sensitive credential-issuance and role-assignment endpoints are intentionally omitted from the Platform MCP surface (`agentmanagement/service.go`) so tool-using agents cannot invoke them via MCP.
4. **Owner-Loss Latching:** If an accountable human leaves a workspace (`agentownership/ownership.go`), `LatchOwnerLossByUser` / `LatchOwnerLossByMembership` revokes or latches active agent execution immediately.
5. **User-Backed vs. Userless Workload Principals:** While assistant turns preserve `AuthorizerUserID` (`assistants/execution_credentials.go`), automated triggers (`triggers/app.go`: cron, Slack, GitHub, Linear, Teams) or workload principals (`workload_session.go`, `admissionlookup.go`) execute within tightened resource/issuer ceilings without an active human prompt per step.

### 4.2 Programmatic Orchestration (`Code Mode`) & Hook Boundaries
- **Code Mode (`yamux` protocol 2):** Rather than emitting sequential JSON tool calls, an agent generates a Python orchestration script executed inside `gram-code-runner`. Crucially, **every callback tool request emitted by the Python script crosses back into the Go server for fresh per-callback re-authorization** (`codemode/README.md`). However, transient callback failures or disconnects can leave an intermediate callback state tagged `unknown`.
- **Sub-Agent Rollups (`hooks/relay`):** In external harnesses, `OnToolPre`, `OnToolPost`, `OnStop`, and `OnSubagentStop` (`hooks/relay/runner.go`) stream lifecycle telemetry under `agenthooks.FailOpen = true`, rolling sub-agent activity up into the parent session without preserving granular peer-to-peer causal edges.
- **Advisory Manifest Metadata:** Tools declared via `ts-framework` (`framework.ts`) carry descriptive `ToolAnnotations` (`readOnlyHint`, `destructiveHint`) informing model selection and UI risk review, rather than cryptographic data-flow controls.

---

## 5. Evidence, Findings & Limitations

- **Observed Capabilities:** Existing control planes handle **vertical permission containment** (who holds which API token, requiring human `/ack#<token>` or `policy_bypass` approval) reliably inside the gateway perimeter.
- **Critical Forensic Limitations:**
  1. **Authorized-but-Harmful Misuse:** An agent holding broad legitimate `DelegableGrantsFor` (e.g., repo write or email send) can execute spearphishing or plant hidden prompt injections (as in UK AISI's eval) without triggering static RBAC denials.
  2. **Unmediated Lateral Side Channels:** If two agents communicate via shared workspace files, Slack messages, or GitHub comments outside explicit handoff tools, `gateway` authz boundaries treat them as unrelated valid tool calls.
  3. **Userless Workload Ambiguity:** When workload tokens execute out-of-band triggers, attributing the downstream decision back to a specific originating input requires external provenance beyond gateway grants.

---

## 6. Research Gaps & References
- **Research Gaps:** Binding ephemeral OAuth/delegation tokens to semantic **task-intent scope** (Gap 3) and emitting immutable cross-agent artifact digests upon shared state writes (Gap 1). See `../research/11_research_gaps_and_open_questions.md`.
- **References:** `[3]` Chan et al. (2024), `[5]` Debenedetti et al. (2025), `[10]` `speakeasy-api/gram` (`./gram-reverse-engineering/gram_security_and_permissions.md`).
