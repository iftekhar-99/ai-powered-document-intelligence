# AI-Powered Document Intelligence System - Assessment Note

**Candidate project links**

- Portfolio showcase: https://iftekhar-mohammed-aritro.vercel.app/
- Source code: https://github.com/iftekhar-99/ai-powered-document-intelligence

## Summary

The project is a modular financial-document processing system with a React/TypeScript review interface and a FastAPI backend. It supports PDF, spreadsheet, and CSV ingestion, structured invoice extraction through Gemini, evidence-grounded review, deterministic accounting validation, duplicate detection, correction audit trails, and hybrid search.

## Design and implementation

The application separates deterministic parsing and validation from generative extraction. Gemini produces structured candidate invoice fields; Pydantic schemas, source-evidence checks, and deterministic arithmetic/business rules validate the results before review. Human edits require a justification and are recorded in an audit trail.

## Recorded verification

- Backend tests: 173 passed, 1 skipped (OCR integration skipped because Tesseract was not installed on the recorded host).
- Frontend tests: 15 passed; production build passed.
- Live Gemini benchmark: 1 representative invoice (N=1), 8/8 header fields and 2/2 line items matched.
- Ground-truth baseline: 13 invoices / 104 fields at 100% fixture agreement; not a live Gemini benchmark across 13 invoices.
- Digital PDF streaming: 1,000 pages at a recorded 14,084.5 pages/second; this measures parsing/chunking rather than LLM extraction throughput.

## Operational limitations

The recorded local evaluation used SQLite and inline FastAPI tasks. PostgreSQL/pgvector and Redis/Celery are configured deployment targets. Tesseract was unavailable in the recorded environment, so scanned documents required review. Authentication and RBAC are not implemented in this project tier.

## Further technical evidence

See `docs/architecture.md`, `docs/evaluation_report.md`, `docs/evaluation_results.json`, `docs/demo_walkthrough.md`, `docs/ai_development_disclosure.md`, and `docs/known_limitations.md` in the source repository.
