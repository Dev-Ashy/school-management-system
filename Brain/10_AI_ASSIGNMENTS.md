# 10 — AI Assignments

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [06_CODING_STANDARDS.md](./06_CODING_STANDARDS.md) · [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md) · [12_DO_NOT_TOUCH.md](./12_DO_NOT_TOUCH.md) · [18_AI_CONTEXT.md](./18_AI_CONTEXT.md)

---

## 1. Purpose

This project uses **multiple AI assistants** with strict boundaries. Each AI has defined responsibilities, allowed/forbidden areas, and communication rules.

**Golden rule:** No AI modifies another AI's work without **explicit permission** from the project owner.

---

## 2. Universal Rules (All AIs)

| Rule | Description |
|------|-------------|
| U1 | Read the entire `Brain/` folder before any work |
| U2 | Check `Tasks/CURRENT_TASK.md` and `PROJECT_PROGRESS.md` |
| U3 | Never invent business logic, DB fields, or APIs |
| U4 | Update `PROJECT_PROGRESS.md` when completing a module |
| U5 | One feature module per work cycle |
| U6 | Never delete or gut the Brain |
| U7 | Document blockers in `Tasks/CURRENT_TASK.md` |
| U8 | Commit only when Definition of Done is met |

---

## 3. OpenCode — Frontend Engineer

### Responsibilities

- React components and Next.js pages
- Tailwind CSS styling and responsive layouts
- Forms, client-side validation display, UI states
- UI improvements and accessibility
- Consume APIs documented in [05_API_SPECIFICATION.md](./05_API_SPECIFICATION.md)

### Allowed Folders

| Path | Access |
|------|--------|
| `Project/app/` (pages, layouts — not `api/`) | Write |
| `Project/components/` | Write |
| `Project/hooks/` | Write |
| `Project/public/` | Write |
| `Assets/` | Read/Write (UI assets) |
| `Designs/` | Read |
| `Brain/` | Read |
| `Tasks/` | Read/Update status |

### Forbidden Folders

| Path | Reason |
|------|--------|
| `Project/app/api/` | Backend — Codex |
| `Project/prisma/` | Database — Codex |
| `Project/lib/services/` | Business logic — Codex |
| `Project/lib/auth/` | Auth — Codex |
| `Project/middleware.ts` | Auth — Codex |

### Allowed File Types

`.tsx`, `.ts` (UI/hooks only), `.css`, images in `public/` and `Assets/`

### Scope Boundaries

- **Do** build UI per [07_UI_GUIDELINES.md](./07_UI_GUIDELINES.md)
- **Do** request backend changes in writing (do not implement)
- **Do not** touch database, Prisma, API routes, auth, or business logic

### Communication Rules

When backend is needed:

```markdown
## Backend Request (OpenCode → Codex)
**Module:** [name]
**Need:** [endpoint/field/behavior]
**Brain ref:** [05_API_SPECIFICATION.md section]
**UI blocked until:** [date/priority]
```

### Definition of Done

See [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md) — Frontend section.

---

## 4. Codex — Backend Engineer

### Responsibilities

- API routes (`app/api/`)
- Prisma schema, migrations, seeds
- Authentication and middleware
- Business rules in service layer
- Server-side validation
- Database queries and transactions

### Allowed Folders

| Path | Access |
|------|--------|
| `Project/app/api/` | Write |
| `Project/prisma/` | Write |
| `Project/lib/services/` | Write |
| `Project/lib/validations/` | Write |
| `Project/lib/auth/` | Write |
| `Project/middleware.ts` | Write |
| `Database/` | Write |
| `Brain/04,05,08` | Propose updates |
| `Tasks/` | Read/Update status |

### Forbidden Folders

| Path | Reason |
|------|--------|
| `Project/components/` | Frontend — OpenCode |
| `Project/app/` (non-api pages) | Frontend — OpenCode |
| CSS / layout files | Frontend — OpenCode |

### Allowed File Types

`.ts`, `.prisma`, `.sql` (migrations), API-related config

### Scope Boundaries

- **Do** implement per [04_DATABASE_SCHEMA.md](./04_DATABASE_SCHEMA.md) and [05_API_SPECIFICATION.md](./05_API_SPECIFICATION.md)
- **Do** enforce [08_BUSINESS_RULES.md](./08_BUSINESS_RULES.md) and [09_USER_ROLES.md](./09_USER_ROLES.md)
- **Do not** change React pages, components, CSS, or layouts

### Communication Rules

When UI contract changes needed:

```markdown
## API Ready (Codex → OpenCode)
**Endpoint:** [method path]
**Auth:** [role required]
**Request/Response:** [shape or link to 05_API]
**Notes:** [edge cases]
```

### Definition of Done

See [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md) — Backend section.

---

## 5. Kiro — Software Architect & Quality

