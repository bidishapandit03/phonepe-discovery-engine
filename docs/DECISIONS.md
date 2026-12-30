# Architecture and Product Decisions

## ADR-001 — Use FastAPI on Vercel instead of Streamlit
- Status: Accepted as target architecture
- Context: User selected Vercel for hosting. Streamlit is not the natural deployment target for Vercel Functions.
- Decision: Use FastAPI as a Vercel Python application with a simple HTML/CSS/vanilla-JS frontend.
- Rationale: Vercel's Python runtime supports FastAPI; avoids operating a separate frontend and backend service.
- Consequences: UI code is slightly more manual than Streamlit, but deployment stays within one project. Keep public demo requests small and stateless.

## ADR-002 — Groq is the initial LLM provider
- Status: Provisional
- Context: No paid tools or API usage permitted.
- Decision: Start with Groq free tier, keep provider/model configurable and validate current account limits before live analysis.
- Consequences: Quotas and model availability may change. Do not hardcode assumptions; add a backup provider only if necessary.

## ADR-003 — Use repository CSV/JSON data, no database in Phase 2
- Status: Accepted for MVP
- Context: Small research dataset and free-tier constraint.
- Decision: Version de-identified curated research data and precomputed results in the repository. Keep public demo uploads in memory only.
- Consequences: No multi-user persistence or permanent visitor-upload storage. This is acceptable for evaluator demo.

## ADR-004 — Manual or explicitly permitted collection only
- Status: Accepted
- Context: Assignment says use only permitted sources and do not scrape logged-in pages or apps.
- Decision: Prefer manual collection or official/permitted APIs; document method and access constraints for every source.
- Consequences: Collection is slower but traceable and lower risk.

## Future decision log template
### ADR-XXX — Title
- Status: Proposed / Accepted / Superseded
- Context:
- Decision:
- Alternatives:
- Consequences:
