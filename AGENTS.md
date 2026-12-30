# OpenCode Project Instructions — PhonePe AI Discovery Engine

## Always read first
Before making changes, read these files in order:
1. `docs/PRD.md`
2. `docs/ARCHITECTURE.md`
3. `docs/ROADMAP.md`
4. `docs/DATA_DICTIONARY.md`
5. `docs/FILE_STRUCTURE.md`
6. `docs/STATUS.md`
7. `docs/DECISIONS.md`

## Project goal
Build a free-tier-first, evidence-led AI discovery web application that analyses permitted, publicly available conversations about shared expenses in India. The project supports a Product Management assignment for PhonePe. It must discover, classify, quantify and compare potential user problem areas related to shared-expense settlement within seven days.

## Locked technical direction
- IDE: Cursor on macOS.
- Coding agent: OpenCode.
- Language: Python 3.12.
- API/web framework: FastAPI.
- Hosting: Vercel Hobby (personal/non-commercial educational use only; verify current terms before deploy).
- LLM: Groq API free tier as first provider; keep provider/model configurable. Do not hardcode a model assumption. A Gemini adapter may be considered only if Groq cannot meet requirements within free limits.
- Data processing: Pandas and Pydantic.
- UI: simple server-rendered HTML plus vanilla JavaScript and CSS. Do not introduce React, Next.js, Streamlit, databases, queues, or paid infrastructure unless the user explicitly approves a documented change.
- Source control: GitHub.
- Dataset: CSV/JSON files in the repository, with source URLs and de-identified text. Never commit API keys, personal identifiers, or raw content that platform terms prohibit retaining.

## Product and research guardrails
- Do not decide the final user problem or MVP in this phase. The evidence must determine that later.
- Treat the PhonePe iOS walkthrough as one exploratory audit, not representative user research.
- Distinguish direct evidence, AI inference, and unknown information.
- Never invent sources, records, quotes, collection dates, sample sizes, labels, metrics, model accuracy, user interviews, or findings.
- Do not scrape logged-in pages, private communities, apps, or pages where access/collection is not permitted. Prefer manual collection or documented official/public APIs and respect source terms and rate limits.
- Do not infer settlement speed, payment method, group type, user role, or sentiment if the source does not say so. Use `unknown` / `insufficient_evidence`.
- Public-conversation frequency describes this collected sample only; it is not population prevalence.
- Public posts are biased toward people with something to say. Explicitly document survivorship, complaint, platform and language biases, plus the absence of quiet-settlement evidence.
- De-identify usernames, handles, phone numbers, UPI IDs, bank details, and other personal information. Do not collect private interview data in this engine.
- Keep short evidence excerpts and the source URL for traceability; do not republish large copyrighted text blocks.
- Use a manually labelled golden set of about 20 records. Human labels must be created before comparing model output. Report exact agreement and field-level agreement transparently.
- Keep 2–3 concrete examples where AI output was rejected or corrected, with reason and final human decision; if fewer genuine errors occur, report the actual number and do not manufacture examples.

## Engineering rules
- Never put secrets in source code, committed files, prompts, logs, or frontend JavaScript.
- Local secrets go in `.env`; production secrets go in Vercel Environment Variables. Commit only `.env.example` with placeholders.
- `.env`, keys, local caches, personal raw data, and machine-specific files must be gitignored.
- Vercel Functions are request-driven and should be treated as stateless. Do not rely on local disk writes for durable storage. The curated sample dataset is read-only in the deployment. Uploaded/live test data is processed in memory and returned to the caller; do not retain it.
- Keep live demo requests small and bounded (initially 5 records per request; configurable after tests) to protect free LLM quotas and Vercel Hobby limits.
- The full research dataset should be analysed locally or in controlled batches; do not run the full corpus through an LLM in a single public request.
- Build deterministic tests with mock LLM responses. Unit tests must not consume API credits.
- Validate every LLM output with Pydantic. Retry malformed output at most once, then mark the record `needs_review` rather than inventing a result.
- Add source ID, prompt version, model ID, processing timestamp and classification status to analysis records.
- Maintain clear logging without logging secrets or unnecessary user content.
- Use type hints, small functions, helpful comments and graceful error handling.
- Do not add dependencies without explaining why and updating `requirements.txt`.

## Required workflow after each task
1. Inspect the current files before editing.
2. Work only on the requested sub-phase; do not silently skip ahead.
3. Run relevant tests and report exact commands/results.
4. Update `docs/STATUS.md` with completed work, files changed, tests run, blockers and next sub-phase.
5. Update `docs/DECISIONS.md` if a technical/product decision changes.
6. Keep `docs/ROADMAP.md` aligned with actual progress.
7. Summarise what the user must do next. Never claim deployment or external account actions succeeded unless verified.

## When context is lost or a new session starts
Read the seven files under “Always read first”, inspect `git status`, then tell the user: current phase/sub-phase, completed items, pending items, blockers, and the single next action. Do not restart or overwrite existing work.
