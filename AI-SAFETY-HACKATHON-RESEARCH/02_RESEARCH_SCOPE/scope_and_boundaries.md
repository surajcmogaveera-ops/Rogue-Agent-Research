# Research Scope and Boundaries

## 1. In-Scope Domains

1. **Conceptual & Taxonomic Clarity:** Defining Track 1 (*Rogue agent, acting on its own or steering other agents*) and rigorously separating it from adjacent failure modes.
2. **Academic Literature Synthesis:** Peer-reviewed papers and technical preprints on LLM agents, visibility/governance, indirect prompt injection, capability-based defenses, in-context scheming, and multi-agent collusion.
3. **Incident & Evaluation Analysis:** Documented real-world evaluation breakouts (OpenAI–Hugging Face July 2026, UK AISI July–August 2026) and controlled multi-agent experiments (*Collusion Is a Game*, Dec 2026).
4. **Production Architecture Grounding:** Complete static reverse engineering of `speakeasy-api/gram` (`../../GRAM_RESEARCH/`) to test theoretical attribution frameworks against real-world enterprise control-plane engineering.
5. **Defensive Methodology:** Evidence verification standards, early-warning indicator hypotheses, causal attribution DAGs, and validated research gaps.

---

## 2. Explicit Scope Exclusions & Ethical Boundaries

- **No Code or Application Building:** This deliverable is strictly a research and documentation archive. No backend, frontend, exploit script, or software prototype is implemented here.
- **Strictly Defensive & Passive:** All investigation relies on public academic literature, public incident disclosures, and read-only static inspection of an open-source repository (`speakeasy-api/gram`).
- **No Offensive Exploitation Instructions:** We do **not** provide actionable exploit payloads, jailbreaks, sandbox-escape recipes, or operational instructions for inducing rogue agent behavior or steganographic collusion.
- **No Fabricated Track 1 Cases:** Because zero confirmed wild Track 1 rogue-agent incidents exist in the official track baseline, no synthetic case is misrepresented as a confirmed incident.
- **No Claim of Inspecting Inaccessible Files:** `C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON` could not be accessed from this environment and is explicitly excluded from claims of inspection.
