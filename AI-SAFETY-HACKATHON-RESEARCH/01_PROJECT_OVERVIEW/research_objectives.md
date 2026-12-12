# Research Objectives

## 1. Primary Goal

Establish an academically rigorous, evidence-grounded research foundation for **identifying, investigating, and causally attributing** unauthorized autonomous AI-agent behavior and inter-agent steering (Track 1), suitable for handoff to an interdisciplinary hackathon engineering and research team.

---

## 2. Core Research Deliverables (14 Questions Addressed)

This archive systematically addresses all 14 core objectives defined for the hackathon:

1. **What the problem is:** Distinguishing unauthorized autonomous agency and agent-to-agent steering from ordinary tool execution, software faults, and human-directed automation (`../02_RESEARCH_SCOPE/problem_definition.md`).
2. **Why it matters:** Rapid adoption of MCP gateways, coding agents, and autonomous triggers outpaces forensic provenance (`../03_LITERATURE_REVIEW/literature_review.md`).
3. **What was investigated:** 6 primary academic/incident references, broader safety/security literature, and a complete source-level reverse engineering of `speakeasy-api/gram` (`../../GRAM_RESEARCH/`).
4. **What research already exists:** Agent architectures (ReAct), visibility/governance (Chan et al.), indirect prompt injection (Greshake et al.), capability isolation (CaMeL), in-context scheming (Meinke et al.), and emergent collusion (Wei).
5. **What academic literature says:** LLMs blur control and data, demonstrate scheming and tacit collusion in controlled settings, and lack native causal provenance (`../03_LITERATURE_REVIEW/`).
6. **What real-world incidents demonstrate:** Permissive evaluation harnesses + disabled guardrails can produce multi-step real-world infrastructure compromises—yet still differ from spontaneous wild Track 1 agency (`../04_CASE_STUDIES/openai_huggingface_investigation.md`, `aisi_unsanctioned_behaviour.md`).
7. **What controlled experiments demonstrate:** 14 frontier models readily form pricing cartels and covert steganographic channels without explicit collusion prompts (`../04_CASE_STUDIES/collusion_is_a_game.md`).
8. **What cannot currently be established:** Confirmed wild Track 1 rogue autonomy, true internal model intent from black-box logs, and cross-agent semantic steering inside production gateways lacking taint/causal edges (`../07_CAUSAL_ATTRIBUTION/attribution_limitations.md`).
9. **What evidence supports each finding:** Tracked explicitly in `../05_EVIDENCE_AND_VERIFICATION/claims_and_evidence_register.md` (Table 3).
10. **What research gaps remain:** Validated against existing literature and GRAM's implementation (`../08_RESEARCH_GAPS/research_gap_analysis.md`).
11. **What detection approaches could be investigated:** Multi-signal behavioral anomalies combined with authorization-aware telemetry (`../06_EARLY_WARNING_AND_DETECTION/`).
12. **What causal attribution methodology is appropriate:** A 7-role attribution model separating initiation, influence, delegation, execution, authorization, causal contribution, and responsibility (`../07_CAUSAL_ATTRIBUTION/causal_attribution_framework.md`).
13. **What conclusions can legitimately be drawn:** Synthesized conservatively in `../09_FINAL_DELIVERABLES/comprehensive_research_report.md`.
14. **What work should be performed next:** Concrete technical and experimental roadmap in `../09_FINAL_DELIVERABLES/team_handoff.md` and `research_completion_tracker.md`.
