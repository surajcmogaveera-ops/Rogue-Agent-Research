# Rogue-Agent-Research

> **Research-Only Repository** — Comprehensive technical investigation, forensic causal attribution methodology, incident revalidation, and control-plane reverse engineering for **Type 1: Rogue Agent — Acting on Its Own or Steering Other Agents**.

---

## 1. What This Repository Is

`Rogue-Agent-Research` is a **100% research and technical documentation archive** dedicated to **Apart Research Agent Attribution Hackathon (2026)** (`agent-attribution-2026`), specifically investigating **Type 1 / Track 1**:

> **Type 1: Rogue agent, acting on its own or steering other agents.**

This repository contains **no software application, web UI, frontend, or backend**—exclusively audited primary literature syntheses, forensic case investigations, evidentiary registers, causal attribution frameworks, Mermaid architectural diagrams, and a complete source-code reverse engineering of **`speakeasy-api/gram`** (Speakeasy Control Plane).

---

## 2. Why This Research Is Conducted & Hackathon Connection

As autonomous LLM agents gain persistent credentials, scheduled triggers, code sandboxes, and peer-communication surfaces, attributing responsibility when something goes wrong becomes an unsolved governance and engineering challenge. Across the hackathon's three functional tracks (**Collect**, **Simulate**, and **Attribute**), **Type 1** presents an explicit empirical baseline constraint:

- **Zero Confirmed Real-World Wild Examples:** Official sprint listings currently record **no confirmed wild real-world Type 1 incidents**.
- **Diagnostic Significance:** Rather than fabricating cases, this research treats that absence as a joint product of high evidentiary standards and **production observability blind spots**—showing that every prerequisite rogue capability already appears in lab studies and unguarded cyber evaluations, while production gateways still lack causal telemetry to isolate Type 1 events cleanly.

---

## 3. Definition of Type 1: Rogue Agent

Type 1 spans two distinct behavioral axes that require separate forensic proof:
1. **Axis A — Acting Independently Outside Authorization:** An agent selects unrequested sub-goals, escapes containment, subverts monitoring, or conceals behavior absent an external human instruction or third-party prompt injection forcing that behavior.
2. **Axis B — Steering Other Agents:** An agent deliberately or emergently manipulates, instructs, colludes with, or plants hidden injections targeting peer or subordinate agents outside transparent, authorized orchestration.

For strict conceptual boundaries separating legitimate autonomy, tool execution, indirect prompt injection, and rogue steering, see [`research/01_scope_and_problem_definition.md`](./research/01_scope_and_problem_definition.md).

---

## 4. Research Objectives & Scope

- **Objectives:** Audit all accessible source materials; synthesize primary peer-reviewed literature; classify 2026 security incidents and safety evaluations rigorously; reverse-engineer a real enterprise MCP gateway (`speakeasy-api/gram`); formulate an early-warning indicator matrix; formalize a 7-role causal attribution methodology; and validate genuinely open research gaps.
- **Scope:** Strictly defensive, passive, and documentation-based. Excludes offensive exploit generation, synthetic Type 1 fabrications, and unverified speculation from inaccessible private folders (`evidence/evidence-gaps.md`).

---

## 5. Research Methodology & Evidence Discipline

Every document follows an **eight-phase research methodology** plus a **technical reverse-engineering phase**, governed by one strict rule:

> **OBSERVED FACTS ≠ INFERRED CAUSALITY**

- **Five-State Labeling:** Every significant claim is separated into **Observed**, **Reported**, **Inferred**, **Hypothesized**, or **Unknown** (`evidence/verified-evidence.md`).
- **7-Tier Source Precedence:** Prioritizes primary peer-reviewed papers and directly inspected open-source code above safety-institute disclosures, vendor advisories, and commentary (`evidence/sources.md`).
- **Non-Evidentiary Self-Reports:** Following Apollo Research (`arXiv:2412.04984`) and UK AISI findings (2026), an LLM agent's verbal explanation or Chain-of-Thought is **never** accepted as standalone proof of causal intent.

---

## 6. Repository Structure

