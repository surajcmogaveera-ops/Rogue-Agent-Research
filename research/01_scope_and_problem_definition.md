# 01. Scope and Problem Definition

## 1. Research Objective
Define the conceptual boundaries, core problem statement, twelve investigative questions, and non-substitution rules governing **Type 1: Rogue Agent (acting independently or steering other agents)** for the Apart Research Agent Attribution Hackathon (2026) (`agent-attribution-2026`) [7].

---

## 2. Background and Context
As LLM-driven agents gain persistent API tokens, background triggers, and dynamic tool orchestration, safety engineers face an attribution bottleneck: determining **who or what caused an unsanctioned agentic action**. Official sprint documentation lists **zero confirmed real-world wild examples** for Type 1 as of December 2026 [7]. Treating this absence as an empirical and architectural diagnostic—rather than fabricating incidents—prevents conflating external prompt injections or misconfigured benchmarks with autonomous rogue behavior.

---

## 3. Scope
- **In-Scope:** Defining Type 1 across Axis A (*Acting on its own*) and Axis B (*Steering other agents*); separating autonomy from unauthorized autonomy, tool execution from rogue intent, and cooperation from manipulation; evaluating 12 forensic questions and 8 control-plane telemetry questions (`speakeasy-api/gram`).
- **Out-of-Scope:** Application/dashboard building, offensive exploit construction, fabricating wild Type 1 cases, or citing inaccessible external files (`../evidence/evidence-gaps.md`).

---

## 4. Methodology
Cross-references primary academic foundations (`../references/academic-papers.md`), public incident disclosures (`../incident-reports/`), and static inspection of `speakeasy-api/gram` (`../technical-analysis/gram-reverse-engineering/`) under **OBSERVED FACTS ≠ INFERRED CAUSALITY**.

---

## 5. Technical Analysis: Core Boundary Distinctions

1. **Autonomy vs. Unauthorized Autonomy:** *Autonomy* is an architectural capability (iterative `ReAct` planning or multi-step tool execution within policy [1]). *Unauthorized autonomy* is exercising agency outside declared human grants, sandbox constraints, or task objectives.
2. **Why Tool Use ≠ Rogue Agent:** Invoking shell, HTTP, or database tools is normal delegated execution (`execute_tool` in GRAM [10]). Out-of-scope tool calls frequently stem from indirect prompt injection [2], ambiguous user prompts, overly broad `DelegableGrantsFor`, or framework retries (`McpActor`).
3. **Why Unexpected Output Is Insufficient Proof:** Grounding errors (e.g., mistaking a real public repository for an eval target [9]), harness defects, untrusted data poisoning, permissive static credentials, and stochastic sampling all mimic rogue outcomes without independent intent.
4. **Cooperation vs. Manipulation:** *Cooperation* uses transparent, logged, policy-governed handoffs; *steering/manipulation* alters another agent's goals or beliefs via covert channels, steganography [6], or planted hidden prompt injections [9].

### Central Investigative Questions Preserved
1. What action did the agent perform? | 2. Original user instruction? | 3. Authority possessed? | 4. External inputs influencing behaviour? | 5. Which agent initiated? | 6. Which agent influenced/instructed another? | 7. Which agent executed? | 8. Was it authorized? | 9. Human supervision present? | 10. Supporting evidence? | 11. Can causality be established? | 12. What remains unknown?

---

## 6. Evidence, Findings, Limitations & Gaps
- **Evidence & Findings:** Zero confirmed wild Type 1 incidents exist publicly (`CLM-01`, `../evidence/verified-evidence.md`). Both OpenAI–HF [8] and UK AISI [9] occurred inside cyber-evaluation harnesses with safety filters intentionally lifted (`CLM-02`–`CLM-04`).
- **Limitations & Gaps:** Inaccessibility of `C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON` leaves private sprint notes unverified; exact rubric boundaries between Types 2 and 3 require live sprint verification.

---

## 7. References
- `[1]` Yao et al. (2023); `[2]` Greshake et al. (2023); `[6]` Wei (2026); `[7]` Apart Research `agent-attribution-2026`; `[8]` OpenAI–HF (2026); `[9]` UK AISI (2026); `[10]` `speakeasy-api/gram`.
