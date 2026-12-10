<p align="center">
  <img src="assets/mghal-digital-os-cover.svg" alt="M.GH.AL Digital OS — project cover" width="100%"/>
</p>

![Status](https://img.shields.io/badge/status-foundation%20%2F%20in%20development-D4AF37?style=flat-square) ![Stack](https://img.shields.io/badge/stack-Next.js%20%7C%20Prisma%20%7C%20PostgreSQL-0B1220?style=flat-square) ![Part of](https://img.shields.io/badge/M.GH.AL-Ecosystem-D4AF37?style=flat-square)

[العربية](#العربية) · [English](#english)

> **Operational statement:** This repository contains a working application foundation and implemented API slices. It is **not certified production-ready**. The visible dashboard still identifies itself as a foundation-phase interface; multi-user authorization, reliable background publishing, and production deployment are not verified as complete.

---

## العربية

### 1. هوية المشروع

- **الاسم:** M.GH.AL Digital OS
- **النوع:** نظام تشغيل رقمي شخصي لإدارة الأعمال والمحتوى والمعرفة والعمليات.
- **المالك:** Mohammed Ghaleb Alaosimi
- **العلامة الجامعة:** M.GH.AL
- **الانتماء:** Part of the M.GH.AL Ecosystem
- **المستودع:** [mghal-digital-os](https://github.com/mghalaosimi-web/mghal-digital-os)

### 2. نظرة عامة والخلفية

يهدف النظام إلى توفير مساحة تشغيل موحدة لإدارة المشاريع والمهام والمعرفة والمحتوى، مع أساس قابل للتوسع لإضافة الأتمتة والمساعدين الذكيين. التنفيذ الحالي هو **أساس تقني قيد التطوير**، وليس نظام ERP أو منصة نشر اجتماعي مكتملة.

### 3. المشكلة والأهداف

**المشكلة:** تشتت إدارة العمل والمحتوى والمعرفة بين أدوات منفصلة، وصعوبة تتبع الحالة والنشاط في مكان واحد.

**الأهداف:**
- جمع إدارة المشاريع والمهام والمحتوى والمعرفة في مساحة عمل.
- توفير واجهات API موثقة ومتحقق من مدخلاتها.
- الاحتفاظ بسجل تدقيق للعمليات المدعومة.
- توفير نقطة توليد مسودات AI مع إبقاء المراجعة والنشر تحت تحكم المالك.
- تأسيس حدود معمارية تسمح بإضافة workers وتكاملات لاحقاً دون الادعاء بأنها موجودة الآن.

### 4. المستخدمون المستهدفون والمتطلبات

النطاق الحالي موجّه إلى مالك مساحة العمل. دعم فرق متعددة، وتفويض الصلاحيات، وعزل بيانات المستخدمين ما زال يتطلب استكمال المصادقة وRBAC وفحوص العضوية على الخادم.

### 5. الميزات المثبتة من الكود

| المجال | ما يثبته المستودع | التصنيف |
|---|---|---|
| المشاريع والمهام | مسارات CRUD ونماذج Prisma | Implemented — Needs Verification |
| قاعدة المعرفة | مسارات CRUD والبحث ونموذج KnowledgeItem | Implemented — Needs Verification |
| المحتوى | CRUD وحالات المحتوى وحقول الجدولة | Implemented — Needs Verification |
| التقويم التحريري | مكوّن تقويم ومسارات محتوى ذات scheduledAt | Implemented — Needs Verification |
| سجل التدقيق | AuditEvent ومسار قراءة مع ترقيم صفحات | Implemented — Needs Verification |
| تصدير البيانات | مسار تصدير JSON موثق في docs/API.md | Implemented — Needs Verification |
| بوابة المالك | OWNER_API_TOKEN وجلسة موقعة HttpOnly | Implemented — Needs Verification |
| تحديد المعدل | Upstash sliding-window لتسجيل الدخول وتوليد AI | Implemented — Needs Verification |
| مسودات AI | API لخدمة متوافقة مع OpenAI؛ لا تنشر تلقائياً | Implemented — Needs Verification |
| واجهة لوحة التحكم | واجهة RTL تأسيسية؛ بعض عناصر العرض وصفية/تمهيدية | In Progress |
| تعدد المستخدمين وRBAC | جداول موجودة؛ تدفقات وصلاحيات كاملة غير مثبتة | Planned / In Progress |
| النشر الاجتماعي والعمال الخلفيون | لا يوجد ناشر خلفي مكتمل مثبت | Not Implemented |

وجود Model أو API route لا يثبت وحده أن تجربة المستخدم أو اتصال الإنتاج مكتمل. التصنيف التفصيلي في [التقييم التشغيلي](docs/OPERATIONAL-STATUS.md).

### 6. المعمارية وتدفق العمل

التطبيق مبني حالياً كـ Next.js App Router مع API routes، وPrisma كطبقة بيانات، وPostgreSQL كمخزن مستهدف. تستخدم مسارات الإدارة حراسة المالك والتحقق من المدخلات. تعتمد حدود المعدل على Upstash Redis. نقطة AI تتصل بمزود متوافق مع OpenAI عند ضبط إعداداته.

![M.GH.AL Digital OS architecture](docs/diagrams/architecture.svg)

![M.GH.AL Digital OS request workflow](docs/diagrams/request-workflow.svg)

![M.GH.AL Digital OS Prisma data model](docs/diagrams/data-model.svg)

**تنبيه:** مخطط Postiz موجود كمصدر Git submodule مثبت في `integrations/postiz`، ويُتحقق من commit والترخيص في CI. هذا لا يعني أن خدمات Postiz أو النشر الاجتماعي مفعّلة داخل Digital OS.

### 7. المكدس التقني

الإصدارات المعلنة أدناه مأخوذة من `package.json` على الفرع الأساسي الذي تمت مراجعته:

- Node.js: `>=22.0.0 <23`
- Next.js: `16.4.5`
- React / React DOM: `19.3.1`
- TypeScript: `^5.9.3`
- Prisma Client / CLI: `^6.19.0`
- PostgreSQL عبر Prisma
- Zod: `^4.1.12`
- Upstash Redis و`@upstash/ratelimit`
- GitHub Actions للتحقق المستمر

### 8. تصميم قاعدة البيانات

يعرض `prisma/schema.prisma` نماذج: User, Workspace, Membership, Project, Task, KnowledgeItem, ContentItem, ContentVariant, AuditEvent, UserSession, WorkspaceInvitation. توجد ثلاث مجموعات migrations في المستودع عند المراجعة. لا يثبت ذلك أن كل migration مطبقة على قاعدة الإنتاج.

**قيد مهم:** توثيق المشروع يذكر أن جدول `ContentVariant` غير موجود في قاعدة الإنتاج التي جرى وصفها سابقاً؛ لذلك تبقى نسخ القنوات الاجتماعية غير متاحة في الإنتاج حتى تنفيذ ترحيل معتمد والتحقق منه. لم تُنفّذ أي migration أو كتابة على قاعدة بيانات ضمن هذه الدفعة.

### 9. المصادقة والأمن

- حراسة المالك تعتمد `OWNER_API_TOKEN` بطول أدنى 32 حرفاً.
- جلسة المالك موقعة بـ HMAC وتستخدم Cookie من نوع HttpOnly.
- فحص أصل الطلب موجود في حراسة API.
- تحقق Zod صارم في مسارات API المختارة.
- Rate limiting لتسجيل الدخول: 8 محاولات لكل 15 دقيقة.
- Rate limiting لتوليد AI: 12 طلباً لكل 10 دقائق.
- في الإنتاج، غياب Redis يؤدي إلى فشل مغلق في مسارات تحديد المعدل.
- لا توجد حتى الآن مصادقة متعددة المستخدمين أو تحقق عضوية/RBAC شامل لكل مورد.

لا تضع الأسرار في المستودع أو في متغيرات `NEXT_PUBLIC_*`. راجع [Security](docs/SECURITY.md).

### 10. واجهات API

تشمل المسارات الموجودة في شجرة المصدر: `/api/workspaces`, `/api/projects`, `/api/tasks`, `/api/knowledge`, `/api/content`, `/api/audit`, `/api/export`, `/api/ai/generate`, `/api/health`, و`/api/ready`. راجع [مرجع API](docs/API.md) قبل استهلاك أي endpoint.

### 11. الاختبارات والتحقق

يحتوي المستودع على اختبارات Node test ضمن `tests/*.test.mjs`، ويشغّل CI فحص الأسرار، وتدقيق التبعيات، وPrisma validation/generation، والاختبارات، وTypeScript، والبناء.

**آخر تحقق CI عُثر عليه للفرع الأساسي:** فشل تشغيل 3 ديسمبر 2026 في خطوة `npm audit --audit-level=high` بسبب ثلاث ثغرات عالية في الحزمة الانتقالية `effect <=3.22.0` القادمة عبر `@prisma/config`؛ وتوقفت الخطوات اللاحقة في ذلك التشغيل. فحص الأسرار نجح. لا تُعد هذه النتيجة دليلاً على فشل الاختبارات أو البناء؛ بل لم تُنفّذ تلك الخطوات في ذلك التشغيل. يلزم تحديث تبعيات آمن ثم إعادة تشغيل CI كاملاً.

### 12. النشر والتشغيل

- لا يوجد عنوان إنتاج تم التحقق منه واعتماده في هذه المراجعة.
- لا تعتمد على رابط Render قديم بوصفه إنتاجاً.
- `/api/health` فحص liveness ولا يثبت اتصال قاعدة البيانات.
- `/api/ready` يفحص PostgreSQL وRedis ومتطلبات الإعداد.
- لم تُجرَ تغييرات على الاستضافة أو متغيرات البيئة أو قواعد البيانات ضمن هذه الدفعة.

### 13. الحالة التشغيلية والمشكلات المعروفة

الحالة العامة: **Foundation / In Development — Not Production Ready**.

أهم الفجوات: إزالة الثغرات عالية الخطورة في التبعيات، التحقق من قاعدة الإنتاج والترحيلات، إكمال عضوية Workspace وRBAC، اختبارات التكامل وE2E، تخزين الملفات الدائم، queue/workers، النشر الاجتماعي، المراقبة والنسخ الاحتياطي واختبار الاستعادة.

### 14. خارطة الطريق

الجدول والتبعيات ومعايير القبول وتقديرات الجهد في [خارطة التسليم](docs/DELIVERY-ROADMAP.md). لا توجد تواريخ تسليم معتمدة مثبتة في Issues أو Milestones التي تمت مراجعتها؛ لذلك كل Target Date هو `TBD — Awaiting Owner Confirmation`.

### 15. التثبيت والإعداد والتطوير

المتطلبات: Node.js 22.x وPostgreSQL. أنشئ نسخة محلية من `.env.example` باسم `.env.local` واضبط القيم محلياً فقط.

```bash
npm ci
npx prisma generate
npm run dev
```

أوامر التحقق:

```bash
npm run typecheck
npm test
npm run build
npx prisma validate
```

لا تشغّل `prisma migrate deploy` أو `db push` على أي بيئة مشتركة أو إنتاجية كجزء من خطوات التطوير العادية دون مراجعة وموافقة منفصلة.

### 16. الصور والرسومات

- غلاف المشروع: [assets/mghal-digital-os-cover.svg](assets/mghal-digital-os-cover.svg)
- المعمارية: [docs/diagrams/architecture.svg](docs/diagrams/architecture.svg)
- دورة الطلب: [docs/diagrams/request-workflow.svg](docs/diagrams/request-workflow.svg)
- لا تتوفر في هذا التغيير لقطات شاشة إنتاجية موثقة؛ لا نستخدم صوراً تخيلية للواجهة.

### 17. الترخيص والإسناد

لم يتم اعتماد ترخيص مستقل لتطبيق M.GH.AL Digital OS في هذه المراجعة. مصدر Postiz المضمّن في `integrations/postiz` يخضع لـ AGPL-3.0 وفق ملف الترخيص المثبت داخله. لا يعني ذلك أن كامل تطبيق Digital OS أصبح تلقائياً مرخصاً بالترخيص نفسه؛ يجب تقييم حدود الدمج والتوزيع قبل أي إصدار. راجع ملفات Postiz والإشعارات الأصلية.

### 18. روابط المشروع والمطور

- [المستودع](https://github.com/mghalaosimi-web/mghal-digital-os)
- [M.GH.AL Digital Automation](https://github.com/mghalaosimi-web/mghal-digital-automation)
- [M.GH.AL Content Studio](https://github.com/mghalaosimi-web/mghal-content-os)
- [M.GH.AL GitHub](https://github.com/mghalaosimi-web)
- [الموقع الشخصي الرسمي](https://mghalaosimi-web.vercel.app)
- [LinkedIn](https://www.linkedin.com/in/mohammed-alaosimi-038155443/)
- [ORCID](https://orcid.org/0009-0000-6007-3170)
- [Credly](https://www.credly.com/users/mohammed-ghaleb-al-aosimi)

---

## English

### 1. Project Identity

- **Name:** M.GH.AL Digital OS
- **Category:** Personal digital operations workspace.
- **Owner:** Mohammed Ghaleb Alaosimi
- **Umbrella brand:** M.GH.AL
- **Ecosystem relationship:** Part of the M.GH.AL Ecosystem
- **Repository:** [mghal-digital-os](https://github.com/mghalaosimi-web/mghal-digital-os)

### 2. Overview and Background

M.GH.AL Digital OS is intended to consolidate project, task, knowledge, and content operations in one workspace, with an extensible foundation for future automation and AI assistance. The current repository represents an **application foundation under development**, not a completed ERP or social publishing platform.

### 3. Problem Statement and Objectives

The project addresses fragmented work and content operations across disconnected tools. Its objectives are to centralize core workspace records, expose validated APIs, record supported audit events, provide owner-controlled AI draft generation, and establish modular boundaries for future workers and integrations.

### 4. Target Users and Requirements

The current access model is owner-oriented. Team collaboration, multi-user identity, workspace membership enforcement, and role-based authorization are not verified as complete.

### 5. Verified Feature Inventory

| Area | Evidence in repository | Status |
|---|---|---|
| Projects and tasks | CRUD API routes and Prisma models | Implemented — Needs Verification |
| Knowledge base | CRUD/search routes and KnowledgeItem model | Implemented — Needs Verification |
| Content management | CRUD routes, workflow states, schedule fields | Implemented — Needs Verification |
| Editorial calendar | Calendar component and scheduled content fields | Implemented — Needs Verification |
| Audit log | AuditEvent model and paginated read route | Implemented — Needs Verification |
| JSON export | Export route documented in docs/API.md | Implemented — Needs Verification |
| Owner gate | OWNER_API_TOKEN and signed HttpOnly session | Implemented — Needs Verification |
| Rate limiting | Upstash sliding-window limiters for login and AI | Implemented — Needs Verification |
| AI drafts | OpenAI-compatible server route; no auto-publishing | Implemented — Needs Verification |
| Dashboard | Foundation-phase RTL interface; some content is presentational | In Progress |
| Multi-user RBAC | Related database models exist; complete flows/guards are not verified | Planned / In Progress |
| Social publishing and workers | No complete background publisher verified | Not Implemented |

A schema or route alone does not prove a complete user-facing or production workflow. See [Operational Status](docs/OPERATIONAL-STATUS.md).

### 6. Architecture and Workflow

The current application uses Next.js App Router API routes, Prisma, PostgreSQL, Upstash Redis for rate limiting, and an OpenAI-compatible provider for draft generation when configured.

![M.GH.AL Digital OS architecture](docs/diagrams/architecture.svg)

![M.GH.AL Digital OS request workflow](docs/diagrams/request-workflow.svg)

The Postiz source is pinned as a Git submodule under `integrations/postiz` and checked by CI. This does not mean Postiz services or social publishing are active inside Digital OS.

### 7. Technology Stack

Versions read from the reviewed base branch's `package.json`:

- Node.js `>=22.0.0 <23`
- Next.js `16.4.5`
- React / React DOM `19.3.1`
- TypeScript `^5.9.3`
- Prisma Client / CLI `^6.19.0`
- PostgreSQL, Zod `^4.1.12`
- Upstash Redis and `@upstash/ratelimit`
- GitHub Actions

### 8. Database Design

The Prisma schema defines User, Workspace, Membership, Project, Task, KnowledgeItem, ContentItem, ContentVariant, AuditEvent, UserSession, and WorkspaceInvitation. Three migration directories were present during review. Their presence does not prove they have all been applied to production.

The existing project documentation reports that `ContentVariant` is not present in the production database previously reviewed. Social channel variants therefore remain unavailable in production until an approved migration is applied and verified. No database migration or write was performed in this documentation batch.

### 9. Authentication and Security

The owner gate uses a server-side `OWNER_API_TOKEN` with a 32-character minimum and a signed HMAC HttpOnly cookie. API origin checks and Zod validation are present in selected routes. Login throttling is 8 attempts per 15 minutes; AI generation throttling is 12 requests per 10 minutes. Production rate limiting fails closed when Redis is unavailable.

There is no complete multi-user authentication, membership enforcement, or RBAC implementation verified across all resources. Never expose secrets through Git or `NEXT_PUBLIC_*` variables. See [Security](docs/SECURITY.md).

### 10. API Architecture

The source tree includes routes for workspaces, projects, tasks, knowledge, content, audit, export, AI generation, health, and readiness. Refer to [API Reference](docs/API.md) for request details and access requirements.

### 11. Testing and CI

The repository includes Node test files under `tests/*.test.mjs`. CI is configured for secret scanning, dependency auditing, Prisma validation/generation, unit tests, TypeScript checks, and a production build.

**Latest base-branch CI run found:** the December 3, 2026 run failed at `npm audit --audit-level=high` because of three high-severity findings in transitive `effect <=3.22.0`, pulled through `@prisma/config`. Subsequent validation, test, typecheck, and build steps were skipped in that run. Secret scanning passed. This is not evidence that those skipped steps failed; the dependency issue must be remediated safely and the full CI pipeline rerun.

### 12. Deployment and Operations

No production URL was verified and approved during this review. Do not treat an old Render URL as an active production environment. `/api/health` is a liveness check; `/api/ready` checks PostgreSQL, Redis, and required configuration. No hosting, environment-variable, or database settings were changed.

### 13. Operational Status and Known Issues

Overall status: **Foundation / In Development — Not Production Ready**.

Remaining work includes resolving the high-severity dependency audit, verifying production database migrations, completing workspace membership and RBAC, integration and E2E tests, durable file storage, queue/workers, social publishing, monitoring, backups, and restore testing.

### 14. Roadmap

Phases, dependencies, acceptance criteria, effort estimates, and target-date policy are documented in [Delivery Roadmap](docs/DELIVERY-ROADMAP.md). No approved due dates were found in the reviewed Issues or Milestones; all target dates are `TBD — Awaiting Owner Confirmation`.

### 15. Installation, Configuration, and Development

Requirements: Node.js 22.x and PostgreSQL. Copy `.env.example` to a local `.env.local` and configure secrets locally.

```bash
npm ci
npx prisma generate
npm run dev
```

Verification commands:

```bash
npm run typecheck
npm test
npm run build
npx prisma validate
```

Do not run production or shared-database migrations as part of routine local setup without a separate review and approval.

### 16. Screenshots and Diagrams

- Project cover: [assets/mghal-digital-os-cover.svg](assets/mghal-digital-os-cover.svg)
- Architecture: [docs/diagrams/architecture.svg](docs/diagrams/architecture.svg)
- Request workflow: [docs/diagrams/request-workflow.svg](docs/diagrams/request-workflow.svg)
- No verified production screenshots were available for this documentation change; no mock UI images are presented as real screenshots.

### 17. License and Attribution

No standalone license for the M.GH.AL Digital OS application was confirmed in this review. The Postiz source pinned under `integrations/postiz` carries AGPL-3.0 according to its included license. This does not automatically establish that the entire Digital OS application is licensed under AGPL-3.0; distribution and integration boundaries require review before release.

### 18. Project and Developer Links

- [Repository](https://github.com/mghalaosimi-web/mghal-digital-os)
- [M.GH.AL Digital Automation](https://github.com/mghalaosimi-web/mghal-digital-automation)
- [M.GH.AL Content Studio](https://github.com/mghalaosimi-web/mghal-content-os)
- [M.GH.AL GitHub](https://github.com/mghalaosimi-web)
- [Official Portfolio](https://mghalaosimi-web.vercel.app)
- [LinkedIn](https://www.linkedin.com/in/mohammed-alaosimi-038155443/)
- [ORCID](https://orcid.org/0009-0000-6007-3170)
- [Credly](https://www.credly.com/users/mohammed-ghaleb-al-aosimi)

---

---

## M.GH.AL Technology Ecosystem | منظومة M.GH.AL التقنية

**Part of the M.GH.AL Technology Ecosystem**  
**Developed and maintained by Mohammed Ghaleb Alaosimi (M.GH.AL).**

An independent project identity within the M.GH.AL technology ecosystem.

This repository represents its own product and retains its product name, purpose, and visual identity while being documented under the M.GH.AL parent identity.

### Official Developer & Contact Links | الروابط الرسمية للمطور

- **Official Portfolio:** https://mghalaosimi-web.vercel.app
- **GitHub:** https://github.com/mghalaosimi-web
- **LinkedIn:** https://www.linkedin.com/in/mohammed-alaosimi-038155443/
- **ORCID:** https://orcid.org/0009-0000-6007-3170
- **Credly:** https://www.credly.com/users/mohammed-ghaleb-al-aosimi
- **Instagram:** https://www.instagram.com/q_v94/
- **TikTok:** https://www.tiktok.com/@m.gh.al.2006

---

<p align="center"><strong>Part of the M.GH.AL Technology Ecosystem</strong></p>
<p align="center">Developed and maintained by <strong>Mohammed Ghaleb Alaosimi</strong>.</p>
<p align="center">جزء من منظومة M.GH.AL التقنية — تطوير وصيانة محمد غالب العصيمي.</p>
