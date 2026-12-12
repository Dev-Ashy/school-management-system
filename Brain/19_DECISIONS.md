# 19 — Technical Decisions

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [01_ARCHITECTURE_RULES.md](./01_ARCHITECTURE_RULES.md) · [02_TECH_STACK.md](./02_TECH_STACK.md) · [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md)

---

## 1. Purpose

This document records all major technical decisions made during the project lifecycle. Each decision includes context, rationale, and status.

Decisions here are **binding** unless explicitly overridden by the project owner.

---

## 2. Decision Log

| ID | Decision | Date | Status | Owner |
|----|----------|------|--------|-------|
| TD-001 | Dark mode support retained in CSS foundation | 2026-07-11 | Approved | Owner |
| TD-002 | TypeScript compiler target remains ES2017 | 2026-07-11 | Approved | Owner |
| TD-003 | No optional dependencies without explicit justification | 2026-07-11 | Approved | Owner |
| TD-004 | Tailwind config corrected (remove Pages Router paths) | 2026-07-11 | Approved | Owner |
| TD-005 | Autoprefixer added as standard PostCSS plugin | 2026-07-11 | Approved | Owner |
| TD-006 | Line ending normalization via .gitattributes | 2026-07-11 | Approved | Owner |
| TD-007 | Auth library: Auth.js (NextAuth v5) | 2026-07-11 | Approved | Owner |
| TD-008 | Database: PostgreSQL with Prisma | 2026-07-11 | Approved | Owner |
| TD-009 | Primary keys: UUIDs on all tables | 2026-07-11 | Approved | Owner |
| TD-010 | Audit fields: createdAt, updatedAt, createdBy, updatedBy | 2026-07-11 | Approved | Owner |
| TD-011 | Soft delete via deletedAt timestamp | 2026-07-11 | Approved | Owner |
| TD-012 | 6 roles: SUPER_ADMIN, ADMIN, PRINCIPAL, BURSAR, TEACHER, PARENT | 2026-07-11 | Approved | Owner |
| TD-013 | SaaS architecture: no school-specific hardcoding | 2026-07-11 | Approved | Owner |
| TD-014 | Forgot password: pluggable email service | 2026-07-11 | Approved | Owner |
| TD-015 | Edge Runtime: dynamic require for bcrypt in Auth.js | 2026-07-12 | Approved | Owner |
| TD-016 | Auth config split: `lib/auth.config.ts` for Node.js routes | 2026-07-12 | Approved | Owner |
| TD-017 | 9 roles: added VICE_PRINCIPAL, RECEPTIONIST, LIBRARIAN | 2026-07-12 | Approved | Owner |
| TD-018 | Schema extended to 18 models: Student, Teacher, Guardian, Fee, Scholarship, Result, Attendance, etc. | 2026-07-12 | Approved | Owner |
| TD-019 | UUID v4 primary keys with audit fields on all models | 2026-07-12 | Approved | Owner |
| TD-020 | Soft delete via `deletedAt` on all data entities | 2026-07-12 | Approved | Owner |
| TD-021 | Death Benefit scholarship: auto-covers orphans in nursery/pry/sec until graduation from that level | 2026-07-12 | Approved | Owner |
| TD-022 | Scholarship types: FULL, TUITION, EXAM, WAEC, NECO, SIBLING, PARTIAL, CUSTOM, DEATH_BENEFIT | 2026-07-12 | Approved | Owner |
| TD-023 | Performance: Turbopack enabled for dev, image optimization, gzip brotli, singleton Prisma client | 2026-07-12 | Approved | Owner |
| TD-024 | Dark mode CSS variables removed from globals.css (simplified theme) | 2026-07-12 | Approved | Owner |
| TD-025 | Dashboard uses lazy-loaded components with Suspense boundaries | 2026-07-12 | Approved | Owner |

---

## 3. Decision Details

### TD-001 — Dark Mode Support

**Context:** `globals.css` contains dark mode CSS variables using `prefers-color-scheme: dark`. The UI guidelines (`07_UI_GUIDELINES.md`) marked dark mode as "TODO — confirm if required."

