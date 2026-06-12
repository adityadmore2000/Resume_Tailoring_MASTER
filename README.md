# Resume Tailor

Resume Tailor is a full-stack, locally-run AI tool that rewrites your resume to match a specific job description. You provide your existing resume and a job posting; the system parses your experience into a structured bank, retrieves the most relevant content via semantic search, and generates a LaTeX-compiled PDF resume targeted at that role.

The project is split across two independently versioned repositories — a Next.js frontend and a FastAPI backend — coordinated by this umbrella repository, which serves as the main documentation entry point.

---

## Why This Project Exists

Manually adapting a resume for each job posting is tedious and inconsistent. Most people either submit the same generic resume everywhere or spend hours rewriting by hand, with no systematic way to know which of their past experiences are most relevant to a given role.

Resume Tailor automates that retrieval and rewriting loop. Your experience is stored once as a structured bank; for each new application, the system queries it semantically, scores and rewrites the most relevant items with an LLM, and assembles a properly formatted LaTeX document — producing a role-targeted resume without starting from scratch each time.

---

## Core Capabilities

- **Resume ingestion** — upload or paste an existing resume (plain text or LaTeX); the backend parses it into a tree of structured experience items
- **Experience bank management** — named banks stored in Postgres; each bank can be previewed at the item level and reused across multiple tailoring runs
- **Semantic retrieval** — Qdrant vector search finds the experience chunks most relevant to a given job description
- **LLM-powered rewriting** — retrieved items are scored and rewritten by an LLM (Ollama, OpenAI, or any OpenAI-compatible endpoint)
- **LaTeX generation and PDF compilation** — the backend assembles a `.tex` document and compiles it via `latexmk` / `pdflatex`
- **Multiple export formats** — PDF, LaTeX, Markdown, and plain text
- **In-browser LaTeX editing** — Monaco editor for post-generation edits with on-demand recompile
- **Traceability view** — see which source experience items influenced each section of the generated resume
- **Async progress tracking** — long-running tailoring jobs return a `task_id`; the frontend polls for live status
- **Provider-agnostic LLM layer** — swap between Ollama, OpenAI, or any OpenAI-compatible endpoint via environment variables
- **One-command Docker stack** — backend, frontend, Qdrant, and Ollama launch together via `docker compose`

> **Note:** PDF compilation requires a LaTeX distribution (`latexmk` / `pdflatex`) in the backend environment. Without it, `.tex`, `.md`, and `.txt` exports still work, but PDF endpoints will fail. The `PUT /api/settings` endpoint currently returns a restart-required response — LLM provider changes require a manual backend restart.

---

## Repository Map

| Path | Type | Responsibility |
| --- | --- | --- |
| `resume-tailor-backend/` | Git submodule | FastAPI REST API — AI/RAG pipeline, Qdrant vector search, Postgres persistence, LaTeX/PDF generation |
| `resume-tailor-frontend/` | Git submodule | Next.js UI — experience bank management, tailoring workflow, Monaco editor, settings, docs |
| `docs/` | Documentation | Project-level documentation and drafts |
| `DEVLOG.md` | Project log | Chronological record of design decisions, experiments, and progress |

---

## Architecture

```mermaid
flowchart LR
    User -->|Pastes resume + JD| Frontend
    Frontend -->|POST /api/banks| Backend
    Frontend -->|POST /api/tailor| Backend
    Backend -->|Embeds & stores chunks| Qdrant[(Qdrant\nvector store)]
    Backend -->|Stores bank metadata| Postgres[(Postgres)]
    Backend -->|Streams task progress| Frontend
    Backend -->|LLM calls| LLM[LLM Provider\nOllama / OpenAI]
    Backend -->|Compiles .tex| LaTeX[LaTeX compiler\nlatexmk / pdflatex]
    Backend -->|Returns PDF / LaTeX / Markdown| Frontend
    Frontend -->|Renders result| User
```

End-to-end flow:

1. **Create an Experience Bank** — the user uploads or pastes their resume. The backend parses it into a tree of experience items, embeds the chunks, and stores them in Qdrant and Postgres.
2. **Tailor a Resume** — the user selects a bank and pastes a job description. The backend analyzes the JD, retrieves the most relevant experience chunks from Qdrant, rewrites and scores them with an LLM, and assembles a LaTeX document.
3. **Long-running progress** — tailoring is async; the backend returns a `task_id` and the frontend polls `GET /api/tasks/{task_id}/progress` for live status.
4. **Output** — the backend compiles the `.tex` to a PDF (when a LaTeX compiler is available) and also exposes the raw LaTeX, Markdown, and plain-text versions.
5. **Edit and recompile** — the user can edit the generated LaTeX in the frontend's Monaco editor and trigger a recompile.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS, TanStack Query, Radix UI, Monaco Editor, Zod |
| Backend | FastAPI, Python 3, Uvicorn, SQLAlchemy (async), Alembic, Pydantic v2 |
| Vector store | Qdrant |
| Database | PostgreSQL (via asyncpg) |
| LLM / embeddings | Ollama (`llama3.1:8b` + `nomic-embed-text` by default), OpenAI, or any OpenAI-compatible endpoint |
| PDF generation | LaTeX (`latexmk` / `pdflatex`) |
| Containerization | Docker, Docker Compose |

