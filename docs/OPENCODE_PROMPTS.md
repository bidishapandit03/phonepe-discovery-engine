# OpenCode Prompt Playbook — Phase 2

Use one prompt at a time. Do not paste the entire playbook into OpenCode in one request. Replace bracketed placeholders only when instructed. After each prompt, inspect the result and run the checks before moving to the next sub-phase.

## How to use this playbook
- **Action from you:** what to do in Cursor / Terminal / accounts.
- **Prompt for OpenCode:** exact text to paste into OpenCode.
- **Done when:** acceptance criteria to verify before continuing.

---

## 2.0 — Initialise repository context (no application code yet)

### Action from you
1. Create a folder named `phonepe_discovery_engine` on your Mac.
2. Open that folder in Cursor.
3. Open Cursor's integrated terminal at the project root.
4. Start OpenCode from that folder.
5. Paste the prompt below.

### Prompt 2.0
```text
We are starting Phase 2 of the PhonePe Product Management project: an AI-powered discovery engine.

First read the existing project brief/context files if present. If the repository is empty, create the durable project documentation using the specifications below. Do not build the application or write business logic yet.

Create and maintain these files:
- AGENTS.md (persistent rules for OpenCode)
- README.md (project purpose, setup overview, links placeholder)
- docs/PRD.md
- docs/ARCHITECTURE.md
- docs/ROADMAP.md
- docs/DATA_DICTIONARY.md
- docs/DECISIONS.md
- docs/STATUS.md
- docs/OPENCODE_PROMPTS.md (preserve this prompt playbook if already present)
- .gitignore
- .env.example (placeholder values only; never put a real key here)

Create the planned empty source folders only if they do not exist: app/api, app/core, app/schemas, app/services, prompts, data/raw, data/processed, data/validation, templates, static/css, static/js, tests.

Use the locked architecture: Python 3.12, FastAPI, Pydantic, Pandas, Groq API as configurable first LLM provider, simple HTML/CSS/vanilla JavaScript UI, GitHub, and Vercel Hobby for personal/non-commercial educational use. Vercel Python runtime supports FastAPI. Do not use Streamlit, React, Next.js, n8n, a database, or paid services unless I approve a documented architecture change.

Research constraints: use only permitted public sources or documented APIs; do not scrape logged-in pages/apps/private communities; de-identify source content; do not invent data or conclusions; public sample counts are not population prevalence. The golden set will contain about 20 human-labelled records. The final discovery must compare opportunities relevant to shared expenses fully settled within 7 days.

Important: Read and incorporate the attached/specification docs I provide in this repository. Do not silently replace requirements with your own assumptions. If this prompt conflicts with an existing project decision, stop and explain the conflict.

Add clear OpenCode instructions to AGENTS.md: always read PRD, architecture, roadmap, data dictionary, status and decisions first; work one sub-phase at a time; run tests; update STATUS.md and DECISIONS.md; never expose keys; treat Vercel functions as stateless; do not claim completion without verification.

At the end, show the file tree, explain the purpose of each doc, list any assumptions, and confirm that no application code or fake research records were created. Update docs/STATUS.md to show Phase 2.0 complete only if all docs exist and are internally consistent.
```

### Done when
- The files exist and are readable.
- OpenCode confirms it created docs only, not fake data or application logic.
- `AGENTS.md` is in repository root.

---

## 2.0.1 — Confirm OpenCode can recover context

### Action from you
Start a fresh OpenCode session in the same project root (or use a new conversation/session) and ask it to recover the state.

### Prompt 2.0.1
```text
This is a fresh session. Do not change any files yet. Read AGENTS.md and the project context docs it specifies. Inspect git status and the repository tree. Report the current phase/sub-phase, project objective, locked stack, guardrails, completed work, pending work, and the exact next sub-phase. Do not infer completion from plans; only report what files/tests prove.
```

### Done when
OpenCode accurately recalls the project's purpose, constraints and current status without relying on previous chat history.