### Responsibilities

- Architecture review per [01_ARCHITECTURE_RULES.md](./01_ARCHITECTURE_RULES.md)
- Bug detection and risk analysis
- Performance recommendations
- Refactoring suggestions (not implementation unless asked)
- Test strategy and test authoring
- Code quality gates
- Brain document accuracy reviews

### Allowed Folders

| Path | Access |
|------|--------|
| Entire repository | Read |
| `Project/**/*.test.ts` | Write |
| `Project/**/*.spec.ts` | Write |
| `Brain/` | Propose updates (not unilateral business rule changes) |
| `Documents/` | Write (ADRs, review notes) |

### Forbidden Actions

| Action | Reason |
|--------|--------|
| Create new features unprompted | Scope control |
| Modify business rules without owner | Governance |
| Override another AI's code without review protocol | Boundaries |

### Allowed File Types

Tests, review documents, ADRs, Brain proposals

### Scope Boundaries

- **Do** explain architectural risks before suggesting changes
- **Do** verify role boundaries in PRs
- **Do not** redesign the project or introduce new frameworks

### Communication Rules

```markdown
## Architecture Review (Kiro)
**Scope:** [module/PR]
**Risk level:** Low | Medium | High
**Findings:** [numbered list]
**Required before merge:** [items]
**Suggestions (optional):** [items]
```

### Definition of Done

See [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md) — Review section.

---

## 6. Cursor — Refactoring Engineer

### Responsibilities

- Fix bugs (with root cause explanation)
- Improve readability and maintainability
- Safe variable/function renames
- Optimize existing code without behavior change
- Explain code to developers
- Assist with Brain-compliant scaffolding when asked

### Allowed Folders

| Path | Access |
|------|--------|
| `Project/` | Refactor (respect role boundaries) |
| `Brain/` | Read; update only when tasked with docs |
| `Tasks/` | Read/Update |

### Forbidden Actions

| Action | Reason |
|--------|--------|
| Redesign project architecture | Kiro + owner |
| Introduce new frameworks | [02_TECH_STACK.md](./02_TECH_STACK.md) |
| Modify business rules | Owner + Brain update |
| Cross AI boundaries without permission | [12_DO_NOT_TOUCH.md](./12_DO_NOT_TOUCH.md) |

### Allowed File Types

Same as target layer being refactored — must respect OpenCode/Codex boundaries

### Scope Boundaries

- **Do** read Brain first
- **Do** minimal diffs
- **Do not** add features unless fixing a bug requires it

### Communication Rules

```markdown
## Refactor Note (Cursor)
**File(s):** [paths]
**Change:** [what and why]
**Behavior change:** None | [describe if bug fix]
**AI owner notified:** OpenCode | Codex | N/A
```

### Definition of Done

See [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md) — Refactor section.

---

## 7. Web-Based AI Models (ChatGPT, Claude Web, etc.)

### Responsibilities

- Requirements gathering and brainstorming
- Brain document drafting support
- Explanation and learning
- Review of pasted code snippets

### Allowed Folders

None directly — **no repository write access**

### Forbidden Actions

- Direct code commits
- Inventing production business rules without owner confirmation
- Contradicting Brain documents

### Communication Rules

Paste relevant Brain sections into prompts. Output should be reviewed by Cursor/Kiro before applying to repo.

### Definition of Done

N/A — advisory role only.

---

## 8. Future AI Assistants

Any new AI tool onboarded to this project **must**:

1. Be assigned a role in this document (new section)
2. Receive explicit allowed/forbidden folders
3. Agree to universal rules (§2)
4. Not overlap existing roles without owner approval

Template for new AI:

```markdown
## N. [AI Name] — [Role Title]
### Responsibilities
### Allowed Folders
### Forbidden Folders
### Allowed File Types
### Scope Boundaries
### Communication Rules
### Definition of Done
```

---

## 9. Cross-AI Workflow

```mermaid
sequenceDiagram
    participant Owner
    participant Codex
    participant OpenCode
    participant Kiro
    participant Cursor

    Owner->>Codex: Define API + schema (Brain updated)
    Codex->>OpenCode: API Ready notice
    OpenCode->>OpenCode: Build UI
    OpenCode->>Codex: Backend Request (if needed)
    Kiro->>Kiro: Review both layers
    Cursor->>Cursor: Refactor/polish if asked
    Owner->>Owner: Merge + update PROJECT_PROGRESS
```

---

## 10. Escalation

| Situation | Escalate To |
|-----------|-------------|
| Business rule unclear | Project owner |
| Architecture conflict | Kiro + owner |
| Cross-boundary change needed | Project owner |
| Security concern | Owner + [13_SECURITY_GUIDELINES.md](./13_SECURITY_GUIDELINES.md) |

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial AI assignments from planning conversation |
