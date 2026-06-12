# Resume Tailor — Architecture Evolution & Devlog

This document traces how the system evolved from a simple resume tailoring script into a structured, evidence-grounded knowledge system. It's meant to explain *why* certain architectural decisions were made, not just what they are.

---

## The Starting Point

The original problem was straightforward: I had a master resume with more content than any single job application needed. Every JD called for a different subset of experiences, and tailoring by hand was repetitive and error-prone.

The first version of the system had a simple flow:

```
Resume → Parse → Analyze JD → Match Experience → Generate Tailored Resume → Export
```

This worked well enough to validate the idea. But building and using it revealed a deeper problem: the challenge wasn't generating a resume. It was **representing resume knowledge in a way that a system could reason about safely**.

---

## Why Treating the Resume as Flat Text Didn't Work

The earliest approach passed the full resume text into an LLM alongside the JD and asked it to produce a tailored version. This created several compounding problems:

- **Context noise.** The master resume is long. Feeding it all to the LLM every time meant the model had to filter relevant from irrelevant content on its own — and it wasn't reliable at this.
- **Hallucination.** Even strong models invented metrics and tools when given too much unstructured context.
- **Factual drift.** Dates and company names got changed. For example, a Neilsoft role dated `07/2023 - 07/2024` came back with incorrect dates in the output.
- **No traceability.** It was impossible to tell why a specific bullet appeared in the output or whether it was grounded in anything from the actual resume.
- **Non-determinism.** Two runs on the same input could produce different results.

The core realization was: **the LLM should not own the facts. The system should.** The LLM's job should be limited to wording, selection, and rewriting — not deciding what is true.

---

## The Experience Bank Idea

To address this, I introduced the concept of an **Experience Bank**: a reusable knowledge base derived from the master resume once, which then becomes the source of truth for all subsequent tailoring.

Instead of feeding the raw resume to the model each time, the flow became:

1. Parse the master resume into structured evidence claims.
2. Store those claims in a queryable bank.
3. For each new JD, retrieve only the relevant evidence from the bank.
4. Assemble the tailored resume from retrieved and verified evidence only.

Early bank storage looked like this:

```
data/experience_bank/<bank_name>/
├── work_experience/
├── projects/
├── capabilities/
├── metrics/
└── metadata/experience_bank_index.json
```

This worked for local development and debugging — the markdown files were human-readable and easy to inspect. But it started showing its limits as soon as I thought about making the system more durable.

---

## Why Local Files Weren't Enough

The file-based approach had a set of problems that would compound in any real deployment:

- **Ephemeral hosting** can delete local files between restarts.
- **Difficult to query.** Finding specific evidence claims required loading and scanning JSON or markdown files.
- **Hard to edit safely.** A chatbot-style edit flow (where a user modifies a bank entry) requires transactional writes — local files don't give you that.
- **Sync fragility.** The bank had three representations: markdown files, a JSON index, and Qdrant points. Keeping these in sync was fragile; any partial failure left the bank in an inconsistent state.
- **No version history.** Rolling back a bad edit was manual.

This made it clear that the storage model needed to be rethought before adding more features on top of it.

---

## The Qdrant Question

At one point I considered putting the full Experience Bank into Qdrant — it already held embeddings for retrieval, so it seemed natural to also use it as the primary store.

The conclusion was: **Qdrant should not be the source of truth.**

Qdrant is excellent at:
- Vector similarity search
- Metadata filtering (e.g., filtering by `bank_folder_name`)
- Returning relevant chunks with low latency

But it's not designed for:
- Structured reads and relational joins
- In-place mutations with consistency guarantees
- Version history and rollback
- Audit trails
- Complex queries across multiple dimensions

Using Qdrant as primary storage would mean working against its design. The right mental model was simpler:

> **Postgres stores the truth. Qdrant indexes it for retrieval.**

This became the foundational storage split for the rest of the architecture.

---

## Why Postgres + JSONB (and Not MongoDB)

Resume data is semi-structured. MongoDB felt like a natural fit at first — the bank's content is document-like, and there's no single rigid schema that covers every resume shape.

But the system also needed things that MongoDB doesn't naturally provide:
- Reliable transactions for bank edits
- Foreign key relationships (evidence → bullet → work entry → bank)
- Joins for traceability (which generated resume used which evidence from which bank)
- Migration support for schema evolution
- Multi-user data isolation (future requirement)

Postgres with JSONB gives the best of both: relational integrity and transactions where structure matters, with flexible document storage via JSONB for semi-structured fields like `metadata`, `tools`, `skills`, and `evidence_ids`.

The initial table plan was:

```
banks
kb_records
evidence_claims
versions
traceability
task_runs
```

