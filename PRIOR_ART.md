# CARI — Prior Art Disclosure

**Compliance, Accreditation & Regulatory Intelligence**  
**Healthcare Compliance Platform**

---

## Defensive Publication Statement

This document constitutes a prior art disclosure for the CARI platform concept, architecture, and feature set as described herein.

This disclosure is intended to:
1. Establish prior art for the purpose of preventing others from obtaining patent protection on the concepts described herein
2. Place these ideas in the public domain as prior art
3. Serve as a timestamped public record of conception and architecture

**The author retains all rights to build, commercialize, and further develop the described platform.**

---

## Disclosure Metadata

| Field | Value |
|---|---|
| **Author** | James (GitHub: junkyard22) — Yak Stacks |
| **Original Concept Date** | February 2025 |
| **Formal Disclosure Date** | April 14, 2025 |
| **Platform** | Orca Enterprise / Yak Stacks |
| **Repository** | github.com/junkyard22/CARI |
| **License** | CC0 1.0 Universal |

---

## Origin & Conception

CARI was conceived in February 2025 by a practicing SUD (Substance Use Disorder) treatment professional with nearly 25 years of experience inside a CARF-accredited treatment facility. The concept originated from direct daily exposure to two parallel pain points:

1. **Clinical documentation burden** — ASAM weekly updates, intake notes, progress documentation, and treatment plan maintenance consuming significant staff time on a recurring weekly basis across all active clients

2. **Compliance overhead** — policy review, CARF standard alignment, state regulation mapping, and survey preparation consuming leadership time over multi-year cycles, with facilities treating accreditation as a periodic emergency rather than a continuous state

**Key insight:** CARF accreditation preparation is not a periodic event — it is a continuous operational state. CARI was conceived as the system that makes survey readiness a default condition rather than an emergency response.

The concept was expanded in April 2025 to cover the full spectrum of healthcare accreditation bodies — Joint Commission, CAP, CHAP, ACHC, AAAHC, CMS CoPs — recognizing that the core platform architecture serves any survey-accredited organization with only a standards library swap.

---

## Concepts Disclosed

The following concepts are disclosed for prior art purposes, without limitation:

### 1. RAG-Based Healthcare Compliance Platform with Modular Standards Library

A platform architecture where accreditation standards (CARF, Joint Commission, CAP, CHAP, ACHC, AAAHC, CMS CoPs, state regulations) are indexed as separate retrieval-augmented generation (RAG) knowledge bases. User compliance queries trigger semantic search across the relevant standards library, retrieving only pertinent excerpts for LLM processing. Switching accrediting body support requires only adding a new indexed knowledge base — no core platform changes required.

### 2. Quality-Gated Compliance Answer Delivery with Mandatory Source Citation

A compliance answer delivery mechanism that verifies every AI-generated response against retrieved source material before delivery. Answers that cannot be traced to retrieved passages from the standards library are blocked and replaced with an explicit "cannot confirm from available standards" response. This prevents hallucinated citations in compliance contexts where fabricated regulatory references create audit risk. All delivered answers include specific citations: standard section identifier, regulation number, or policy paragraph reference.

### 3. PHI Containment Routing via Artifact Classification

A document routing architecture using artifact classification tags to enforce processing boundaries for PHI-containing content. Documents are classified as `phi:likely`, `phi:removed`, or `phi:none`. The routing layer enforces that `phi:likely` artifacts are restricted to on-premises local model processing and never transmitted to cloud infrastructure. Only artifacts tagged `phi:removed` or `phi:none` are eligible for cloud model processing. De-identification pipeline includes a verification step that attempts to recover PHI to confirm removal before reclassifying an artifact.

### 4. ASAM Weekly Update Engine Using Structured Incremental Inputs

A clinical documentation assistance tool that updates prior ASAM (American Society of Addiction Medicine) narrative documentation using structured weekly change inputs rather than full rewrites. The system accepts the prior week's ASAM narrative plus structured change indicators per dimension (improved / worsened / no change / new issue) with optional short notes, preserves stable content, carries forward unchanged dimension language, and rewrites only the changed portions while maintaining medical necessity justification language and clinical tone consistency. Designed to reduce the recurring weekly documentation burden across an entire active client census.

### 5. CARF Gap Simulation Mode

A survey preparation tool that simulates a CARF accreditation survey by systematically comparing facility documentation and policies against indexed CARF standards, producing a prioritized remediation list with specific findings, the standards they violate, and suggested corrective actions. Designed to enable continuous gap identification rather than requiring a dedicated pre-survey audit engagement.

### 6. Multi-Accreditor Crosswalk with Overlap Analysis

