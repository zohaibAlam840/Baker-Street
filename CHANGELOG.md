# Changelog

## 1.0.0-rc.1

Feature complete. Every capability the specification asks for is built and
tested. Not yet run against a live database or deployed, which is why this is a
release candidate rather than 1.0.0 — see "Before this becomes 1.0.0" below.

### Scheduling engine

- 17 hard and soft constraints, each returning the reason a booking fails
  rather than a yes/no.
- Candidate generation, ranked availability search and the Fill Service
  analysis that answers "get this patient to N hours", with the binding
  constraints listed when it cannot.
- Multi-service optimisation across every configured service at once, with
  atomic approval through a Postgres function.
- Optional CP-SAT solver (`services/cp_sat_solver`, OR-Tools, Docker). It
  receives opaque ids and integer slots only — no names, contacts or
  diagnoses — and its answers are re-checked against the TypeScript rule
  engine before anything is offered. Falls back to the deterministic optimiser
  when unavailable.

### Access and safety

- Supabase authentication, with roles read from `user_profiles` rather than
  chosen by the client.
- Row-level security across the domain tables, with an access-matrix test
  suite.
- Seven roles, each scoped; audit entries on schedule changes; override
  reasons required.

### Communications

- Contact model including guardian relationships, with contact-change events.
- Email (SendGrid, with delivery receipts and an event webhook), SMS (Twilio)
  and web push, all behind explicit enable flags.

### Assistant

- Deterministic parser over the scheduling engine: the language layer chooses
  the question, the engine computes every figure.
- Optional external language model, gated behind `LLM_ASSISTANT_PHI_APPROVED`
  so it cannot be switched on without someone affirming an agreement that
  covers patient data. Falls back to the deterministic parser on any failure.

### Verified at this tag

- TypeScript: clean.
- Tests: 222 passing across 37 files.
- Migrations: 24.

### Before this becomes 1.0.0

None of these are code changes. They are the things that have never been
exercised:

- Migrations applied to a real Supabase project, on a paid plan with a signed
  business associate agreement.
- `USE_SYNTHETIC_DATA` switched off. The application refuses to run with it on
  outside local development.
- Runtime configuration supplied: service role key, SendGrid, Twilio, CP-SAT
  and the alert thresholds.
- The solver image deployed behind private HTTPS ingress.
- GitHub workflows re-enabled; their triggers were removed on 2026-10-25.
- The full release gate in `docs/PRODUCTION_RUNBOOK.md` run end to end,
  including the e2e suite, the migration dry run and `verify:role-access`.
