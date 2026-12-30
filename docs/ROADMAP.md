# Phase 2 Roadmap — AI-Powered Discovery Engine

Status: 2.0 and 2.0.1 completed; next sub-phase is 2.1. Do not mark work complete until verified. This roadmap mirrors `docs/OPENCODE_PROMPTS.md`.

## 2.0 — Repository and durable context setup (completed)
- Create the `phonepe_discovery_engine` folder structure.
- Add `AGENTS.md`, PRD, architecture, roadmap, data dictionary, decisions and status files.
- Configure Python environment, dependencies and gitignore.
- Verify OpenCode reads repository `AGENTS.md`.
- Acceptance: a restarted OpenCode session can recover project context by reading docs.

## 2.0.1 — Confirm OpenCode can recover context (passed)
- Start a fresh OpenCode session in the project root and recover state from repository files only.
- Inspect `git status` and the repository tree; report current phase/sub-phase, objective, locked stack, guardrails, completed/pending work, blockers and the single next action.
- Acceptance: OpenCode accurately recalls purpose, constraints and current status without relying on previous chat history. Snapshot: `docs/CONTEXT_RECOVERY_REPORT.md`.

## 2.1 — Research source strategy
- No coding yet; agree the source list and search strategy first, then save the approved protocol to `docs/SOURCE_STRATEGY.md`.
- List source platforms, permitted collection methods, keyword/search query plan and time window.
- Define inclusion/exclusion criteria, language considerations, source/product-context tags and source balance.
- Record access/terms constraints and source bias; include a source inventory template.
- Make clear quiet settlements are underrepresented and plan for neutral/positive evidence plus later primary research.
- Acceptance: source plan approved by user; no scraping of logged-in/restricted content.

## 2.2 — Data collection template and data dictionary
- Finalise raw CSV schema, `data/templates/raw_feedback_template.csv` and `data/templates/source_inventory_template.csv` (headers only, no fabricated customer records).
- Define source inventory and evidence traceability, PII removal and deduplication rules.
- Create `docs/COLLECTION_GUIDE.md` and update `DATA_DICTIONARY.md` to match the approved template.
- Acceptance: valid empty/template CSVs; any synthetic example is kept in a clearly named synthetic fixture separate from research data.

## 2.3 — Collect and curate public feedback
- Collect a diverse initial sample manually or through explicitly permitted documented APIs (planning target 100–150, adjust to available permitted evidence).
- Preserve source URL and collection date; de-identify and deduplicate; flag possible near-duplicates without silently deleting ambiguous records.
- Label product context (PhonePe, competitor, generic/offline).
- Write curated copy to `data/processed/curated_feedback.csv` and audit report to `docs/DATA_QUALITY_REPORT.md`.
- Acceptance: actual row count, source mix, language mix and exclusions documented; no invented records; no LLM calls in this sub-phase.

## 2.4 — Build taxonomy and structured output schema
- Define theme taxonomy, group type, user role, settlement behaviour/method, barrier, workaround and evidence status with definitions, inclusion/exclusion rules and definitions of `unknown` / `not_stated` / `insufficient_evidence`.
- Design Pydantic models under `app/schemas/` and JSON Schema artefacts under `config/schemas/`; add schema tests.
- Keep original raw text separate from AI output; do not call the LLM yet.
- Acceptance: taxonomy version 1 and schema tests approved.

## 2.5 — Prompt and LLM provider design
- Create `prompts/classify_feedback_v1.md` with cautious qualitative-analyst instructions and few-shot examples drawn from real labelled or clearly synthetic examples.
- Implement a provider abstraction and a Groq provider using `GROQ_API_KEY` and `GROQ_MODEL` from environment variables; confirm current free-tier availability and structured-output support.
- Add Pydantic validation, bounded input length, timeout, safe error handling and at most one retry for malformed outputs; add a local smoke-test command.
- Unit tests must mock the provider and consume no API credits; do not process the entire dataset yet.
- Acceptance: one test record produces Pydantic-valid outputs; key never exposed.