---

## 2.1 — Research source strategy

### Action from you
No coding yet. We will first agree the source list and search strategy with ChatGPT. After that, save the approved source strategy to `docs/SOURCE_STRATEGY.md`.

### Prompt 2.1
```text
Read AGENTS.md and all required project docs. We are doing Phase 2.1 only: Research Source Strategy. Do not code a scraper or collect records yet.

Create docs/SOURCE_STRATEGY.md as a research protocol. Include: research questions, target geography/context (India), time window to be agreed, source platforms, permitted collection method for each source, query/keyword plan, inclusion/exclusion rules, language considerations, source/product-context tags (PhonePe, competitor, generic shared expense, offline behaviour), target source mix, planned sample size range (100–150 only as a planning target subject to available evidence), duplicate strategy, and bias/limitations.

Do not state a source is accessible or permitted unless verified. Do not propose scraping logged-in pages, app internals, private communities, or sources whose terms prohibit collection. Prefer manual public-page collection or documented official APIs. Add a source inventory template with columns: source_id, platform, source_name, public_url, date_accessed, published_date, collection_method, terms_or_permission_notes, language, expected_relevance, limitations.

Make clear that quiet settlements are underrepresented in public posts. Add a plan to include neutral/positive evidence and later primary research. Do not invent any actual sources or results. Update STATUS.md and ROADMAP.md. Summarise questions that require my approval.
```

### Done when
A source protocol exists, and the user has approved it before any collection starts.

---

## 2.2 — Finalise collection template and data dictionary

### Action from you
Review `docs/SOURCE_STRATEGY.md` with ChatGPT. Approve its fields and collection plan. Ask OpenCode to build templates only after approval.

### Prompt 2.2
```text
Read AGENTS.md, PRD, architecture, roadmap, data dictionary and the approved SOURCE_STRATEGY.md. Work on Phase 2.2 only.

Create:
1. data/templates/raw_feedback_template.csv with headers only (no fabricated customer records).
2. data/templates/source_inventory_template.csv with headers only.
3. docs/COLLECTION_GUIDE.md explaining how I manually collect a permitted public item, capture the source URL/date/context, de-identify it, and record exclusions.
4. Update DATA_DICTIONARY.md to match the approved template.

Add validation rules for required columns, enum values, empty text, duplicate record IDs, missing URLs where a URL is available, date parsing, text length, and PII review. Do not write a scraper. Do not insert synthetic data into the research dataset. If an example is needed, put it in a clearly named synthetic fixture separate from research data.

Add tests for CSV validation only if the validation module is being implemented; otherwise document the tests planned. Update STATUS.md and ROADMAP.md.
```

### Done when
Templates and collection guide are ready, with no fake research observations.

---

## 2.3 — Collect and curate public feedback

### Action from you
Use the approved protocol to collect items manually or through explicitly permitted documented APIs. Enter each into the template. Do not collect usernames, phone numbers, UPI IDs or other unnecessary identifiers. Save the populated file as `data/raw/public_feedback.csv` only after reviewing permissions and de-identification.

### Prompt 2.3
```text
Read the project docs and the approved SOURCE_STRATEGY.md and COLLECTION_GUIDE.md. Work on Phase 2.3 only.

Inspect data/raw/public_feedback.csv if it exists. Do not invent or supplement missing feedback. Build a curation report containing actual row count, source mix, product-context mix, publication-date coverage, language mix, duplicate count, excluded count, records needing review, missing-field counts and data limitations.

Implement or improve a safe cleaning script that validates schema, normalises whitespace, detects exact duplicates and flags possible near-duplicates without silently deleting ambiguous records. De-identify personal identifiers where possible and flag for human review. Keep raw input unchanged; write a curated copy to data/processed/curated_feedback.csv and an audit report to docs/DATA_QUALITY_REPORT.md.

Do not call any LLM in this sub-phase. Do not scrape the web. Do not count synthetic fixtures as research. If the file is missing, stop and give me the exact collection action required.

Add tests and update STATUS.md / ROADMAP.md with the actual counts only.
```

