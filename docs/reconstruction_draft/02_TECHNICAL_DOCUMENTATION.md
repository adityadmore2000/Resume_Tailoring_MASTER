# Technical Documentation

This document describes the **Current Implemented System** present in the repository today.

## Product Objective
The system is an automated Resume Tailoring engine. It ingests a master resume, stores it safely as a hierarchical tree, and when provided with a Job Description (JD), uses a combination of vector search and constrained LLM rewriting to deterministically generate a tailored resume. The primary goal is to adapt bullet points to match the JD while strictly preventing factual drift (hallucinated dates, roles, or metrics).

## Supported and Unsupported Inputs
**Supported:**
* **LaTeX files (`.tex`)**: Fully supported.
* **Plain Text files (`.txt`)**: Fully supported.

**Unsupported:**
* **PDF files (`.pdf`)**: Not currently supported. Attempting to upload a PDF will fail at the parser level.
* **Visual/Two-Column Layouts**: Not supported. The parser assumes a linear, single-column document flow.

## Current End-to-End Runtime Flow
1. **Upload**: User uploads a `.tex` or `.txt` resume.
2. **Ingest**: The system parses the text and normalizes it into Sections, Items, and Bullets.
3. **Store**: The normalized structure is saved to Postgres as a tree of `resume_nodes`. Factual metadata is stored in a `metadata_` JSONB column.
4. **Index**: Searchable nodes are embedded and pushed to Qdrant.
5. **Tailor**: A JD is provided. The system embeds the JD and queries Qdrant to retrieve relevant node IDs.
6. **Reconstruct Context**: The backend fetches the matched nodes and their ancestors from Postgres.
7. **Rewrite**: Relevant bullet nodes are passed to the LLM to be rewritten against the JD. Factual metadata bypasses the LLM entirely.
8. **Verify**: Rewritten bullets are deterministically checked for formatting, metrics, and hallucinations.
9. **Render**: The `tree_renderer` dynamically assembles a final LaTeX document from the Postgres metadata and the rewritten bullets.
10. **Compile**: `latexmk` compiles the document to PDF.

## Ingestion and Postgres Tree Model
The database uses an adjacency list pattern in the `resume_nodes` table. 
* **`node_type`**: Represents structural roles (`resume_root`, `section`, `item`, `detail`).
* **`metadata_`**: A JSONB field that holds the factual truth. Top-level metadata such as company names, dates, section structure, and source text are inserted here deterministically. 
This structure acts as the current runtime representation for supported inputs.

## Qdrant Indexing and Retrieval Flow
Qdrant is used strictly as a semantic search index, not as primary storage.
* `metadata.searchable = true` flags dictate which nodes (usually `detail` nodes) are embedded and sent to Qdrant.
* Queries embed the JD text and filter strictly by `resume_id` to ensure isolated retrieval.

## The LLM Boundary
The architecture reduces factual drift by strictly controlling the LLM's inputs and outputs.
* **LLM Input**: Plain text of the bullet, JD keywords, JD role focus, and a list of allowed tools/skills extracted during ingestion.
* **LLM Output**: A plain-text rewritten bullet and a rationale.
* **Bypass**: Top-level metadata (company names, dates) bypass the LLM completely. The LLM cannot hallucinate a new company because it is never asked to generate one.

## Verifier Pipeline
The `app/verifier.py` module applies deterministic checks to catch common unsupported claims and formatting issues before rendering.
* **LaTeX Safety**: Checks for unbalanced braces and forbidden macros (e.g., `\write18`).
* **Structural Safety**: Rejects injections of `\section` or `\item`.
* **Tool Hallucination**: Uses heuristic regex and stop-words to flag tools not present in the allowed skills list. *(Limitation: heuristic-based, may false-flag).*
* **Fabricated Metrics**: Detects newly introduced numeric claims. *(Limitation: only checks digits, misses spelled-out numbers).*
* **Keyword Stuffing**: Approximate checks for high keyword density.
* **Semantic Drift**: Warning-oriented ratio check to flag massive rewrites.

*Note: Verifier checks significantly reduce risk but are not mathematically complete guarantees. Some edge cases remain.*

## LaTeX Rendering and PDF Compilation
* **Preferred Renderer**: `tree_renderer` (`app/resume_tree/latex_renderer.py`). This dynamically rebuilds the LaTeX document from the tree structure, ensuring clean, predictable output.
* **Compilation**: `app/generated_resumes/latex_compiler.py` shells out to the local system's `latexmk` or `pdflatex` to produce the final PDF.

## API Overview
* `POST /api/banks`: Ingests a new resume text/file.
* `GET /api/banks/{bank_name}/tree`: Retrieves the Postgres tree.
* `POST /api/tailor`: Triggers the async tailoring pipeline.
* `GET /api/tasks/{task_id}/progress`: Polls task status.

## Legacy Paths and Clean Up
The codebase contains several paths pending removal:
* **Streamlit UI**: `app/ui/`
* **Local Markdown Bank**: `app/experience_bank/` and `app/bank_generator/`
* **Span-Patching Fallback**: A legacy rendering path hidden behind the `LEGACY_TEX_SPAN_PATCH` environment variable.
* **Disabled API Routes**: Routes like `GET /api/banks/{name}/files` are hardcoded to return `501 Not Implemented`.

## Partial Implementations and Limitations
* **Authentication**: None.
* **Multi-User Isolation**: None. The system assumes a single tenant environment.
* **Observability**: Incomplete. Relies entirely on the simplistic `TASKS` polling dictionary.
* **Tree-Node Editing**: No UI or API currently exists to manually edit individual Postgres `resume_nodes`.
* **Tests**: Incomplete end-to-end test coverage, particularly for edge cases in the verifier.

---

## Future Direction Summary
The current architecture solves the factual drift problem for linear text and LaTeX resumes. However, it cannot handle arbitrary PDF layouts (e.g., two columns, sidebars). The next architectural phase involves shifting to a **Verified Career Profile Platform** requiring layout-aware extraction and human-in-the-loop verification. See `05_FUTURE_DIRECTION.md` for details.
