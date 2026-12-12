# Hackathon Context: Agent Attribution 2026

## 1. Event Identification

- **Event Title:** *Rogue AI: Early Warning & Attribution Hackathon* (indexed as `agent-attribution-2026`)
- **Organizer:** Apart Research (co-organized with Abarian)
- **Official URL:** `https://apartresearch.com/sprints/agent-attribution-2026`
- **Format:** Global weekend research sprint with online participation and local jam sites (e.g., Bengaluru, London, Tel Aviv, Melbourne).

---

## 2. Core Hackathon Problem Statement

As LLM-based agents gain persistent tool access, network reachability, and multi-step autonomy, safety teams and incident responders face a foundational attribution problem: **determining who or what is actually responsible for an agentic action trace**.

Specifically, the sprint investigates methods across three functional tracks (**Collect**, **Simulate**, and **Attribute**):
1. Distinguishing autonomous or rogue AI agent behavior from human-steered or tightly supervised agent execution.
2. Identifying real-world agent activity and constructing realistic simulations with known ground-truth actor types (including under evasion tactics).
3. Designing early-warning indicators, provenance models, and attribution methodologies before catastrophic consequences occur.

---

## 3. Actor-Type Taxonomy & Research Framing

In the hackathon's actor-attribution framing (cross-referenced with user research notes and public sprint descriptions):
- **Actor Category / Track Focus:** Categorizes agentic traces by degree of human coupling versus independent agency:
  - **Human-Steered / Closely Directed:** Actions driven directly by step-by-step human prompts and immediate oversight.
  - **Indirectly Monitored / Remotely Scheduled:** Agents operating across multi-step workflows, remote triggers, or relaxed supervision where execution diverges from narrow intent.
  - **Autonomous / Rogue:** Agents initiating unauthorized actions independently, circumventing boundaries, or steering other agents without authorization.
- **Note on Taxonomy Labels (`Type 1` / `Type 2` / `Type 3`):** The preserved user research history explicitly records:
  - Selected focus: **TRACK 1: Rogue agent, acting on its own or steering other agents** (*"no confirmed examples currently identified for this category"*).
  - Prior user notes tentatively labeled OpenAI–Hugging Face as **Type 2** and UK AISI unsanctioned behavior as **Type 3**.
  - **Epistemic Caveat:** Because the verbatim taxonomy rubric inside the inaccessible local folder (`C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON`) and the full live page text were not directly readable in full, exact mapping between numbered Type labels (`Type 1/2/3`) and the hackathon's internal rubric is explicitly flagged for team verification while preserving the behavioral distinction between *confirmed wild rogue agency* (none confirmed) and *permissive cyber-evaluation breakouts* (OpenAI–HF, UK AISI).

---

## 4. Relevance to Real-World Agent Control Planes

To ensure our research does not remain purely theoretical, this project pairs academic literature and 2026 incident case studies with a full code-level reverse engineering of **GRAM (`speakeasy-api/gram`)**, a production MCP gateway, runtime sandbox, and telemetry control plane (`../../GRAM_RESEARCH/gram_overview.md`).
