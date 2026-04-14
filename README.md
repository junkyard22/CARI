# CARI — Compliance, Accreditation & Regulatory Intelligence

**Healthcare Compliance Platform**

> *"Keep your organization survey-ready every day — not just inspection week."*

---

## What is CARI?

CARI is a healthcare compliance platform designed for any organization subject to formal survey, accreditation, or regulatory inspection. It combines AI-assisted clinical documentation, standards-based compliance analysis, and continuous survey readiness tooling into a single integrated platform.

CARI is built on the [Orca](https://github.com/junkyard22/Orca) AI orchestration engine, developed under the Yak Stacks brand.

---

## The Problem

Healthcare organizations — SUD treatment facilities, hospitals, labs, home health agencies — face a recurring, exhausting cycle:

- Policies drift out of alignment with current standards
- Clinical documentation weakens over time
- Survey preparation consumes months of staff time every 3–5 years
- Compliance officers spend hours manually comparing policies to accreditation requirements
- Audit findings catch organizations off guard despite years of operation

CARI addresses this by making survey readiness a **permanent operational state** rather than a periodic emergency.

---

## Target Markets

| Organization Type | Accrediting Body |
|---|---|
| SUD / Behavioral Health | CARF, Joint Commission |
| Hospitals & Health Systems | Joint Commission (TJC) |
| Clinical Laboratories | CAP |
| Home Health Agencies | CHAP / ACHC / Joint Commission |
| Ambulatory Surgery Centers | AAAHC / Joint Commission / CMS |
| Critical Access Hospitals | CMS Conditions of Participation |
| Mental Health Facilities | CARF / Joint Commission |
| Recovery Housing | NARR / State Standards |

---

## Core Capabilities

### Clinical Documentation Engine
- ASAM Weekly Update Engine
- ASAM Dimension Extractor (intake PDF → structured dimensions)
- Intake Note Generator
- Progress Note Quality Analyzer
- Treatment Plan Alignment Checker
- Medical Necessity Guardrail Engine
- LOC Justification Consistency Checker

### Compliance Intelligence Engine
- CARF Standards Crosswalk Tool
- Joint Commission Crosswalk Tool
- State Standards & Regulation Checker (KRS/KAR + extensible)
- Policy Diff & Rewrite Assistant
- Compliance Q&A with mandatory source citations
- Regulation Watch & Update Monitor

### Survey Readiness Engine
- Audit Readiness Scanner
- CARF Gap Simulation Mode
- Joint Commission Survey Simulation Mode
- Evidence & Documentation Organizer
- Missing Documentation Detector
- Audit Report Generator

### Administrative & Operational
- PHI De-Identification & True Redaction
- Policy Version Control & Change Tracker
- Training & Competency Tracker
- Structured Clinical Template Library
- Outcomes & Trend Analyzer

---

## Architecture Highlights

- **RAG-based standards engine** — standards are indexed locally; only relevant excerpts are passed to the LLM, keeping costs low and accuracy high
- **Pappy quality gate** — all AI outputs are verified against retrieved source material before delivery; speculative answers are blocked
- **PHI containment routing** — clinical content (PHI) never leaves on-premises infrastructure; artifact tagging enforces this at the system level
- **Standards-agnostic** — swap the knowledge base to support any accrediting body without platform changes
- **Microsoft 365 / Entra ID integration** — SSO + MFA + Conditional Access for healthcare-grade authentication
- **Cited answers only** — every compliance response includes specific standard section, regulation number, or policy citation

---

## Key Differentiator

Most AI compliance tools generate answers. CARI only delivers answers it can **prove**.

The Pappy verification engine confirms every output traces back to retrieved source material. If evidence is insufficient, the system returns *"cannot confirm from available standards"* rather than hallucinating a citation. In a compliance context, that distinction matters enormously.

---

## Prior Art

This repository serves as a **defensive publication** establishing prior art for the CARI platform concept, architecture, and feature set.

See [`PRIOR_ART.md`](./PRIOR_ART.md) for the full disclosure document.

**Original concept date:** February 2025  
**Formal disclosure date:** April 14, 2025

---

## Origin

CARI was conceived by a SUD treatment professional with nearly 25 years of operational experience inside a CARF-accredited facility. The feature set and workflow design reflect actual daily pain points — not inferred from the outside.

The platform is being actively developed under the Yak Stacks brand as a commercial product.

---

## License

**CC0 1.0 Universal** — This prior art disclosure is dedicated to the public domain to establish prior art and prevent others from obtaining patent protection on the concepts described herein.

The author retains all rights to build, commercialize, and further develop the described platform.

---

## Related Projects

- [junkyard22/Orca](https://github.com/junkyard22/Orca) — AI orchestration platform (foundation)
- [junkyard22/AHP](https://github.com/junkyard22/AHP) — Agent Handoff Protocol
- [junkyard22/holster-memory](https://github.com/junkyard22/holster-memory) — Tiered GPU memory architecture
- [YakStacks/moonshiner-recipes](https://github.com/YakStacks/moonshiner-recipes) — Model distillation DSL

---

*Yak Stacks | junkyard22 | 2025*
