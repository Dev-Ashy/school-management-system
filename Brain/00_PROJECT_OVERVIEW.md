# 00 — Project Overview

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [01_ARCHITECTURE_RULES.md](./01_ARCHITECTURE_RULES.md) · [16_MVP_ROADMAP.md](./16_MVP_ROADMAP.md) · [17_FEATURE_ROADMAP.md](./17_FEATURE_ROADMAP.md)

---

## 1. Project Name

**School Management System (SMS)**

---

## 2. Executive Summary

SMS is a web-based school administration platform intended to manage core school operations: student records, fees, academic results, attendance, parent access, reporting, and notifications.

The long-term vision (from planning discussions) is to build a **configurable, multi-school product** — not a one-off single-school build. Fee structures, user roles, and school settings should be designed for reuse across institutions.

> **Status:** Requirements are partially defined. Detailed business rules, data models, and API contracts are marked TODO until the full requirements conversation is incorporated.

---

## 3. Problem Statement

Schools need a centralized system to:

- Register and manage students
- Track fees and payments
- Record and publish academic results
- Monitor attendance
- Give parents visibility into their children's progress
- Generate operational reports
- Send notifications to stakeholders

---

## 4. Goals

### Primary Goals

| Goal | Description | Status |
|------|-------------|--------|
| G1 | Centralized student lifecycle management | Planned |
| G2 | Fee management and tracking | Planned |
| G3 | Role-based access for staff, parents, and admins | Planned |
| G4 | Configurable school settings for multi-tenant future | Planned (architectural intent) |

### Secondary Goals

| Goal | Description | Status |
|------|-------------|--------|
| G5 | Parent self-service portal | Planned |
| G6 | Attendance tracking | Planned |
| G7 | Reporting and analytics | Planned |
| G8 | Notification system | Planned |

---

## 5. Stakeholders

| Stakeholder | Interest | TODO |
|-------------|----------|------|
| School administrators | Full system control | Confirm specific permissions |
| Teachers / staff | Student data, attendance, results entry | Confirm role boundaries |
| Parents / guardians | View child progress, fees, notifications | Confirm portal scope |
| Students | TODO | Confirm if students have login access |
| IT / developers | Maintainable, documented codebase | Defined via Brain |
| Project owner | Delivery on roadmap, quality | TBD |

---

## 6. Scope

### In Scope (Confirmed from Planning)

- Authentication / login
- Student registration (add, edit, passport upload, validation, persistence)
- Dashboard
- School fees module
- Results module
- Parent portal
- Attendance module
- Reports module
- Notifications module

### Out of Scope (Until Confirmed)

> **TODO:** Define explicit out-of-scope items with project owner (e.g., payroll, library, transport, LMS integration).

---

## 7. Requirements Classification

### Functional Requirements (Known — Detail Pending)

| ID | Requirement | Priority | Detail Status |
|----|-------------|----------|---------------|
| FR-001 | User login | High | TODO — auth method, MFA, password policy |
| FR-002 | Student registration (CRUD) | High | Partial — add/edit/upload passport/validate/save |
| FR-003 | Dashboard | High | TODO — widgets, role-specific views |
| FR-004 | School fees | High | TODO — fee types, payment flow, receipts |
| FR-005 | Results | Medium | TODO — grading system, term structure |
| FR-006 | Parent portal | Medium | TODO — allowed actions vs read-only |
| FR-007 | Attendance | Medium | TODO — daily vs period, excused absences |
| FR-008 | Reports | Medium | TODO — report types, export formats |
| FR-009 | Notifications | Medium | TODO — channels (email, SMS, in-app) |

### Non-Functional Requirements

| ID | Requirement | Target | Status |
|----|-------------|--------|--------|
| NFR-001 | Maintainability | Brain-driven, modular code | Defined |
| NFR-002 | Multi-school readiness | Configurable settings architecture | Intent only — TODO detail |
| NFR-003 | Security | Role-based access, secure auth | TODO — see [13_SECURITY_GUIDELINES.md](./13_SECURITY_GUIDELINES.md) |
| NFR-004 | Performance | TODO | Not defined |
| NFR-005 | Availability / uptime | TODO | Not defined |
| NFR-006 | Accessibility | TODO | Not defined |
| NFR-007 | Localization | TODO | Not defined |

### Assumptions

| ID | Assumption | Risk if Wrong |
|----|------------|---------------|
| A-001 | Web application (browser-based) | Architecture mismatch |
| A-002 | Next.js + React + Prisma stack (see [02_TECH_STACK.md](./02_TECH_STACK.md)) | Stack change required |
| A-003 | Single deployment initially, multi-school later | Over/under-engineering |
| A-004 | English UI initially | i18n rework needed |

### Constraints

| ID | Constraint |
|----|------------|
| C-001 | Brain must be completed before application code |
| C-002 | No invented business logic — TODO until confirmed |
| C-003 | Documentation in Markdown |
| C-004 | Brain lives outside `Project/` at repository root |
| C-005 | Multiple AI tools collaborate — boundaries in [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md) |

### Future Features (Post-MVP)

See [17_FEATURE_ROADMAP.md](./17_FEATURE_ROADMAP.md).

### MVP Features

See [16_MVP_ROADMAP.md](./16_MVP_ROADMAP.md).

### Stretch Goals

> **TODO:** Confirm with project owner (e.g., mobile app, offline mode, biometric attendance, payment gateway integration).

---

## 8. Repository Layout (High Level)

```text
School-Management-System/
├── Brain/           ← This documentation (constitution)
├── Project/         ← Application source code
├── Documents/       ← External docs, contracts, specs
├── Designs/         ← UI/UX mockups, wireframes
├── Assets/          ← Images, logos, static media
├── Database/        ← Migrations exports, seeds, DB docs
└── Tasks/           ← Sprint/task tracking for AI team
```

See [03_FOLDER_STRUCTURE.md](./03_FOLDER_STRUCTURE.md) for full detail.

---

## 9. Development Workflow

```mermaid
flowchart LR
    A[Read Brain] --> B[Pick task from Tasks/]
    B --> C[Implement one module]
    C --> D[Review against DoD]
    D --> E[Update PROJECT_PROGRESS]
    E --> F[Git commit]
    F --> B
```

1. Build and review Brain → commit
2. Scaffold project → commit
3. Build **one feature module at a time** → commit after each completed module
4. Keep `PROJECT_PROGRESS.md` and `Tasks/CURRENT_TASK.md` synchronized

---

## 10. Success Criteria

- [ ] Brain complete and reviewed
- [ ] Project scaffolded per [02_TECH_STACK.md](./02_TECH_STACK.md)
- [ ] MVP modules delivered per [16_MVP_ROADMAP.md](./16_MVP_ROADMAP.md)
- [ ] Each module meets [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md)
- [ ] Security baseline per [13_SECURITY_GUIDELINES.md](./13_SECURITY_GUIDELINES.md)

---

## 11. Open Questions (TODO)

| # | Question | Owner |
|---|----------|-------|
| Q1 | Full ChatGPT requirements conversation — paste into project for Brain v1.1 | Project owner |
| Q2 | Target country/region (affects fees, grading, calendar)? | Project owner |
| Q3 | Number of schools at launch (single vs multi-tenant)? | Project owner |
| Q4 | Payment integration required in MVP? | Project owner |
| Q5 | Hosting and domain preferences? | Project owner |
| Q6 | Student user accounts — yes or no? | Project owner |

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial overview from planning conversation |
