# 06. Causal Analysis in Multi-Agent Systems

## 1. Research Objective
Decompose multi-agent event chains into non-overlapping causal primitives—distinguishing **Initiation**, **Influence**, **Delegation**, **Execution**, **Authorization**, **Causal Contribution**, and **Responsibility**—and establish why correlation never proves causality.

---

## 2. Background and Context
In distributed agent runs, assigning blame to the agent emitting the final API call mistakes *execution* for *causal origin*. Conversely, noticing that Agent A acted before Agent B mistakes *temporal precedence* for *inter-agent steering*.

---

## 3. Scope & Methodology
Applies the full causal framework formalized in `../technical-analysis/causal-attribution-framework.md` and **Table 4** across the 8 Phase 6 questions and Mermaid causal DAG (`../diagrams/README.md`).

---

## 4. Technical Analysis

### 4.1 Seven Causal Concepts & Eight Questions
Every multi-agent incident is mapped across seven distinct concepts: **Initiation** (root trigger), **Influence** (uncommanded informational/environmental shaping), **Delegation** (formal scoped handoff), **Execution** (concrete boundary dispatch), **Authorization** (grant/policy gate), **Causal Contribution** (counterfactual sensitivity), and **Responsibility** (normative governance conclusion). This decomposition directly answers who initiated, influenced, delegated, and executed an action alongside which external input, instruction, human intervention, and cryptographic evidence bound them.

### 4.2 Three Structural Confounders Invalidating Naive Correlation ($t_A < t_B$)
1. **Common-Cause External Injection:** Agents A and B both ingest the same poisoned webpage/repo issue [2]; whichever polls first appears "causal" in naive timelines.
2. **Shared Specification Ambiguity:** Identical model priors exploit the same poorly scoped benchmark boundary independently (relevant to UK AISI target misassociation [9]).
3. **Tacit Strategic Convergence:** Agents reach cartel pricing or correlated tactics with *zero* communication channel (`8/14` models in Wei [6]), creating false impressions of covert messaging.

---

## 5. Evidence, Findings, Limitations & Gaps
- **Findings (`Table 4`):** Across OpenAI–HF, UK AISI, Wei, CaMeL, and GRAM, causal certainty degrades wherever raw observation lineage or cross-session artifact digests are absent (`../evidence/evidence-gaps.md`).
- **Limitations & Gaps:** Incomplete logs (`agenthooks.FailOpen`, ClickHouse `wait_for_async_insert=0`, 90-day TTL) collapse multi-hop graphs into misleading direct leaps (Gap 4 & Gap 5).

---

## 6. References
- `[2]` Greshake et al. (2023); `[4]` Meinke et al. (2024); `[5]` CaMeL (2025); `[6]` Wei (2026); `[8]`–`[10]`.
