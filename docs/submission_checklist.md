# Assessment Submission Checklist

**Portfolio showcase:** https://iftekhar-mohammed-aritro.vercel.app/  
**Source repository:** https://github.com/iftekhar-99/ai-powered-document-intelligence

## Documentation included in the project

- `README.md` - overview, project links, stack, setup, test commands, and documentation index.
- `docs/architecture.md` - architecture and data model (existing repository document).
- `docs/evaluation_report.md` and `docs/evaluation_results.json` - methodology and recorded benchmark evidence.
- `docs/demo_walkthrough.md` - 5-7 minute demo script.
- `docs/ai_development_disclosure.md` - development-time AI assistance, runtime Gemini use, and deterministic guardrails.
- `docs/known_limitations.md` and `docs/tesseract_setup.md` - environment constraints and OCR instructions (existing repository documents).
- `docs/assessment_submission_note.md` - concise reviewer-facing technical summary.

## Metrics that must be represented accurately

- Recorded backend test run: 173 passed, 1 skipped (genuine OCR integration skipped due to missing host Tesseract binary).
- Recorded frontend test run: 15 passed across 3 suites; frontend production build passed.
- Live Gemini extraction: one representative invoice (N=1), 8/8 header fields and 2/2 line items matched; latency 9,493.66 ms.
- The separate 13-invoice / 104-field result is a ground-truth fixture baseline, not 13 live Gemini extractions.
- 1,000-page digital PDF text streaming/chunking: 0.071 seconds / 14,084.5 pages per second. This is not end-to-end LLM throughput.

These are recorded results from existing project evidence and were not rerun during the documentation refresh.

## Manual steps before sending

1. Record the 5-7 minute walkthrough using `docs/demo_walkthrough.md`; upload it to a shareable location and include the video URL in your email.
2. Recommended: install Tesseract following `docs/tesseract_setup.md`, rerun `backend/tests/test_ocr_genuine_integration.py`, and test a scanned sample. Update the evaluation files only with actual results.
3. Attach your current CV and the assessment report PDF to the email. Ensure your CV contact email matches the address you use to apply.
4. Confirm the public repo has no API keys, `.env` files, or other secrets.
5. Upload/commit the files in this documentation package to the GitHub repository. The attempted direct repository write was not authorized.

## Submission email should include

- GitHub source repository link.
- Portfolio showcase link.
- Current CV attachment.
- Technical assessment report PDF attachment.
- Shareable walkthrough video URL.
