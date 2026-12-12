# 15 — Testing Strategy

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md) · [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md)

---

## 1. Testing Philosophy

| Principle | Description |
|-----------|-------------|
| Test behavior | Not implementation details |
| Server-side critical | Auth, permissions, business rules must have tests |
| Pragmatic coverage | Meaningful tests over 100% vanity metrics |
| Kiro ownership | Primary test author and strategy owner |

---

## 2. Test Pyramid

```mermaid
flowchart TB
    E2E[E2E Tests — Few]
    INT[Integration Tests — Some]
    UNIT[Unit Tests — Many]
    E2E --> INT --> UNIT
```

| Level | Scope | Tool (Proposed) | Owner |
|-------|-------|-----------------|-------|
| Unit | Services, validators, utils | Vitest | Kiro / Codex |
| Integration | API routes + DB | Vitest + test DB | Kiro / Codex |
| E2E | Critical user flows | Playwright | Kiro |
| Manual | Exploratory, UX | Checklist | Owner |

---

## 3. What Must Be Tested

### Per Feature Module (Minimum)

| Area | Test Type | Priority |
|------|-----------|----------|
| Auth guards | Integration | P0 |
| Role permissions | Integration | P0 |
| Validation schemas | Unit | P0 |
| Business rules | Unit/Integration | P0 |
| CRUD happy path | Integration | P1 |
| Error cases | Unit/Integration | P1 |
| UI critical flows | E2E | P2 |

### Student Registration (Known MVP)

- [ ] Create student with valid data
- [ ] Reject invalid form data
- [ ] Upload passport — valid file accepted
- [ ] Upload passport — invalid file rejected
- [ ] Unauthorized role cannot create student
- [ ] Edit student updates record

> **TODO:** Expand when fields are defined.

---

## 4. Test File Conventions

```text
Project/
├── lib/services/students/student.service.test.ts
├── app/api/students/route.test.ts
└── e2e/student-registration.spec.ts
```

| Convention | Rule |
|------------|------|
| Unit/integration | `*.test.ts` next to source or in `__tests__/` |
| E2E | `e2e/*.spec.ts` |
| Fixtures | `test/fixtures/` |
| Test DB | Separate `DATABASE_URL` for CI |

---

## 5. CI Integration

> **TODO:** Configure in GitHub Actions.

```yaml
# Illustrative — not active until CI configured
# - npm run lint
# - npm run test
# - npm run build
```

PRs should not merge with failing tests (when CI active).

---

## 6. Manual QA Checklist (Per Module)

- [ ] Happy path works in browser
- [ ] Form validation messages correct
- [ ] Mobile layout acceptable
- [ ] Unauthorized user blocked
- [ ] Error states display correctly

---

## 7. Test Data

| Rule | Description |
|------|-------------|
| No real PII in tests | Use factories/faker |
| Seeds for dev | `prisma/seed.ts` |
| Reset between tests | Transaction rollback or test DB wipe |

---

## 8. Coverage Targets

> **TODO:** Confirm with owner.

| Layer | Proposed Target |
|-------|-----------------|
| Services | ≥ 80% |
| API routes | ≥ 70% |
| UI components | ≥ 50% (critical paths) |
| E2E | Critical paths only |

---

## 9. Regression Policy

Every bug fix should include a test that would have caught the bug (unless impractical — document why).

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial testing strategy |