This worked, but a deeper realization about the resume's natural structure led to a better model.

---

## The Resume Is a Tree

The most important architectural insight was recognizing that a resume is inherently hierarchical:

```
Resume Root
├── Summary
│   └── Content
├── Experience
│   └── Role / Company / Dates
│       ├── Bullet
│       └── Bullet
├── Projects
│   └── Project Name / Stack
│       ├── Bullet
│       └── Bullet
├── Skills
│   └── Category → Skills
└── Education
    └── Institution / Degree / Dates
```

Representing this as flat, purpose-specific tables (`experiences`, `projects`, `bullets`, `skills`) creates a schema that is rigid and breaks down when handling custom sections, unusual resume structures, or future section types.

Instead, the system uses a **generic tree model**:

- `resumes` — one row per bank/resume
- `resume_nodes` — one row per node, with `node_type`, `parent_id`, `position`, and a JSONB `metadata` column

Every element in the resume — a section, an experience entry, a bullet, an education block — is a `resume_node`. The `node_type` field captures structural role (section, item, detail). The `metadata` JSONB field captures semantic content: company name, dates, role title, source text, evidence IDs, and so on.

The key design rule:

> **`node_type` = structural role. `metadata` = semantic meaning.**

For example:

```
node_type: item
metadata.semantic_role: experience_item
metadata.company: Neilsoft
metadata.role_title: AI/ML Engineer
metadata.start_date: 07/2023
metadata.end_date: 07/2024

node_type: detail
metadata.semantic_role: bullet
metadata.searchable: true
metadata.source_text: "Designed modular AI workflows..."
metadata.evidence_ids: ["ev_001", "ev_002"]
```

This structure supports operations that would be awkward with a fixed schema: inserting custom sections, moving nodes, reordering children, retrieving a full hierarchy, reconstructing ancestor context for retrieval, and adding future node types without migrations.

Most importantly, it keeps factual metadata (company, dates, role) in Postgres, separate from the LLM entirely. The assembler reads these fields directly from the database and copies them into the output verbatim — the model never touches them.

---

## Example Resume Tree (Actual Resume)

```
Resume Root
├── Summary
│   └── summary_bullet_1
├── Experience
│   ├── NDSoftTech Solutions — Intern
│   ├── Freelancer — AI Engineer
│   └── Neilsoft — AI/ML Engineer
├── Projects
│   ├── Math Mentor AI
│   ├── Offline Voice-to-Voice AI Assistant
│   └── Warehouse Parcel Monitoring System
├── Skills
│   ├── Programming & Frameworks
│   ├── ML & Computer Vision
│   ├── Generative AI & LLMs
│   └── Deployment & Infrastructure
└── Education
    └── [Institution]
```

Each node under Experience and Projects has child `detail` nodes for bullets, and each `item` node stores its factual metadata in JSONB.

---

## Migration Strategy and What Went Wrong

Attempting to migrate the full system in one pass failed. Too many things changed at once, and bugs were hard to isolate.

The solution was to phase the migration:

| Phase | Work |
|---|---|
| 1 | Postgres + SQLAlchemy async + Alembic + base schema |
| 2 | `ResumeTreeService` CRUD: insert/update/delete/move/reorder/retrieve |
| 3 | Bank creation maps to Postgres resume tree |
| 4 | Qdrant indexing and retrieval from `resume_nodes` |
| 5 | Tailoring reads from Postgres tree + Qdrant retrieval |

Phase-by-phase isolation made bugs much easier to catch.

### Phase 5 Bug: Empty Tailored Resume

After completing Phase 5, the tailored resume output was empty across all sections:

```
SUMMARY: (empty)
EXPERIENCE: (empty)
PROJECTS: (empty)
SKILLS: Unclear from resume
EDUCATION: Unclear from resume
```

The root cause: Postgres had all the `resume_nodes` correctly, but Qdrant had zero indexed points for that resume. The tailoring flow started with a Qdrant search, got zero results, and produced an empty context — which the assembler dutifully turned into an empty resume.

```
JD → embed → Qdrant search → 0 node_ids → empty context → empty resume
```

The fix path: verify that searchable nodes are being indexed at bank creation time, add a debug endpoint to inspect `qdrant_points_count`, retrieve `node_ids` from a known-good query, and trace through the hierarchy reconstruction to confirm context was being built correctly.

This bug made clear that **retrieval pipeline observability is not optional**. In a system where an empty retrieval silently produces an empty output, you need explicit checks at the boundary between Postgres and Qdrant.

---

## Hierarchy-First Interpretation

