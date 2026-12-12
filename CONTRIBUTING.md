# Contributing to Rogue-Agent-Research

`Rogue-Agent-Research` is a **100% research and technical documentation repository** supporting **Type 1 (Rogue agent, acting on its own or steering other agents)** attribution research for the **Apart Research Agent Attribution Hackathon (2026)**.

---

## 1. Strict Repository Policy

- **Documentation Only:** Do **not** add frontend applications, backend APIs, web dashboards, build scripts, or unrelated application source files.
- **Defensive Orientation:** Contributions must focus strictly on defensive monitoring, evidence preservation, provenance verification, and causal attribution methodology. Do **not** submit actionable exploit payloads, jailbreaks, or instructions for triggering rogue agent behavior.

---

## 2. Epistemic & Citation Standards

All new analyses, case reports, and edits must enforce:

> **OBSERVED FACTS ≠ INFERRED CAUSALITY**

1. **Explicit Labeling:** Tag analytical claims clearly as **Observed**, **Reported**, **Inferred**, **Hypothesized**, or **Unknown**.
2. **Source Precedence:** Prioritize primary peer-reviewed literature, audited open-source codebases, official safety-institute evaluations, and verified disclosures over secondary commentary.
3. **IEEE Citation Discipline:** Include inline citations, full publication metadata (authors, year, venue, URL/DOI), and explicit verification notes. Never fabricate papers, authors, DOIs, quotes, or incidents.
4. **Non-Evidentiary Self-Reports:** Never treat an AI model's verbal rationalization or Chain-of-Thought (CoT) as standalone proof of causal intent without corroborating system telemetry.

---

## 3. Formatting & Structural Guidelines

- **Major Research Reports (`research/`):** Maintain clear technical English using the standard structure (*Title, Research objective, Background and context, Scope, Methodology, Technical analysis, Evidence, Findings, Limitations, Research gaps, References*).
- **Incident Reports (`incident-reports/documented-incidents/`):** Use the 22-point forensic investigation template and classify honestly across Categories A–F (do not force evaluation breakouts or lab studies into Category A wild incidents).
- **Diagrams:** Use **Mermaid** diagrams inside Markdown or documented architecture files in `diagrams/` rather than UI screenshots.
- **Link Verification:** Ensure all internal relative Markdown links resolve cleanly before committing changes.