**Decision:** Retain dark mode CSS variables in the foundation. They are lightweight, zero-cost, and enable future theme toggle without refactoring.

**Rationale:** Modern enterprise SaaS platforms expect dark mode. Keeping the CSS foundation now avoids a larger refactor later. Implementation of the toggle can wait for Phase 13 (Settings).

**Impact:** `globals.css` retains `@media (prefers-color-scheme: dark)` block.

---

### TD-002 — TypeScript Compiler Target

**Context:** `tsconfig.json` targets `ES2017`. Modern Next.js 15 apps typically target `ES2022` for private class fields, logical assignment operators, and better tree-shaking.

**Decision:** Keep `ES2017` for now.

**Rationale:** Changing the target affects all transpiled code and could introduce runtime issues on older browsers. The benefit (marginally smaller output, newer syntax) does not justify the risk in Phase 0.5. Revisit when browser support requirements are confirmed.

**Impact:** No change to `tsconfig.json` target.

---

### TD-003 — Optional Dependencies

**Context:** The audit identified optional Tailwind plugins (`@tailwindcss/typography`, `@tailwindcss/forms`) and other utilities (Prettier, date-fns).

**Decision:** No optional dependencies installed without explicit justification and owner approval.

**Rationale:** Every dependency increases bundle size, maintenance surface, and security audit scope. The Brain (`02_TECH_STACK.md:53`) requires: "No new dependency without updating this document and `CHANGELOG.md`."

**Impact:** `package.json` only gains dependencies when a module requires them (e.g., Zod for validation in Phase 1, Auth.js for authentication in Phase 1).

---

### TD-004 — Tailwind Config Correction

**Context:** `tailwind.config.ts` includes `./pages/**/*.{js,ts,jsx,tsx,mdx}` in the `content` array. The project uses App Router, not Pages Router. This path matches nothing.

**Decision:** Remove the Pages Router path. Keep only App Router paths.

**Rationale:** Dead configuration paths create confusion and should not exist in production config.

**Impact:** `tailwind.config.ts` content array updated to match actual project structure.

---

### TD-005 — Autoprefixer

**Context:** `postcss.config.mjs` includes `tailwindcss` but not `autoprefixer`. Autoprefixer is a standard PostCSS plugin that adds vendor prefixes for cross-browser CSS compatibility.

**Decision:** Add `autoprefixer` to PostCSS config.

**Rationale:** Autoprefixer is not optional — it is a standard part of the Tailwind CSS PostCSS pipeline. It ensures CSS works across browsers without manual prefix management. It is included in the `postcss` dependency already installed.

**Impact:** `postcss.config.mjs` gains `autoprefixer: {}` plugin.

---

### TD-007 — Auth Library: Auth.js (NextAuth v5)

**Context:** Phase 1 requires authentication. Options evaluated: Auth.js v5, custom auth, Clerk.

**Decision:** Use Auth.js (NextAuth v5) with Credentials provider.

**Rationale:** Native Next.js App Router integration, database sessions, built-in CSRF protection, role injection via callbacks, free and open source. Best fit for a commercial SaaS product.

**Impact:** Dependencies: `next-auth@beta`, `@auth/prisma-adapter`, `bcryptjs`. Session strategy: database.

---

### TD-008 — Database: PostgreSQL with Prisma

**Context:** Phase 1 requires database for user storage and sessions.

**Decision:** Use PostgreSQL with Prisma ORM.

**Rationale:** Prisma's recommended default, native JSONB for future configurable settings, scales to multi-school architecture, Neon free tier available.

**Impact:** Prisma schema uses PostgreSQL-specific types. `DATABASE_URL` points to PostgreSQL instance.

---

### TD-009 — UUID Primary Keys

**Context:** Schema design requires primary key strategy.

**Decision:** All tables use UUID v4 as primary keys (`@default(uuid())`).

**Rationale:** Prevents ID enumeration attacks, works across distributed systems, no sequential leaks, standard for SaaS products.

