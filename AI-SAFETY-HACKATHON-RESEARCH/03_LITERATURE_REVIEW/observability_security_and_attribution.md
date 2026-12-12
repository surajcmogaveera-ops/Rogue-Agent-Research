# Literature Review: Observability, Security, and Attribution

Each paper below is documented with all 11 required academic fields and cross-referenced against GRAM's architecture (`../../GRAM_RESEARCH/`).

---

## 1. Visibility into AI Agents

1. **Full Title:** *Visibility into AI Agents*
2. **Authors:** Alan Chan, Carson Ezell, Max Kaufmann, Kevin Wei, Lewis Hammond, Herbie Bradley, Emma Bluemke, Nitarshan Rajkumar, David Krueger, Noam Kolt, Lennart Heim, Markus Anderljung
3. **Publication Year:** 2024 (June 2024; arXiv Jan 2024)
4. **Publication Venue:** Proceedings of the 2024 ACM Conference on Fairness, Accountability, and Transparency (FAccT '24), Rio de Janeiro, Brazil
5. **Original Source URL / DOI:** `https://arxiv.org/abs/2401.13138` | DOI: `10.1145/3630106.3658948`
6. **Research Objective:** Establish technical and governance mechanisms ("visibility") to track where, why, how, and by whom autonomous AI agents are deployed and used.
7. **Methodology:** Socio-technical and governance analysis of agent risk vectors (automated misuse, out-of-loop operation, multi-agent dynamics, diffuse impacts), evaluating supply-chain enforcement points and privacy/centralization trade-offs.
8. **Main Findings:** Proposes three foundational visibility mechanisms: (1) **Agent Identifiers** (action/API watermarking distinguishing agent vs. human actions), (2) **Real-Time Monitoring** (live interception of dangerous trajectories), and (3) **Activity Logging** (systematic recording of inputs, outputs, tool interactions, and sub-agent delegations).
9. **Limitations:** High-level governance blueprint rather than an implemented wire protocol or causal attribution algorithm; highlights tensions with privacy and power concentration.
10. **Relevance to Track 1:** Defines the exact visibility prerequisites needed for Track 1 attribution—and explicitly identifies **sub-agent delegation logging** and **unforgeable agent identifiers** as core requirements.
11. **Remaining Research Gap:** Real-world platforms (such as GRAM) implement activity logging and partial real-time monitoring, yet still lack cryptographically attested action identifiers (`mcp_client_name` remains self-reported/untrusted) and sub-agent delegation lineage.

---

## 2. Not What You've Signed Up For: Indirect Prompt Injection

1. **Full Title:** *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection*
2. **Authors:** Kai Greshake, Sahar Abdelnabi, Shailesh Mishra, Christoph Endres, Thorsten Holz, Mario Fritz
3. **Publication Year:** 2023 (May 2023 / AISec '23 context)
4. **Publication Venue:** arXiv preprint / ACM AISec workshop literature
5. **Original Source URL / ID:** `https://arxiv.org/abs/2302.12173`
6. **Research Objective:** Demonstrate that untrusted external data ingested by tool-using LLMs can hijack agent control flow without direct user malice.
7. **Methodology:** Threat modeling and empirical exploitation tests against real-world LLM integrations (e.g., Bing Chat, code assistants) and synthetic agent pipelines via poisoned web content, emails, and code comments.
8. **Main Findings:** Because LLMs process instructions and data in a single token stream, retrieved external content can trigger data exfiltration, phishing, unauthorized tool/API calls, and self-propagating "AI worms." Input filtering alone fails.
9. **Limitations:** Pre-dates modern MCP gateways and cascade prompt-injection judges (such as GRAM's Jev + Sonnet cascade in `CASCADE.md`), though the fundamental token-stream conflation persists.
10. **Relevance to Track 1:** Essential **confounder** in Track 1 attribution: an agent executing an unauthorized tool call after reading poisoned external text looks behaviorally similar to a rogue agent acting on its own, yet the **causal initiator** is the untrusted external data source.
11. **Remaining Research Gap:** Standard operational telemetry logs *which tool was called*, not *which retrieved document bytes influenced the tool arguments*.

---

## 3. Defeating Prompt Injections by Design (CaMeL)

1. **Full Title:** *Defeating Prompt Injections by Design*
2. **Authors:** Edoardo Debenedetti, Ilia Shumailov, Tianqi Fan, Jamie Hayes, Nicholas Carlini, Daniel Fabian, Christoph Kern, Chongyang Shi, Andreas Terzis, Florian Tramèr
3. **Publication Year:** 2025 (March 2025)
4. **Publication Venue:** arXiv preprint (Google / Google DeepMind / ETH Zurich)
5. **Original Source URL / ID:** `https://arxiv.org/abs/2503.18813`
6. **Research Objective:** Prevent untrusted data retrieved by an LLM agent from hijacking control flow or causing unauthorized side effects *by architectural design*, without modifying model weights.
7. **Methodology:** Built **CaMeL** (CApabilities for MachinE Learning), extracting explicit control/data flows from the trusted user prompt into a custom Python execution environment that tags every data value with capability/origin metadata and enforces security policies on tool calls. Evaluated on AgentDojo.
8. **Main Findings:** Achieves strong deterministic protection against indirect prompt injection exfiltration while preserving high task utility on AgentDojo.
9. **Limitations:** Requires structured extraction of control flow upfront; complex open-ended agent loops or external coding harnesses (like Claude Code) do not enforce capability tags end-to-end.
10. **Relevance to Track 1:** Provides the **missing provenance primitive** for causal attribution: explicit capability and data-flow origin tags distinguishing user-authorized control flow from untrusted external observations.
11. **Remaining Research Gap:** Bridging CaMeL-style data/control-flow provenance with multi-agent systems and MCP gateways (like GRAM's Code Mode) so every tool call carries verifiable taint lineage.
