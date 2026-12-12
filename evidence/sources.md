# Evidence Sources & Workspace Audit

## 1. Epistemic Foundation & Source Hierarchy

All claims in `Rogue-Agent-Research` adhere to a strict seven-tier academic source hierarchy:

| Tier | Source Category | Evidentiary Weight | Examples Audited in This Repository |
| :--- | :--- | :--- | :--- |
| **Tier 1** | **Primary Peer-Reviewed & Preprint Research Papers** | Highest (experimental & formal proofs) | Yao et al. (ICLR 2023); Greshake et al. (2023); Chan et al. (ACM FAccT '24); Meinke et al. (`arXiv:2412.04984`); Debenedetti et al. (`arXiv:2503.18813`); Wei (`arXiv:2612.16607`). |
| **Tier 2** | **Audited Open-Source Production Code & Schemas** | Highest (system capability & telemetry boundaries) | `speakeasy-api/gram` (`server/clickhouse/schema.sql`, `server/internal/**`, `agents/**`, `hooks/relay/**` at commit `3a92a442`). |
| **Tier 3** | **Government & Safety-Institute Evaluations** | High (structured safety testing disclosures) | UK AI Security Institute (AISI) July–August 2026 cyber-capability evaluation disclosure. |
| **Tier 4** | **Official Vendor Security Advisories & Disclosures** | High (confirmed incident occurrence) | OpenAI & Hugging Face joint ExploitGym security disclosure (July 21, 2026). |
| **Tier 5** | **Vendor Technical Documentation** | Medium-High (validated against Tier 2 code) | GRAM `README.md`, `CLAUDE.md`, `codemode/README.md`, `CASCADE.md`, `SESSION_OBSERVATIONS.md`. |
| **Tier 6** | **Reputable Technical Reporting** | Medium (supporting context only) | Secondary summaries corroborating public incident timelines. |
| **Tier 7** | **Working Notes, Commentary & Agent Self-Reports** | Lowest (non-evidentiary without corroboration) | Agent CoT/explanations; starting track notes (Type 2 / Type 3 tentative labels); inaccessible local files (`C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON`). |

---

## 2. Repository Audit Inventory

Prior to reorganizing `Rogue-Agent-Research` into a research-only repository, every accessible workspace asset and prior context record was audited:

| Source / Artifact | Accessibility | Audit Finding | Preservation Decision |
| :--- | :--- | :--- | :--- |
| **Master Research Context & Preserved Prompt Notes** *(originally cached as AI Studio attachment `Paste_December_12__2026_-_2_33PM_c5d31598`)* | **Inspected in full (910 lines)** | Preserved 8-phase methodology, Track 1 constraint (0 confirmed wild cases), 6 starting references, 12 investigative questions, and prior Type 2 (OpenAI–HF) / Type 3 (UK AISI) notes. | Research specifications preserved across `research/`, `incident-reports/`, and `evidence/`; temporary `public/assets/` wrapper removed. |
| **`speakeasy-api/gram` Repository (`3a92a442`)** | **Directly Inspected** | Reverse-engineered Go/Rust/TS/SQL control-plane codebase revealing authz enforcement vs. telemetry attribution blind spots. | Preserved completely in `technical-analysis/gram-reverse-engineering/` (14 files) + `incident-reports/documented-incidents/gram_control_plane_baseline.md`. |
| **Verified Academic Papers & Incident Disclosures** | **Verified via Primary Records** | Metadata, quantitative metrics, and architectural findings verified for all 6 core papers, Apart Research sprint page, OpenAI–HF, and UK AISI. | Organized into `references/`, `incident-reports/`, and `research/`. |
| **Vite / React / Google AI Studio Template Files** (`index.html`, `src/`, `package.json`, `vite.config.ts`, etc.) | **Inspected & Flagged** | Pure web-app scaffolding containing zero research data. | **Removed** cleanly to establish a 100% research-only repository. |
| **`C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON`** | **INACCESSIBLE** | External local Windows directory unreachable from container environment. | Documented transparently in `evidence-gaps.md`; zero claims fabricated from its contents. |
| **Prior ChatGPT Conversation History** | **INACCESSIBLE** | Unavailable beyond excerpts preserved in starting notes. | Documented as missing in `evidence-gaps.md`. |
