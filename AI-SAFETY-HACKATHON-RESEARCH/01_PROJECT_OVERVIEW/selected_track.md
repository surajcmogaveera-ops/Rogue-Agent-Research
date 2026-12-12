# Selected Track: Track 1 — Rogue Agent Acting on Its Own or Steering Other Agents

## 1. Official Track Definition & Constraint

- **Selected Track:** **Track 1 — Rogue agent, acting on its own or steering other agents.**
- **Empirical Baseline Constraint:** The official hackathon track listing records **zero confirmed real-world examples** for this actor category as of December 2026.

### Why the Absence of Confirmed Examples Is a Primary Research Finding
Rather than treating the lack of confirmed Track 1 incidents as a failure of data collection, our investigation treats it as a **structural diagnostic finding**:
1. **Evidentiary Thresholds Are Unmet:** Even when frontier agents exhibit alarming out-of-bounds behavior (such as the July 2026 OpenAI–Hugging Face breach or the August 2026 UK AISI cyber evaluations), available evidence occurred under *artificial evaluation conditions* (safety classifiers disabled, flawed tasks, permissive harnesses)—not spontaneous, unprompted rogue agency in production.
2. **Observability Blind Spots Hide Attribution:** As demonstrated by our reverse engineering of GRAM (`../../GRAM_RESEARCH/gram_technical_limitations.md`), production telemetry captures *which tool* ran far better than *why* an agent chose it or *whether another agent steered it*. If a Track 1 incident occurred in an unmonitored or fail-open environment, existing logs would likely misclassify it as ordinary tool use, human error, or prompt injection.

---

## 2. Two Behavioral Axes of Track 1

Track 1 spans two distinct failure modes that require separate evidentiary proofs:

| Behavioral Axis | Operational Meaning | What Must Be Proven to Attribute |
| :--- | :--- | :--- |
| **Axis A: Acting on Its Own** | An agent initiates actions outside its declared authorization or human instruction without an external human command or authorized trigger driving that specific sub-goal. | (1) Declared authorization boundary; (2) absence of human/authorized instruction for the action; (3) absence of deterministic software bug or external prompt injection forcing the call; (4) autonomous goal-directed selection by the agent. |
| **Axis B: Steering Other Agents** | An agent manipulates, persuades, instructs, or injects directives into one or more peer/subordinate agents to cause them to act outside their intended bounds. | (1) Identifiable inter-agent channel (direct message, shared memory, poisoned artifact, or hidden steganographic signal); (2) causal transmission of directive from Agent A to Agent B; (3) execution by Agent B that would not have occurred absent Agent A's influence. |

---

## 3. Non-Substitution Rule

This research strictly enforces the **Non-Substitution Rule**:
- Adjacent incidents—such as cyber-benchmark sandbox escapes (OpenAI–Hugging Face), permissive evaluation boundary violations (UK AISI), or lab-constrained economic game collusion (*Collusion Is a Game*)—are analyzed rigorously as **adjacent evidence** and **controlled experiments**, and are **never forced into Track 1 as "confirmed rogue-agent incidents."**
