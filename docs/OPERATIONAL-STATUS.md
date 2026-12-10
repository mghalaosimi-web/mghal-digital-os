# M.GH.AL Digital OS — Operational Status / الحالة التشغيلية

**Reviewed against:** the `main` source tree, package manifest, Prisma schema, API routes, CI workflow, and existing project documentation.  
**Review date:** 2026-12-10.  
**Overall classification:** Foundation / In Development — Not Production Ready.

## Status legend

- **Verified & Working:** behavior observed through a current successful test or runtime check.
- **Implemented — Needs Verification:** implementation exists in source; full end-to-end or production behavior was not freshly verified.
- **In Progress:** partial implementation or incomplete workflow.
- **Planned:** documented future work without complete implementation.
- **Not Implemented:** no working implementation identified.
- **Deprecated:** superseded or no longer recommended.

## Feature register

| Area | Evidence inspected | Classification | Gap / acceptance evidence still required |
|---|---|---|---|
| Next.js application shell | `package.json`, `src/app/layout.tsx`, `src/app/page.tsx` | Implemented — Needs Verification | Responsive browser QA at mobile and desktop widths |
| Arabic RTL interface | App page and global styles | Implemented — Needs Verification | Accessibility and real-device visual QA |
| Workspaces | `src/app/api/workspaces`, Prisma Workspace | Implemented — Needs Verification | Workspace authorization and integration tests |
| Projects | `src/app/api/projects`, Prisma Project | Implemented — Needs Verification | Cross-workspace isolation tests |
| Tasks | `src/app/api/tasks`, Prisma Task | Implemented — Needs Verification | Lifecycle and authorization integration tests |
| Knowledge base | `src/app/api/knowledge`, Prisma KnowledgeItem | Implemented — Needs Verification | Search, pagination, and data isolation tests |
| Content CRUD and scheduling fields | `src/app/api/content`, Prisma ContentItem | Implemented — Needs Verification | UI-to-database workflow and scheduler verification |
| Editorial calendar | `src/components/editorial-calendar.tsx` | Implemented — Needs Verification | Browser interaction and persisted schedule verification |
| Audit log | `src/app/api/audit`, Prisma AuditEvent | Implemented — Needs Verification | Confirm coverage of every mutation; verify transaction boundaries |
| JSON export | `src/app/api/export`, `docs/API.md` | Implemented — Needs Verification | Large dataset and privacy tests |
| Owner authentication gate | `src/lib/owner-session.ts`, `src/lib/api-auth.ts` | Implemented — Needs Verification | Cookie flags, expiry, origin and deployment tests |
| Login rate limiting | `src/lib/login-rate-limit.ts` | Implemented — Needs Verification | Redis integration and abuse tests |
| AI rate limiting | `src/lib/ai-rate-limit.ts` | Implemented — Needs Verification | Redis integration and concurrency tests |
| AI draft generation | `src/app/api/ai/generate/route.ts` | Implemented — Needs Verification | Provider contract tests, timeout/retry policy, live provider verification |
| PostgreSQL data model | `prisma/schema.prisma` | Implemented — Needs Verification | Verify production schema/migration state; no live DB check in this review |
| Prisma migrations | `prisma/migrations/` (three migration directories) | Implemented — Needs Verification | Reconcile migration history with production before any release |
| ContentVariant production table | Existing roadmap states table absent in production | In Progress | Approved migration, backup, staging validation, production verification |
| Multi-user authentication | UserSession and WorkspaceInvitation models exist; full flows not evidenced | In Progress | Registration, login/logout, session revocation, invitations |
| Membership and RBAC | Membership model exists; complete per-resource guards not evidenced | Not Implemented | Server-side authorization tests for every resource |
| Social OAuth and publishing | No complete integration/publisher flow verified | Not Implemented | Provider apps, OAuth, token storage, publishing workers |
| Queue and background workers | No working worker/queue found in current app structure | Not Implemented | Durable queue, retries, idempotency, dead-letter handling |
| File/object storage | Environment placeholders only | Planned | Select provider, threat model, retention and upload controls |
| Observability and recovery | Health/readiness routes exist; backup/restore not verified | In Progress | Monitoring, alerts, scheduled backup and restore drill |

## Security and CI findings

- `OWNER_API_TOKEN` is server-side and must be at least 32 characters.
- Owner session uses an HMAC-SHA256 signature and a seven-day expiry.
- API guard checks request origin and uses timing-safe token comparison.
- Login rate limit: 8 attempts / 15 minutes.
- AI generation rate limit: 12 requests / 10 minutes.
- Production readiness requires configured and reachable PostgreSQL and Upstash Redis.
- The latest base-branch workflow found (2026-12-03) failed at dependency audit: three high-severity findings in transitive `effect <=3.22.0` via `@prisma/config`. Secret scan passed. Later Prisma, test, typecheck and build steps were skipped by fail-fast behavior.
- Do not apply `npm audit fix --force` blindly: the audit output proposed a breaking Prisma downgrade. Resolve the dependency path deliberately in a separate code change.

## Deployment assessment

No production URL or current production deployment was independently verified. The old Render reference is not accepted as production evidence. The readiness endpoint checks configured and reachable PostgreSQL and Redis; it does not prove the full product workflow.

## Scope boundary for this closure batch

Documentation and SVG diagrams only. No application source, dependencies, Prisma migrations, database records, environment variables, deployment configuration, or hosting settings were changed.
