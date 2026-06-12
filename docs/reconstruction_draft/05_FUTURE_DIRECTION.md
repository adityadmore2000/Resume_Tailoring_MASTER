# Future Direction: Verified Career Profile Platform

This document outlines the architectural roadmap for the Resume Tailor. It addresses the fundamental limitations of the current tree-based parsing model and defines the next major iteration of the system.

## Problem with the Current Tree-First Ingestion Model
The current system successfully isolates facts from the LLM by storing resumes as a hierarchical Postgres tree (`resume_nodes`). However, it relies on a linear text parser. It assumes that parsing a document naturally produces a clean hierarchy of sections, items, and bullets. 

While this works for LaTeX and simple plain-text, it fails completely on arbitrary PDFs.

## Why Raw Resumes Are Visual Documents
A raw resume PDF is not a text document; it is a visually structured document. It communicates hierarchy and relationship through spatial cues rather than linear text:
* Two-column layouts,
* Sidebars,
* Right-aligned dates next to left-aligned job titles,
* Spacing and indentation,
* Visual grouping.

Attempting to linearly extract text from a visual resume shreds these spatial relationships, destroying the semantic link between a date, a company, and a responsibility. Therefore, raw resumes cannot be parsed directly into a canonical data tree.

## Proposed Representation Layers
To handle arbitrary resumes safely, the ingestion architecture must be split into distinct layers:

1. **Raw Resume PDF**: The uploaded visual document.
2. **Layout-Aware Document Blocks**: An intermediate state produced by OCR/PDF extraction, retaining bounding boxes, columns, and visual groupings.
3. **Draft Parsed Profile**: An attempt by the system to map the layout blocks to semantic fields (e.g., "this block looks like a job title"). Includes confidence scores and ambiguous relationships.
4. **User Verification**: A human-in-the-loop step where the user reviews the draft against the original PDF and corrects misalignments.
5. **Verified Career Profile**: The canonical, reusable data store containing the trusted facts (work experiences, skills, education). This becomes the new "Experience Bank."
6. **Searchable Evidence Index**: The vector database (Qdrant) indexing the verified claims.
7. **Generated Resume Composition**: A JD-specific, tailored view generated on the fly from the Verified Career Profile.
8. **Exported PDF**: The final downloaded artifact.

## Future High-Level Architecture

```mermaid
flowchart TD
    PDF[Raw Resume PDF] --> Extractor[Layout-Aware Extractor]
    Extractor --> Blocks[Document Blocks & Bboxes]
    Blocks --> Mapper[Semantic Mapper]
    Mapper --> Draft[Draft Parsed Profile\nwith Confidence Scores]
    
    Draft --> UI[User Verification UI]
    User((User)) <--> UI
    UI --> Profile[(Verified Career Profile\nPostgres)]
    
    Profile --> Index[(Searchable Evidence\nQdrant)]
    
    JD[Job Description] --> Engine[Tailoring Engine]
    Index --> Engine
    Profile --> Engine
    
    Engine --> Comp[Generated Resume Composition]
    Comp --> Output[Exported PDF]
```

## User Verification Workflow
The verification workflow bridges the gap between probabilistic layout extraction and deterministic storage.

```mermaid
flowchart LR
    subgraph Original PDF View
        Visual[Original PDF Render]
        BBox[Highlighted Bounding Box]
    end

    subgraph User Corrections
        Form[Editable Form Fields]
        Approve[Approve Claim]
    end

    Visual --> BBox
    BBox -.->|Linked| Form
    Form --> Approve
```

## Future Data Ownership Model

| Layer | Purpose | Source of Truth? |
| ----- | ------- | ---------------- |
| **PDF** | Initial user upload | No (Raw Input) |
| **Draft Profile** | Probabilistic mapping of visual blocks | No (Intermediate) |
| **Verified Career Profile** | Structured, verified professional history | **Yes (Canonical)** |
| **Generated Resume** | JD-tailored view | No (Derived Artifact) |

## Open Research and Engineering Questions
Building this platform introduces several hard engineering challenges:
* **Two-Column Parsing**: Which layout-aware OCR/extraction models (e.g., LayoutLM, unstructured.io) best handle resume column detection without cloud vendor lock-in?
* **Visual Grouping**: How do we programmatically relate a right-aligned date block to a left-aligned company block?
* **Confidence Scoring**: How does the parser accurately assign a confidence score to prompt the user for verification?
* **User Correction UX**: How do we build a frontend that seamlessly links a database field to a visual bounding box on a PDF canvas?
* **Career-Profile Canonical Schema**: What does the ultimate normalized schema for a "Career Profile" look like, replacing the generic `resume_nodes` tree?
* **Profile Versioning**: How do we handle updates to the career profile over time?
* **Source Traceability**: How do we maintain a traceability link from a generated PDF bullet all the way back to the bounding box on the original uploaded PDF?
