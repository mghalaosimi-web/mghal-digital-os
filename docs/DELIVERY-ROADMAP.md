# M.GH.AL Digital OS — Delivery Roadmap / خارطة التسليم

**Planning basis:** source audit and current documented gaps.  
**Schedule policy:** no approved delivery dates were found in the reviewed repository Issues or Milestones. Every target date is therefore `TBD — Awaiting Owner Confirmation`. Estimates are effort ranges, not commitments.

| Phase | Deliverable | Dependencies | Acceptance criteria | Effort estimate | Target date |
|---|---|---|---|---:|---|
| 0. Dependency security | Resolve high-severity `effect` / Prisma dependency audit | Dependency tree review; compatible package versions | `npm audit --audit-level=high` passes without forced breaking downgrade; lockfile reproducible | 0.5–2 days | TBD — Awaiting Owner Confirmation |
| 1. Database readiness | Reconcile migrations and production schema | Approved database access, backup, staging DB | Migration status documented; staging migration and rollback/recovery plan verified; production change separately approved | 1–3 days | TBD — Awaiting Owner Confirmation |
| 2. Identity and authorization | Complete user sessions, invitations, Membership and RBAC | Phase 1; identity design | Every API resource enforces workspace membership/role; negative isolation tests pass | 1–3 weeks | TBD — Awaiting Owner Confirmation |
| 3. Domain API quality | Integration tests for CRUD, audit, export and validation | Phase 2 | Tests cover success, invalid input, unauthorized access, missing resources, pagination and transaction boundaries | 1–2 weeks | TBD — Awaiting Owner Confirmation |
| 4. Content variants | Apply and verify ContentVariant migration | Phase 1; approved migration window | Production schema verified; variants can be created/read/updated with workspace authorization; failure path documented | 2–5 days | TBD — Awaiting Owner Confirmation |
| 5. Reliable scheduling | Queue, workers, idempotency and retries | Phase 2–4; queue selection | Scheduled jobs execute once logically; retries and dead-letter path tested; operational logs available | 2–4 weeks | TBD — Awaiting Owner Confirmation |
| 6. Social integrations | OAuth and provider publishing | Phase 5; provider developer approvals and credentials | Explicit user consent; secure token storage; provider contract tests; publish/failure state reconciled | 3–6 weeks | TBD — Awaiting Owner Confirmation |
| 7. AI production hardening | Provider verification, limits, observability and cost controls | Provider credentials; Phase 0 and 2 | Timeouts, safe errors, rate limits, bounded output, provider tests and spend limits verified | 1–2 weeks | TBD — Awaiting Owner Confirmation |
| 8. Operational readiness | Monitoring, backups, restore and accessibility/performance QA | Stable app and database | Alerts tested; backup restore drill completed; mobile/desktop accessibility and performance evidence attached | 1–3 weeks | TBD — Awaiting Owner Confirmation |

## Delivery rules

1. Estimates are engineering effort only; they are not due dates.
2. Production database changes, hosting changes and secrets management require separate explicit approval.
3. No feature is considered complete from a Prisma model or route file alone.
4. Each phase requires evidence: automated tests, runtime verification, or an approved operational record.
5. The project remains **Not Production Ready** until security, authorization, data recovery and end-to-end acceptance criteria are met.
