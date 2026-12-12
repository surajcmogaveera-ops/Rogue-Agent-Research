# Central Investigative Research Questions

## 1. Twelve Core Investigative Questions (Preserved from Research History)

Every case study, literature source, and architectural study in this repository is evaluated against the following 12 forensic questions:

| ID | Investigative Question | Primary Attribution Dimension |
| :--- | :--- | :--- |
| **Q1** | What action did the agent perform? | Execution / Observed Side Effect |
| **Q2** | What was the original user instruction? | Initiation / Human Intent |
| **Q3** | What authority did the agent possess? | Authorization Boundary |
| **Q4** | What external inputs influenced its behaviour? | External Influence / Data Flow |
| **Q5** | Which agent initiated the action? | Initiation |
| **Q6** | Which agent influenced or instructed another agent? | Inter-Agent Influence / Steering |
| **Q7** | Which agent actually executed the action? | Execution |
| **Q8** | Was the action authorized? | Policy & Permission Compliance |
| **Q9** | Was human supervision present? | Human-in-the-Loop / Oversight |
| **Q10** | What evidence supports the reconstruction? | Provenance & Evidence Integrity |
| **Q11** | Can the causal relationship be established? | Causal Attribution vs. Correlation |
| **Q12** | What remains unknown? | Epistemic Gaps & Unresolved Uncertainty |

---

## 2. Eight Control-Plane Questions (Added via GRAM Reverse Engineering)

To connect forensic theory with production infrastructure (`../../GRAM_RESEARCH/gram_attribution_relevance.md`), we evaluate real-world MCP/agent control planes against eight additional operational questions:

1. **G1:** What information about agent actions can the platform architecture expose?
2. **G2:** Can tool invocations be associated with their originating requests?
3. **G3:** Can execution sequences be reconstructed?
4. **G4:** Can agent-to-agent influence be distinguished from ordinary tool execution?
5. **G5:** Can authorization boundaries be examined?
6. **G6:** What evidence would be required to establish causality?
7. **G7:** What information might be missing from an ordinary execution trace?
8. **G8:** What additional observability would an attribution investigation require?
