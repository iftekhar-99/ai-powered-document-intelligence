# System Evaluation and Benchmark Report

**Project:** AI-Powered Financial Document Intelligence System  
**Recorded evaluation date:** 19 November 2026  
**Evaluation harness:** `backend/scripts/run_evaluation.py`  
**Portfolio showcase:** https://iftekhar-mohammed-aritro.vercel.app/  
**Source repository:** https://github.com/iftekhar-99/ai-powered-document-intelligence  
**Machine-readable evidence:** [evaluation_results.json](evaluation_results.json)

> **Evidence status:** The primary benchmark metrics below are from the **19 November 2026** evaluation harness run. A **13 December 2026** follow-up verification was executed specifically after installing Tesseract OCR on the host (see Section 8).

## 1. Executive summary

The recorded evaluation covers ingestion of digital PDFs, spreadsheet and CSV parsing, structured invoice extraction, financial validation, duplicate detection, manual correction/auditing, hybrid search, and a large digital-PDF streaming benchmark.

Recorded regression results (19 November 2026 baseline):

- Backend: **173 passed, 1 skipped**. The skipped case was the genuine Tesseract OCR integration test because Tesseract was not yet installed on the evaluation host.
- Frontend: **15 passed** across 3 test suites.
- Frontend production build: **passed**, with 0 reported errors.

Follow-up OCR verification (13 December 2026):

- Host Tesseract `5.3.4` (`eng`, `osd`) installed and verified; genuine OCR integration test **passed** and full backend suite updated to **174 passed, 0 skipped** (see Section 8).

## 2. Live Gemini evaluation - report separately

One representative digital invoice (`01_digital_single_page.pdf`) was submitted to the live Gemini API during the benchmark.

| Metric | Recorded result |
|---|---:|
| Live invoices evaluated | 1 (N=1) |
| Header fields matched | 8 / 8 (100%) |
| Line items matched | 2 / 2 (100%) |
| End-to-end extraction latency | 9,493.66 ms |

This is a single-sample result. It demonstrates that the selected example was extracted correctly; it does not establish broad model accuracy across different vendors, formats, or document quality levels.

## 3. Controlled fixture baseline - not live AI accuracy

A separate controlled baseline covered 13 synthetic invoices and 104 fields, reporting 100% agreement with authored ground-truth fixtures. The benchmark audit found that the expected fixture values were loaded directly for this loop; invoices 2 through 13 were not all independently submitted to Gemini during the benchmark.

Accordingly, this result supports software checks around schema normalization, evidence matching, validation, and persistence. It must not be described as 13 live Gemini extractions or as general model accuracy.

## 4. Document processing outcomes

The 15-document synthetic ingestion set recorded:

| Outcome | Count | Share |
|---|---:|---:|
| Completed | 11 | 73.33% |
| Needs review | 3 | 20.00% |
| Failed | 1 | 6.67% |

The two scanned image samples and one empty/scanned-like PDF required review because Tesseract was unavailable. A malformed PDF was safely recorded as failed. These cases demonstrate graceful status handling, not successful OCR extraction.

## 5. Large digital PDF streaming benchmark

A generated 1,000-page digital text PDF was streamed and parsed in a recorded **0.071 seconds**, or **14,084.5 pages/second**. This benchmark measures digital text streaming/chunking. It is not a measurement of 1,000-page Gemini extraction, database ingestion throughput, or end-to-end production capacity.

## 6. Deterministic validation and search

The recorded tests demonstrated detection of:

- Arithmetic mismatch: stated total $490.00 versus expected $440.00 from $400.00 subtotal + $40.00 tax.
- Missing invoice number/date conditions.
- Duplicate invoice identifiers across separate documents.
- Manual correction with a required justification, before/after audit record, and revalidation.

Search modes recorded these results:

| Mode | Latency | Method |
|---|---:|---|
| Keyword | 68.55 ms | SQL keyword/token matching |
| Semantic | 598.39 ms | Gemini embedding + cosine similarity |
| Hybrid | 621.20 ms | Reciprocal Rank Fusion |

These are point measurements from the recorded evaluation run, not service-level guarantees.

## 7. Environment and limitations

The recorded environment used Python 3.12.3, SQLite via aiosqlite, and inline FastAPI background tasks. PostgreSQL 16 + pgvector, Redis 7, and Celery are configured production targets but were not active in the recorded local evaluation.

Tesseract was not installed on the recorded 19 November 2026 host, so scanned images and scanned PDF pages fell back to `NEEDS_REVIEW` and the genuine OCR integration test was skipped in that baseline run. See Section 8 for the 13 December 2026 host OCR verification and [Tesseract setup](tesseract_setup.md) for host installation details.

Authentication and role-based access controls are not implemented in this project tier. CORS and deployment settings should be restricted before any public multi-user deployment.

## 8. Follow-up host OCR verification (13 December 2026)

Distinct from the 19 November 2026 benchmark run above, Tesseract OCR was installed and verified on the Pop!_OS 24.04 LTS host:

- **Installed packages & binary:** `tesseract-ocr`, `tesseract-ocr-eng`, `libtesseract-dev`; `/usr/bin/tesseract` (`tesseract 5.3.4`, languages `eng`, `osd`).
- **Pipeline fix (`backend/app/services/document_processing/ocr_engine.py`):** Removed destructive `3x3` median blurring in `preprocess_image()` that degraded thin glyph strokes, and added bicubic upscaling in `recognize()` for low-resolution inputs (`< 2000 px`) while preserving `preprocess_image()` dimensions.
- **Genuine OCR integration test:** `backend/tests/test_ocr_genuine_integration.py` **PASSED** (invoked `/usr/bin/tesseract` directly without mocking).
- **Scanned invoice pipeline verification:** Running `DocumentProcessor.process_document()` on the synthetic scanned invoice fixtures produced:
  - `12_scanned_image_invoice.png`: `completed`, method `OCR`, confidence `85.12`, recognized `INV-2026-012` and `$120.00`.
  - `13_scanned_image_invoice.jpg`: `completed`, method `OCR`, confidence `90.29`, recognized `INV-2026-012` and `$120.00`.
- **Full backend test suite:** **174 passed, 0 skipped** (`PYTHONPATH=backend backend/.venv/bin/python -m pytest backend/tests`).

Note: The N=1 live Gemini extraction, 13-invoice fixture baseline, 1,000-page PDF streaming benchmark, and search latency figures remain from the 19 November 2026 evaluation run and were not rerun here.

## 9. Reproduction commands

```bash
# Backend tests
PYTHONPATH=backend backend/.venv/bin/pytest backend/tests

# Frontend tests and build
npm --prefix frontend test -- --run
npm --prefix frontend run build

# Regenerate the synthetic evaluation corpus and run the benchmark
backend/.venv/bin/python backend/scripts/generate_evaluation_dataset.py
backend/.venv/bin/python backend/scripts/run_evaluation.py
```

## 10. Conclusion

The recorded 19 November 2026 evidence supports the implemented ingestion/parsing workflow, deterministic financial checks, audit flow, search functionality, and the measured digital-PDF streaming benchmark, along with a single-example live Gemini trial. The 13 December 2026 follow-up verification additionally establishes live host Tesseract OCR execution (`5.3.4`, `eng`) across the genuine OCR integration test, scanned PNG/JPG pipeline documents, and all 174 backend tests. The small live-AI sample, local SQLite/inline execution mode, and absent authentication must remain explicit in any technical presentation.
