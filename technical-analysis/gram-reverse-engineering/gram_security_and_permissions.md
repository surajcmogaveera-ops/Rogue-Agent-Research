# GRAM Security Boundaries, Authorization, and Permissions

## 1. Multi-Layered Security Architecture

GRAM enforces security across **five distinct boundaries**: (1) Human vs. Agent Administration, (2) Delegation & Permission Containment, (3) Workload & Session Admission, (4) Runtime Sandboxing & SSRF Protection, and (5) Real-Time Content & Behavioral Policy Enforcement.

---

## 2. Human-Only Agent Management & Delegation Containment

### 2.1 `RequireHuman` Boundary (`server/internal/agentmanagement/authorize.go`)
GRAM strictly prevents agents, API keys, workload tokens, OAuth clients, and support impersonation sessions from administering agent identities or widening agent permissions:
- `ordinaryHumanAuth(ctx)` explicitly rejects (`403 Forbidden`):
  - Any `APIKeyID` / `APIKeyScopes` / `OrgWidePluginHooksKey`
  - `PrincipalCredentialAuthorization` (workload/agent credentials)
  - `GetAssistantPrincipal` (managed assistants)
  - `GetOAuthClientID` (third-party OAuth clients)
  - `GetActingSurface` / `IsSupportSession` / `IsLegacyImpersonatedSession`
- Only an authenticated, non-impersonated human dashboard/session with an active organization membership (`HumanContext`) can register, suspend, revoke, transfer, or grant policies to an agent.

### 2.2 Intersection-Based Delegation Containment (`server/internal/agentmanagement/delegable.go`)
An agent can **never** hold more authority than the intersection of:
1. Its own declared `AgentPolicy` grants,
2. Its accountable owner's live grants (`ownerPolicy`), and
3. The administering human's live grants (`human.grants`).

Furthermore, `HumanContext.overridden` ensures scope overrides only narrow—never widen—delegation containment (`authorize.go:39-42`), and `agentownership/ownership.go` latches agents immediately upon owner deletion or org membership loss.

### 2.3 Platform MCP Safeguards (`server/internal/agentmanagement/service.go`)
Comments in `agentmanagement/service.go` document deliberate security omissions from Platform MCP (the MCP surface usable by assistants):
- Plaintext agent credential issuance is **permanently omitted** from Platform MCP so agents cannot mint credentials for other agents or bypass dashboard show-once handoffs.
- `CreateRoleTx` and `UpdateRoleTx` in Platform MCP pass `AgentIds: nil` so an assistant editing RBAC roles cannot silently alter agent principal role assignments.

---

## 3. Workload Identity & Execution Credential Boundaries

- **Admission Gate (`server/internal/workloadidentity/admissionlookup.go`):** A valid OIDC/JWT signature from an external IdP (e.g., GitHub Actions) is insufficient by itself; `IsAdmitted` checks tenant-scoped `(OrganizationID, ProjectID, WorkloadIssuerID, Subject)` admission rules so another tenant's workload on the same public CI provider cannot impersonate a customer workload.
- **Per-Turn Credentials (`server/internal/assistants/execution_credentials.go`, `server/internal/mcp/workload_session.go`):**
  - User-backed turns record `AuthorizerUserID`; userless triggers (`cron`, unmapped webhooks) leave `AuthorizerUserID` empty and bind a `workload` principal.
  - Every Code Mode callback re-runs issuer admission, bypasses the session-policy cache, refreshes grants, and intersects them with the admission boundary (`server/internal/codemode/README.md`).

---

## 4. Runtime & Network Isolation Boundaries

| Surface | Isolation Mechanism | Verified Source |
| :--- | :--- | :--- |
| **Gateway Code Mode (`gram-code-worker`)** | Ephemeral single-use Monty Python process (`max_checkouts_per_worker=1`); Landlock FS restriction (no `/proc`, `/sys`, `/tmp`); `seccomp` blocking `ptrace`, `process_vm_readv`, child processes; `RLIMIT_CPU=2s`; 64 MiB memory; zero credentials or network access in worker. | `agents/code-runner/README.md` |
| **Managed Assistant (`gram-runner`)** | Per-pod `peer_guard::reject_same_host` blocks `bun_run` code in the pod's network namespace from reaching `/state`, `/threads/{id}/turn`, or `/interrupt` on loopback or pod IP. | `agents/runner/src/peer_guard.rs` |
| **Outbound HTTP (`guardian`)** | `guardian.Policy` enforces URL/IP restrictions, connection pooling, and credential/control-char redaction in error snippets. | `server/internal/guardian/` |
| **Custom Domain Lockdown (`mcp/serveendpoint.go`)** | Blocks public-host (`app.getgram.ai`) MCP execution (`403`) whenever an org configures a custom domain IP allowlist, forcing traffic through the allowlisted ingress (or `SurfacePrivateNetwork`). | `server/internal/mcp/serveendpoint.go` |
| **Tunnel Routing (`tunnel/README.md`)** | Caller never controls `X-Gram-Tunnel-Id`; `gram-server` derives it from the project-scoped DB row and overwrites inbound headers. Optional signed `X-Speakeasy-Identity` JWT verified via JWKS. | `tunnel/README.md` |

---

## 5. Real-Time Risk Scanning & Policy Enforcement (`server/internal/risk/`)

### 5.1 Scanner Families (`server/internal/scanners/`)
1. **Gitleaks (`gitleaks/`):** Regex + entropy secret detection (API keys, tokens, credentials).
2. **Presidio (`presidiofp/`, `pystreams/`):** PII detection (emails, SSNs, credit cards) with false-positive suppression.
3. **Prompt Injection Cascade (`promptinjection/CASCADE.md`):** Multi-stage cascade using a fast classifier prefilter (`Jev`) followed by an LLM confirmation judge (`Sonnet`) distinguishing authorized user role-play from untrusted directives planted in tool results.
4. **LLM Analyzer (`llmanalyzer/`) & Custom Rule Analyzer (`customruleanalyzer/`):** Semantic evaluation of prompts and tool requests (receiving `ToolCallID` so the judge sees the harness call ID).
5. **Destructive Tool (`destructivetool/`, `clidestructive/`):** Flags destructive CLI or tool invocations.
6. **Shadow MCP (`shadowmcp/`):** Detects unapproved MCP server URLs/stdio commands (`block_all` or `allow_all` dispositions) using injected `x-gram-toolset-id` markers (`server/internal/risk/scanner.go`).

### 5.2 Policy Actions & Fail-Open vs. Fail-Closed Posture
- **Actions:** `observe` (log finding), `warn` (challenge via time-bounded `/ack#<token>` approval recorded in Postgres/audit log and scoped to `callFingerprint`), `block` (deny turn/tool), or session quarantine.
- **Credential Ratchet (`hooks/relay/runner.go`):** While `agenthooks` defaults to `FailOpen` on transport/backend errors to avoid bricking developer tooling, the local relay maintains a persistent ratchet (`stateNeverAuthed` -> fail-open; `stateBroken` / `stateReauthNeeded` -> tool calls fail-closed) so deleting local credentials cannot silently disable enforcement.
- **AHP Failure Policy (`server/internal/hooks/README.md`):** Intercept subscriptions (`turn.start`, `user.message.inbound`, `tool.before`) use a fixed 10-second timeout and obey the organization's configured `fail-open` or `fail-closed` policy.