---

## Prerequisites

**Mandatory for Docker Compose path:**
- Docker and Docker Compose

**Mandatory for manual setup:**
- Python 3.11+
- Node.js 20+ and npm
- A running PostgreSQL instance
- A running Qdrant instance

**Optional:**
- A LaTeX distribution (`texlive-full` or equivalent) for PDF compilation
- [Ollama](https://ollama.com) running locally, or an OpenAI API key

---

## Clone the Complete Project

```bash
git clone --recurse-submodules <RESUME_TAILORING_MASTER_GITHUB_URL>
cd Resume_tailoring
```

If you have already cloned the umbrella repository without submodules:

```bash
git submodule update --init --recursive
```

---

## Local Setup

### Option A — Docker Compose (recommended)

Runs the full stack (frontend, backend, Qdrant, Ollama) with a single command.

```bash
cd resume-tailor-backend
docker compose up --build
```

On first run, pull the default Ollama models:

```bash
docker exec -it <ollama-container-name> ollama pull llama3.1:8b
docker exec -it <ollama-container-name> ollama pull nomic-embed-text
```

| Service | URL |
| --- | --- |
| Frontend | http://localhost:3000 |
| Backend API | http://localhost:8000 |
| Qdrant | http://localhost:6333 |
| Ollama | http://localhost:11434 |

---

### Option B — Manual setup

#### 1. Backend

```bash
cd resume-tailor-backend

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

Start Qdrant (if not already running):

```bash
docker run -p 6333:6333 qdrant/qdrant:latest
```

Run database migrations (skip if `AUTO_MIGRATE=true` is set in `.env`):

```bash
alembic upgrade head
```

Start the backend:

```bash
uvicorn app.main:app --reload --port 8000
```

#### 2. Frontend

```bash
cd resume-tailor-frontend
npm install
```

Create `.env.local`:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
```

Start the frontend:

```bash
npm run dev
```

#### 3. End-to-end verification

Open [http://localhost:3000](http://localhost:3000) in your browser.

Confirm the backend is healthy:

```bash
curl http://localhost:8000/api/health
```

The backend fails fast with a clear error if Qdrant is unreachable — check that service first if startup fails.

API docs are available at [http://localhost:8000/api/docs](http://localhost:8000/api/docs).

---

## Environment Variables

### `resume-tailor-backend`

| Variable | Required | Purpose | Safe Example |
| --- | --- | --- | --- |
| `DATABASE_URL` | Yes | Postgres connection DSN | `postgresql+asyncpg://postgres:postgres@localhost:5432/resumedb` |
| `QDRANT_URL` | Yes | Qdrant instance URL | `http://localhost:6333` |
| `FRONTEND_URL` | No | CORS allowlist origin | `http://localhost:3000` |
| `QDRANT_COLLECTION` | No | Base collection name | `resume_tailor_chunks` |
| `QDRANT_RESUME_NODES_COLLECTION` | No | Explicit override for resume_nodes collection | *(derived from `QDRANT_COLLECTION` by default)* |
| `AUTO_MIGRATE` | No | Run Alembic migrations on startup | `true` |
| `LLM_PROVIDER` | No | LLM backend to use | `ollama` \| `openai` \| `openai_compatible` |
| `OLLAMA_HOST` | No | Ollama server URL | `http://localhost:11434` |
| `OLLAMA_MODEL` | No | Ollama chat model | `llama3.1:8b` |
| `OLLAMA_EMBED_MODEL` | No | Ollama embedding model | `nomic-embed-text` |
| `OPENAI_API_KEY` | No | OpenAI API key (when `LLM_PROVIDER=openai`) | *(secret — do not commit)* |
| `OPENAI_MODEL` | No | OpenAI chat model | `gpt-4o` |
| `OPENAI_EMBED_MODEL` | No | OpenAI embedding model | `text-embedding-3-small` |
| `OPENAI_COMPATIBLE_BASE_URL` | No | Base URL for OpenAI-compatible provider | *(provider URL)* |
| `OPENAI_COMPATIBLE_API_KEY` | No | API key for OpenAI-compatible provider | *(secret — do not commit)* |
| `OPENAI_COMPATIBLE_MODEL` | No | Chat model for OpenAI-compatible provider | *(model name)* |
| `OPENAI_COMPATIBLE_EMBED_MODEL` | No | Embedding model for OpenAI-compatible provider | *(model name)* |
| `EXPORT_KB_TO_FILES` | No | Export Postgres data to local snapshot files | `false` |

### `resume-tailor-frontend`

| Variable | Required | Purpose | Safe Example |
| --- | --- | --- | --- |
| `NEXT_PUBLIC_API_BASE_URL` | No | Backend API base URL | `http://localhost:8000` |

---

## How to Use the Application

1. **Open** [http://localhost:3000](http://localhost:3000).
2. **Create an Experience Bank** — navigate to `/banks/create`, paste or upload your existing resume, and submit. The backend parses it into a structured bank and stores it in Postgres and Qdrant.
3. **Tailor a Resume** — navigate to `/tailor`, select your bank, paste a job description, and submit. The backend retrieves relevant experience chunks, rewrites them with an LLM, and assembles a LaTeX document. A live progress panel tracks the async job.
4. **Review the output** — once complete, the result page shows the tailored resume as PDF (if LaTeX is available), with options to download or view in LaTeX, Markdown, or plain text formats.
5. **Edit and recompile** — use the Monaco editor to tweak the generated LaTeX directly and trigger a recompile from the UI.
6. **Check traceability** — the traceability view shows which source experience items from your bank influenced each section.

---

## API Overview

| Group | Endpoint | Notes |
| --- | --- | --- |
| Health | `GET /api/health` | Readiness check |
| Banks | `GET /api/banks` | List all experience banks |
| Banks | `POST /api/banks` | Create a new bank from resume input |
| Banks | `GET /api/banks/{bank_name}/tree` | Get bank as experience tree |
| Banks | `GET /api/banks/{bank_name}/items` | Get flat list of bank items |
| Tailoring | `POST /api/tailor` | Start async tailoring job |
| Tasks | `GET /api/tasks/{task_id}/progress` | Poll job progress |
| Resumes | `GET /api/resumes/{resume_id}` | Get resume metadata |
| Resumes | `GET /api/resumes/{resume_id}/latex` | Get generated LaTeX source |
| Resumes | `PUT /api/resumes/{resume_id}/latex` | Save edited LaTeX |
| Resumes | `POST /api/resumes/{resume_id}/compile` | Trigger LaTeX compilation |
| Resumes | `GET /api/resumes/{resume_id}/pdf` | Get compiled PDF |
| Resumes | `GET /api/resumes/{resume_id}/markdown` | Get Markdown version |
| Resumes | `GET /api/resumes/{resume_id}/text` | Get plain text version |
| Resumes | `GET /api/resumes/{resume_id}/traceability` | Get source traceability map |
| Settings | `GET /api/settings` | Get current LLM config |
| Settings | `POST /api/settings/test-llm` | Test LLM connectivity |
| Settings | `POST /api/settings/test-embeddings` | Test embedding connectivity |
| Docs | `GET /api/docs` | List documentation pages |
| Docs | `GET /api/docs/{slug}` | Get documentation page |

Full interactive docs: [http://localhost:8000/api/docs](http://localhost:8000/api/docs)

---

## Testing

| Repository | Command | Notes |
| --- | --- | --- |
| `resume-tailor-backend` | `pytest` | Run from the backend directory with the venv active |

---

## Development Workflow

Changes must be committed inside the relevant child repository first, then the umbrella repository's submodule pointer is updated separately.

```bash
# 1. Make changes inside the child repository
cd resume-tailor-backend     # or resume-tailor-frontend
git add <changed-files>
git commit -m "feat: your meaningful change description"
git push

# 2. Update the umbrella repository's submodule pointer
cd ..
git add resume-tailor-backend
git commit -m "chore: update resume-tailor-backend revision"
git push
```

The child-repository commit and the umbrella-repository pointer update are always two separate commits. The umbrella repository stores a pointer (a specific commit SHA) to each submodule — it does not track file changes inside them directly.

When working across both repos simultaneously, commit and push the child repo first, then update the umbrella pointer.

---

## Current Limitations

- **PDF compilation** requires `latexmk` or `pdflatex` in the backend environment. Without it, `.tex`, `.md`, and `.txt` exports work but PDF endpoints fail.
- **LLM provider settings** (`PUT /api/settings`) return a restart-required response; runtime provider switching is not yet implemented.
- **Lottie animation assets** (`public/assets/loading.dotlottie`, `public/assets/no-data.dotlottie`) are not included in the frontend repository. Loading and empty-state animations degrade gracefully without them.
- Both child repositories are currently on feature branches locally; the submodule pointers track the `main` branch on each remote. Merge feature branches to `main` and update submodule pointers to surface those changes here.

---

## Documentation Map

| Document | Description |
| --- | --- |
| [`DEVLOG.md`](./DEVLOG.md) | Chronological project log — design decisions, experiments, pivots |
| [`docs/`](./docs/) | Project-level documentation and drafts |
| [http://localhost:8000/api/docs](http://localhost:8000/api/docs) | Backend OpenAPI interactive docs (when running locally) |

---

## Related Repositories

| Repository | GitHub URL |
| --- | --- |
| `resume-tailor-backend` | `git@github-adi:adityadmore2000/Resume_tailoring_workflow.git` |
| `resume-tailor-frontend` | `git@github-adi:adityadmore2000/Resume_tailoring_workflow_Frontend.git` |

---

## License

License information has not yet been added.