### Done when
There is a traceable, de-identified curated dataset and a data quality report grounded in real records.

---

## 2.4 — Finalise taxonomy and structured output schema

### Action from you
Review the suggested taxonomy in DATA_DICTIONARY.md alongside a sample of actual records. Discuss categories with ChatGPT. Approve version 1 before implementation.

### Prompt 2.4
```text
Read all project docs and inspect a representative sample from data/processed/curated_feedback.csv. Work on Phase 2.4 only.

Propose a versioned taxonomy for: primary theme, secondary themes, group type, user role, settlement status, settlement method, stated barrier, stated workaround, user-stated need, evidence status (direct/inferred/unknown), confidence and human-review flag.

For every category, provide a definition, inclusion rule, exclusion rule and one evidence-based example from the dataset where available. If a category has no example, label the example as a synthetic illustration and keep it out of the research data. Provide explicit unknown/not_stated/insufficient_evidence values. Avoid forcing every comment into a problem category; include not_relevant and insufficient_evidence.

Create Pydantic schemas under app/schemas and JSON Schema artefacts under config/schemas. Add schema tests. Do not call the LLM yet. Keep original raw text separate from AI output. Update DATA_DICTIONARY.md, STATUS.md and ROADMAP.md.
```

### Done when
Taxonomy version 1 and schema validation tests are approved.

---

## 2.5 — Design the system prompt and LLM provider

### Action from you
Create a Groq account if you do not already have one. Generate an API key. Put it only in your local `.env` file (never paste it into ChatGPT or OpenCode prompts). Confirm the currently available free model and its structured-output support in Groq's official docs/dashboard.

### Prompt 2.5
```text
Read AGENTS.md, PRD, architecture, data dictionary, approved taxonomy and curated dataset. Work on Phase 2.5 only.

Create prompts/classify_feedback_v1.md. The prompt must: act as a cautious qualitative research analyst; classify only what the source supports; separate direct statements from inference; return unknown/not_stated when missing; not infer exact settlement timing, payment method, role or group type without evidence; identify user behaviour, barriers and workarounds; avoid sentiment-only summaries; avoid recommendations unless asked; provide a short evidence excerpt; flag ambiguity and low confidence; never hallucinate quotes or source facts.

Implement a provider abstraction and a Groq provider using environment variables GROQ_API_KEY and GROQ_MODEL. Confirm the selected model supports the chosen structured output mode using current provider documentation; do not guess model IDs. Use Pydantic validation even when provider-side JSON Schema is enabled. Add timeout, bounded input length, safe error handling and at most one retry for malformed outputs. Do not expose the key to the frontend or logs.

Add `.env.example` with placeholders only and ensure `.env` is gitignored. Add a local smoke-test command that analyses one de-identified record. Unit tests must mock the provider and must not consume API credits. Do not process the entire dataset yet. Update STATUS.md and ROADMAP.md.
```

### Done when
One test record produces schema-valid output locally, and no secret is committed or exposed.

---

## 2.6 — Build the full analysis pipeline

### Action from you
Run the local smoke test. Review output. If acceptable, ask OpenCode to build batch processing with conservative limits. Use a small batch first.

### Prompt 2.6
```text
Read all required project docs and inspect the current implementation. Work on Phase 2.6 only.

Implement the controlled analysis pipeline: load curated CSV; split work into configurable small batches; call the configured LLM provider; validate every output against Pydantic; attach record_id, source_url, prompt_version, schema_version, model_id and processed_at; flag low-confidence or failed rows for review; preserve source rows; export processed results to data/processed/classified_feedback.csv and JSONL.

Do not run the entire dataset automatically. Add a dry-run mode, max-records option, progress reporting, retry-once policy, quota/timeout handling and a resume mechanism that skips records already processed with the same prompt/schema/model version. Do not overwrite prior outputs without backup or an explicit flag.

Implement deterministic tests with mocked LLM responses for valid output, malformed output, unknown fields, timeout, quota error, duplicate ID and resume behaviour. Run tests and report exact results. Update STATUS.md and ROADMAP.md.
```

