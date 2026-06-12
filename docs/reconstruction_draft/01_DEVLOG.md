# Devlog: Architecture Evolution

This document traces the engineering journey of the Resume Tailor system, detailing how it evolved from a simple LLM script into a structured, evidence-grounded knowledge system, and where it is heading next.

## 1. Direct Resume Tailoring

**Previous Approach**
The earliest version passed the full raw resume text and the Job Description (JD) directly into an LLM, asking it to produce a tailored resume.

**Problem Observed**
The LLM struggled to filter relevant context from a massive master resume. More critically, it suffered from hallucination and factual drift—changing dates, inventing metrics, and rewriting company names.

**Why It Mattered**
Factual drift is unacceptable in a resume context. A system that hallucinates dates or job titles breaks the core trust of the user.

**New Realization**
The LLM should not own the facts. Its job should be limited to phrasing and selection. The system, not the model, must be the source of truth.

**Design Change**
Introduced the concept of an "Experience Bank"—a structured local store of resume components.

**Improvement**
By retrieving only relevant experiences and deterministically injecting metadata, factual drift was heavily reduced.

**Remaining Tradeoff**
The bank was stored as local Markdown and JSON files. This was fragile, hard to keep in sync with retrieval embeddings, and impossible to update transactionally.

---

## 2. Postgres + Qdrant Separation

**Previous Approach**
Local file-based Experience Bank.

**Problem Observed**
Ephemeral hosting could wipe local files. Updating a specific bullet required messy file-system writes, making chatbot-style edits or multi-user access impossible.

**Why It Mattered**
Without a reliable, queryable storage layer, the system could not scale beyond a local developer tool. 

**New Realization**
Postgres should store the factual truth. Qdrant should index it for semantic retrieval.

**Design Change**
Migrated the local files into a Postgres relational model using a hierarchical `resume_nodes` tree (Section → Item → Detail). Factual metadata (company names, dates) is stored safely in JSONB columns. Searchable bullet text is embedded and indexed in Qdrant.

**Improvement**
The system gained transactional guarantees, deterministic hierarchy reconstruction, and fast semantic retrieval, fully isolating facts from the LLM.

**Remaining Tradeoff**
The `resume_nodes` tree parsing assumes a linear document structure. It works perfectly for plain-text and LaTeX, but breaks down entirely when confronted with a visual, multi-column PDF.

---

## 3. Future Direction: Verified Career Profile Platform

**Previous Approach**
Assuming that parsing a resume directly produces a clean, linear tree of sections and bullets.

**Problem Observed**
Real-world PDF resumes are visual documents. They contain two-column layouts, sidebars, right-aligned dates, and spatial grouping. Linear text extraction shreds this visual context, destroying the semantic relationship between a date, a company, and a bullet.

**Why It Mattered**
Without layout-aware parsing, arbitrary PDF ingestion will always be unreliable, limiting the platform's usability to users who can provide LaTeX or perfect plain text.

**New Realization**
Arbitrary visual resumes require a fundamentally different ingestion model. A raw resume should not be parsed directly into a final tree. It must pass through a draft state involving layout-aware block extraction and manual user verification.

**Design Change**
Shift the architectural roadmap toward a "Verified Career Profile Platform" (detailed in [05_FUTURE_DIRECTION.md](./05_FUTURE_DIRECTION.md)).

**Improvement (Future)**
Allows reliable ingestion of complex PDFs by establishing a human-in-the-loop verification step, creating a durable, reusable career profile.

**Remaining Tradeoff (Future)**
Significantly increases ingestion complexity, requiring OCR, bounding-box logic, and new frontend UI components for the verification workflow.

---

## Timeline of Architecture

| Phase | Architecture State | Status |
| ----- | ------------------ | ------ |
| 1 | Raw Resume + LLM Prompting | Deprecated |
| 2 | Local Markdown Experience Bank | Legacy (Pending Cleanup) |
| 3 | Postgres `resume_nodes` + Qdrant Indexing | **Current Implemented Runtime** |
| 4 | Layout-Aware PDF Parsing & Verified Profiles | Future Direction |

---

## Evolution Diagram

```mermaid
flowchart TD
    subPhase1[Phase 1: Direct LLM]
    subPhase2[Phase 2: Local Files]
    subPhase3[Phase 3: Postgres + Qdrant]
    subPhase4[Phase 4: Verified Profile]

    subPhase1 -->|Factual Drift| subPhase2
    subPhase2 -->|Sync & Deploy Issues| subPhase3
    subPhase3 -->|Visual Layout Failures| subPhase4

    style subPhase3 stroke:#2ecc71,stroke-width:4px
    style subPhase4 stroke:#3498db,stroke-width:2px,stroke-dasharray: 5 5
```

---

## Current Open Questions

* **Generic Tree Viability:** Does a rigid `resume_nodes` tree remain the best canonical data model if we eventually support complex, layout-aware document flow?
* **Legacy Cleanup:** When should we officially purge the `app/experience_bank/` and Streamlit UI code paths from the repository to reduce developer confusion?
* **Multi-User Isolation:** How soon do we need to implement authentication and tenant isolation in the Postgres schema?