**Impact:** All `id` fields are `String @default(uuid())` in Prisma.

---

### TD-010 — Audit Fields

**Context:** Every record needs accountability.

**Decision:** All tables include `createdAt`, `updatedAt`, `createdBy`, `updatedBy`.

**Rationale:** Standard audit trail for compliance and debugging. `createdBy` and `updatedBy` are UUIDs referencing User.

**Impact:** All Prisma models include these fields. Service layer populates them from session.

---

### TD-011 — Soft Delete

**Context:** Records should be recoverable.

**Decision:** All tables include `deletedAt DateTime?`. Null = active, non-null = soft-deleted.

**Rationale:** Prevents accidental data loss, enables recovery, maintains referential integrity.

**Impact:** All queries must filter `WHERE deletedAt IS NULL` unless explicitly including deleted records.

---

### TD-012 — Six Roles for MVP

**Context:** User specified 6 roles for the system.

**Decision:** SUPER_ADMIN, ADMIN, PRINCIPAL, BURSAR, TEACHER, PARENT.

**Rationale:** Covers platform management, school administration, financial operations, academic operations, and parent access. Principal ≠ Admin permissions (defined in RBAC phase).

**Impact:** Prisma `Role` enum has 6 values. Middleware and permission checks reference these.

---

### TD-013 — SaaS Architecture

**Context:** System must not be school-specific.

**Decision:** No hardcoded school names, logos, or configurations. Everything configurable via database.

**Rationale:** Commercial SaaS product — must support multiple schools with different branding and settings.

**Impact:** School configuration (name, logo, motto, colors, sessions, terms, fees, grading) all stored in database. UI reads from config.

---

### TD-014 — Pluggable Email Service

**Context:** Forgot password requires email sending.

**Decision:** Build complete forgot password flow with token generation. Email sending designed as pluggable service.

**Rationale:** Decouples auth from email provider. SMTP integration added later when provider is selected.

**Impact:** `lib/services/email.service.ts` defines interface. Implementation is placeholder. Token flow works end-to-end.

### TD-006 — Line Ending Normalization

**Context:** All tracked files show as modified in git status, likely due to CRLF (Windows) vs LF (Linux/WSL) line ending differences.

**Decision:** Add `.gitattributes` to enforce consistent line endings.

**Rationale:** Prevents git noise on every operation and ensures consistency across Windows and Linux development environments.

**Impact:** New `.gitattributes` file at repository root.

---

## 4. Pending Decisions

These decisions are required before the referenced phase can begin:

| ID | Decision | Options | Recommendation | Required By |
|----|----------|---------|----------------|-------------|
| PD-001 | Database engine | PostgreSQL, MySQL, SQLite | PostgreSQL | Phase 1 |
| PD-002 | Auth library | Auth.js, custom | Auth.js | Phase 1 |
| PD-003 | Package manager | npm, pnpm | npm (already in use) | Phase 1 |
| PD-004 | Student login access | Yes, No | No (MVP scope) | Phase 1 |
| PD-005 | School branding assets | Provide, placeholder | Provide logo/colors/photos | Phase 2 |
| PD-006 | Student field definitions | Per requirements | Owner must define | Phase 4 |
| PD-007 | Grading scale structure | Numeric, letter, custom | Owner must define | Phase 9 |
| PD-008 | Fee billing cycle | Term, monthly, custom | Owner must define | Phase 7 |
| PD-009 | Attendance granularity | Daily, period-based | Owner must define | Phase 10 |
| PD-010 | Notification channels | In-app, email, SMS | In-app (MVP) | Phase 12 |

---

## 5. Decision Process

```mermaid
flowchart LR
    A[Technical need identified] --> B[Lead Engineer proposes]
    B --> C{Owner decision required?}
    C -->|No| D[Implement and log here]
    C -->|Yes| E[Present options to owner]
    E --> F[Owner decides]
    F --> G[Log decision here]
    G --> D
```

All technical decisions must be logged in this document before implementation.

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial decisions from Phase 0.5 audit |
