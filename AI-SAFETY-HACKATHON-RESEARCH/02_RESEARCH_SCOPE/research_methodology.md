# Eight-Phase Research Methodology

## 1. Overview of the Eight Phases

This project preserves the original eight-phase investigative methodology and pairs it with an additional technical reverse-engineering phase (`GRAM_RESEARCH/`):

| Phase | Title | Core Objective | Actual Status (Audited) |
| :--- | :--- | :--- | :--- |
| **Phase 1** | Problem Scope and Source Audit | Inspect all accessible materials, define Track 1 boundaries, build inventory. | **Completed** (with local Windows folder documented as inaccessible). |
| **Phase 2** | Academic Literature Review | Review primary papers across autonomy, visibility, security, scheming, collusion. | **Completed** (core 6+ primary papers verified; ongoing expansion optional). |
| **Phase 3** | Real-World Incident Investigation & Case Studies | Structure OpenAI–HF, Collusion Is a Game, UK AISI, and GRAM architectural study. | **Partially Completed** (completed from public disclosures & GRAM repo; raw proprietary logs unavailable). |
| **Phase 4** | Evidence Verification and Classification | Enforce Observed/Reported/Inferred/Hypothesized/Unknown across claims register. | **Completed** (initial register built; pending team review of local Windows notes). |
| **Phase 5** | Early-Warning Indicators & Detection Framework | Define 10 behavioral/observability indicators, alternatives, and false-positive risks. | **Completed (Theoretical)** — empirical validation against live benchmarks pending. |
| **Phase 6** | Causal Attribution Methodology | Formalize 7-role causal framework and provenance requirements. | **Completed (Framework)** — empirical testing on multi-agent simulator pending. |
| **Phase 7** | Research-Gap Identification & Validation | Validate gaps against academic SOTA and GRAM codebase. | **Completed** |
| **Phase 8** | Final Research Synthesis & Team Handoff | Deliver 20-chapter comprehensive report, executive summary, and actionable handoff. | **Completed** |

*(Detailed completion evidence and remaining work appear in `../09_FINAL_DELIVERABLES/research_completion_tracker.md`.)*

---

## 2. Source Hierarchy & Epistemic Rules

1. **Source Precedence:** (1) Peer-reviewed / primary academic papers -> (2) Official technical reports -> (3) Government/safety-institute disclosures -> (4) Official incident disclosures -> (5) Primary source code & technical documentation -> (6) Reputable reporting -> (7) Secondary commentary.
2. **Non-Fabrication Rule:** No invented papers, authors, DOIs, quotes, or Track 1 incidents.
3. **Self-Explanation Rule:** An LLM agent's own verbal explanation or chain-of-thought is treated as *Reported / Self-Claimed Behavior*, never as independent proof of causality (especially given documented deceptive persistence in Meinke et al. [2024]).
4. **Correlation ≠ Causation:** Co-occurrence of a tool call and an external event is insufficient for causal attribution without unbroken provenance and counterfactual isolation.
