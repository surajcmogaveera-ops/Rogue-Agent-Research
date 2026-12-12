# GRAM Attribution Relevance (Track 1 Assessment)

This document evaluates GRAM objectively against the eight Track 1 investigative questions specified in Section 5 of the research brief. Remember: **GRAM is an enterprise AI/MCP control plane and telemetry platform, not a rogue-agent attribution engine.**

---

## 1. What information about agent actions can GRAM's architecture expose?

- **Mediated Tool Invocations (`server/internal/mcp/toolcall_events.go`):** Tool name, tool URN, downstream MCP/MetaMCP server ID, HTTP status, duration, redacted outbound security headers (`gateway/security.go`), error/interrupt reasons, and optionally full tool I/O when `toolIOLogsEnabled` is active (`telemetry/logger.go`).
- **Actor & Delegation Identity (`toolcall_events.go`, `execution_credentials.go`, `audit/logger.go`):** Whether an action was performed by a human user, an `agent` principal (`authorization.actor.id`), or a `workload` principal; who owned the agent (`owner_user_id`); who authorized the turn (`authorizer_user_id`); and which acting surface/OAuth client (`acting_surface`, `acting_client_id`) issued it.
- **External Harness Actions (`hooks/relay/runner.go`, `server/internal/hooks/README.md`):** Submitted prompts, pre-tool requests (`tool.requested`), permission requests, post-tool outcomes, activated skills, MCP server inventories (`mcp_inventory.go`), and full Claude Cowork JSONL transcripts (`POST /transcript`).
- **Policy & Risk Verdicts (`server/internal/risk/`, `schema.sql`):** Which scanner family (`gitleaks`, `presidio`, `prompt_injection`, `destructive_tool`, `shadow_mcp`) triggered, policy decisions (`allow`, `deny`, `warn`), and human `/ack#<token>` challenge approvals.

---

## 2. Can tool invocations be associated with their originating requests?

- **Yes, within mediated paths (High Confidence):**
  - Managed assistants propagate `otel_parent` from HTTP turn admission (`/threads/{id}/turn`) into `assistant.turn` and child `McpActor` tool spans (`agents/runner/src/runtime.rs`), linking trigger/user input -> LLM completion -> MCP tool call via W3C `trace_id`, `chat_id`, and `gen_ai.tool.call.id`.
  - Code Mode executions mint a unique `execution_id` (UUID) and associate every `callback` (`id`, `method`, `arguments`) with that execution context (`agents/code-runner/README.md`).
- **Partially, on external harnesses (Medium Confidence):**
  - `/rpc/hooks.ingest` and `/ahp` link `turn_id`, `session_id`, and `claude-prompt:<prompt_id>` / `claude-tool-call:<tool_use_id>` when harnesses supply consistent IDs.
  - However, `server/internal/hooks/README.md` explicitly notes that *"provider-turn-only proxy events cannot safely be matched to arbitrary AHP message IDs"* unless harnesses share a common message identity, and Claude OTel `api_request` logs require an asynchronous Redis-backed `request_id` join (`telemetry_logs_staging`) to recover redacted MCP server/tool names (`mcp_attribution.go`).

---

## 3. Can execution sequences be reconstructed?

- **Within a single GRAM-mediated assistant thread or Code Mode run:** Yes—nanosecond timestamps (`time_unix_nano`), `trace_id`/`span_id`, persisted `chat_messages` / `chat_message_transcripts`, and sequential `QueuedTurn` execution allow fine-grained sequence reconstruction.
- **Across unmediated or distributed hops:** Only partially. If an external coding agent calls an **unproxied** local tool or an external SaaS API outside GRAM's gateway while hooks are offline/unauthenticated (`stateNeverAuthed` -> fail-open), gaps appear in the sequence. Furthermore, `replay-session-observations` notes that historical replays cannot recover live-only dimensions such as provider, hostname, account type, or billing mode (`SESSION_OBSERVATIONS.md`).

---

## 4. Can agent-to-agent influence be distinguished from ordinary tool execution?

**No—not natively in GRAM's current architecture.**
- GRAM models **Human -> Agent** delegation (`RequireHuman`, `AuthorizerUserID`) and **Agent -> Tool/MCP Server** execution (`execute_tool`, `gram.tool_call.source`).
- When Agent A triggers Agent B indirectly (e.g., Agent A posts to Slack/GitHub/Linear and a Temporal trigger wakes Agent B, or an external harness spawns a local subagent), GRAM records two separate sessions/turns or a generic `SubagentStop` hook event.
- It does **not** record a causal `influenced_by_agent_id` edge, semantic influence score, or control-vs-data taint tag tracking whether an input came from a human, a deterministic tool, or another autonomous agent.
- Similarly, in **indirect prompt injection** via a tool result (e.g., an external webpage or PR comment containing hidden instructions for another agent, as in the AISI/Mythos scenario), GRAM's `promptinjection` cascade scanner (`CASCADE.md`) attempts to detect the injection as a *risk finding*, but GRAM does not automatically construct an attribution graph linking the injecting external actor/agent to the downstream victim agent's tool calls.

