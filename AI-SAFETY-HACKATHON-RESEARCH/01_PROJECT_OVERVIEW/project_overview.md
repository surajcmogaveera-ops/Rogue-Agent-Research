# Project Overview & Research Material Audit

## 1. Purpose of This Archive

This repository documents the complete, evidence-audited research foundation for **Track 1: Rogue agent, acting on its own or steering other agents** of the **Apart Research Agent Attribution Hackathon (2026)** (`agent-attribution-2026`), together with the **Additional Research Phase** reverse-engineering `speakeasy-api/gram` (Speakeasy Control Plane) in `../GRAM_RESEARCH/`.

All documents adhere strictly to the governing epistemic standard:
**OBSERVED FACTS ≠ INFERRED CAUSALITY.**

---

## 2. Workspace & Source Material Audit (Phase 1 Requirement)

Per Section 4 of the Master Prompt (*Audit All Available Research Material*), an exhaustive inspection of accessible workspace paths and external references was conducted prior to synthesis.

### 2.1 Accessible vs. Inaccessible Materials

| Source Location | Accessibility Status | Inspection Outcome |
| :--- | :--- | :--- |
| `/public/assets/aistudio/Paste_December_12__2026_-_2_33PM_c5d31598` | **Accessible (Inspected in full, 910 lines)** | Contains the Master Prompt specification, preserved research history (8 phases, 6 starting references, 12 investigative questions), and prior actor-type notes (OpenAI–Hugging Face -> Type 2; AISI -> Type 3). |
| Workspace root (`/`, `/src/`, `/public/`, `package.json`, `metadata.json`) | **Accessible (Inspected)** | Clean Vite/React starter template; contains **no** prior hackathon markdown drafts or research notes. |
| `https://github.com/speakeasy-api/gram` (cloned read-only to `/tmp/gram`, commit `3a92a442`) | **Accessible (Inspected)** | Full Go/Rust/TypeScript/SQL codebase inspected directly; findings documented in `../GRAM_RESEARCH/` (14 files). |
| Public web / academic primary sources (via `search_web`) | **Accessible (Verified)** | Verified metadata and abstracts/summaries for `apartresearch.com/sprints/agent-attribution-2026`, Chan et al. (FAccT 2024), Yao et al. (ICLR 2023), Wei (*Collusion Is a Game*, arXiv:2612.16607), Greshake et al. (2023), Meinke et al. (arXiv:2412.04984), Debenedetti et al. (arXiv:2503.18813), OpenAI–Hugging Face (July 2026), and UK AISI (July–August 2026). |
| `C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON` | **NOT ACCESSIBLE** | Local Windows host path is outside this Linux container environment and could not be inspected. Any unpublished notes, drafts, or chat exports residing solely in that folder remain unverified and are marked accordingly. |
| Prior ChatGPT conversation history | **NOT ACCESSIBLE** | Unavailable in this environment; only the preserved context explicitly supplied in the prompt/attachment was used. |

### 2.2 File Inventory of Inspected Research Materials

| File Name | File Type | Location | Research Topic | Date | Original Research | Verified Findings | References | Incomplete | Include in Final Docs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Paste_December_12__2026_-_2_33PM_c5d31598` | Plaintext/Markdown | `/public/assets/aistudio/` | Master research prompt, preserved 8-phase history & taxonomy notes | 2026-12-12 | User research plan & notes | Partial (starting refs require verification) | Yes (6 starting refs) | Yes (phases 2–8 pending) | Yes (basis for audit) |
| `README.md`, `CLAUDE.md`, `CONTRIBUTING.md` | Markdown | `/tmp/gram/` (read-only) | GRAM / Speakeasy Control Plane overview & local stack | Dec 2026 (`3a92a442`) | No (vendor docs) | Yes (verified against code) | Yes | No | Yes |
| `server/internal/**`, `agents/**`, `hooks/**`, `tunnel/**`, `server/clickhouse/schema.sql` | Go, Rust, TS, SQL | `/tmp/gram/` (read-only) | GRAM architecture, authz, MCP gateway, Code Mode, hooks, telemetry, risk, sigint | Dec 2026 (`3a92a442`) | Yes (reverse-engineered in `GRAM_RESEARCH/`) | Yes (code-verified) | Yes | No | Yes |
| `C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON` | Local directory | External Windows FS | User's prior local hackathon notes | Unknown | Unknown | **Unverified (Inaccessible)** | Unknown | Unknown | **Excluded until supplied** |

### 2.3 Audit Findings: Gaps, Conflicts & Missing Evidence in Starting Context
1. **Unverified Prior Classifications:** The starting notes classified OpenAI–Hugging Face as Type 2 and UK AISI unsanctioned behaviour as Type 3. Revalidation against public reports (see `../04_CASE_STUDIES/case_study_index.md`) is required because external evaluation harnesses intentionally disabled safety filters and permitted autonomous cyber loops.
2. **Incomplete Local Note Access:** Because `C:/Users/chand/OneDrive/Documents/AI SAFETY HACAKTHON` could not be read, any local interview notes, private logs, or draft matrices stored there are missing from this archive and explicitly flagged in `../05_EVIDENCE_AND_VERIFICATION/verified_and_unverified_findings.md`.
3. **Full-Text Primary Document Limitation:** Web search provided bibliographic metadata and summaries for the July–August 2026 incident disclosures and `apartresearch.com` sprint overview, whereas full raw forensic logs from OpenAI/Hugging Face and UK AISI are not publicly released.

---

## 3. Repository Navigation

- `01_PROJECT_OVERVIEW/` — Context, track selection, objectives, and this audit.
- `02_RESEARCH_SCOPE/` — Problem boundaries, definitions, investigative questions, and methodology.
- `03_LITERATURE_REVIEW/` — Academic literature synthesis and Table 2.
- `04_CASE_STUDIES/` — Structured investigations (22-point format), GRAM architectural study, and Table 1.
- `05_EVIDENCE_AND_VERIFICATION/` — Epistemic rules, source reliability, Table 3, and verification status.
- `06_EARLY_WARNING_AND_DETECTION/` — Early-warning indicators, false-positive analysis, and Table 5.
- `07_CAUSAL_ATTRIBUTION/` — Initiation/influence/delegation/execution framework and Table 4.
- `08_RESEARCH_GAPS/` — Literature-grounded gap validation, Table 6, and future direction.
- `09_FINAL_DELIVERABLES/` — Executive summary, 20-chapter comprehensive report, team handoff, bibliography, and Table 7.
- `../GRAM_RESEARCH/` — 14-document technical reverse engineering of `speakeasy-api/gram`.
