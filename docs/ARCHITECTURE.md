# Architecture — PhonePe AI Discovery Engine

- Version: 0.1
- Status: Initial target architecture

## 1. Architecture decision
Use a single Python FastAPI application deployed on Vercel's Python runtime. Use server-rendered HTML with Jinja2 plus vanilla JavaScript and CSS. Use Groq as the initial LLM provider. Use CSV/JSON files as the versioned research dataset and Pandas for analysis.

Do not use Streamlit on Vercel. Do not add a separate React/Next.js application for the first release. Keep the UI and backend in one repository to reduce moving parts.

Vercel's Python runtime supports FastAPI applications. Vercel's FastAPI integration also supports static assets through public files or StaticFiles mounts. Check current Vercel documentation before deployment because platform limits and behaviour can change.

## 2. High-level components

1. Research data layer
   - `data/raw/`: local working copies only; commit only when de-identified and permitted.
   - `data/processed/`: curated, de-identified sample and final classifications.
   - `data/validation/`: manually labelled golden set and validation results.
   - Source inventory includes source name, public URL, date accessed, collection method, terms/permission notes and limitations.

2. API / web layer (`app/main.py`, `app/api/`)
   - `GET /`: dashboard HTML.
   - `GET /api/health`: health and version.
   - `GET /api/summary`: precomputed sample-level metrics.
   - `GET /api/records`: paginated/filterable prepared records.
   - `POST /api/analyze`: analyse a bounded list of supplied feedback items (initial limit 5).
   - `GET /api/opportunities`: precomputed opportunity comparison.
   - `GET /api/validation`: golden-set validation summary.
   - `GET /api/export`: export processed dataset where appropriate.

3. Frontend (`templates/`, `static/`)
   - Overview dashboard with dataset size, sources and caveats.
   - Source coverage and data-quality panel.
   - Record explorer showing original excerpt, source URL and classification.
   - Theme/segment charts with explicit denominators.
   - Opportunity comparison with scoring rationale.
   - Golden-set validation and rejected/corrected output examples.
   - Bounded live-analysis panel for evaluator testing.

4. Analysis layer (`app/services/`)
   - Ingestion and CSV validation.
   - Normalisation and de-duplication.
   - LLM provider interface and Groq implementation.
   - Prompt loading and version tracking.
   - Pydantic structured-output validation.
   - Retry malformed model output at most once.
   - Pandas aggregations and opportunity scoring support.
   - Human review/correction handling.

5. Schemas (`app/schemas/`)
   - Input record, classification output, batch analysis response, opportunity record, validation report.
   - All model outputs validated before they enter downstream analysis.

## 3. Data flow

A. Offline/research flow:
Public permitted sources → manual/API collection → de-identification → raw CSV → cleaning/dedupe → LLM analysis in controlled local batches → Pydantic validation → human review → processed dataset → Pandas aggregation → charts/opportunity report → repository artefacts.

B. Public demo flow:
Evaluator opens Vercel app → app loads read-only prepared sample → evaluator selects sample or supplies up to 5 short comments → FastAPI validates input → Groq receives prompt and context → structured JSON response validated → response returned in memory → UI displays result/export. Do not persist visitor input or depend on ephemeral filesystem writes.

## 4. Persistence strategy
Vercel Functions must be treated as stateless/request-driven. The application must not assume local writes will persist across invocations. The versioned de-identified dataset, precomputed classifications, and validation reports are packaged with the code/repository. User-supplied demo text is processed in memory only and is not stored after the request. If durable storage becomes necessary, stop and propose options before adding a database or object store.

## 5. LLM integration
- Use an adapter boundary so provider/model can change without changing taxonomy or UI.
- Initial provider: Groq API.
- Read `GROQ_API_KEY` and `GROQ_MODEL` from environment variables.
- Never expose secrets to browser JavaScript.
- Use provider-supported JSON Schema structured output if the selected model supports it; otherwise request JSON and validate strictly with Pydantic.
- Keep `prompts/classify_feedback_v1.md` versioned.
- Include `prompt_version`, `model_id`, `processed_at`, and `schema_version` in each analysis record.
- Use bounded batches, timeouts, safe error messages and one retry maximum.
- Do not silently fallback to an unverified model or silently change providers.

## 6. Hosting design
- Vercel Python runtime / FastAPI preset.
- Root entrypoint `main.py` exports `app` from `app.main`.
- Static assets served using a supported FastAPI `StaticFiles` mount or Vercel `public/` directory; choose and test one approach.
- Environment variables configured in Vercel Project Settings, never committed.
- Keep the live demo small. Hobby function duration is limited; use a conservative request timeout and 5-record cap initially.
- Vercel Hobby is only for personal/non-commercial use under current terms. Confirm this is appropriate for the educational assignment.

## 7. Security and privacy
- `.env` and any API keys are gitignored.
- `.env.example` contains placeholder values only.
- Remove usernames/handles, email addresses, phone numbers, UPI IDs and other unnecessary identifiers before committing research data.
- No interview transcripts, private messages or personal account data in the public application.
- Limit file upload size, file type and number of rows; validate encodings and CSV columns.
- Do not render raw HTML from source feedback; escape content to prevent XSS.
- Do not log API keys or full user-submitted content.

## 8. Reliability and tests
- Unit tests for cleaning, deduplication, schema validation, metrics and scoring.
- Mock LLM client in tests; tests must not call external APIs.
- Integration test the provider only when user explicitly runs a local smoke test with their own free-tier key.
- Add graceful states for missing API key, quota exceeded, model unavailable, malformed JSON and timeout.
- Health endpoint must not reveal secrets or environment variable values.

## 9. Initial limits
- Public live analysis: maximum 5 records/request and maximum reasonable text length per record (define in code and tests).
- Offline dataset size: target around 100–150 records if evidence availability permits; this is a planning target, not a quota or guaranteed sample size.
- Golden set: approximately 20 manually labelled records.
- The dataset must include source and group types diversity where possible, not just PhonePe app complaints.

## 10. Architecture diagram

```mermaid
flowchart TD
    A[Permitted public sources] --> B[Manual or permitted API collection]
    B --> C[De-identified raw CSV]
    C --> D[Cleaning and deduplication]
    D --> E[Prompt + Groq LLM]
    E --> F[Pydantic schema validation]
    F --> G[Human review and golden-set comparison]
    G --> H[Processed CSV / JSON]
    H --> I[Pandas metrics and opportunity analysis]
    I --> J[FastAPI endpoints]
    J --> K[HTML / CSS / JavaScript dashboard]
    K --> L[Vercel public deployment]
```
