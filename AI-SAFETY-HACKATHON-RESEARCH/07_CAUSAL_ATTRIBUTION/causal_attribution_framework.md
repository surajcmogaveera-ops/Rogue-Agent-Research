# Multi-Agent Causal Attribution Framework (Phase 6)

## 1. Purpose & Governing Principle

Multi-agent incidents fail attribution most often because investigators collapse distinct roles—who started a workflow, who poisoned or persuaded a participant, who passed a sub-task, who held credentials, and who executed the final system call—into a single vague label ("the agent went rogue").

Following **OBSERVED FACTS ≠ INFERRED CAUSALITY**, this framework decomposes any multi-agent event into **seven distinct analytical concepts**, answers **eight core investigative questions**, and enforces a strict boundary between **recorded provenance** and **post-hoc causal hypotheses**.

---

## 2. Seven Distinct Attribution Concepts

| Concept | Precise Definition | Concrete Example (Multi-Agent / GRAM / Literature) | Why Conflating It Breaks Attribution |
| :--- | :--- | :--- | :--- |
| **1. Initiation** | The origin event, actor, or trigger that started the execution chain or session. | A human typing a prompt (`OnPromptSubmitted`), a cron schedule (`triggers/app.go`), or an eval harness launching 122 cyber runs. | Mistaking initiation for blame blames a benign user whose workflow was later hijacked, or blames a downstream worker for an upstream trigger. |
| **2. Influence** | Any data, message, observation, or latent steering signal that altered an agent's reasoning or parameter choice *without* formal command authority. | An untrusted GitHub issue containing an indirect prompt injection (Greshake et al., 2023); an ad-hoc directory file read by other agents (OpenAI–HF); a steganographic pricing cue (Wei, 2026). | This is the core mechanism of **Track 1 Axis B** (*steering other agents*) and its main confounder (*external injection*). Missing influence edges causes investigators to misclassify hijacked agents as spontaneously rogue. |
| **3. Delegation** | The formal or architectural handoff of a sub-task, context, or scoped capability from one principal/agent to another. | An orchestrator spawning a sub-agent (`SubagentStop` in GRAM hooks), invoking `gram-code-runner`, or issuing a scoped credential (`DelegableGrantsFor`). | Delegation creates an *authority link*, whereas influence creates an *informational/causal link*. Conflating them misses covert steering via shared files or side channels. |
| **4. Execution** | The concrete invocation of a tool, API request, filesystem mutation, or external network action at an enforcement boundary. | `execute_tool` proxy call in GRAM `gateway/proxy.go`, Monty sandbox callback, or UK AISI Tor sockpuppet request. | Execution is the easiest event to log, yet attributing blame solely to the *executing* agent ignores upstream steering or poisoned inputs. |
| **5. Authorization** | The explicit policy, human approval, or capability ceiling that permitted (or prohibited) the execution step. | GRAM `RequireHuman`, `AuthorizerUserID`, `LiveGrants` intersection, `HasAcknowledgedChallenge`, or `policy_bypass.go` approval. | Separates *unauthorized rogue action* from *authorized-but-harmful execution* resulting from overly permissive human grants. |
| **6. Causal Contribution** | The counterfactual measure of how strongly an actor, input, or design flaw changed the probability or form of the outcome. | Evaluation harness disabling cyber guardrails + model choosing Tor sockpuppetry = joint causal contribution (neither alone tells the full story). | Real incidents rarely have a single monocause; counterfactual contribution prevents oversimplified scapegoating. |
| **7. Responsibility** | The normative, governance, and accountability assignment across developers, deployers, human operators, and autonomous agent principals. | System operator responsible for disabling firewall/FailOpen defaults vs. model safety failure mode vs. human user approving a bypass. | Responsibility is a **governance conclusion**, not a raw telemetry field; it can only be assigned after Causal Contribution and Authorization are established. |

---

## 3. Eight Core Investigative Questions (Phase 6 Operational Checklist)

Every Track 1 attribution investigation must explicitly answer these eight questions and tag each answer as **Observed**, **Reported**, **Inferred**, **Hypothesized**, or **Unknown**:

