# S.P.A.R.K. Intelligence Engine

**Semantic Processing & Relational Knowledge for Forensic Investigation**

S.P.A.R.K. is a local investigation-support prototype that turns uploaded evidence into searchable text, extracted entities and relationships, an interactive radial link graph, and document-grounded Q&A powered by a local Ollama model.

The current implementation uses a React + Vite dashboard, a FastAPI backend, PostgreSQL (SQLAlchemy), Tesseract OCR, ChromaDB vector retrieval, and Ollama (`llama3.2`).

## Implemented features

- **Evidence ingestion:** extracts text from `.txt` (UTF-8), text-based `.pdf` (`pypdf`), and `.docx` (`python-docx`) files, and routes all other file types (such as PNG/JPG/JPEG images) through Pillow + Tesseract OCR (`pytesseract`).
- **Entity and relationship extraction:** sends extracted text synchronously to Ollama (`llama3.2`, JSON mode) to identify `person`, `organization`, `location`, and `phone` entities, risk labels, and directed relationships, storing them in PostgreSQL.
- **Entity registry:** lists extracted entities for the active case with model-assigned risk labels and a slide-out inspector panel.
- **Link analysis:** renders cases, evidence, notes, entities, and extracted relationships in a custom SVG + HTML radial layout with search, pan, zoom, and node/edge inspection.
- **Evidence assistant (vector RAG):** lazily upserts each evidence item's full extracted text into a per-case ChromaDB collection on chat requests, retrieves the top 3 matching documents, and passes them to Ollama (`llama3.2`) for Q&A.
- **Investigation notes:** creates and lists case-specific notes stored in PostgreSQL (with client-side quick tags).

## Architecture

```text
React / Vite dashboard (frontend/)
        |
        v
FastAPI REST API (backend/)
        |
        +-- PostgreSQL (SQLAlchemy): cases, evidences, notes, entities, relationships
        +-- pypdf / python-docx / Pillow + pytesseract: text & OCR extraction
        +-- Ollama (llama3.2): JSON entity/relationship extraction & chat answers
        +-- ChromaDB (./chroma_db): per-case document embeddings & top-3 vector retrieval
```

All orchestration is handled directly inside FastAPI route handlers (`main.py`, `chat.py`, `graph.py`). Graph payloads are assembled on demand from PostgreSQL records. The AI assistant uses flat document-level vector retrieval from ChromaDB and does **not** query extracted entities or relationships.

## Technology stack

| Layer | Technologies actually used in code |
| --- | --- |
| Frontend | React 18, Vite 6, Tailwind CSS 4, Lucide React, Axios, custom SVG/HTML link graph |
| Backend API | Python, FastAPI, Pydantic v2, Uvicorn |
| Database | PostgreSQL, SQLAlchemy, psycopg2-binary |
| Retrieval | ChromaDB (persistent local store) |
| Local AI | Ollama (`llama3.2`) via HTTP `requests` |
| Document & OCR processing | pypdf, python-docx, Pillow, pytesseract, Tesseract OCR |

> **Note on unused dependencies:** `frontend/package.json` also lists `react-force-graph-2d` and `react-router-dom`, and `backend/main.py` retains an unused regex `extract_entities` helper. None of these are wired into the active application flow.

## Local setup

### Prerequisites

- Python 3.11 or 3.12 (recommended for dependency compatibility; no version is pinned).
- Node.js 20.19+ and npm.
- PostgreSQL running locally.
- Ollama running locally at `http://localhost:11434`.
- Tesseract OCR installed and available on `PATH` for image ingestion (`pytesseract` alone is not enough).

### 1. Install backend dependencies

```bash
python3.12 -m venv .venv
source .venv/bin/activate   # PowerShell: .\.venv\Scripts\Activate.ps1
pip install -r backend/requirements.txt
```

### 2. Configure PostgreSQL

Create the database:

```bash
psql -U postgres -h localhost -c "CREATE DATABASE spark_db;"
```

Update `SQLALCHEMY_DATABASE_URL` in [`backend/database.py`](backend/database.py) to match your local credentials. Configuration is hardcoded (`.env` files are not loaded). Tables are created automatically on backend startup; there are no schema migrations.

### 3. Prepare the local model

```bash
ollama pull llama3.2
ollama serve   # if the background service is not already running
```

Both [`backend/extraction.py`](backend/extraction.py) and [`backend/chat.py`](backend/chat.py) call `http://localhost:11434/api/generate` with model `llama3.2`. ChromaDB may download its default embedding model on the first assistant query.

### 4. Start the backend

Run from `backend/` because imports are module-local:

```bash
cd backend
../.venv/bin/python -m uvicorn main:app --reload --port 8000
```

Interactive API docs: [http://localhost:8000/docs](http://localhost:8000/docs)

### 5. Start the frontend

In a separate terminal:

```bash
cd frontend
npm install --legacy-peer-deps
npm run dev
```

`--legacy-peer-deps` avoids a peer dependency mismatch between `eslint-plugin-react-hooks@5.2.0` (`eslint <= 9`) and `eslint@^10.10.0` in `frontend/package.json`.

Open the URL printed by Vite (typically [http://localhost:5173](http://localhost:5173)). The dashboard calls `http://localhost:8000/api/v1` directly (configured in [`frontend/src/api.js`](frontend/src/api.js)).

## Using the dashboard

1. Open the app with PostgreSQL, FastAPI, and Ollama running. It automatically creates a new case named **Live Session**.
2. Open **Evidence Pipeline** and upload a TXT, PDF, DOCX, PNG, JPG, or JPEG file.
3. Wait for text extraction and synchronous Ollama entity extraction to complete.
4. Review extracted records in **Entity Registry** and **Link Analysis**.
5. Save case notes in **Case Notes**.
6. Ask questions about uploaded evidence in **AI Assistant**.

The active case ID lives only in browser memory. Reloading starts a new case; previous records remain in PostgreSQL and are accessible via the API.

## API reference

All routes use the `/api/v1` prefix. Case IDs are UUIDs.

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/cases/` | Create a case (`title`, optional `description`) |
| `GET` | `/cases/` | List cases (`skip`, `limit`) |
| `POST` | `/cases/{case_id}/evidence/` | Upload multipart form data (`file`) and trigger extraction |
| `GET` | `/cases/{case_id}/evidence/` | List evidence items and extracted text |
| `GET` | `/cases/{case_id}/registry/` | List extracted entities |
| `GET` | `/cases/{case_id}/graph/` | Return graph `nodes` and `links` built from PostgreSQL |
| `POST` | `/cases/{case_id}/notes/` | Create a note (`content`) |
| `GET` | `/cases/{case_id}/notes/` | List saved notes |
| `POST` | `/cases/{case_id}/chat/` | Run ChromaDB top-3 vector lookup + Ollama Q&A (`prompt`) |

## Project structure

```text
SPARK-Intelligence-Engine/
|-- backend/
|   |-- main.py              # FastAPI app, CORS, routes, evidence ingestion
|   |-- database.py          # PostgreSQL engine and session dependency
|   |-- models.py            # SQLAlchemy models (Case, Evidence, Note, Entity, Relationship)
|   |-- schemas.py           # Pydantic request/response schemas
|   |-- extraction.py        # Ollama JSON entity & relationship extraction
|   |-- ocr.py               # Pillow + pytesseract OCR helper
|   |-- chat.py              # Lazy ChromaDB upsert/query + Ollama Q&A
|   |-- graph.py             # Graph payload builder from PostgreSQL
|   `-- requirements.txt
|-- frontend/
|   |-- src/
|   |   |-- App.jsx          # Dashboard shell, navigation state, session init
|   |   |-- api.js           # Axios API client
|   |   `-- components/      # Views (Overview, Pipeline, Registry, Graph, Timeline, Notes, Assistant)
|   |-- package.json
|   |-- package-lock.json
|   `-- vite.config.js
`-- README.md
```

When started from `backend/`, ChromaDB persists data under `backend/chroma_db/`.

## Development checks

From `frontend/`:

```bash
npm run lint
npm run build
npm run preview
```

There is no automated test suite in this repository yet.

## Current limitations

- **Placeholder views/controls:** Overview metrics, global search (`⌘K`), and the export dialog are placeholders. **Timeline** calls `GET /api/v1/cases/{case_id}/timeline/`, which is not implemented in the backend and falls back to an empty list.
- **Client-only note actions:** pinning and deleting notes only update React state and are not persisted to PostgreSQL.
- **File storage:** uploaded binaries are not saved to disk; `file_path` is stored as a placeholder `/storage/<filename>` string.
- **PDF OCR:** only text-layer PDFs are parsed; scanned PDFs are not automatically routed through Tesseract OCR.
- **Extraction & error handling:** extraction runs synchronously during upload (120s timeout) and silently logs/rolls back on failure, so uploads can succeed with an empty registry. Chat falls back to `"System Error: Llama 3.2 offline"` on any exception (30s timeout).
- **Entity quality & grounding:** entities are not deduplicated across uploads, and neither entities nor assistant answers include source document IDs, text spans, or structured citations. Risk labels and answers are model-generated and require human review.
- **Security:** authentication, authorization, and audit logging are not implemented, and CORS allows all origins. Use synthetic data for local demos.

## Roadmap

The following technologies and capabilities are **not** implemented in the current checkout and are planned future work:

- **Neo4j** property-graph database backend (currently PostgreSQL-only)
- **GraphRAG** (graph-aware retrieval combining entities, relationships, and evidence passages)
- **LangGraph** multi-step agentic orchestration (currently direct synchronous FastAPI calls)
- Cross-document entity/alias resolution (e.g., `spaCy`, `Sentence-BERT`, clustering)
- Automated timelines merged across evidence sources and NLI-based contradiction detection
- Source-grounded citations (document IDs and text spans) for entities, links, and chat answers
- Graph-based link prediction (e.g., `GraphSAGE`) and annotated evaluation benchmarks (precision/recall/F1)

## Project team

Piyush Banarjee, Hilal Pawar, Mayank Ranjan, and Tahami Ali.  
Project guide: Dr. Ajitkumar Pundge.

## License

No license file is currently included in this repository.
