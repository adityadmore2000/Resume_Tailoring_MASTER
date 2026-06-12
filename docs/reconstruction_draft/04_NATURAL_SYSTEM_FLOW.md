# Natural System Flow

This document breaks down the product workflows in simple, non-technical language. It separates what the system actually does today from what it aspires to do in the future.

---

## Current Implemented Flow

This is the workflow currently supported by the repository, processing LaTeX or plain-text master resumes.

| Step | User Action | System Responsibility | Output |
| ---- | ----------- | --------------------- | ------ |
| **1. Resume Upload** | Uploads a `.tex` or `.txt` master resume file via the UI. | Parses text, categorizes it into sections (Experience, Projects, etc.), and stores it as a structured tree in the database. | A saved "Experience Bank" ready for tailoring. |
| **2. Indexing** | (None) | Embeds the individual bullet points and saves them to a semantic search index (Qdrant). | Searchable resume bullets. |
| **3. JD Submission** | Pastes a Job Description (JD) and selects an Experience Bank. | Analyzes the JD to extract key skills and role focus. | A list of target keywords. |
| **4. Evidence Retrieval**| (None) | Searches the index to find the resume bullets that best match the JD's requirements. | A short-list of relevant bullets. |
| **5. Rewriting** | (None) | Asks the AI to rewrite the relevant bullets to better highlight the JD's keywords. The AI is strictly prevented from touching company names or dates. | Candidate rewritten bullets. |
| **6. Verification** | (None) | Runs automated checks to ensure the AI didn't invent tools, fake numbers, or break formatting. Drops bad rewrites. | Safe, verified bullets. |
| **7. Composition** | (None) | Assembles the final resume from the database facts and the verified bullets, then compiles it. | A final PDF and LaTeX source file. |
| **8. Export** | Clicks download. | Serves the PDF. | Downloaded tailored resume. |

---

## Future Desired Flow

This is the roadmap direction. It relies on a "Verified Career Profile Platform" handling arbitrary PDFs with a human-in-the-loop verification step.

| Step | User Action | System Responsibility | Output |
| ---- | ----------- | --------------------- | ------ |
| **1. PDF Upload** | Uploads any visual PDF resume. | Performs layout-aware extraction, identifying columns, sidebars, and visual blocks. | A draft profile of extracted fields with confidence scores. |
| **2. Verification** | Reviews the draft profile side-by-side with the original PDF. Corrects mistakes. | Flags low-confidence extraction. Saves the user's manual corrections. | A **Verified Career Profile**. |
| **3. JD Submission** | Pastes a JD and selects their verified profile. | Analyzes the JD. | Target keywords. |
| **4. Retrieval** | (None) | Searches the verified profile for relevant evidence blocks. | Relevant career evidence. |
| **5. Constrained Rewrite**| (None) | Rewrites the evidence blocks safely based on the JD. | Tailored content. |
| **6. Composition** | (None) | Generates a specific resume layout (e.g., standard one-column) from the verified profile facts and the tailored content. | A draft PDF. |
| **7. User Review** | Reviews the generated PDF and tweaks wording if desired. | Provides an interactive editing interface. Recompiles on the fly. | Finalized tailoring. |
| **8. Export** | Approves and downloads. | Serves the PDF. | Downloaded tailored resume. |
