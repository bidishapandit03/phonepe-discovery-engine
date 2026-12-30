## Context recovery report (historical snapshot)

> Recorded during Phase 2.0.1 before the 2026-12-30 documentation consistency cleanup. Status statements and listed discrepancies describe that point in time only; see `docs/STATUS.md` and `docs/ROADMAP.md` for current state.

All requested docs live under `phonepe_discovery_engine/` (cwd is `PhonePe`).

**1. What are we building?** A free-tier-first, evidence-led FastAPI web app (`PhonePe AI Discovery Engine`) that turns permitted public conversations about shared expenses in India into traceable, structured evidence and a transparent comparison of product opportunities. Researcher-facing demo on Vercel; no final problem/MVP decided in Phase 2.

**2. Business problem investigated?** Increase the percentage of shared expenses fully settled within 7 days of being added (every participant's share paid, in-app or recorded as paid). The underlying user problem is deliberately unknown and must emerge from evidence.

**3. Locked stack?** Python 3.12, FastAPI + Pydantic, Pandas, Groq API free tier (provider/model configurable via `GROQ_API_KEY`/`GROQ_MODEL`; Gemini only if Groq fails free limits), Jinja2/server-rendered HTML + vanilla JS/CSS, CSV/JSON repo dataset, GitHub, Vercel Hobby (personal/non-commercial educational use — verify terms). No Streamlit, React/Next.js, DB, queues, or paid infra without documented approval.

**4. Architecture?** Single FastAPI app on Vercel Python runtime, stateless request-driven functions; offline research flow (permitted public sources → de-identify → clean/dedupe → batched LLM → Pydantic validation → human review → processed CSV/JSON → Pandas metrics) and bounded public demo flow (≤5 records/request, in-memory only, no durable writes). Services for ingestion, cleaning, LLM provider adapter, classifier, metrics, opportunities, evidence log; endpoints `/`, `/api/health`, `/api/summary`, `/api/records`, `/api/analyze`, `/api/opportunities`, `/api/validation`, `/api/export`.

**5. Research & privacy constraints?** Only permitted public/manual/official-API collection; no logged-in/private/app scraping; de-identify PII; never invent sources, records, quotes, dates, labels, metrics, or accuracy; distinguish direct evidence vs inference vs `unknown`/`insufficient_evidence`; sample frequencies ≠ population prevalence; document survivorship/complaint/platform/language bias and missing quiet settlements; ~20 human-labelled golden set created before model comparison; ≥2–3 real rejected/corrected AI outputs; no secrets in code/logs/JS; Vercel uploads processed in memory.

**6. Phase 2 sub-phases?** 2.0 repo & durable context; 2.1 research source strategy; 2.2 templates & data dictionary; 2.3 collect/curate public feedback; 2.4 taxonomy & output schema; 2.5 prompt & LLM provider; 2.6 analysis pipeline; 2.7 golden-set validation & AI Evidence Log; 2.8 quantification & opportunity comparison; 2.9 dashboard/evaluator experience; 2.10 Vercel deployment & verification; plus 2.11 final release review in `OPENCODE_PROMPTS.md`.

**7. Completed so far?** Starter documentation and empty folder scaffold exist (AGENTS.md, README.md, 8 requested docs + OPENCODE_PROMPTS.md, .gitignore, .env.example, .python-version, requirements*.txt, empty `app/`, `config/schemas/`, `data/`, `prompts/`, `static/`, `templates/`, `tests/`). No application code, no collected data, no tests run, no deployment. `STATUS.md` claims Phase 1 product understanding + iOS walkthrough done and stack selected.

**8. Next sub-phase?** 2.1 — Research source strategy (this session is the 2.0.1 context-recovery check; 2.0 artifacts exist but STATUS/ROADMAP still say "Not started"). Note `docs/STATUS.md:9` and `docs/ROADMAP.md:3` are stale.

**9. Actions required from you?** (a) Approve resolving the stale status/roadmap and minor doc inconsistencies below; (b) set up an isolated Git repo/GitHub for `phonepe_discovery_engine` (currently untracked in `/Users/bidishapandit/PM Resources`, 0 commits); (c) agree the source/query protocol for 2.1 before any collection; (d) later create a Groq key and put it only in local `.env` / Vercel env vars.

**Documentation integrity check**: All 8 requested docs exist and are substantively consistent on goals, stack, guardrails, and workflow. Discrepancies:
- `docs/STATUS.md:3`, `docs/STATUS.md:9`, `docs/STATUS.md:35`, `docs/ROADMAP.md:3` say Phase 2.0 not started / folder must be created, contradicting the existing scaffold; `docs/STATUS.md:39` next action still says run Prompt 2.0.
- Folder name `phonepe-discovery-engine/` in `docs/FILE_STRUCTURE.md:6` and `docs/OPENCODE_PROMPTS.md:15` vs actual `phonepe_discovery_engine/`.
- `docs/FILE_STRUCTURE.md:19` references roadmap "2.0–2.11", but `docs/ROADMAP.md` ends at 2.10 (2.11 exists in `docs/OPENCODE_PROMPTS.md:306`).
- `docs/ARCHITECTURE.md:71` says `prompts/classify_feedback.md` vs `prompts/classify_feedback_v1.md` in `docs/FILE_STRUCTURE.md:61` and `docs/OPENCODE_PROMPTS.md:172`.

Waiting for your instructions.
