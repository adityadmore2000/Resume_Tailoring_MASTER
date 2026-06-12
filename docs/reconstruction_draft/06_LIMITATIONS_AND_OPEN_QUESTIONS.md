# Limitations and Open Questions

This document candidly lists the boundaries, known issues, and unresolved design questions for both the current runtime and the future roadmap.

## Current Limitations

The following limitations apply to the system as implemented in the repository today.

* **PDF Unsupported**: The system cannot parse or ingest PDF resumes. Uploading a `.pdf` will result in a hard `ValueError` from the parser registry.
* **Text/LaTeX Only**: The system only officially supports single-column `.txt` or `.tex` master resumes.
* **No Layout-Aware Parsing**: The ingestion pipeline assumes a strictly linear document flow. Visual formatting, sidebars, and right-aligned elements will break the hierarchy inference.
* **No Authentication**: The FastAPI backend and Next.js frontend lack any concept of user logins or session security.
* **No Multi-User Isolation**: The Postgres database does not associate `resume_nodes` or `resumes` with a `user_id` or tenant. It is fundamentally a single-tenant local application right now.
* **Incomplete Editing Workflow**: While the Postgres tree allows for transactional edits, there are no API routes or UI components to manually edit a node in the Experience Bank.
* **Heuristic Verifier Gaps**: The Verifier catches many issues but is not foolproof.
  * *Tool Hallucination* relies on basic regex and static stop-words; it might flag an uncommon verb or miss an injected generic tool.
  * *Fabricated Metrics* only detects digits (e.g., "50%"). It cannot detect if the LLM hallucinated the spelled-out word "fifty percent."
* **Legacy Cleanup Pending**: The codebase still contains deprecated Streamlit UI files, old RAG logic, and file-based bank generator code that can confuse new contributors.
* **Incomplete Tests**: The test suite lacks comprehensive end-to-end coverage, especially regarding edge cases where the LLM produces malformed output or the verifier fails to catch an obscure hallucination.

## Future Design Questions

The following questions must be resolved to transition the system to the "Verified Career Profile Platform."

* **Raw Layout Representation**: What is the correct data structure to store a parsed visual block (e.g., text, coordinates, page number, confidence score) before it is mapped to a semantic field?
* **Draft Profile Model**: How do we represent a "Draft Profile" in Postgres that explicitly tracks which fields need human verification?
* **Verified Career Profile Schema**: If we abandon the generic `resume_nodes` tree for a structured profile, what is the exact schema? How does it handle custom sections (e.g., "Patents" or "Publications") without becoming overly rigid?
* **User Verification Workflow**: What does the UI look like? How do we render an uploaded PDF alongside editable form fields, linking the two visually?
* **Source Traceability**: How do we maintain an audit trail so that every bullet in a generated PDF can be traced back to its exact origin in the verified profile, and ultimately to the original master resume?
* **Recruiter-Side Semantic Search**: The Qdrant architecture supports querying *across* candidates, but how do we build an indexing strategy and UI to support recruiters searching for semantic skills across thousands of profiles simultaneously?
