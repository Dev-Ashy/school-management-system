# 16 — MVP Roadmap

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [17_FEATURE_ROADMAP.md](./17_FEATURE_ROADMAP.md) · [PROJECT_PROGRESS.md](./PROJECT_PROGRESS.md) · [00_PROJECT_OVERVIEW.md](./00_PROJECT_OVERVIEW.md)

---

## 1. MVP Definition

**Minimum Viable Product** delivers core school operations for **one school** with essential modules usable by administrators and staff. Parent portal may be MVP or Phase 2 — **TODO: confirm with owner**.

---

## 2. Development Phases

```mermaid
gantt
    title MVP Phases (Indicative)
    dateFormat YYYY-MM-DD
    section Foundation
    Brain + Git setup           :done, 2026-07-11, 1d
    Project scaffold            :active, 2026-07-12, 2d
    Auth + roles foundation     :2026-07-14, 5d
    section Core
    Student Registration        :2026-07-19, 7d
    Dashboard                   :2026-07-26, 5d
    School Fees                 :2026-08-02, 7d
    section Academic
    Results                     :2026-08-09, 7d
    Attendance                  :2026-08-16, 7d
    section Engagement
    Parent Portal               :2026-08-23, 7d
    Notifications               :2026-08-30, 5d
    Reports                     :2026-09-04, 7d
```

> Dates are **indicative placeholders** — adjust with project owner.

---

## 3. MVP Feature List

| Phase | Module | Priority | Dependencies | Status |
|-------|--------|----------|--------------|--------|
| 0 | Brain documentation | P0 | None | ✅ In progress |
| 0 | Git repository | P0 | None | TODO |
| 1 | Project scaffold | P0 | Brain committed | TODO |
| 1 | Login / Auth | P0 | Scaffold | TODO |
| 1 | User roles foundation | P0 | Auth | TODO |
| 2 | Student Registration | P0 | Auth, roles | TODO |
| 2 | Dashboard | P0 | Auth | TODO |
| 3 | School Fees | P1 | Students | TODO |
| 4 | Results | P1 | Students | TODO |
| 4 | Attendance | P1 | Students | TODO |
| 5 | Parent Portal | P1 | Students, fees, results | TODO |
| 5 | Notifications | P2 | Users | TODO |
| 5 | Reports | P2 | All data modules | TODO |

---

## 4. Phase 0 — Foundation (Current)

### Deliverables

- [x] Brain folder with all constitution documents
- [ ] Brain reviewed by owner
- [ ] Brain committed to Git
- [ ] `Tasks/` folder active

### Exit Criteria

Brain DoD met ([11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md) §3)

---

## 5. Phase 1 — Scaffold & Auth

### Deliverables

- [ ] Next.js app in `Project/`
- [ ] Prisma + database connected
- [ ] Auth library integrated
- [ ] Role-based middleware
- [ ] Login page

### Exit Criteria

Admin can log in and see protected route.

---

## 6. Phase 2 — Students & Dashboard

### Student Registration Deliverables

- [ ] Add student
- [ ] Edit student
- [ ] Upload passport
- [ ] Form validation
- [ ] Save to database

### Dashboard Deliverables

- [ ] Role-appropriate summary view
- [ ] Navigation to modules

### Exit Criteria

Feature Module DoD for students and dashboard.

---

## 7. Phase 3–5 — Remaining MVP Modules

Each module follows the same cycle:

1. Update Brain (business rules, API, schema)
2. Codex → backend
3. OpenCode → frontend
4. Kiro → review + tests
5. Commit + update `PROJECT_PROGRESS.md`

> **TODO:** Detailed acceptance criteria per module when requirements conversation is pasted.

---

## 8. MVP Milestones

| Milestone | Description | Target |
|-----------|-------------|--------|
| M0 | Brain complete | 2026-07-11 |
| M1 | App runs locally | TODO |
| M2 | Admin login works | TODO |
| M3 | First student registered | TODO |
| M4 | Fees tracked | TODO |
| M5 | MVP feature-complete | TODO |

---

## 9. Out of MVP (Unless Owner Promotes)

| Feature | See |
|---------|-----|
| Multi-school tenancy | [17_FEATURE_ROADMAP.md](./17_FEATURE_ROADMAP.md) |
| Payment gateway | [17_FEATURE_ROADMAP.md](./17_FEATURE_ROADMAP.md) |
| SMS notifications | [17_FEATURE_ROADMAP.md](./17_FEATURE_ROADMAP.md) |
| Mobile app | [17_FEATURE_ROADMAP.md](./17_FEATURE_ROADMAP.md) |

---

## 10. Sprint Planning Template

| Sprint | Module | Assigned AI | Commit message |
|--------|--------|-------------|----------------|
| 1 | Scaffold | Cursor/Codex | `chore(project): scaffold` |
| 2 | Auth | Codex + OpenCode | `feat(auth): login` |
| 3 | Students | Codex + OpenCode | `feat(students): registration` |
| ... | ... | ... | ... |

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial MVP roadmap from planning conversation |
