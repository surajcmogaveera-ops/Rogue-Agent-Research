# GRAM Agent Interaction & Orchestration Patterns

## 1. Core Architectural Finding on Agent Interactions

A central finding of this reverse-engineering investigation is that **GRAM models human-to-agent delegation, machine-workload admission, and single-agent tool execution—not peer-to-peer multi-agent orchestration or agent-to-agent steering**.

Specifically, across `server/internal/assistants/`, `agents/runner/`, `server/internal/agents/`, and `hooks/relay/`:
- **Managed assistants** operate as single-loop per-thread actors (`agents/runner/src/runtime.rs`) interacting with tools (`McpActor`, `bun_run`, `tool_search`, `inspect_asset`), users (chat/Slack/Teams), and external triggers (`github`, `linear`, `cron`, `wake`).
- **Autonomous/registered agents** (`server/internal/agents/`, `agentmanagement/`) are principal identities owned by a specific human user (`owner_user_id`), bounded by owner-subset permission ceilings (`DelegableGrantsFor`), and authenticating to MCP endpoints via API keys, workload OIDC assertions, or turn credentials.
- **External coding agents** (Claude Code, Codex, Cursor, OpenCode, Pi, Vibe, OpenClaw) execute on user devices or Cowork VMs and report events—including `SubagentStop` (`hooks/relay/runner.go`)—to GRAM via hooks, AHP, or OTel.

---

## 2. Three Agent Interaction Paradigms in GRAM

### 2.1 Managed Assistants (`server/internal/assistants/` + `agents/runner/`)
Managed assistants are hosted LLM loops configured per project:
- **Thread & Turn Serialization (`agents/runner/src/runtime.rs`):** Each `thread_id` maps to one Tokio task (`ConfiguredThread`) that processes one `QueuedTurn` at a time. Subsequent triggers or messages remain pending on the backend until the active turn completes or is interrupted (`/threads/{id}/interrupt`).
- **Context & Memory (`assistantmemories/`, `businessmemory/`, `compaction_persist.go`):** Assistants use persisted transcript compaction epochs (`EpochCompactor`) and optional team/business memory digests.
- **Trigger-Driven Activation (`server/internal/background/triggers/`):** Assistants can act asynchronously without a live chat user via Slack mentions/DMs (`speakeasy_slack`), MS Teams, GitHub events, Linear webhooks, Cron schedules, or `wake` triggers (`wake_authority.go`).
- **User-Backed vs. Userless Execution (`execution_credentials.go`):**
  - When `identity.HumanKnown` is true (e.g., an authenticated user in chat or mapped Slack/Teams user), the turn mints a credential with `Principal = agent:<agentID>` and `AuthorizerUserID = identity.UserID`.
  - When a trigger fires without a human authorizer (e.g., Cron or unattributed webhook), it uses `Principal = workload:<issuerID>:<subject>` with `AuthorizerUserID = ""` (`ContextUserless`).

### 2.2 Registered Agent Principals & Workload Identities (`agentmanagement/`, `workloadidentity/`)
GRAM treats external autonomous or semi-autonomous agents (e.g., CI/CD agents, background bots, service agents) as first-class **Agent Principals** (`urn:principal:agent:<id>`):
- **Human Ownership Invariant (`agentownership/ownership.go`):** Every registered agent has an accountable `owner_user_id`. If the owner is deleted or loses org membership (`LatchOwnerLossByUser`, `LatchOwnerLossByMembership`), the agent enters an owner-reassignment-required state and cannot exercise delegated authority (`delegable.go`).
- **Device & Workload Admission (`workloadidentity/`):** Non-human workloads authenticate via OIDC/JWT assertions from admitted issuers (`IsAdmitted` in `admissionlookup.go`), binding `(OrganizationID, ProjectID, WorkloadIssuerID, Subject)` to an agent assignment (`agentassignmentlookup.go`).
- **Session Reach (`server/internal/mcp/workload_session.go`):** Workload sessions carry an immutable ceiling (`workloadSessionCredential`), carry **no `AuthorizerUserID`** (explicitly distinguishing machine-initiated workloads from human-authorized agent credentials), and intersect live agent policy with owner grants at admission time.

### 2.3 External Coding Harnesses & Subagent Telemetry (`hooks/relay/`, `server/internal/hooks/`)
When external harnesses spawn local subagents (such as Claude Code's Task/subagent mechanism):
- `hooks/relay/runner.go` registers `runner.OnStop(r.onStop)` and `runner.OnSubagentStop(r.onStop)`.
- Inside `server/internal/hooks/README.md`, `turn.start` ingestion explicitly distinguishes user-role prompts (`user` or `external` triggers) from continuation/hook turns.
- **Limitation Observed:** While `SubagentStop` is hooked and raw transcripts (`claude.transcript.v1`) can contain subagent/tool blocks, GRAM does **not** construct a dedicated inter-agent influence graph separating a parent agent's steering prompt from a child subagent's autonomous divergence—both roll up under the device session (`gram.session.id` / `chat_id`) and authenticated token owner (`AuthContext`).

---

## 3. Indirect Agent-to-Agent Pathways (Emergent Surface)

Although GRAM has no native `delegate_to_agent()` primitive in `agents/runner/`, indirect agent-to-agent interaction can still occur across GRAM's surfaces:
1. **Shared MCP / Platform MCP Surfaces:** One agent writing to a shared external resource (e.g., GitHub issue, Slack channel, Linear ticket, or shared memory/skill) that triggers or is later read by a second assistant via `triggers/` or MCP `tools/call`.
2. **Code Mode Loop (`codemode/`):** Python code generated by an LLM calls multiple downstream MCP servers sequentially, passing output from Server A as input to Server B—potentially propagating indirect prompt injections across tools.
3. **Trigger Chains (`background/triggers/`):** A webhook emitted by an external system after Agent A acts can wake Agent B via a Temporal trigger workflow.

In none of these indirect cases does GRAM natively link Agent A's internal reasoning trace to Agent B's downstream execution trace as a unified causal edge.