### Done when
The pipeline is reproducible, resumable, tested without API calls, and can process a small real batch with the user's key.

---

## 2.7 — Build golden-set validation and AI Evidence Log

### Action from you
Select approximately 20 diverse records and label them manually in a separate file BEFORE reviewing model classifications. Then ask OpenCode to compare labels.

### Prompt 2.7
```text
Read the project docs and inspect the manually labelled golden set. Work on Phase 2.7 only.

Do not alter human labels. Compare AI output with human labels using exact agreement for primary_theme and field-level agreement for group_type, user_role, settlement_status, settlement_method and evidence_status. Report numerator, denominator, percentage and unlabelled/ambiguous items. Explain that a 20-item set is small and agreement is not proof of general model accuracy.

Create docs/AI_EVIDENCE_LOG.md with: source platforms and URLs, actual dataset volume by source, collection methods, date range, inclusion/exclusion rules, cleaning/deduplication, prompt and model versions, golden-set selection method, manual labels, agreement calculations, failure categories, at least 2–3 real rejected/corrected outputs where they exist, and limitations. If fewer than 2–3 genuine errors occurred, report the actual number and do not manufacture failures.

Create a validation results CSV and tests for all calculations. Update STATUS.md and ROADMAP.md.
```

### Done when
The AI Evidence Log reports genuine results and every agreement number is reproducible.

---

## 2.8 — Quantify themes and compare opportunities

### Action from you
Review the taxonomy and AI Evidence Log. Confirm that the classified data is sufficiently complete for sample-level analysis.

### Prompt 2.8
```text
Read the project docs, curated dataset, classified output and AI Evidence Log. Work on Phase 2.8 only.

Build Pandas analysis for theme counts and percentages, source distribution, group-type distribution, user-role distribution, settlement status/method where explicitly evidenced, barrier/workaround frequency and cross-tabs where sample sizes permit. Always show counts and denominators. Include unknown and missing values instead of dropping them silently.

Create an opportunity comparison framework using: frequency within this collected sample, severity evidence, explicit link to delayed/full settlement within 7 days, product influenceability, evidence confidence and feasibility. Make it clear which values are observed from records and which are analyst judgements. Do not let an LLM invent scores. Provide a written rationale and supporting record IDs for every opportunity.

Include caveats about public-post bias, quiet settlements, source/platform bias, English-language bias and small/uneven segment counts. Do not claim population prevalence or causality. Create reproducible outputs in data/processed/ and docs/OPPORTUNITY_ANALYSIS.md. Add tests and update status/roadmap.
```

### Done when
Every opportunity can be traced to source records and its score/rationale is transparent.

---

## 2.9 — Build the interactive web application

### Action from you
Confirm the research dataset, classification pipeline and analysis outputs are ready. Ask OpenCode to build the user interface in small increments.

### Prompt 2.9
```text
Read AGENTS.md and every required project document. Inspect the current code and data before making changes. Work on Phase 2.9 only.

Build the evaluator-facing dashboard using FastAPI, Jinja2 templates, vanilla JavaScript and CSS. Do not add React, Next.js, Streamlit, a database or paid components.

The UI must include:
1. Overview: actual analysed record count, source coverage, date range and bias warning.
2. Data & Sources: source inventory, collection methods and quality summary.
3. Record Explorer: filterable records with source excerpt, URL, original/AI/human labels and confidence.
4. Theme & Segment Analysis: charts with counts, denominators and unknown values.
5. Opportunity Comparison: opportunity evidence, rationale and observed-vs-judgement labels.
6. AI Validation: golden-set size, exact/field agreement, error examples and limitations.
7. Try the Engine: use prepared sample data and allow at most 5 short custom feedback records per request.

The public demo must not require an evaluator API key. The Groq key stays server-side in Vercel environment variables. Do not persist visitor-uploaded data. Do not log full submitted text unnecessarily. Validate size, type, row count and content. Add loading states, quota/timeout messages, empty states and export options.

All displayed numbers must come from actual data. Any design placeholders must be visibly labelled and removed before release. Add responsive styling and accessibility basics. Write tests for API routes and frontend critical paths where feasible. Update README, STATUS and ROADMAP.
```

