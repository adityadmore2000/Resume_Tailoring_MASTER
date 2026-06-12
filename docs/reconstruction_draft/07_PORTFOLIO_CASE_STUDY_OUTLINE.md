# Engineering Case Study Outline

This outline is designed to be easily converted into a portfolio-ready website case study, intended for engineering managers and technical recruiters.

## Part 1: What I Built

**Recruiter-Friendly Overview**
* A one-sentence summary: "An automated resume tailoring engine that strictly isolates factual data from LLM generation to prevent hallucinations."

**The Problem**
* Tailoring resumes manually is tedious.
* Passing a whole resume to an LLM causes the model to drop important details, hallucinate dates, and invent job titles.

**Why the Problem Is Hard**
* LLMs are probabilistic, but resumes require deterministic truth. Factual drift on a resume immediately disqualifies a candidate.

**Architecture Overview**
* Explain the separation of concerns:
  * Postgres stores the facts (dates, titles, company names).
  * Qdrant indexes the searchable bullet points.
  * The LLM is only allowed to touch the wording of the bullet points.
* *Recommended Diagram: Current High-Level Architecture (from `03_SYSTEM_DESIGN.md`).*

**Main Components**
* **The Experience Bank**: Parsing the master resume into a hierarchical database tree (`resume_nodes`).
* **Semantic Retrieval**: Using Qdrant to find the exact bullets that match a target Job Description.
* **The Verifier Pipeline**: A deterministic layer between the LLM and the final output that blocks LaTeX corruption, fake metrics, and tool hallucinations.
* *Recommended Diagram: JD-Tailoring Flow or Verifier Pipeline (from `03_SYSTEM_DESIGN.md`).*

**Reliability Decisions**
* Why I chose Postgres JSONB + Adjacency List over a NoSQL document store (transactions and hierarchy reconstruction).
* Why I chose a `tree_renderer` over regex-based span-patching for LaTeX.

**Real Bugs and Lessons**
* *The Empty Context Bug*: How an empty Qdrant retrieval silently generated an empty resume, teaching me about boundary observability.
* *The Math-Mode Bug*: How the LLM injected `\text{}` into bullets, breaking LaTeX compilation, which led to the deterministic plain-text verifier.

---

## Part 2: What I Learned and How I Would Evolve It

**Current Limitations**
* The current pipeline works beautifully for LaTeX and plain-text resumes. It does not yet solve arbitrary PDF parsing.

**The Epiphany: Resumes are Visual Documents**
* Explain why linear text parsing fails on PDFs. A raw resume uses spatial cues (two columns, right-aligned dates, sidebars) to communicate semantic meaning. Shredding that visual context destroys the data.

**Future Direction: The Verified Career Profile**
* How arbitrary resume ingestion requires a shift from "direct parsing" to a "human-in-the-loop verification" platform.
* *Recommended Diagram: Future High-Level Architecture (from `05_FUTURE_DIRECTION.md`).*

**The Evolution of the Design**
* Moving from direct LLM manipulation, to a local Experience Bank, to a Postgres/Qdrant split, to the future layout-aware verified profile.
* *Recommended Diagram: Architecture Evolution Timeline (from `01_DEVLOG.md`).*

**Interview Walkthrough Prompts**
* "If you'd like, I can walk you through how the deterministic verifier catches fabricated metrics."
* "I can draw out why the adjacency-list tree model in Postgres solved our context-reconstruction problem."
