# Planned File Structure

This is the target structure for Phase 2. Folders are created in the starter kit; most application files are intentionally not written until their roadmap sub-phase.

```text
phonepe_discovery_engine/
├── AGENTS.md                         # Persistent OpenCode project instructions
├── README.md                         # Setup, usage, deployment and links
├── .gitignore                        # Ignore secrets, local raw data and build files
├── .env.example                      # Placeholder environment variables only
├── .python-version                   # Local/deploy Python version (3.12)
├── requirements.txt                  # Python runtime dependencies
├── main.py                           # Vercel FastAPI entrypoint (created during build phase)
├── vercel.json                       # Optional Vercel function configuration (only if needed)
│
├── docs/
│   ├── PRD.md                         # Product requirements and acceptance criteria
│   ├── ARCHITECTURE.md                # System design, data flow and hosting constraints
│   ├── ROADMAP.md                     # Phase 2.0–2.11 execution sequence
│   ├── STATUS.md                      # Durable current state and next action
│   ├── DECISIONS.md                   # Architecture decision record
│   ├── DATA_DICTIONARY.md             # Raw and AI output fields/enums
│   ├── FILE_STRUCTURE.md              # Purpose of every major file/folder
│   ├── OPENCODE_PROMPTS.md            # Step-by-step prompts and user actions
│   ├── CONTEXT_RECOVERY_REPORT.md     # Point-in-time context recovery snapshot (2.0.1)
│   ├── SOURCE_STRATEGY.md             # Approved source/query/permission strategy
│   ├── COLLECTION_GUIDE.md            # Manual collection and de-identification steps
│   ├── DATA_QUALITY_REPORT.md         # Actual collection and cleaning statistics
│   ├── AI_EVIDENCE_LOG.md              # Sources, golden set, agreement and corrections
│   ├── OPPORTUNITY_ANALYSIS.md         # Evidence-backed opportunity comparison
│   └── PHASE_2_RELEASE_CHECKLIST.md    # Final Phase 2 release audit (2.11)
│
├── app/
│   ├── __init__.py
│   ├── main.py                        # FastAPI app, templates and static mount
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes/
│   │       ├── health.py              # Health/version endpoint
│   │       ├── summary.py             # Dashboard summary metrics
│   │       ├── records.py             # Record explorer filters/pagination
│   │       ├── analyze.py             # Bounded live LLM analysis endpoint
│   │       ├── opportunities.py       # Opportunity comparison endpoint
│   │       └── validation.py          # Golden-set report endpoint
│   ├── core/
│   │   ├── config.py                  # Environment/config handling
│   │   └── security.py                # Upload limits and secret-safe helpers
│   ├── schemas/
│   │   ├── input.py                   # Incoming feedback schema
│   │   ├── classification.py          # Pydantic LLM output schema
│   │   └── responses.py                # API response schemas
│   └── services/
│       ├── ingestion.py                # CSV loading/validation
│       ├── cleaning.py                 # Normalisation and deduplication
│       ├── llm_provider.py             # Provider interface
│       ├── groq_provider.py            # Groq adapter
│       ├── classifier.py               # Prompt, batching and validation
│       ├── metrics.py                  # Pandas aggregations
│       ├── opportunities.py            # Opportunity comparison logic
│       └── evidence_log.py              # Validation/evidence report generation
│
├── prompts/
│   └── classify_feedback_v1.md        # Versioned classification system prompt
│
├── config/
│   └── schemas/
│       └── classification_v1.json     # JSON Schema matching Pydantic output
│
├── data/
│   ├── raw/                            # Local working data; gitignored by default
│   ├── processed/
│   │   ├── curated_feedback.csv        # De-identified permitted research sample
│   │   └── classified_feedback.csv     # Versioned AI classifications
│   ├── validation/
│   │   ├── golden_set.csv              # Approximately 20 human-labelled records
│   │   └── validation_results.csv      # Comparison output
│   └── templates/
│       ├── raw_feedback_template.csv
│       └── source_inventory_template.csv
│
├── templates/
│   └── index.html                      # Dashboard HTML (Jinja2)
├── static/
│   ├── css/styles.css                  # Responsive dashboard styles
│   └── js/app.js                       # UI interaction and API requests
│
└── tests/
    ├── test_cleaning.py
    ├── test_schemas.py
    ├── test_metrics.py
    ├── test_classifier.py
    └── test_api.py
```

## File lifecycle
- `AGENTS.md` and `docs/*` are created/maintained from Phase 2.0 onward.
- Collection templates are created in 2.2; curated data in 2.3.
- Taxonomy/schemas are implemented in 2.4.
- Prompt and LLM integration are implemented in 2.5.
- Analysis services are implemented in 2.6–2.8.
- API/frontend files are implemented in 2.9.
- `main.py`, Vercel configuration and deployment validation are finalised in 2.10.
- Do not create empty application files merely to make the tree look complete. Create files when their sub-phase is reached.
