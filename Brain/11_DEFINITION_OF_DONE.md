# 11 — Definition of Done

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md) · [15_TESTING_STRATEGY.md](./15_TESTING_STRATEGY.md) · [PROJECT_PROGRESS.md](./PROJECT_PROGRESS.md)

---

## 1. Purpose

Definition of Done (DoD) is the checklist that must pass before a work item is considered **complete**, **committed**, and **marked done** in `PROJECT_PROGRESS.md`.

---

## 2. Universal DoD (All Work)

- [ ] Brain read and followed
- [ ] Work matches `Tasks/CURRENT_TASK.md` scope
- [ ] No invented business logic
- [ ] No secrets in code
- [ ] TypeScript compiles
- [ ] ESLint passes (when configured)
- [ ] Role boundaries respected ([10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md))
- [ ] `PROJECT_PROGRESS.md` updated if module complete
- [ ] `CHANGELOG.md` updated if Brain changed
- [ ] Git commit with conventional message ([03_FOLDER_STRUCTURE.md](./03_FOLDER_STRUCTURE.md))

---

## 3. Brain Documentation DoD

Applies when creating or updating Brain files.

- [ ] Accurate — no invented requirements
- [ ] TODO sections for unknowns
- [ ] Version number in header updated if material change
- [ ] Revision history entry added
- [ ] Cross-references valid
- [ ] Reviewed by project owner or Kiro
- [ ] Committed: `docs(brain): [description]`

---

## 4. Project Scaffold DoD

- [ ] `create-next-app` (or approved scaffold) in `Project/`
- [ ] Matches [02_TECH_STACK.md](./02_TECH_STACK.md)
- [ ] `.env.example` present (no real secrets)
- [ ] `.gitignore` covers `node_modules`, `.env`, build output
- [ ] README in `Project/` with run instructions
- [ ] Committed: `chore(project): scaffold next.js application`

---

## 5. Feature Module DoD

A **module** is one feature area (e.g., Student Registration).

### Planning

- [ ] Requirements in Brain (business rules, API, schema sections)
- [ ] `Tasks/CURRENT_TASK.md` reflects module
- [ ] AI assignments clear (OpenCode + Codex + Kiro)

### Backend (Codex)

- [ ] Prisma models migrated (if applicable)
- [ ] API routes documented in [05_API_SPECIFICATION.md](./05_API_SPECIFICATION.md)
- [ ] Validation schemas implemented
- [ ] Business rules enforced server-side
- [ ] Role permissions enforced ([09_USER_ROLES.md](./09_USER_ROLES.md))
- [ ] Error handling consistent

### Frontend (OpenCode)

- [ ] UI matches [07_UI_GUIDELINES.md](./07_UI_GUIDELINES.md)
- [ ] Forms with validation feedback
- [ ] Loading, empty, and error states
- [ ] Responsive layout
- [ ] Integrated with documented APIs

### Quality (Kiro)

- [ ] Architecture review passed
- [ ] Tests per [15_TESTING_STRATEGY.md](./15_TESTING_STRATEGY.md) (minimum viable)
- [ ] No critical security issues ([13_SECURITY_GUIDELINES.md](./13_SECURITY_GUIDELINES.md))

### Completion

- [ ] End-to-end manual test by owner (or checklist)
- [ ] `PROJECT_PROGRESS.md` item marked complete
- [ ] `Tasks/CURRENT_TASK.md` status → Done
- [ ] Committed: `feat({module}): [description]`

---

## 6. Frontend-Only DoD (OpenCode)

- [ ] Components in allowed folders only
- [ ] No API or Prisma changes
- [ ] Props typed
- [ ] Accessible form labels and focus management
- [ ] Works at mobile, tablet, desktop breakpoints
- [ ] Backend requests filed if blocked

---

## 7. Backend-Only DoD (Codex)

- [ ] Changes in allowed folders only
- [ ] No React/CSS changes
- [ ] API documented before or with implementation
- [ ] Migrations committed with schema
- [ ] "API Ready" notice posted for OpenCode

---

## 8. Review DoD (Kiro)

- [ ] Review notes documented
- [ ] Risk level assigned
- [ ] Required fixes listed
- [ ] Brain compliance verified
- [ ] Approval or change request issued

---

## 9. Refactor DoD (Cursor)

- [ ] Behavior unchanged (unless bug fix — document)
- [ ] Minimal diff scope
- [ ] Original AI owner informed if cross-boundary
- [ ] Tests still pass
- [ ] Committed: `refactor({scope}): [description]`

---

## 10. Bug Fix DoD

- [ ] Root cause identified and documented in commit or issue
- [ ] Fix addresses cause, not symptom
- [ ] Regression test added when applicable
- [ ] Committed: `fix({scope}): [description]`

---

## 11. Release DoD

> **TODO:** Complete when deployment target defined. See [14_DEPLOYMENT_PLAN.md](./14_DEPLOYMENT_PLAN.md).

- [ ] All MVP modules meet Feature Module DoD
- [ ] Security checklist passed
- [ ] Production environment configured
- [ ] Backup strategy confirmed
- [ ] Version tagged

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial Definition of Done |
