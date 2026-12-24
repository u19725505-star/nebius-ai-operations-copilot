# Architecture Notes

**Status: intentionally undecided.**

The project concept has not yet been selected. No application framework, database, hosting provider, model, or partner integration is committed by this starter document.

## Design requirements

1. The selected solution must use at least one eligible Nebius product meaningfully.
2. If hosted model inference is used, route inference directly through Nebius Token Factory rather than a third-party model router.
3. If Nebius AI Cloud compute is used for the core AI workload, that workload must run on Nebius AI Cloud.
4. Optional partner tools must perform real runtime work and be relevant to the user journey.
5. Any external write action must be gated by explicit user approval and appropriate confirmation.
6. Credentials must be stored as environment secrets, never in source code.
7. The application must degrade clearly when a provider is unavailable or a credit limit is reached.

## Decisions to record

| Decision | Status |
|---|---|
| Problem and project concept | Pending |
| Runtime and framework | Pending |
| Nebius product and integration | Pending |
| Model and exact model identifier | Pending |
| Optional partner integrations | Pending |
| Data storage | Pending |
| Hosting and try-out URL | Pending |
| Test and evaluation strategy | Pending |