One open design question was whether `node_type` should be a fixed enum or a flexible string. The conclusion was to keep it flexible, but to derive semantic meaning from the tree structure rather than the type value alone.

The interpretation rules are position-based:
- A node under the Experience section with child `detail` nodes → treat as an experience item
- A node under the Projects section with child `detail` nodes → treat as a project item
- A `detail` node with `metadata.searchable = true` → index its embedding in Qdrant

This avoids the need for a rigid type hierarchy while still allowing the assembler and retriever to interpret nodes correctly. New section types can be added without schema changes.

---

## Final Tailoring Flow (Post-Migration)

```
JD text
→ embed JD
→ Qdrant search, filtered by resume_id
→ retrieve matching node_ids
→ fetch matched nodes from Postgres
→ fetch ancestor nodes from Postgres (for hierarchy context)
→ reconstruct context: Section → Item → Details
→ LLM selects/rewrites content
→ deterministic renderer fills factual metadata from Postgres
→ validation: no unsupported claims introduced
→ store generated resume + traceability
```

The LLM does not generate company names, dates, titles, or locations. Those are read from `metadata` in Postgres and copied into the output directly.

---

## LaTeX Rendering Bug

After the tailoring pipeline was working, a formatting bug appeared in the generated output:

```latex
\resumeItem{\text{Designed modular AI workflows...}}
```

This is invalid in a standard LaTeX resume context. `\text{}` is a math-mode command and doesn't belong here. The expected output was:

```latex
\resumeItem{Designed modular AI workflows...}
```

Fix direction: strip accidental `\text{}` wrappers from generated bullet content, keep bullets as plain LaTeX-safe text, and add tests that validate `\resumeItem{}` formatting directly.

---

## Current Migration State

As of the last inspection, the core runtime path is migrated:

**Done:**
- FastAPI bank and tailoring paths read from the Postgres resume tree
- Qdrant indexes `resume_nodes` and supports `resume_id`-scoped retrieval
- Tailoring workflow builds context from the tree and assembles output deterministically

**Still present (cleanup pending):**
- Old Streamlit UI
- Legacy file-based Experience Bank generator
- Markdown-first bank editing utilities
- Old chunk-based RAG using `bank_folder_name` scoping
- `banks_registry.json` and `data/experience_bank/` directory structure

The cleanup phases remaining:
1. Remove the Streamlit product UI
2. Remove legacy file-based bank runtime paths
3. Replace bank editing with tree-node editing via the API
4. Update docs, tests, and Docker config for the new architecture

---

## The Recruiter-Side Extension

Building this system exposed a second problem: most ATS systems are keyword-heavy and context-poor. A strong candidate with relevant experience can be rejected because their resume doesn't use exact keyword matches.

Since the system already represents resumes as structured semantic trees, the same infrastructure could support recruiter-side candidate search:

- Ingest a batch of resume PDFs
- Parse each into a `resume_nodes` tree
- Index semantic nodes in Qdrant
- Let recruiters query in natural language: *"candidates with production-grade RAG experience"*, *"engineers who've deployed offline AI systems"*, etc.
- Return ranked candidates with matching evidence snippets, not just scores

This is not keyword matching against PDF text. It's **structured professional knowledge retrieval** — the query matches against evidence claims extracted from each candidate's resume tree, with ancestor context providing hierarchical grounding.

The key insight is that the architecture built for tailoring (tree storage + semantic retrieval + evidence grounding) applies equally well to search. The same `resume_nodes` schema, the same Qdrant index, and the same retrieval logic can serve both workflows.

---

## Key Engineering Lessons

1. **LLMs should not own factual truth.** Facts live in the data store; the model reasons over them.
2. **Resume is not flat text.** It's a hierarchical knowledge structure, and treating it as one unlocks safe, structured operations.
3. **Qdrant is a retrieval layer, not a database.** Using it as primary storage works against its design.
4. **Tree architecture is more durable than purpose-specific tables.** It handles custom sections, future node types, and structural queries without schema migrations.
5. **Migrations must be phased.** Attempting a full-system migration in one pass makes bugs hard to isolate.
6. **Retrieval pipeline observability is essential.** Silent empty retrievals produce silently empty outputs. You need explicit checks at every boundary.
7. **Traceability is a trust mechanism.** Knowing which bullet came from which evidence claim is what makes the system auditable and safe to iterate on.
8. **Context quality matters more than prompt complexity.** A well-structured context with relevant nodes beats a long prompt with the full resume.
9. **The strongest part of the system is the data model, not the LLM.** The tree + Postgres + Qdrant split is what makes the generation safe, not the prompts.
10. **Production storage architecture decisions compound early.** Making them after the system is built means migration; making them at the start costs almost nothing extra.
