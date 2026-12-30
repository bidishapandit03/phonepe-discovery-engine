# Product Requirements Document (PRD)
## PhonePe AI-Powered Shared-Expense Discovery Engine

- Project phase: Phase 2 — AI-powered discovery engine
- PRD version: 0.1 (initial baseline)
- Status: Draft; research taxonomy and implementation details may evolve with evidence
- Owner: Project author

## 1. Background
The assignment's business goal is to increase the percentage of shared expenses fully settled within seven days of being added. An expense is fully settled when every participant's share has been paid, whether through the app or outside it and recorded as paid.

The underlying user problem is not provided. This engine must analyse permitted public conversations about shared expenses in India to identify, quantify within the collected sample, and compare potential opportunity areas. It must not select the final problem or solution in advance.

## 2. Product vision
A researcher-facing web application that turns public, unstructured feedback into traceable, structured behavioural evidence and a transparent comparison of potential product opportunities.

## 3. Primary user
The project author acting as a Growth Product Manager / researcher. Secondary user: evaluator or mentor who opens the public demo and attempts a real analysis task.

## 4. Goals
1. Import a documented dataset of permitted public feedback.
2. Clean and de-duplicate records while preserving traceability to source URLs.
3. Classify each relevant record using a deliberately designed LLM prompt and structured schema.
4. Separate what the source explicitly states from model inference and unknowns.
5. Explore patterns by group type, user role, settlement behaviour/method, barrier, and workaround when evidence exists.
6. Quantify themes within the collected dataset and show denominators.
7. Compare opportunity areas using transparent criteria linked to the seven-day settlement metric.
8. Validate model outputs against a manually labelled golden set of approximately 20 records.
9. Publish an interactive, publicly accessible demo on Vercel using free-tier resources.
10. Produce an AI Evidence Log containing sources, volume, golden-set agreement, limitations and 2–3 corrected/rejected AI outputs where they occur.

## 5. Non-goals
- Choosing or validating the final user problem (that requires primary research too).
- Building the final AI-native MVP (later project phase).
- Moving money, integrating payment rails, collecting payment credentials or contacting group members.
- Scraping logged-in pages, private communities, restricted app content or sources where collection is not permitted.
- Claiming that public-feedback frequencies represent PhonePe's user population or all Indian users.
- Building a general-purpose social listening platform.
- Storing user-uploaded test data permanently.

## 6. Research questions
- Why do people add shared expenses and what do they expect next?
- What happens between expense creation and settlement?
- What reasons are explicitly given for fast or delayed settlement?
- How are expenses settled (in-app UPI, other UPI, cash, offset/netting, other, unknown)?
- What roles do people describe (initial payer, participant who owes, coordinator, mixed, unknown)?
- What do users trust or doubt about expense balances?
- What do people say or avoid saying to group members about money owed?
- How do themes vary by group type, group size and amounts when reported?
- What workarounds and unmet needs appear in the collected evidence?

## 7. Core user stories
- As a researcher, I can upload or select a prepared CSV dataset and see its source coverage and data quality.
- As a researcher, I can analyse a bounded set of records and get schema-valid classifications.
- As a researcher, I can inspect every classification alongside the source excerpt and URL.
- As a researcher, I can correct classifications and retain both model and human labels.
- As a researcher, I can compare theme counts across group types and evidence categories.
- As an evaluator, I can open the hosted demo, load sample data, run a small analysis, and view structured outputs without supplying an API key.
- As an evaluator, I can inspect methodology, sample limitations, and the AI validation results.

## 8. MVP scope
### In scope
- Dataset import from CSV (initial columns defined in DATA_DICTIONARY.md).
- Input validation, duplicate detection and text normalisation.
- Curated, de-identified sample dataset bundled with the repository.
- LLM classification via Groq API, with provider and model configured through environment variables.
- Pydantic validation of structured outputs.
- Rule-based counts and segment breakdowns using Pandas.
- Interactive views: Overview, Data & Sources, Record Explorer, Themes & Segments, Opportunity Comparison, AI Validation / Evidence Log.
- Small live demo (initially maximum 5 records per request).
- Export of analysis results as CSV/JSON.
- Vercel deployment using FastAPI Python runtime and simple HTML/CSS/JavaScript frontend.

### Out of scope for initial MVP
- Automated crawling/scraping of websites.
- User accounts, authentication, multi-tenant projects or collaboration.
- Persistent database, background queue or scheduled jobs.
- Unlimited or bulk LLM processing through the public demo.
- Automatic claims about statistical significance or population prevalence.

## 9. Functional requirements
FR-01: The system shall accept a CSV with required source fields and reject invalid files with actionable messages.
FR-02: The system shall assign or preserve a stable record ID and retain source URL/date/platform when provided.
FR-03: The system shall normalise whitespace and detect exact/near duplicates; any removed records must be counted and auditable.
FR-04: The system shall classify relevant feedback using a versioned system prompt and versioned schema.
FR-05: The model shall return `unknown`, `not_stated`, or `insufficient_evidence` where facts are absent.
FR-06: The system shall validate outputs and flag invalid/low-confidence records for human review.
FR-07: The system shall keep model output separate from human corrections.
FR-08: Aggregations shall show count, denominator, percentage and filters; they shall be described as sample-level observations.
FR-09: The opportunity comparison shall show evidence supporting each score and clearly label analyst judgement.
FR-10: The system shall show the golden-set size, exact match rate for primary theme, field-level agreement and error examples.
FR-11: The public demo shall run a bounded sample only and must not expose API credentials.
FR-12: The application shall operate without permanent local filesystem writes in production.

## 10. Non-functional requirements
- Free-tier-first: no paid subscriptions or paid APIs required for the planned MVP.
- Python 3.12, FastAPI, Pydantic, Pandas, Groq SDK, HTML/CSS/vanilla JS.
- Vercel Hobby-compatible function duration and resource use.
- API key stored only in local `.env` or Vercel environment variables.
- Accessible responsive UI, plain language, clear loading and error states.
- Unit tests use mocked LLM responses and consume no API credits.
- Explain source limitations and AI uncertainty in the interface.

## 11. Success criteria for the discovery engine
- A public URL loads and an evaluator can complete a bounded sample analysis.
- The prepared research dataset and source inventory are accessible to the project author/evaluator as appropriate.
- All displayed counts can be traced to the versioned dataset.
- Every model classification contains a record ID and source evidence.
- Golden-set agreement is computed from actual manual labels; no target accuracy is invented in advance.
- At least 2–3 AI misclassifications or corrections are documented if they occur; do not fabricate failure examples.
- The AI Evidence Log includes sources, collected volume, method, bias limitations, golden-set results and corrections.

## 12. Constraints and risks
- Source terms, access rules and rate limits govern collection.
- Public feedback over-represents people motivated to post; quiet successful settlements are under-observed.
- Feedback may concern Splitwise, Google Pay or generic offline behaviours rather than PhonePe specifically; tag the product context.
- The sample may be English-heavy and platform-skewed.
- Free LLM quotas and Vercel Hobby limits can change; keep requests small and configurable.
- Model classification is not ground truth; manual validation is mandatory.
- Do not store or process personal or sensitive identifiers unnecessarily.