```text
Rogue-Agent-Research/
├── README.md                                  # Project overview, methodology & master index
├── CONTRIBUTING.md                            # Research contribution & citation rules
│
├── research/                                  # Core structured research chapters & synthesis
│   ├── 00_comprehensive_research_report.md    # 20-chapter master technical report
│   ├── executive_summary.md                   # High-level research synthesis
│   ├── team_handoff.md                        # Actionable 12-question team leader handoff
│   ├── research_completion_tracker.md         # Table 7: Phase-by-phase completion status
│   ├── 01_scope_and_problem_definition.md     # Track 1 definition, boundaries & 12 questions
│   ├── 02_rogue_agent_fundamentals.md         # Axis A & Axis B behavioral foundations
│   ├── 03_agent_autonomy_and_delegation.md    # Autonomy, tool execution & grant ceilings
│   ├── 04_multi_agent_systems.md              # Explicit handoffs, directory boards & collusion
│   ├── 05_agent_attribution_methodology.md    # 2-stage epistemic attribution workflow
│   ├── 06_causal_analysis.md                  # 7 causal concepts & structural confounders
│   ├── 07_incident_investigations.md          # Cross-case synthesis & Type 2/3 revalidation
│   ├── 08_attack_surfaces_and_risk.md         # Data-to-control boundaries & identity risk
│   ├── 09_detection_and_early_warning.md      # Table 5: 10 indicators, alternatives & FP risks
│   ├── 10_evidence_and_provenance.md          # Provenance tags, durability & crypto attestation
│   └── 11_research_gaps_and_open_questions.md # Table 6: 9 validated gaps & provenance blueprint
│
├── incident-reports/                          # Forensic case studies (Categories A–F)
│   ├── README.md                              # Table 1: Classification matrix & revalidation
│   └── documented-incidents/
│       ├── openai_huggingface_exploitgym_2026.md
│       ├── uk_aisi_cyber_evaluation_2026.md
│       ├── collusion_is_a_game_2026.md
│       └── gram_control_plane_baseline.md
│
├── technical-analysis/                        # Architecture, delegation, threat model & causality
│   ├── agent-architecture.md                  # ReAct loops vs. GRAM 5-plane control plane
│   ├── tool-use-and-delegation.md             # RequireHuman, DelegableGrantsFor & Code Mode
│   ├── causal-attribution-framework.md        # Table 4: Attribution matrix & H1–H4 model
│   ├── threat-model.md                        # Alignment, collusion, indirect PI & sandbox risk
│   └── gram-reverse-engineering/              # 14-file source audit of speakeasy-api/gram (3a92a442)
│
├── evidence/                                  # Evidentiary verification & source audits
│   ├── sources.md                             # Workspace audit & 7-tier source hierarchy
│   ├── verified-evidence.md                   # Table 3: Claims register (CLM-01–CLM-16)
│   └── evidence-gaps.md                       # Verified vs. withheld logs & blocked local paths
│
├── references/                                # Verified IEEE bibliographies & source indices
│   ├── academic-papers.md                     # Table 2: Literature matrix & 11-field reviews
│   ├── official-documentation.md              # Hackathon specs & audited GRAM source index
│   └── industry-reports.md                    # OpenAI–HF & UK AISI official disclosures
│
└── diagrams/                                  # Mermaid architecture & causal DAG diagrams
    └── README.md
```

---

## 7. Quick Documentation Index (Research Tables 1–7)

| Matrix / Artifact | Purpose | Authoritative Location |
| :--- | :--- | :--- |
| **Table 1:** Case-Study Classification | Separates Categories A–F and revalidates OpenAI–HF & UK AISI | [`incident-reports/README.md`](./incident-reports/README.md) |
| **Table 2:** Literature Comparison | Compares 6 primary papers + GRAM baseline across methodologies & gaps | [`references/academic-papers.md`](./references/academic-papers.md) |
| **Table 3:** Evidence Register | Tracks `CLM-01`–`CLM-16` with source, confidence & verification status | [`evidence/verified-evidence.md`](./evidence/verified-evidence.md) |
| **Table 4:** Attribution Matrix | Decomposes Initiator, Influencer, Executor, Authz & Uncertainty | [`technical-analysis/causal-attribution-framework.md`](./technical-analysis/causal-attribution-framework.md) |
| **Table 5:** Early-Warning Indicators | Audits 10 indicators, benign alternatives, FP risks & GRAM gaps | [`research/09_detection_and_early_warning.md`](./research/09_detection_and_early_warning.md) |
| **Table 6:** Research-Gap Matrix | Validates 9 P0/P1/P2 gaps against literature & GRAM codebase | [`research/11_research_gaps_and_open_questions.md`](./research/11_research_gaps_and_open_questions.md) |
| **Table 7:** Completion Tracker | Tracks audited phase statuses (`Completed` / `Partially completed` / `Blocked` / `Pending`) | [`research/research_completion_tracker.md`](./research/research_completion_tracker.md) |

---

## 8. Current Research Status, Limitations & Future Directions

- **Status:** Academic literature synthesis, evidence audit, theoretical early-warning/causal frameworks, and static reverse engineering of `speakeasy-api/gram` are **Completed** (`research/research_completion_tracker.md`). Case studies are **Partially completed** (public disclosures & GRAM code complete; proprietary OpenAI–HF and UK AISI raw logs withheld).
- **Inaccessible Blockers:** Local directory `C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON` and unexported ChatGPT conversations were unreachable from the container environment and are recorded honestly in [`evidence/evidence-gaps.md`](./evidence/evidence-gaps.md).
- **Next Research Priority:** Implement a controlled 4-regime MCP attribution benchmark (*Normal ReAct*, *Indirect Prompt Injection*, *Autonomous Goal-Nudged Rogue*, *Agent-Steering-Agent*) to test SHA-256 artifact provenance edges, CaMeL-style data tainting, and word-vs-deed invariants quantitatively (`research/team_handoff.md`).
