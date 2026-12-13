# 5-7 Minute Assessment Walkthrough

**Portfolio showcase:** https://iftekhar-mohammed-aritro.vercel.app/  
**Source repository:** https://github.com/iftekhar-99/ai-powered-document-intelligence

> The portfolio URL is the public showcase. The full interactive FastAPI + React application should be demonstrated from a running local environment unless a separate hosted application/API deployment is available.

## Before recording

1. Confirm `.env` contains a valid Gemini API key; never show the key on screen.
2. Start the backend and frontend using the README instructions.
3. Open the portfolio in one browser tab and the application at `http://localhost:5173` in another.
4. Have the synthetic evaluation files available under `data/evaluation/documents/`.
5. Avoid uploading confidential or real customer financial documents during the demo.

## Suggested script

### 0:00-0:40 - Introduce the project

Show the portfolio project section and source repository. Explain that the system is a financial-document intelligence workflow: ingestion, structured extraction, deterministic validation, evidence review, and search.

### 0:40-1:20 - Architecture

Show `docs/architecture.md`. Briefly explain the React/TypeScript client, FastAPI backend, document parsers, Gemini extraction adapter, deterministic validation services, storage, and hybrid search.

### 1:20-2:15 - Upload a digital invoice

In the app, upload `01_digital_single_page.pdf`. Show the upload and processing status. Explain signature checks, chunked storage, SHA-256 hashing, and PyMuPDF text extraction.

### 2:15-3:15 - Extraction and evidence

Run invoice extraction and open invoice `INV-2026-001`. Show the header fields, line items, and supporting source-chunk evidence. Explain that Gemini proposes structured fields while the application validates the schema and cited evidence.

### 3:15-4:15 - Financial validation and correction

Upload `04_arithmetic_error_invoice.pdf`, extract the invoice, and show the arithmetic mismatch. If the review flow is available in the current local data state, correct the total with a justification and show the audit history/revalidation. Do not claim the correction is completed unless it is visibly shown in the recording.

### 4:15-5:00 - Search

Search for `Cloud consulting`. Compare keyword, semantic, and hybrid modes. Explain that hybrid mode combines ranked keyword and vector results using Reciprocal Rank Fusion.

### 5:00-6:00 - Tests and limitations

Show the evaluation report. State accurately: 173 backend tests passed and 1 was skipped, 15 frontend tests passed, and the frontend build passed in the recorded test run. Live Gemini accuracy is one representative invoice (N=1). The 13-invoice baseline uses ground-truth fixtures, not 13 live Gemini calls. The recorded host lacked Tesseract, so scanned examples required review and the genuine OCR integration test was skipped.

### 6:00-6:30 - Close

Show the GitHub repository and documentation index. Invite the reviewer to inspect the README, architecture, evaluation evidence, and AI-development disclosure.

## Recording checklist

- [ ] 5-7 minute screen recording completed.
- [ ] Browser shows portfolio/source links without exposing credentials.
- [ ] Application behavior shown is from the current running build.
- [ ] Limitations and benchmark denominators are stated accurately.
- [ ] Video link is accessible to the hiring team and added to the submission email.
