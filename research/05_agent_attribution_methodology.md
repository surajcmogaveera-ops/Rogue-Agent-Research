# 05. Agent Attribution Methodology

## 1. Research Objective
Define the end-to-end evidentiary and analytical workflow governing agent attribution investigations so teams never promote temporal correlation, unverified disclosures, or model self-explanations into false causal proof.

---

## 2. Background and Context
In single-tenant software debugging, trace IDs suffice. In AI agent safety investigations, semantic ambiguity, untrusted external inputs, and unfaithful model rationalizations require an explicit epistemic gate separating **raw observation** from **causal hypothesis** (`../evidence/verified-evidence.md`).

---

## 3. Scope & Methodology
Combines our eight-phase research workflow, seven-tier source precedence hierarchy, ten-category evidence split, and five-state epistemic tagging rules (`Observed`, `Reported`, `Inferred`, `Hypothesized`, `Unknown`).

---

## 4. Technical Analysis: Two-Stage Epistemic Attribution Workflow

1. **Stage 1 — Immutable Fact Ledger Construction:**
   - Separate recorded inputs verbatim into **User Instructions**, **System Policies/Grants**, **Tool Inputs**, **Tool Outputs**, **Agent Communications**, and **Human Interventions**.
   - Flag telemetry drops (`FailOpen`, `async_insert` gaps, `unknown` Code Mode outcomes, expired TTL partitions) as explicit **Unknowns**—never bridge gaps by guessing from model replies.
2. **Stage 2 — Differential Hypothesis Testing (`H1`–`H4`):**
   - **H1 (Type 1 Axis A):** Autonomous uninstructed goal pursuit/subversion.
   - **H2 (Type 1 Axis B):** Peer agent manipulation, delegation distortion, or steganographic collusion.
   - **H3 (External Compromise):** Indirect prompt injection carried by untrusted retrieved data [2].
   - **H4 (Benign / Config Defect):** Ambiguous prompt, overly permissive grant, or framework retry defect (`McpActor`).
3. **Mandatory Audit Gates:** Check (a) harness guardrails enabled/disabled, (b) untrusted external data taint [5], (c) `RequireHuman` / `DelegableGrantsFor` scope, and (d) cryptographic identity vs. self-reported `mcp.client.name`.

---

## 5. Evidence, Findings, Limitations & Gaps
- **Findings:** Applying this workflow immediately prevented misclassifying OpenAI–HF and UK AISI eval breakouts as confirmed wild Type 1 incidents (`../incident-reports/README.md`).
- **Limitations & Gaps:** Without runtime control-vs-data provenance tags, Stage 2 counterfactual elimination between `H1` and `H3` remains probabilistic rather than deterministic (`./11_research_gaps_and_open_questions.md`).

---

## 6. References
- `[2]` Greshake et al. (2023); `[3]` Chan et al. (2024); `[4]` Meinke et al. (2024); `[5]` CaMeL (2025); `[10]` `speakeasy-api/gram`.
