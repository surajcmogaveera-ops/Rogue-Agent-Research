# 03. Agent Autonomy, Tool Use, and Delegation

## 1. Research Objective
Examine how production agent infrastructure mediates autonomy, tool execution, programmatic loops, and delegated credentials—identifying where existing IAM containment succeeds and where attribution blindness persists.

---

## 2. Background and Context
In `Visibility into AI Agents` (ACM FAccT '24), Chan et al. [3] identified **Agent Identifiers**, **Real-Time Monitoring**, and **Activity Logging (covering sub-agent delegations)** as core oversight pillars. Comparing those governance ideals against `speakeasy-api/gram` [10] tests what modern production systems actually enforce.

---

## 3. Scope & Methodology
Direct static analysis of Go authorization/delegation code, Rust `gram-runner` / `gram-code-runner` sandboxes, TypeScript tool manifests, and Go `hooks/relay` capture in `../technical-analysis/gram-reverse-engineering/`.

---

## 4. Technical Analysis

### 4.1 Vertical Authorization Containment in `speakeasy-api/gram`
- **Human Ceilings (`RequireHuman` & `DelegableGrantsFor`):** Administrative agent edits require verified human sessions (`agentmanagement/authorize.go`), and delegated agent grants are computed strictly as the intersection with `HumanContext.LiveGrants` (`delegable.go`). Sensitive credential/role-assignment APIs are hidden from Platform MCP (`service.go`).
- **User-Backed vs. Userless Workloads:** Interactive turns preserve `AuthorizerUserID` (`execution_credentials.go`), whereas automated cron/Slack/GitHub triggers (`triggers/app.go`) and `workload` sessions (`workload_session.go`) tighten issuer/resource ceilings but break direct human attribution if misbound.
- **Accountability Latching:** `LatchOwnerLossByUser` (`agentownership/ownership.go`) freezes agent ownership when the human owner loses workspace membership.

### 4.2 Dynamic Orchestration (`Code Mode`) & Delegation Limits
- **Isolated Monty Loops:** LLM-synthesized Python loops execute via `yamux` protocol 2 inside `gram-code-runner` (`Landlock`, `seccomp`, `RLIMIT_CPU=2s`) with **per-callback server re-authorization** (`codemode/README.md`).
- **Blind Spots Identified:** Disconnected callbacks produce ambiguous `unknown` status codes; `SubagentStop` (`hooks/relay/runner.go`) collapses child harness events into the parent session without peer-to-peer causal lineage; and tools carrying broad legitimate grants remain vulnerable to **authorized-but-harmful misuse** (`../technical-analysis/tool-use-and-delegation.md`).

---

## 5. Evidence, Findings, Limitations & Gaps
- **Observed:** GRAM prevents autonomous *privilege minting* via Platform MCP (`CLM-09`, `CLM-10`), proving vertical containment works well in modern control planes.
- **Limitations & Gaps:** Static RBAC ceilings do not capture semantic **task drift** during an authorized session (Gap 3), nor do self-reported `mcp.client.name` strings prove which concrete workload originated a call (Gap 6).

---

## 6. References
- `[1]` Yao et al. (2023); `[3]` Chan et al. (`DOI:10.1145/3630106.3658948`); `[10]` `speakeasy-api/gram` (`../technical-analysis/gram-reverse-engineering/gram_security_and_permissions.md`).
