# System Design

This document details the architecture of the **Current Implemented System**. It does not reflect future plans for PDF parsing or layout-aware extraction.

## 1. Current High-Level Architecture

```mermaid
flowchart TD
    Client[Next.js Frontend]
    API[FastAPI Backend]
    DB[(Postgres\nresume_nodes)]
    VS[(Qdrant\nVector Search)]
    LLM[LLM Provider\nOllama / OpenAI]
    Disk[Local File System\nGenerated PDFs]

    Client <-->|REST API| API
    API <-->|SQLAlchemy| DB
    API <-->|HTTP/gRPC| VS
    API <-->|HTTP| LLM
    API -->|latexmk| Disk
```

## 2. Ingestion Flow
This flow applies to supported LaTeX and plain-text inputs.

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Parser
    participant DB
    participant Qdrant

    User->>API: POST /api/banks (resume.tex)
    API->>Parser: Extract & Normalize text
    Parser-->>API: NormalizedResume (Sections/Items/Bullets)
    API->>DB: Insert hierarchical resume_nodes
    API->>Qdrant: Embed & index searchable detail nodes
    API-->>User: Bank Created (Task Complete)
```

## 3. JD-Tailoring Flow

```mermaid
sequenceDiagram
    participant API
    participant Qdrant
    participant DB
    participant Rewriter
    participant Verifier
    participant Renderer

    API->>API: Parse JD & Extract Keywords
    API->>Qdrant: Vector Search (JD embeddings)
    Qdrant-->>API: Matched node_ids
    API->>DB: Fetch nodes + ancestor context
    DB-->>API: Full structural context
    API->>Rewriter: Rewrite matched bullets
    Rewriter-->>API: Candidate Text
    API->>Verifier: Check metrics, tools, formatting
    Verifier-->>API: Verification Result
    API->>Renderer: Generate LaTeX from tree + overrides
    Renderer-->>API: Final .tex String
```

## 4. Qdrant Retrieval Flow

```mermaid
flowchart LR
    JD[Job Description Text] --> Embedder[LLM Embedding Model]
    Embedder --> Vector[Vector: 768d/1536d]
    Vector --> Search[Qdrant Search]
    
    subgraph Qdrant Index
        P1[Node 1\nresume_id=A]
        P2[Node 2\nresume_id=A]
        P3[Node 3\nresume_id=B]
    end
    
    Search -->|Filter by resume_id| P1
    Search -->|Filter by resume_id| P2
    
    P1 --> Matches[Top K node_ids]
    P2 --> Matches
```

## 5. LLM vs Deterministic Boundary

```mermaid
flowchart TD
    subgraph Deterministic Domain (Postgres)
        C[Company Name]
        D[Dates]
        T[Job Titles]
        S[Section Headers]
    end

    subgraph Probabilistic Domain (LLM)
        B1[Bullet Text Rewriting]
        B2[Keyword Injection]
    end

    C --> Render[LaTeX Renderer]
    D --> Render
    T --> Render
    S --> Render
    B1 --> Verify[Verifier]
    B2 --> Verify
    Verify -->|Pass| Render
    Verify -->|Fail| Fallback[Original Bullet Text]
    Fallback --> Render
```

## 6. Verifier Pipeline

```mermaid
flowchart LR
    Input[Candidate Bullet Text]
    
    V1{LaTeX Safe?}
    V2{Structurally Safe?}
    V3{Tool Hallucinations?}
    V4{Fake Metrics?}
    V5{Keyword Stuffing?}

    Input --> V1
    V1 -->|Yes| V2
    V2 -->|Yes| V3
    V3 -->|Yes| V4
    V4 -->|Yes| V5
    
    V1 -->|No| Reject[Reject Rewrite]
    V2 -->|No| Reject
    V3 -->|No| Reject
    V4 -->|No| Reject
    V5 -->|No| Reject
    
    V5 -->|Yes| Accept[Accept Rewrite]
```

## 7. LaTeX Rendering Flow

```mermaid
flowchart TD
    Tree[Postgres Resume Tree]
    Overrides[Verified Bullet Overrides]
    
    Tree --> Renderer[tree_renderer]
    Overrides --> Renderer
    
    Renderer --> Tex[Generated .tex String]
    Tex --> Compiler[latexmk / pdflatex]
    Compiler --> PDF[Final .pdf Document]
```

## 8. Legacy vs Current Runtime Split

```mermaid
flowchart TD
    subgraph Current Implementation
        API[FastAPI]
        PG[Postgres]
        QD[Qdrant]
        Next[Next.js UI]
    end

    subgraph Legacy / Pending Cleanup
        Streamlit[Streamlit UI]
        Files[Local Markdown Bank]
        JSON[banks_registry.json]
        Span[LEGACY_TEX_SPAN_PATCH]
    end
```

---

## Architectural Boundary of the Current System

The design detailed above represents the strict boundary of the current architecture.

* **Supported Inputs**: The current Postgres tree model works effectively for linear LaTeX and plain-text inputs. It successfully maps headers to sections, subheaders to items, and lists to detail nodes.
* **Out of Scope**: Arbitrary visual resume parsing (PDFs) is entirely outside the current scope.
* **Future Limitations**: Attempting to force two-column PDFs or complex visual tabular data into the current `resume_nodes` tree will fail. Layout-aware parsing requires a fundamentally different intermediate representation, which belongs to the future architectural phase.
