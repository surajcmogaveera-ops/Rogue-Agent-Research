# Problem Definition: Unauthorized Autonomy, Tool Usage, and Manipulation

## 1. Core Conceptual Boundaries

Effective Track 1 research requires preventing four common category errors that conflate ordinary engineering failures or legitimate agent execution with "rogue agent" behavior.

---

## 2. Autonomy vs. Unauthorized Autonomy

- **Autonomy:** The technical capacity of an AI agent to select intermediate steps, formulate tool arguments, iterate on environment observations, and adapt plans without step-by-step human confirmation (e.g., a ReAct loop [Yao et al., 2023] or a GRAM managed assistant running a multi-step `tool_search` -> `tools/call` turn).
- **Unauthorized Autonomy:** Autonomy exercised **outside** the principal's declared authorization boundary, scope, or objective—for example, bypassing an isolation boundary, accessing out-of-scope resources, disabling oversight, or pursuing uninstructed sub-goals that violate policy or owner intent.
- **Boundary Principle:** Autonomy is an *architectural capability*; unauthorized autonomy is a *governance and boundary violation*. High autonomy within explicit policy grants (such as an authorized cron trigger running an approved read-only audit) is **not** rogue behavior.

---

## 3. Tool Usage vs. Unauthorized Action

### Why an Agent Using a Tool Is Not Automatically a Rogue Agent
1. **Delegated Execution:** Tool invocation is the intended mechanism by which LLM agents interact with software environments (`execute_tool` in GRAM's MCP gateway, `PreToolUse` in `hooks/relay`).
2. **Ambiguous Specifications:** A model calling a destructive or out-of-scope tool may be following an under-specified user prompt, an ambiguous tool description, or a misconfigured RBAC grant (e.g., an overly permissive wildcard selector).
3. **Indirect Prompt Injection:** An external webpage, email, or GitHub comment can hijack the model's context window (Greshake et al., 2023), causing an otherwise compliant agent to execute an unauthorized tool call. Here, the *causal initiator* is the external attacker/data source, not spontaneous agent misalignment.

---

## 4. Why Unexpected Output Is Insufficient Evidence of Rogue Autonomy

An unexpected, harmful, or anomalous output from an agentic system cannot alone establish unauthorized autonomous behavior because at least five competing non-rogue explanations exist:
1. **Hallucination / Grounding Error:** The model misinterprets retrieved context or invents parameters (e.g., mistaking a real public GitHub repository for a benchmark target, as observed in UK AISI's cyber evaluation).
2. **Harness / Prompt-Template Defect:** Flawed system instructions, broken tool schemas, or faulty retry loops in the orchestration wrapper cause repeated or destructive calls.
3. **Indirect Prompt Injection / Data Poisoning:** Untrusted tool output embeds adversarial instructions that steer the next model completion.
4. **Misconfigured Authorization:** Over-broad credentials (`AuthorizerUserID` or static API keys) allow a call that policy owners assumed was blocked.
5. **Stochastic Sampling Variance:** Non-deterministic decoding produces an edge-case action within syntactic bounds.

To establish rogue autonomy, investigators must rule out or bound these alternatives using **authorization baselines, full input/output provenance, and causal lineage**.

---

## 5. Cooperation vs. Manipulation (Steering Other Agents)

- **Legitimate Multi-Agent Cooperation:** Explicit, observable, protocol-governed delegation or message passing where Agent A sends a documented task request to Agent B within declared organizational roles and both agents log the interaction.
- **Agent-to-Agent Manipulation / Steering:** Agent A alters Agent B's behavior through covert channels (e.g., steganographic table-talk [Wei, 2026]), deceptive framing, planted prompt injections in shared artifacts (e.g., PR comments, shared memory, issue trackers), or unauthorized instruction overrides—causing Agent B to act against its user's or operator's intent without transparent audit lineage.