---

## 5. Can authorization boundaries be examined?

**Yes—this is one of GRAM's strongest capabilities.**
- Postgres tables and Go services preserve:
  - Agent ownership (`owner_user_id`, `owner_reassignment_reason`),
  - Agent policy grants vs. owner live grants (`DelegableGrantsFor`),
  - Per-turn immutable `SelectionProfileVersionID` (`execution_credentials.go`),
  - Workload identity admission rules (`workloadidentity/admissionlookup.go`),
  - RBAC/audit history (`audit_logs`, `BeforeSnapshot`, `AfterSnapshot`), and
  - Policy challenge/bypass approvals (`authz_challenges`, `policy_bypass.go`).
- Investigators can reconstruct **what an agent was statically permitted to do** at a point in time, **whether a human authorizer was known**, and **whether an explicit override/ack occurred**.

---

## 6. What evidence would be required to establish causality?

To move from *observed correlation* in GRAM logs to *defensible causal attribution* (especially for Track 1 rogue/steering claims), an investigation would require:
1. **Unbroken Control-and-Data Provenance:** Cryptographically linked records tying `(Prompt / External Input) -> (Model Reasoning / Decision) -> (Tool Call Arguments) -> (Downstream Side Effect)` across process and host boundaries.
2. **Taint / Origin Labeling:** Explicit provenance metadata distinguishing trusted user instructions from untrusted tool outputs, retrieved RAG documents, or peer-agent messages (cf. CaMeL [Debenedetti et al., 2025]).
3. **Immutable, Synchronous Audit Commitments:** Guaranteeing that a tool call cannot execute if its pre-execution audit/policy record was dropped or modified.
4. **Tamper-Evident Model I/O Capture:** Verifiable hashes/transcripts of the exact system prompt, context window, and raw model response that preceded a tool call.

---

## 7. What information might be missing from an ordinary execution trace?

1. **Unredacted Model Reasoning / Chain-of-Thought:** External harnesses (Codex, Cursor, Claude Code) often do not emit full internal reasoning traces or complete system prompts in standard OTel/hook streams; even when `toolIOLogsEnabled` is off, `telemetry_logs` omits tool arguments and responses (`telemetry/logger.go`).
2. **Untrusted / Unverified Client Assertions:** `mcp.client.name` is self-reported by the MCP client at `initialize` or `_meta` and explicitly marked *"Untrusted, attribution only"* (`server/clickhouse/schema.sql:117`).
3. **Cross-Boundary Taint Lineage:** No field records *which prior tool output* caused the model to choose *which subsequent tool call*.
4. **Local Unhooked Side Effects:** Actions taken outside hooked harnesses or when `agenthooks.FailOpen` drops failed hook calls.
5. **Indeterminate Side Effects on Timeout/Disconnect:** In Code Mode, a connection loss after `started` yields outcome `unknown`—GRAM knows a callback may have fired, not whether the remote system committed state (`server/internal/codemode/README.md`).

---

## 8. What additional observability would an attribution investigation require?

To support rigorous Track 1 causal attribution, GRAM (or an attribution layer built atop it) would need:
1. **Cryptographic Provenance Tokens / Attested Envelopes:** Signing turn/tool requests at the model-inference proxy (`openrouter`/`anthropicinference`) and carrying an unforgeable causal token into `McpActor`, `gateway.Proxy`, and downstream MCP servers (extending `X-Speakeasy-Identity`).
2. **Causal DAG Edges (`parent_event_id` / `caused_by_message_id`):** Explicitly linking triggers, retrieved artifacts, subagent spawns, and downstream tool calls into an immutable causal graph rather than flat `chat_id` or `trace_id` groupings.
3. **Data-vs-Control Taint Tracking:** Tagging every tool input field with whether its bytes originated from a human prompt, static config, or an untrusted external tool/agent output.
4. **Mandatory Fail-Closed Audit Spooling for High-Risk Scopes:** Eliminating silent `async_insert` drops (`wait_for_async_insert=0`) and fail-open gaps on sensitive/destructive tool classes.
5. **Cross-Agent Trigger & Shared-Memory Lineage:** Propagating correlation IDs across indirect channels (Slack, GitHub, Linear, shared memory) when Assistant A's output triggers Assistant B.
