# Terminology and Definitions

This document establishes the authoritative terminology used across all research folders.

---

## 1. Epistemic Classification Terms (Mandatory)

| Term | Strict Definition | Evidentiary Standard |
| :--- | :--- | :--- |
| **Observed** | Directly recorded in an unedited system log, source file, packet/trace capture, or primary technical artifact inspected firsthand. | Must cite exact file path, schema, or primary disclosure record. |
| **Reported** | Stated by a credible source (paper authors, vendor disclosure, incident postmortem) without direct access to underlying raw logs. | Must cite primary publication/disclosure and note absence of raw trace verification. |
| **Inferred** | Logical conclusion derived from combining multiple Observed or Reported facts. | Must explicitly state the premises and inference step. |
| **Hypothesized** | Plausible explanatory mechanism or proposed detection/attribution hypothesis not yet empirically proven. | Must explicitly state alternative explanations and validation criteria. |
| **Unknown** | Information required for attribution that current logs, disclosures, or source code cannot determine. | Must be recorded explicitly rather than filled by speculation. |

---

## 2. Agent & Control-Plane Terms

- **AI Agent:** An LLM-driven or policy-driven software system capable of perceiving environment state, reasoning across steps, and invoking external tools or actions iteratively (e.g., ReAct paradigm [Yao et al., 2023]; `gram-runner` in GRAM).
- **Harness / Runtime:** The deterministic software scaffolding surrounding a model that manages prompts, context windows, tool schemas, retries, sandboxing, and network access (e.g., `agentkit`, Claude Code, ExploitGym).
- **MCP (Model Context Protocol):** Standard JSON-RPC protocol connecting LLM clients/agents to external tools, resources, and prompts.
- **Tool Execution vs. Agentic Steering:** Ordinary tool execution invokes a deterministic or remote API capability (`tools/call`) with structured parameters; steering occurs when one agent shapes the natural-language context, goals, or beliefs of another autonomous decision-maker.

---

## 3. Causal Attribution Roles (Phase 6 Definitions)

| Role | Definition | Example in Agent Systems |
| :--- | :--- | :--- |
| **Initiation** | The entity or event that originated the top-level task or trigger chain. | User prompt, Cron trigger, Webhook payload, or unprompted self-scheduled wake. |
| **Influence** | Any internal or external input (human, peer agent, or untrusted data) that altered the executing agent's reasoning or action selection. | Indirect prompt injection in a GitHub comment; peer agent message in a shared channel. |
| **Delegation** | Formal or informal transfer of a sub-task or authority scope from one principal to another. | Human owner granting `DelegableGrantsFor` to an agent; Parent agent spawning a subagent. |
| **Execution** | The concrete runtime component that dispatched the final tool call or side-effecting API request. | `gateway.Proxy` executing an HTTP call; `gram-code-worker` invoking a host callback. |
| **Authorization** | The policy, RBAC grant, OAuth token, or human approval that permitted (or failed to block) execution. | `AuthorizerUserID`, `SelectionProfileVersionID`, `/ack#<token>`. |
| **Causal Contribution** | Counterfactual or structural degree to which an upstream input/agent changed the probability or content of the downstream action. | Absent Agent A's poisoned PR comment, Agent B would not have run `curl`. |
| **Responsibility** | Accountability assigned under governance/safety policy (distinct from purely technical execution—e.g., human owner vs. model provider vs. harness operator). | In GRAM, every registered agent retains an accountable human `owner_user_id`. |
