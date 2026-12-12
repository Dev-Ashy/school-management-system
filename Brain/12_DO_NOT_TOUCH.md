# 12 — Do Not Touch

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md) · [03_FOLDER_STRUCTURE.md](./03_FOLDER_STRUCTURE.md)

---

## 1. Purpose

This document lists files, folders, and behaviors that are **protected**. Changes require explicit project owner approval and often a Brain update.

---

## 2. Absolutely Protected

| Item | Rule | Reason |
|------|------|--------|
| `Brain/` (entire folder) | Never delete; update only | Project constitution |
| `Brain/README.md` | Never remove | Entry point for all contributors |
| `Brain/10_AI_ASSIGNMENTS.md` | Owner approval for role changes | AI governance |
| `Brain/08_BUSINESS_RULES.md` | Owner approval for rule changes | Domain integrity |
| `.env` / secrets | Never commit | Security |
| Production database | No manual edits | Data integrity |

---

## 3. AI Boundary — Do Not Cross Without Permission

### OpenCode Must NOT Touch

| Path | Owner |
|------|-------|
| `Project/app/api/**` | Codex |
| `Project/prisma/**` | Codex |
| `Project/lib/services/**` | Codex |
| `Project/lib/auth/**` | Codex |
| `Project/lib/validations/**` | Codex |
| `Project/middleware.ts` | Codex |

### Codex Must NOT Touch

| Path | Owner |
|------|-------|
| `Project/components/**` | OpenCode |
| `Project/app/**/page.tsx` (non-api) | OpenCode |
| `Project/app/**/layout.tsx` | OpenCode |
| `tailwind.config.ts` (styling) | OpenCode |
| Global CSS files | OpenCode |

### Kiro Must NOT Unilaterally Change

| Path | Reason |
|------|--------|
| `Brain/08_BUSINESS_RULES.md` | Owner authority |
| Production feature code (unless asked) | Scope |

### Cursor Must NOT

| Action | Reason |
|--------|--------|
| Redesign architecture | [01_ARCHITECTURE_RULES.md](./01_ARCHITECTURE_RULES.md) |
| Add frameworks | [02_TECH_STACK.md](./02_TECH_STACK.md) |
| Merge OpenCode + Codex layers without permission | AI boundaries |

---

## 4. Files Requiring Owner + Brain Update Before Change

| File / Area | Change Type |
|-------------|-------------|
| `Brain/04_DATABASE_SCHEMA.md` | New entities, fields |
| `Brain/05_API_SPECIFICATION.md` | New/changed endpoints |
| `Brain/09_USER_ROLES.md` | Permission changes |
| `Brain/02_TECH_STACK.md` | New dependencies, stack change |
| `Brain/16_MVP_ROADMAP.md` | MVP scope change |
| `prisma/schema.prisma` | Schema (Codex after Brain update) |

---

## 5. Git Protected Practices

| Practice | Status |
|----------|--------|
| Force push to `main` | **Forbidden** unless owner explicitly requests |
| Commit secrets | **Forbidden** |
| Skip hooks (`--no-verify`) | **Forbidden** unless owner requests |
| Delete Brain in git history | **Forbidden** |

---

## 6. Runtime Protected Behaviors

| Behavior | Rule |
|----------|------|
| Client-only authorization | **Forbidden** — must validate server-side |
| Bypass auth middleware | **Forbidden** |
| Raw SQL without documentation | **Forbidden** |
| Hardcoded school-specific fees in code | **Forbidden** — use configuration (future) |

---

## 7. Permission to Override

Override requires **written approval** from project owner in `Tasks/CURRENT_TASK.md` or issue tracker:

```markdown
## Override Approval
**Date:** YYYY-MM-DD
**Requested by:** [AI name]
**File/area:** [path]
**Reason:** [why]
**Approved by:** Project owner
```

---

## 8. Emergency Exception

Production-down hotfix: Cursor or Codex may fix critical bugs with minimal scope, then **immediately** document in CHANGELOG and notify owner. Business rules must not change in emergency fixes.

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial do-not-touch registry |
