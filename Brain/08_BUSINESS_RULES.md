# 08 — Business Rules

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [04_DATABASE_SCHEMA.md](./04_DATABASE_SCHEMA.md) · [05_API_SPECIFICATION.md](./05_API_SPECIFICATION.md) · [09_USER_ROLES.md](./09_USER_ROLES.md)

---

## ⚠️ Status: Partial — Awaiting Full Requirements

Business rules below are extracted **only** from confirmed planning conversation items. All other domains are marked **TODO**. No AI may invent rules not listed here.

---

## 1. Rule Categories

| Category | Document Section |
|----------|------------------|
| Functional Requirements | §2 |
| Non-Functional Requirements | §3 |
| Business Rules (domain logic) | §4 |
| Assumptions | §5 |
| Constraints | §6 |
| Future Features | §7 |
| MVP Features | §8 |
| Stretch Goals | §9 |

---

## 2. Functional Requirements (Confirmed Names Only)

| ID | Module | Requirement | Detail |
|----|--------|-------------|--------|
| FR-AUTH-001 | Login | Users can authenticate to access the system | TODO — credentials, lockout, recovery |
| FR-STU-001 | Student Registration | Add new student | TODO — required fields |
| FR-STU-002 | Student Registration | Edit existing student | TODO |
| FR-STU-003 | Student Registration | Upload passport photo | TODO — format, size, storage |
| FR-STU-004 | Student Registration | Form validation before save | TODO — rules per field |
| FR-STU-005 | Student Registration | Persist student to database | TODO |
| FR-DASH-001 | Dashboard | Role-appropriate overview | TODO |
| FR-FEE-001 | School Fees | Fee management | TODO |
| FR-RES-001 | Results | Academic results management | TODO |
| FR-PAR-001 | Parent Portal | Parent access to child data | TODO |
| FR-ATT-001 | Attendance | Attendance tracking | TODO |
| FR-REP-001 | Reports | Operational reporting | TODO |
| FR-NOT-001 | Notifications | User notifications | TODO |

---

## 3. Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-001 | Configurability | Fee structures, roles, school settings should be configurable for multi-school future |
| NFR-002 | Documentation | Brain is authoritative |
| NFR-003 | Modularity | One feature module at a time |
| NFR-004 | Data integrity | Validated before persistence |
| NFR-005+ | Performance, scale, uptime | **TODO** |

---

## 4. Business Rules by Domain

### 4.1 Authentication (Login)

| Rule ID | Rule | Status |
|---------|------|--------|
| BR-AUTH-001 | Only authenticated users access protected modules | Confirmed |
| BR-AUTH-002 | Role determines accessible modules | Confirmed |
| BR-AUTH-003 | Password minimum 8 characters | Confirmed |
| BR-AUTH-004 | Passwords stored as bcrypt hashes (12 rounds) | Confirmed |
| BR-AUTH-005 | Session expires after 30 days (configurable) | Confirmed |
| BR-AUTH-006 | Failed login shows generic error (no email enumeration) | Confirmed |
| BR-AUTH-007 | Forgot password generates 1-hour token | Confirmed |
| BR-AUTH-008 | Reset password invalidates all existing sessions | Confirmed |
| BR-AUTH-009 | Users can only reset their own password | Confirmed |
| BR-AUTH-010 | Soft-deleted users cannot authenticate | Confirmed |
| BR-AUTH-011 | Inactive users (isActive=false) cannot authenticate | Confirmed |

### 4.2 Student Registration

| Rule ID | Rule | Status |
|---------|------|--------|
| BR-STU-001 | Student record must pass validation before database save | Confirmed (planning) |
| BR-STU-002 | Passport photo upload is part of registration | Confirmed (planning) |
| BR-STU-003 | Students can be added and edited | Confirmed (planning) |
| BR-STU-004+ | Unique admission number, class assignment, age rules | **TODO** |

### 4.3 School Fees

| Rule ID | Rule | Status |
|---------|------|--------|
| BR-FEE-001 | Fee structures should be configurable (multi-school intent) | Intent only |
| BR-FEE-002+ | Payment terms, partial payments, late fees, receipts | **TODO** |

### 4.4 Results

| Rule ID | Rule | Status |
|---------|------|--------|
| BR-RES-001+ | Grading scale, terms, publish workflow, parent visibility | **TODO** |

### 4.5 Parent Portal

| Rule ID | Rule | Status |
|---------|------|--------|
| BR-PAR-001+ | Parent sees only their linked children | **TODO** |
| BR-PAR-002+ | Read-only vs actionable permissions | **TODO** |

### 4.6 Attendance

| Rule ID | Rule | Status |
|---------|------|--------|
| BR-ATT-001+ | Daily vs period attendance, excused absences, notifications | **TODO** |

### 4.7 Reports

| Rule ID | Rule | Status |
|---------|------|--------|
| BR-REP-001+ | Report types, date ranges, export formats, who can generate | **TODO** |

### 4.8 Notifications

| Rule ID | Rule | Status |
|---------|------|--------|
| BR-NOT-001+ | Channels (email, SMS, in-app), triggers, opt-out | **TODO** |

---

## 5. Assumptions

| ID | Assumption |
|----|------------|
| BA-001 | System serves at least one school at MVP |
| BA-002 | Staff and parents are primary users |
| BA-003 | English-language UI initially |
| BA-004 | Web browser is the client |

---

## 6. Constraints

| ID | Constraint |
|----|------------|
| BC-001 | No business rule may be implemented without Brain documentation |
| BC-002 | Codex implements business rules in services; OpenCode displays outcomes |
| BC-003 | Changes to business rules require Brain update + owner approval |

---

## 7. Future Features

See [17_FEATURE_ROADMAP.md](./17_FEATURE_ROADMAP.md).

---

## 8. MVP Features

See [16_MVP_ROADMAP.md](./16_MVP_ROADMAP.md).

---

## 9. Stretch Goals

> **TODO:** Confirm with project owner.

| Idea | Status |
|------|--------|
| Multi-school tenant isolation | Architectural intent |
| Payment gateway integration | TODO |
| SMS notifications | TODO |
| Mobile native app | TODO |
| Biometric attendance | TODO |

---

## 10. Rule Change Process

```mermaid
flowchart LR
    A[Owner requests change] --> B[Update 08_BUSINESS_RULES.md]
    B --> C[Update 04, 05, 09 if needed]
    C --> D[Kiro reviews impact]
    D --> E[Codex implements]
    E --> F[OpenCode updates UI]
    F --> G[Update CHANGELOG + PROJECT_PROGRESS]
```

---

## 11. Open Questions

| # | Question |
|---|----------|
| Q1 | Paste full ChatGPT requirements to populate all BR-* rules |
| Q2 | Academic calendar structure (terms, semesters)? |
| Q3 | Currency and fee billing cycle? |
| Q4 | Can parents register students or admin-only? |
| Q5 | Data privacy / GDPR / local education law compliance? |

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial business rules — student registration partial, rest TODO |