### Done when
A local evaluator can load the app, inspect prepared evidence and run a bounded custom analysis without seeing credentials.

---

## 2.10 — Deploy on Vercel and verify public use

### Action from you
1. Create a GitHub repository and push the project.
2. Create a Vercel account on the free Hobby plan if eligible for personal/non-commercial educational use.
3. Import the repository into Vercel.
4. Add `GROQ_API_KEY` and `GROQ_MODEL` in Vercel Environment Variables. Never share the key in chat.
5. Deploy and copy the public URL.

### Prompt 2.10
```text
Read all project docs and inspect the complete application. Work on Phase 2.10 only.

Prepare the FastAPI application for Vercel's current Python runtime. Verify the correct entrypoint and dependencies against current official Vercel documentation. Ensure static assets are served using the supported FastAPI/Vercel static-file approach. Keep function duration and live LLM request size conservative for Hobby limits. Do not introduce paid services.

Check that `.env`, secrets, local datasets containing unnecessary personal data, caches and local build files are excluded from Git. Add deployment notes to README. Confirm environment variable names match the code. Do not put secrets in vercel.json or frontend code.

Run all local tests and a local production-like smoke test. Then provide the exact Vercel setup steps and wait for me to perform account actions. Do not claim that the app is deployed until I provide the public URL or deployment evidence.

After deployment, test: homepage, health endpoint, prepared sample dashboard, one bounded live analysis, invalid input, quota/timeout failure, exports and source links. Record the verified URL, deployment date, test results and known limits in STATUS.md. Update ROADMAP.md only for work actually completed.
```

### Done when
Another person can open the public URL, inspect the prepared discovery analysis and run a bounded real task.

---

## 2.11 — Final Phase 2 release review

### Action from you
Open the public URL in an incognito/private browser window and ask a friend/mentor to try it. Give OpenCode any observed defects.

### Prompt 2.11
```text
Read all required project docs and inspect current deployment status. Perform a final Phase 2 release audit. Do not invent test results.

Check all PRD acceptance criteria, source attribution, actual counts, sample limitations, PII exposure, API-key security, public demo behaviour, golden-set calculation, AI Evidence Log, opportunity traceability, mobile responsiveness and Vercel Hobby compatibility.

Create docs/PHASE_2_RELEASE_CHECKLIST.md with pass/fail/not-tested for each item and evidence. Fix only confirmed defects within scope. Summarise what remains untested and what should be done in primary research (Phase 3/4 of overall project). Mark Phase 2 complete only if the public app, data evidence and AI validation are genuinely complete.
```

### Done when
The release checklist is honest, complete, and the evaluator-facing links work.

---

## Recovery prompt for any restarted OpenCode session

### Action from you
Start OpenCode from the project root and paste this whenever the agent loses context.

### Recovery prompt
```text
Recover this project from repository files, not from chat memory. Read AGENTS.md and the required docs listed there. Inspect the file tree and git status. Read docs/STATUS.md and docs/ROADMAP.md carefully. Do not edit anything yet.

Report:
1. Overall assignment objective.
2. Current Phase 2 sub-phase.
3. Locked architecture and free-tier constraints.
4. Completed work with evidence.
5. In-progress work.
6. Pending work and blockers.
7. Last tests run and their actual results.
8. The single next action I should take.

Do not restart completed work, fabricate data, or skip ahead. Wait for my instruction before editing.
```