A compliance analysis tool that maps facility policies against multiple accrediting body standards simultaneously, identifying where standards overlap, where they conflict, and where separate documentation strategies are required for dual-accredited organizations. Supports CARF, Joint Commission, CAP, CHAP, ACHC, AAAHC, and CMS Conditions of Participation from a single platform instance.

### 7. Continuous Survey Readiness Model via Daily-Use Clinical Tools

A platform design philosophy where daily-use clinical documentation tools (ASAM update engine, progress note quality analyzer, medical necessity guardrail, treatment plan alignment checker) produce survey readiness as an operational byproduct. Rather than treating survey preparation as a dedicated periodic activity, the system maintains readiness as a continuous state through the accumulated effect of daily documentation quality enforcement.

### 8. Regulation Watch System with Federal Register API Integration

An automated standards currency monitoring system that tracks changes to indexed regulatory sources using public APIs (Federal Register API for federal regulatory changes) and state legislative databases, alerts compliance officers when updates may impact current policies, maintains version-controlled standards with effective dates, and retains prior versions for audit trail purposes enabling historical queries about what a standard required on a specific date.

### 9. Healthcare Compliance Platform on Multi-Agent Orchestration Foundation with Quality Verification Gate

A healthcare compliance platform architecture built on a multi-agent AI orchestration foundation where a dedicated quality verification agent (separate from the generation agent) gates all outputs before delivery. The separation of generation and verification into distinct agent roles with defined contracts enables systematic quality enforcement that cannot be bypassed by the generation step.

### 10. Domain-Specific Fine-Tuning Pipeline Using Quality-Gated Compliance Outputs as Training Signal

Application of a model distillation pipeline (Moonshiner) that uses only quality-gate-verified compliance and clinical documentation outputs as training signal for domain-specific specialist model fine-tuning. Training data enters the pipeline only after passing quality verification, preventing degraded outputs from contaminating the training set. Produces healthcare-domain specialist models (ASAM jar, CARF jar, HIPAA jar) trained on verified clinical and compliance language patterns.

### 11. Medical Necessity Guardrail Engine for Clinical Documentation

A continuous monitoring tool that analyzes clinical documentation for weakening medical necessity justification language, identifying documentation where LOC (level of care) support is deteriorating, repetitive, or inconsistent before it becomes an audit finding. Operates as a passive quality monitor on ongoing documentation rather than a point-in-time audit tool.

### 12. Treatment Plan to Progress Note Alignment Checker

A cross-document analysis tool that systematically compares treatment plan goals and objectives against progress note content to identify goal drift, missing interventions, and misalignment between the documented plan and the documented delivery of care — a common source of accreditation findings.

---

## Platform Architecture Summary

```
CARI Platform
├── Orca Enterprise Foundation (multi-agent orchestration)
│   ├── Brain (routing & task decomposition)
│   ├── Miranda (permissions & PHI containment enforcement)
│   ├── Pappy (quality gate — verifies before delivery)
│   ├── Benson (output rendering with citation formatting)
│   └── Dewey (user context & preferences)
├── Clinical Documentation Engine (PHI-contained, on-premises)
│   ├── ASAM Weekly Update Engine
│   ├── ASAM Dimension Extractor
│   ├── Intake Note Generator
│   ├── Progress Note Quality Analyzer
│   ├── Treatment Plan Alignment Checker
│   ├── Medical Necessity Guardrail Engine
│   └── LOC Justification Consistency Checker
├── Compliance Intelligence Engine (standards RAG)
│   ├── Standards Library (CARF, TJC, CAP, CHAP, ACHC, AAAHC, CMS)
│   ├── Policy Crosswalk Tool (multi-accreditor)
│   ├── Compliance Q&A with Citations
│   ├── Policy Diff & Rewrite Assistant
│   └── Regulation Watch System
├── Survey Readiness Engine
│   ├── Audit Readiness Scanner
│   ├── Gap Simulation Mode (CARF, TJC)
│   ├── Evidence Organizer
│   ├── Missing Documentation Detector
│   └── Audit Report Generator
└── Security & Infrastructure
    ├── Microsoft Entra ID SSO + MFA
    ├── PHI Containment Router (artifact tagging)
    ├── PHI De-Identification Pipeline
    ├── Role-Based Access Control
    └── Audit Logging
```

---

## Changelog

| Date | Entry |
|---|---|
| February 2025 | Original concept conceived — SUD facility compliance and documentation AI |
| April 14, 2025 | Formal prior art disclosure — expanded to full healthcare compliance platform covering CARF, Joint Commission, CAP, CHAP, ACHC, AAAHC, CMS CoPs |

---

## License

CC0 1.0 Universal — This prior art disclosure is dedicated to the public domain.

See [LICENSE](./LICENSE) for full terms.

---

*Yak Stacks | junkyard22 | April 2025*
