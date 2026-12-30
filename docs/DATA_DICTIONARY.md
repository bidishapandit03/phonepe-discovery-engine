# Data Dictionary — Version 0.1

This is a proposed initial schema. Revise it after reviewing the source strategy. Do not assume missing facts.

## A. Raw feedback CSV columns

| Column | Type | Required | Description |
|---|---|---:|---|
| record_id | string | Yes | Stable unique ID, e.g. FB-0001 |
| source_platform | enum/string | Yes | play_store, app_store, reddit, youtube, blog, forum, other |
| source_name | string | Yes | App/community/channel/publication name |
| source_url | URL/string | Yes where available | Public URL to original item |
| published_at | date/string | No | Publication date when visible |
| collected_at | date | Yes | Date research item was collected |
| language | string | No | Language of original feedback |
| product_context | enum | Yes | phonepe, competitor, generic_shared_expense, offline_behaviour, unclear |
| feedback_text | string | Yes | De-identified text or short relevant excerpt |
| source_context | string | No | Small amount of surrounding context needed to interpret item |
| collector_notes | string | No | Human notes; distinguish from user-authored text |
| permission_method | string | Yes | manual_public_view, official_api, permitted_export, other_documented |
| inclusion_status | enum | Yes | included, excluded, needs_review |
| exclusion_reason | string | No | Why excluded or held for review |

## B. AI classification fields

| Field | Type / allowed values | Notes |
|---|---|---|
| primary_theme | enum | social_discomfort, forgetfulness_attention, trust_accuracy, recording_friction, settlement_reconciliation, payment_timing_liquidity, group_norms_expectations, coordination, discoverability_usability, other, not_relevant, insufficient_evidence |
| secondary_themes | list[enum] | Zero or more, only when evidenced |
| group_type | enum | trip, flatmates, friends, colleagues, couple, family, mixed, other, unknown |
| user_role | enum | initial_payer, participant_who_owes, creditor, coordinator, mixed, unknown |
| settlement_status | enum | settled_within_7_days, settled_after_7_days, partially_settled, unsettled, unknown |
| settlement_method | enum | in_app_upi, other_upi, cash, offset_or_netting, other, unknown |
| stated_barrier | string/unknown | Barrier directly stated by source, otherwise `not_stated` |
| stated_workaround | string/unknown | Workaround directly stated by source, otherwise `not_stated` |
| user_stated_need | string/unknown | Do not invent an unmet need; use `not_stated` where absent |
| evidence_excerpt | string | Short quote fragment supporting the classification |
| evidence_status | enum | direct, inferred, unknown |
| inference_note | string | Explain model inference separately from source facts |
| confidence | enum | high, medium, low |
| needs_human_review | boolean | True for low confidence, ambiguous or conflicting evidence |
| prompt_version | string | Version of prompt used |
| schema_version | string | Version of output schema |
| model_id | string | Exact model ID used |
| processed_at | datetime | Processing timestamp |

## C. Validation fields

| Field | Description |
|---|---|
| human_primary_theme | Manually assigned primary theme |
| human_group_type | Manually assigned group type |
| human_settlement_status | Manually assigned settlement status |
| human_settlement_method | Manually assigned settlement method |
| human_evidence_status | Direct/inferred/unknown from human review |
| exact_primary_theme_match | Boolean |
| field_match_details | Per-field comparison |
| reviewer_decision | accept_model, correct_model, reject_record, needs_adjudication |
| correction_reason | Explanation of correction/rejection |

## D. Taxonomy principles
- Taxonomy is provisional and must be reviewed against real collected examples.
- One record may have one primary theme and several secondary themes.
- Do not label settlement status or method unless stated or strongly evidenced; otherwise use unknown.
- Distinguish expense creation problems from post-entry settlement problems.
- Distinguish an actual user problem from a feature request or preference.
- Do not equate negative sentiment with severity.
