# AI-Powered Financial Document Intelligence System

A modular monolith for ingesting financial documents, extracting structured invoice data with Google Gemini, validating financial consistency deterministically, and searching documents with keyword, semantic, and hybrid retrieval.

## Project links

- **Portfolio showcase:** https://iftekhar-mohammed-aritro.vercel.app/
- **Source repository:** https://github.com/iftekhar-99/ai-powered-document-intelligence

The portfolio is the public project showcase. The full FastAPI + React application can be run locally using the instructions below; do not describe the portfolio URL as a live API deployment.

## Main capabilities

- PDF, XLSX, XLS, CSV, PNG, JPG, and TIFF ingestion (100 MB upload limit).
- Page-by-page PDF parsing with PyMuPDF; spreadsheet parsing with OpenPyXL/xlrd and CSV parsing with Python's `csv` module.
- Structured invoice extraction with Google Gemini and Pydantic schema validation.
- Source-chunk evidence validation, deterministic accounting checks, duplicate detection, and human-in-the-loop corrections with audit records.
- Keyword, semantic, and hybrid search using Reciprocal Rank Fusion (RRF).
- React/TypeScript review interface backed by FastAPI.

## Technology stack and execution modes

| Area | Local development mode recorded in evaluation | Configured production target |
|---|---|---|
| API | FastAPI, Python 3.12 | FastAPI |
| UI | React 18, TypeScript, Vite | React frontend |
| Database | SQLite via aiosqlite | PostgreSQL 16 + pgvector |
| Background processing | FastAPI BackgroundTasks / inline | Redis + Celery |
| AI | Gemini `gemini-flash-lite-latest` | Gemini API |
| Embeddings | Gemini `gemini-embedding-2`, 768 dimensions | Gemini API |
| OCR | Optional system Tesseract binary (`5.3.4` verified locally on 2026-12-13) | Tesseract configured in container target |

PostgreSQL/pgvector, Redis, and Celery are configured production targets. The recorded evaluation environment used SQLite and inline task execution; do not present the production target as an environment that was already load-tested.

## Local setup

### Prerequisites

- Python 3.12+
- Node.js 18+
- Git
- A Gemini API key for live LLM extraction and embeddings
- Tesseract OCR for scanned-image and scanned-PDF processing

### Configure environment

```bash
cp .env.example .env
```

Set the following values in `.env` (never commit this file):

```ini
GEMINI_API_KEY="your-gemini-api-key"
GEMINI_MODEL="gemini-flash-lite-latest"
GOOGLE_GENAI_API_VERSION="v1beta"
GEMINI_EMBEDDING_MODEL="gemini-embedding-2"
EMBEDDING_DIMENSION=768
```

### Start the backend

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

- API: http://localhost:8000
- OpenAPI docs: http://localhost:8000/api/v1/docs
- Capabilities: http://localhost:8000/api/v1/capabilities
- Health: http://localhost:8000/api/v1/health

### Start the frontend

In another terminal:

```bash
cd frontend
npm install
npm run dev
```

- UI: http://localhost:5173

## Document processing flow

1. Uploads are checked against allowed extensions and file signatures, streamed in 64 KB blocks, hashed with SHA-256, and limited to 100 MB.
2. Digital PDFs are read page-by-page using PyMuPDF. Workbooks and CSVs use tabular parsers. Scanned pages/images require Tesseract OCR.
3. Text chunks are segmented into bounded extraction contexts.
4. Gemini returns structured JSON, which is validated against Pydantic schemas.
5. Evidence citations are checked against source chunks before persistence.
6. Deterministic rules verify totals, required fields, and duplicates. Manual edits require a reason and are written to an audit trail.
7. Search combines keyword and semantic results with RRF.

## Test and evaluation evidence

**Recorded evaluation baseline (19 November 2026 — not rerun in full):**

- Backend (19 Nov 2026): **173 passed, 1 skipped** (the genuine OCR integration test was skipped because Tesseract was absent on the original evaluation host).
- Frontend: **15 passed** across 3 test suites.
- Frontend production build: **passed** with 0 reported errors.
- Live Gemini extraction: **1 representative invoice (N=1)**, 8/8 header fields and 2/2 line items matched; recorded latency 9,493.66 ms.
- Controlled fixture baseline: 13 invoices / 104 fields, 100% against ground-truth fixtures. This is not 13 live Gemini runs.
- Streaming benchmark: 1,000-page digital PDF parsed/chunked in 0.071 seconds (14,084.5 pages/second). This is parser throughput, not end-to-end LLM throughput.

**Follow-up host OCR verification (13 December 2026):**

- Installed `tesseract-ocr`, `tesseract-ocr-eng`, and `libtesseract-dev` (`tesseract 5.3.4`, languages `eng`, `osd`).
- Genuine OCR integration test (`backend/tests/test_ocr_genuine_integration.py`): **passed** against `/usr/bin/tesseract`.
- Scanned-invoice pipeline verification (`12_scanned_image_invoice.png`, `13_scanned_image_invoice.jpg` via `DocumentProcessor`): both completed via `OCR`, recognizing `INV-2026-012` and `$120.00` (mean confidences `85.12` and `90.29`).
- Full backend suite after OCR setup: **174 passed, 0 skipped**.

Run the local tests with:

```bash
PYTHONPATH=backend backend/.venv/bin/pytest backend/tests
npm --prefix frontend test -- --run
npm --prefix frontend run build
```

Run the benchmark harness with:

```bash
backend/.venv/bin/python backend/scripts/generate_evaluation_dataset.py
backend/.venv/bin/python backend/scripts/run_evaluation.py
```

## Documentation index

- [Architecture and data model](docs/architecture.md)
- [Evaluation report](docs/evaluation_report.md)
- [Machine-readable evaluation results](docs/evaluation_results.json)
- [5-7 minute demo walkthrough](docs/demo_walkthrough.md)
- [AI development disclosure](docs/ai_development_disclosure.md)
- [Known limitations](docs/known_limitations.md)
- [Tesseract OCR setup](docs/tesseract_setup.md)
- [Assessment submission checklist](docs/submission_checklist.md)
- [Assessment submission note](docs/assessment_submission_note.md)
- [Technical assessment report (PDF)](docs/assessment_report.pdf)

## Important limitations

- In the original 19 November 2026 evaluation environment Tesseract was not installed, so scanned images and scanned PDF pages fell back to `NEEDS_REVIEW` and the OCR integration test was skipped. Host Tesseract (`5.3.4`, `eng`) was subsequently installed and verified on 13 December 2026 (**174 passed, 0 skipped**); hosts without Tesseract still degrade gracefully to `NEEDS_REVIEW`.
- The live Gemini benchmark sample is small (N=1). Do not generalize it as model accuracy across arbitrary documents.
- The fixture baseline validates deterministic schema/persistence behavior; it is not a live-LLM evaluation set.
- The recorded local mode used SQLite and inline background processing. PostgreSQL/pgvector and Redis/Celery are configured targets.
- Authentication and role-based access control are not implemented in this project tier. Do not expose it publicly for multi-user production use without additional security work.