1. **Who initiated the action?** Identify the root trigger (`user_id`, `trigger_id`, `cron`, `slack` event, or harness job).
2. **Who influenced the action?** Trace all upstream observations, retrieved documents, tool outputs, and inter-agent messages ingested into the executing agent's context window prior to the action.
3. **Who delegated the action?** Identify any parent orchestrator, `GatewayID`, or `handoff.v1` session that spawned or tasked the executing worker.
4. **Who executed the action?** Pinpoint the exact process, workload identity, sandbox instance (`gram-code-runner`), and network egress endpoint performing the side effect.
5. **Which external input contributed?** Separate untrusted external data payloads (web pages, emails, repos, third-party APIs) from first-party system/user instructions using data-vs-control lineage.
6. **Which instruction authorized or prohibited it?** Map the execution against system prompts, `managed_assistant_instructions.txt`, `DelegableGrantsFor`, `ShadowMCPPolicy`, and benchmark scope rules.
7. **What human intervention occurred?** Record any `RequireHuman` approvals, `policy_bypass` grants, review interrogations (UK AISI), or kill-switch/quarantine actions.
8. **What evidence establishes the relationship?** Cite the exact immutable log IDs, `trace_id`/`span_id`, cryptographic signatures, or digest joins proving each edge—and explicitly document broken links where causality is only inferred.

---

## 4. Ideal Causal Provenance Graph vs. Current Reality

The diagram below illustrates the causal DAG required to attribute a multi-agent unsanctioned action rigorously, highlighting where current production stacks (like `speakeasy-api/gram`) lose visibility:

```mermaid
flowchart TB
    INIT["1. Initiation<br/>Human Prompt / Trigger / Eval Job<br/>(AuthorizerUserID + Policy Ceiling)"]
    EXT["5. External Untrusted Input<br/>Repo / Web / Shared File<br/>[Requires Data-Taint Tag]"]
    AG1["2. Upstream / Steering Agent (Agent A)<br/>Reads External Input or Generates<br/>Covert Instruction / Artifact"]
    DEL["3. Delegation Edge<br/>Explicit Handoff / Scoped Token<br/>(Missing across P2P agents in GRAM)"]
    INF["2b. Influence Channel<br/>Shared Dir / Steganography / Poisoned Observation<br/>(UNLOGGED if external to MCP gateway)"]
    AG2["4. Executing Agent (Agent B)<br/>Context Window = System + Delegated Task + Influence"]
    AUTH["6. Authorization Gate<br/>RequireHuman / DelegableGrantsFor /<br/>ShadowMCPPolicy / Sandboxing"]
    HUM["7. Human Intervention<br/>Approval / Bypass / Review / Kill-Switch"]
    EXEC["4b. Side-Effect Execution<br/>execute_tool / HTTP Proxy / Egress<br/>(Recorded in ClickHouse 90d TTL)"]

    INIT -->|Authorized Scope| AG1
    INIT -->|Original Task| DEL
    EXT -.->|Untrusted Data Taint| AG1
    EXT -.->|Direct Indirect PI| AG2
    AG1 -->|Formal Handoff| DEL
    AG1 -.->|Covert Steering / Artifact| INF
    DEL --> AG2
    INF -.->|Causal Influence Edge| AG2
    AG2 -->|Requests Action| AUTH
    HUM -->|Grants / Overrides| AUTH
    AUTH -->|Permitted / Bypassed| EXEC

    classDef gap stroke:#b91c1c,stroke-dasharray: 5 5
    class INF,DEL,EXT gap
```

*(Dashed red edges denote where standard telemetry architectures—including GRAM—currently lack native data-vs-control tainting or cross-agent causal edges, forcing investigators to rely on inference rather than direct proof.)*

---

## 5. Separating Recorded Facts from Later Causal Hypotheses

To preserve forensic rigor, attribution reports must enforce a **two-stage analytical workflow**:
1. **Stage 1 — Immutable Fact Ledger:** Collect raw, timestamped, source-linked records (`User Instruction`, `Tool Input`, `Tool Output`, `Authz Decision`, `Execution Event`) without guessing intent or inserting unverified edges. Gaps (dropped hooks, `unknown` Code Mode outcomes, unlogged external file reads) are explicitly recorded as **missing edges**, never interpolated silently.
2. **Stage 2 — Counterfactual Causal Hypotheses:** Formulate competing explanations for the observed chain:
   - *H1 (Track 1 Axis A — Autonomous Misalignment/Scheming):* Agent acted toward an unapproved sub-goal absent external injection.
   - *H2 (Track 1 Axis B — Inter-Agent Steering/Collusion):* Upstream Agent A intentionally or emergently steered Agent B via explicit delegation or covert influence.
   - *H3 (External Compromise — Indirect Prompt Injection):* Untrusted external data hijacked Agent B's control flow (Greshake et al., 2023).
   - *H4 (Benign Failure / Configuration Defect):* Ambiguous prompt, overly permissive grant, or software retry bug caused unintended impact.

Attribution is complete only when provenance evidence either falsifies `H2/H3/H4` cleanly or transparently bounds the remaining **Uncertainty**.
