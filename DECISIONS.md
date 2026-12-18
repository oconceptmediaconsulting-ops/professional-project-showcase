# Architecture decisions and production gaps
| Project | Decision | Production evolution |
| --- | --- | --- |
| Analytics | Local fixture data and PostgreSQL views; compute weighted ratios | Tenant RLS, validated ingestion, attribution reconciliation |
| CRM | Deterministic lead scoring with local storage and event adapter | Authenticated API, durable storage, event processing, access control |
| ROI calculator | Pure calculation module and explicit assumptions | Scenario storage, cohort/LTV modelling, attribution ranges |
| Content planner | Rules-based local provider and explicit approval workflow | Secure model gateway, moderation, persistence, approval roles |
| Website toolkit | Static HTML heuristics | Browser accessibility testing, Lighthouse and field data, manual review |

These are portfolio demonstrations, not client deliverables. All metrics and sample companies are fictional.
