# AI Development Disclosure and Runtime AI Architecture

**Project:** AI-Powered Financial Document Intelligence System  
**Portfolio showcase:** https://iftekhar-mohammed-aritro.vercel.app/  
**Source repository:** https://github.com/iftekhar-99/ai-powered-document-intelligence

## 1. Development-time AI assistance

An agentic AI coding assistant (Antigravity by Google DeepMind) was used collaboratively during development. The recorded scope included assistance with architecture and scaffolding, Pydantic schemas and TypeScript interfaces, service implementation, test generation, and synthetic benchmark tooling.

AI assistance was used as a development aid, not as a substitute for engineering verification. The project documentation records regression testing, schema/type validation, and a methodological audit that separated true live Gemini calls from ground-truth fixture checks. Reported test totals are 173 backend tests passed and 1 skipped (OCR host dependency unavailable), plus 15 frontend tests passed.

## 2. Runtime AI use

The application uses Google's Gemini Developer API for two runtime capabilities:

- **Structured invoice extraction:** `gemini-flash-lite-latest`, via the `google-genai` SDK and `v1beta` API. The response is requested as JSON and validated against Pydantic schemas.
- **Semantic embeddings:** `gemini-embedding-2`, with 768-dimensional vectors for semantic retrieval.

The Gemini API key is supplied through environment configuration. It must not be committed to source control or included in screenshots or recordings.

## 3. Deterministic controls around model output

The application does not rely on the LLM for accounting arithmetic or critical data-integrity rules. Deterministic components are responsible for:

- Parsing digital PDF text, spreadsheet cells, and CSV data.
- Segmenting source text into bounded extraction contexts.
- Validating model responses against typed schemas.
- Checking source chunk identifiers and quoted evidence.
- Reconciling subtotal, tax, and total values with a small rounding tolerance.
- Detecting missing required fields and duplicate invoices.
- Recording manual corrections with a required justification and audit history.
- Combining keyword and semantic search rankings using Reciprocal Rank Fusion.

## 4. Evaluation caveats

The recorded live Gemini benchmark covered one representative invoice (N=1). Its 8/8 header-field and 2/2 line-item result should be described as a single-sample trial, not general model accuracy. The separate 13-invoice / 104-field synthetic baseline used ground-truth fixtures and is not 13 live Gemini extractions.

The recorded test run reported 173 backend tests passed and 1 skipped because Tesseract was unavailable, plus 15 frontend tests passed. These totals are inherited from the recorded test evidence and were not rerun during this documentation update.

## 5. Prompt implementation reference

The runtime extraction prompt is maintained in the source code at:

`backend/app/services/extraction/prompt_builder.py`

Reviewers can inspect this file in the public source repository. It contains the runtime extraction instructions; the disclosure above summarizes the development-time use of AI assistance and runtime model boundaries.
