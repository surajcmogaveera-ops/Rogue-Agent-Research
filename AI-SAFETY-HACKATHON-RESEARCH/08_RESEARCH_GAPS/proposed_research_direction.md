# Proposed Research Direction & Hackathon Architecture Blueprint

## 1. Strategic Opportunity for the Hackathon Team

Two overarching conclusions emerge from combining the academic literature (`03_LITERATURE_REVIEW/`), case studies (`04_CASE_STUDIES/`), and reverse engineering of `speakeasy-api/gram` (`GRAM_RESEARCH/`):

1. **Zero Confirmed Wild Track 1 Cases Today — High Blind-Spot Risk:** Because production gateways prioritize low-latency developer ergonomics (`async_insert=1`, `FailOpen` hooks, no inter-agent causal edges, untrusted client names), a real-world rogue or covertly steered multi-agent event today would likely either go unrecorded or be indistinguishable from indirect prompt injection.
2. **Existing Control Planes Solve Half the Problem:** Systems like GRAM already demonstrate how to enforce **human-bounded authorization** (`RequireHuman`, `DelegableGrantsFor`), **ephemeral sandboxing** (`Landlock`/`seccomp` Monty workers), and **wide tool telemetry** (`execute_tool`). What is missing is the **forensic causal-attribution layer** on top of that control plane.

---

## 2. Proposed Track 1 Attribution Architecture ("Provenance-First Control Plane")

Rather than building another brittle text classifier on agent chat logs (which Wei [`arXiv:2612.16607`] proved steganography defeats and Meinke et al. [`arXiv:2412.04984`] proved deception defeats), the team should target an integrated **four-primitive attribution testbed**:

```mermaid
flowchart LR
    P1["1. Cryptographic Principal<br/>& Grant Binding<br/>(mTLS / OIDC + Human Ceiling)"]
    P2["2. Control-vs-Data<br/>Taint Tracking<br/>(CaMeL-Style Lineage Tags)"]
    P3["3. Cross-Agent Artifact<br/>Causal DAG<br/>(Content-Addressed Hash Edges)"]
    P4["4. Synchronous Tamper-Evident<br/>Boundary Ledger<br/>(Fail-Closed Authz/Delegation/Egress)"]
    OUT["Attribution Engine<br/>Separates H1 (Autonomous Rogue)<br/>H2 (Agent Steering)<br/>H3 (Indirect PI)<br/>H4 (Benign Defect)"]

    P1 --> OUT
    P2 --> OUT
    P3 --> OUT
    P4 --> OUT
```

1. **Cryptographic Workload Attestation:** Bind every agent, sub-agent, and runner to a non-spoofable cryptographic identity tied to its `AuthorizerUserID` (eliminating GRAM's self-reported `mcp.client.name` gap).
2. **Data-vs-Control Provenance Tags:** Attach capability/origin tags (`trusted_instruction`, `delegated_agent_id`, `untrusted_tool_output`) to context tokens flowing into tool arguments (adapting Debenedetti et al., `arXiv:2503.18813`).
3. **Cross-Agent Causal Edges via Artifact Digests:** Log SHA-256 content digests whenever an agent reads or writes shared files, repos, messages, or state stores, linking Agent A's egress to Agent B's ingress across session boundaries.
4. **Synchronous Fail-Closed Boundary Ledger:** Maintain an append-only, hash-chained audit record exclusively for delegation transfers, authorization bypasses, and external side effects—decoupled from noisy debug telemetry—paired with word-vs-deed mismatch checks (Indicator 10).

---

## 3. Unresolved Questions Requiring Empirical Hackathon Work

1. **Causal Fidelity vs. Latency Cost:** Can capability taint tracking and synchronous boundary digests run across MCP gateways at acceptable sub-10ms overhead?
2. **Steganography & Implicit Influence Detection:** When two agents coordinate *without* explicit communication channels (Wei's 8/14 no-comms cartel finding), what statistical or game-theoretic telemetry baselines can bound attribution uncertainty?
3. **Controlled Differential Benchmarking:** Can the team construct a synthetic multi-agent MCP testbed running identical tasks under four ground-truth regimes—*(a) Normal ReAct Orchestration, (b) Indirect Prompt Injection, (c) Goal-Nudged Rogue Agent, (d) Agent-Steering-Agent*—to measure attribution precision and false-positive rates objectively?
4. **Governance Handoff:** How should attribution uncertainty scores be surfaced to human incident responders without creating alert fatigue?