## 2.6 — Analysis pipeline
- Implement CSV ingestion, cleaning, deduplication, controlled batch classification, Pydantic validation, retry/error handling and exports.
- Attach `record_id`, `source_url`, `prompt_version`, `schema_version`, `model_id` and `processed_at`; flag low-confidence or failed rows for review; preserve source rows.
- Add dry-run mode, `max-records`, progress reporting, quota/timeout handling and resume by version; do not overwrite prior outputs without backup or an explicit flag.
- Acceptance: deterministic tests with mocked LLM and reproducible processed dataset; small real batch run with the user's key.

## 2.7 — Golden-set validation and AI Evidence Log
- Manually label approximately 20 diverse records in a separate file BEFORE examining model classifications; do not alter human labels.
- Compare AI output with human labels using exact agreement for `primary_theme` and field-level agreement for `group_type`, `user_role`, `settlement_status`, `settlement_method` and `evidence_status`; report numerator, denominator, percentage and unlabelled/ambiguous items.
- Create `docs/AI_EVIDENCE_LOG.md`, a validation results CSV and tests for all calculations; document failure categories and at least 2–3 real corrections/rejections where they exist.
- Acceptance: AI Evidence Log reports genuine results and every agreement number is reproducible; no invented accuracy.

## 2.8 — Quantification and opportunity comparison
- Build Pandas analysis for theme counts and percentages, source/group-type/user-role distributions, settlement status/method where explicitly evidenced, barrier/workaround frequency and cross-tabs where sample sizes permit; always show counts and denominators and retain unknown/missing values.
- Build an opportunity comparison from frequency-in-sample, severity evidence, relevance to seven-day settlement, product influenceability, evidence confidence and feasibility; distinguish observed data from analyst judgement and cite supporting record IDs.
- Include public-post, quiet-settlement, platform, language and small-segment caveats; create reproducible outputs in `data/processed/` and `docs/OPPORTUNITY_ANALYSIS.md`.
- Acceptance: every opportunity is traceable to records; sample bias limitations visible.

## 2.9 — Dashboard and evaluator experience
- Build the evaluator-facing FastAPI dashboard with Jinja2 templates, vanilla JavaScript and CSS: Overview, Data & Sources, Record Explorer, Theme & Segment Analysis, Opportunity Comparison, AI Validation and Try the Engine (prepared sample plus at most 5 short custom feedback records per request).
- Keep the Groq key server-side; no evaluator API key required; do not persist visitor-uploaded data; validate size, type, row count and content; add loading, error, empty states and export options.
- Acceptance: a local evaluator can load the app, inspect prepared evidence and run a bounded custom analysis without seeing credentials; all displayed numbers come from actual data or are explicitly labelled placeholders removed before release.

## 2.10 — Deploy on Vercel and verify public use
- Create a GitHub repository and push the project; create a Vercel Hobby account if eligible for personal/non-commercial educational use; import the repository.
- Configure `GROQ_API_KEY` and `GROQ_MODEL` in Vercel Environment Variables; prepare the FastAPI app for Vercel's current Python runtime and verify entrypoint, static assets, dependencies and secret exclusions.
- Run local tests and a local production-like smoke test; provide exact setup steps and wait for user account actions; do not claim deployment until verified.
- After deployment, test homepage, health endpoint, prepared sample dashboard, one bounded live analysis, invalid input, quota/timeout failure, exports and source links; record the verified URL, deployment date, test results and known limits in `docs/STATUS.md` and README.
- Acceptance: another person can open the public URL, inspect the prepared discovery analysis and run a bounded real task.

## 2.11 — Final Phase 2 release review
- Open the public URL in an incognito/private browser window and ask a friend/mentor to try it; give OpenCode any observed defects.
- Audit PRD acceptance criteria, source attribution, actual counts, sample limitations, PII exposure, API-key security, public demo behaviour, golden-set calculation, AI Evidence Log, opportunity traceability, mobile responsiveness and Vercel Hobby compatibility.
- Create `docs/PHASE_2_RELEASE_CHECKLIST.md` with pass/fail/not-tested for each item and evidence; fix only confirmed defects within scope; summarise untested items and next primary research steps.
- Acceptance: the release checklist is honest and complete, and evaluator-facing links work; mark Phase 2 complete only if public app, data evidence and AI validation are genuinely complete.

## Completion gate
Phase 2 is complete only when the live discovery engine, public deployment, source dataset, validation results, opportunity comparison and AI Evidence Log are all real, reproducible and accessible.
