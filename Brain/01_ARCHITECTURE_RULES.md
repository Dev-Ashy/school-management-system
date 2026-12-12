# 01 — Architecture Rules

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [02_TECH_STACK.md](./02_TECH_STACK.md) · [03_FOLDER_STRUCTURE.md](./03_FOLDER_STRUCTURE.md) · [12_DO_NOT_TOUCH.md](./12_DO_NOT_TOUCH.md)

---

## 1. Architectural Vision

SMS follows a **modular monolith** architecture within a single Next.js application, with clear separation between:

- **Presentation** (pages, components, layouts)
- **Application logic** (services, validation, business rules)
- **Data access** (Prisma ORM, database)
- **Cross-cutting concerns** (auth, logging, error handling)

Long-term intent: design for **multi-school configurability** without premature multi-tenant complexity in MVP.

---

## 2. Core Principles

| # | Principle | Rule |
|---|-----------|------|
| P1 | Brain first | No application code until Brain is reviewed and committed |
| P2 | Single source of truth | Brain documents override ad-hoc AI suggestions |
| P3 | Bounded contexts | Each feature module owns its UI + API + data slice |
| P4 | No invented logic | Undocumented behavior → TODO, not implementation |
| P5 | Thin routes, fat services | API routes delegate to service layer |
| P6 | Config over hardcode | School settings, fees, roles should be data-driven (future-proof) |
| P7 | Fail secure | Deny by default; explicit permission grants |
| P8 | One module per commit cycle | Complete, test, document, commit one feature at a time |

---

## 3. System Context

```mermaid
C4Context
    title School Management System — Context
    Person(admin, "School Admin", "Manages school operations")
    Person(teacher, "Teacher/Staff", "Enters attendance and results")
    Person(parent, "Parent/Guardian", "Views child information")
    System(sms, "SMS Web App", "Next.js application")
    SystemDb(db, "Database", "PostgreSQL via Prisma")
    Rel(admin, sms, "Uses")
    Rel(teacher, sms, "Uses")
    Rel(parent, sms, "Uses")
    Rel(sms, db, "Reads/Writes")
```

> **TODO:** Confirm database engine (PostgreSQL assumed as Prisma default — verify with project owner).

---

## 4. Layered Architecture

```mermaid
flowchart TB
    subgraph Client
        UI[React Components / Pages]
    end
    subgraph Server
        API[API Routes / Server Actions]
        SVC[Service Layer]
        VAL[Validation]
        AUTH[Auth Middleware]
    end
    subgraph Data
        PRISMA[Prisma Client]
        DB[(Database)]
    end
    UI --> API
    API --> AUTH
    AUTH --> VAL
    VAL --> SVC
    SVC --> PRISMA
    PRISMA --> DB
```

### Layer Responsibilities

| Layer | Location (expected) | Responsibility |
|-------|---------------------|----------------|
| UI | `Project/app/`, `Project/components/` | Rendering, forms, client state |
| API | `Project/app/api/` | HTTP interface, status codes, auth checks |
| Services | `Project/lib/services/` | Business rules, orchestration |
| Validation | `Project/lib/validations/` | Input schemas (e.g., Zod) |
| Data | `Project/prisma/` | Schema, migrations, seeds |
| Auth | `Project/lib/auth/`, `Project/middleware.ts` | Sessions, roles, guards |

> **TODO:** Confirm exact folder paths after `create-next-app` scaffold.

---

## 5. Module Boundaries

Each feature is a **module** with isolated ownership:

| Module | UI Owner | API Owner | Review Owner |
|--------|----------|-----------|--------------|
| Auth / Login | OpenCode | Codex | Kiro |
| Student Registration | OpenCode | Codex | Kiro |
| Dashboard | OpenCode | Codex | Kiro |
| School Fees | OpenCode | Codex | Kiro |
| Results | OpenCode | Codex | Kiro |
| Parent Portal | OpenCode | Codex | Kiro |
| Attendance | OpenCode | Codex | Kiro |
| Reports | OpenCode | Codex | Kiro |
| Notifications | OpenCode | Codex | Kiro |

Cross-module changes require architect review (Kiro) and Brain update.

---

## 6. Multi-School Readiness (Future)

Design guidelines for eventual multi-school support:

| Concern | MVP Approach | Future Approach |
|---------|--------------|-----------------|
| School identity | Single school config | `schoolId` on tenant-scoped tables |
| Fee structures | School-level config table | Per-school fee templates |
| User roles | Global role enum + permissions | Per-school role assignments |
| Branding | Single theme | Per-school logo/colors |

> **TODO:** Confirm whether MVP is strictly single-school or multi-tenant from day one.

---

## 7. Communication Patterns

| Pattern | Use When | Avoid When |
|---------|----------|------------|
| REST API routes | CRUD, external consumers | Simple server-only mutations (consider Server Actions) |
| Server Actions | Form submissions, internal mutations | Complex public API |
| Direct Prisma in components | Never | Always — use services |
| Client-side data fetching | Dashboards, dynamic lists | Sensitive operations without auth |

> **TODO:** Finalize Server Actions vs API routes policy after scaffold.

---

## 8. Error Handling

| Layer | Strategy |
|-------|----------|
| API | Consistent JSON error shape `{ error: string, code?: string }` |
| Services | Throw typed domain errors |
| UI | User-friendly messages; log technical detail server-side |
| Auth | 401 unauthenticated, 403 unauthorized — never leak existence of resources |

---

## 9. Forbidden Architectural Changes

Without explicit project owner approval:

- Switching frameworks (e.g., away from Next.js)
- Introducing microservices
- Adding unapproved databases or ORMs
- Bypassing Prisma for raw queries (except documented exceptions)
- Storing secrets in source control

See [12_DO_NOT_TOUCH.md](./12_DO_NOT_TOUCH.md).

---

## 10. Architecture Decision Records (ADR)

| ADR | Decision | Status |
|-----|----------|--------|
| ADR-001 | Next.js App Router for full-stack app | Proposed |
| ADR-002 | Prisma as ORM | Proposed |
| ADR-003 | Tailwind CSS for styling | Proposed |
| ADR-004 | Modular monolith (not microservices) | Proposed |
| ADR-005 | Brain at repo root, separate from Project/ | Approved |

> **TODO:** Move ADRs to `Documents/adr/` as they are ratified.

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial architecture rules |
