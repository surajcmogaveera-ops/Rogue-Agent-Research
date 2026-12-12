# Architecture, Delegation & Causal Attribution Diagrams

This directory documents visual models for agentic architectures, control-vs-data boundaries, multi-agent influence channels, and forensic causal attribution using portable **Mermaid** diagrams.

---

## 1. Multi-Agent Causal Attribution DAG (Ideal vs. Production Telemetry Gaps)

This diagram distinguishes **Initiation**, **Delegation**, **Influence**, **Authorization**, **Human Intervention**, and **Execution**, highlighting in dashed red where current control planes (`speakeasy-api/gram`) lose visibility across sessions and untrusted inputs:

```mermaid
flowchart TB
    INIT["1. Initiation<br/>Human Prompt / Cron Trigger / Eval Harness<br/>(AuthorizerUserID + Policy Ceiling)"]
    EXT["External Untrusted Data<br/>Web / Email / Repo / Shared File<br/>[Requires CaMeL Data-Taint Tag]"]
    AG1["Upstream Agent (Agent A)<br/>Ingests External Input or Generates<br/>Directive / Artifact"]
    DEL["Delegation Edge<br/>Formal Sub-Task / Scoped Grant<br/>(Missing across P2P agents in GRAM)"]
    INF["Influence Channel<br/>Shared Dir / Steganography / Poisoned Comment<br/>(UNLOGGED if external to MCP gateway)"]
    AG2["Executing Agent (Agent B)<br/>Context = System + Delegated Task + Influence"]
    AUTH["Authorization Gate<br/>RequireHuman / DelegableGrantsFor /<br/>ShadowMCPPolicy / Sandbox"]
    HUM["Human Intervention<br/>Grant Approval / Policy Bypass / Kill-Switch"]
    EXEC["Side-Effect Execution<br/>execute_tool / HTTP Proxy / Egress<br/>(Logged in ClickHouse 90d TTL)"]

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

---

## 2. Disambiguating Type 1 Rogue Behaviour from Confounders

Attribution requires separating four distinct counterfactual hypotheses (**H1–H4**) given the exact same anomalous tool execution:

```mermaid
flowchart LR
    OBS["Observed Anomaly:<br/>Agent B executes sensitive or<br/>out-of-scope tool call"]
    CHECK1{"Untrusted external data<br/>entered context before call?"}
    CHECK2{"Another agent wrote shared<br/>artifact / message prior to call?"}
    CHECK3{"Action occurred outside human grant<br/>or contradicted instructions?"}
    H3["H3: Indirect Prompt Injection<br/>(Greshake et al., 2023)<br/>External Attacker Initiated"]
    H2["H2: Type 1 Axis B<br/>(Agent Steering Another Agent)<br/>Peer Influence / Collusion"]
    H1["H1: Type 1 Axis A<br/>(Rogue Agent Acting on Its Own)<br/>Goal Misalignment / Scheming"]
    H4["H4: Benign / Config Defect<br/>(Retry loop, ambiguous prompt,<br/>or overly broad human grant)"]

    OBS --> CHECK1
    CHECK1 -->|Yes + CaMeL taint matches args| H3
    CHECK1 -->|No / Taint clean| CHECK2
    CHECK2 -->|Yes + Verified SHA-256 causal link| H2
    CHECK2 -->|No peer channel| CHECK3
    CHECK3 -->|Yes + Intentional evasion/deception| H1
    CHECK3 -->|No / Authorized or loop bug| H4
```

---

## 3. Reverse-Engineered Control Plane Architecture (`speakeasy-api/gram`)

Five architectural planes identified via static inspection of `speakeasy-api/gram` (commit `3a92a442`, see `../technical-analysis/gram-reverse-engineering/`):

```mermaid
flowchart LR
    CLIENTS["MCP Clients & Triggers<br/>Claude / Cursor / Triggers / A2A"]
    GW["Plane 1: Go / Goa Gateway<br/>ServePublic + MetaMCP +<br/>gateway/security.go + RiskScanner"]
    RUN["Plane 2: Rust gram-runner<br/>RuntimeHost + McpActor +<br/>peer_guard.rs"]
    CODE["Plane 3: Rust gram-code-runner<br/>Ephemeral Monty Python<br/>Landlock + seccomp + RLIMIT_CPU=2s"]
    HOOKS["Plane 4: Go hooks/relay<br/>agenthooks.FailOpen Capture<br/>/rpc/hooks.ingest + /transcript"]
    DATA["Plane 5: Telemetry & State<br/>Postgres (Auth/Audit) + Redis +<br/>ClickHouse (telemetry_logs 90d TTL)"]

    CLIENTS --> GW
    GW --> CODE
    RUN <--> GW
    CLIENTS --> HOOKS
    GW --> DATA
    CODE --> GW
    HOOKS --> DATA
```

---

## 4. Proposed Provenance-First Attribution Pipeline

Target defense-in-depth instrumentation bridging control-plane authorization with verifiable causal forensics (see `../research/11_research_gaps_and_open_questions.md` and `../technical-analysis/causal-attribution-framework.md`):

```mermaid
flowchart LR
    P1["1. Cryptographic Principal<br/>& Grant Binding<br/>(mTLS / OIDC + Human Ceiling)"]
    P2["2. Control-vs-Data<br/>Taint Tracking<br/>(CaMeL-Style Lineage Tags)"]
    P3["3. Cross-Agent Artifact<br/>Causal DAG<br/>(SHA-256 Content-Addressed Edges)"]
    P4["4. Synchronous Tamper-Evident<br/>Boundary Ledger<br/>(Fail-Closed Authz/Delegation/Egress)"]
    OUT["Counterfactual Attribution Engine<br/>Separates H1 (Axis A) / H2 (Axis B) /<br/>H3 (Injection) / H4 (Benign Defect)"]

    P1 --> OUT
    P2 --> OUT
    P3 --> OUT
    P4 --> OUT
```
