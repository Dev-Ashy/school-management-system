# Brain — School Management System

**Version:** 1.0.0  
**Status:** Initial constitution draft  
**Last Updated:** 2026-07-11

---

## What Is the Brain?

The **Brain** is the single source of truth for the School Management System (SMS) project. Every AI assistant, IDE, developer, and future contributor **must read and follow** these documents before writing code, changing architecture, or modifying business rules.

The Brain is **not** application code. It is the project's constitution, engineering handbook, and operational memory.

---

## Document Index

| # | Document | Purpose |
|---|----------|---------|
| 00 | [00_PROJECT_OVERVIEW.md](./00_PROJECT_OVERVIEW.md) | Vision, scope, stakeholders, constraints |
| 01 | [01_ARCHITECTURE_RULES.md](./01_ARCHITECTURE_RULES.md) | System design principles and boundaries |
| 02 | [02_TECH_STACK.md](./02_TECH_STACK.md) | Approved technologies and versions |
| 03 | [03_FOLDER_STRUCTURE.md](./03_FOLDER_STRUCTURE.md) | Repository layout and file ownership |
| 04 | [04_DATABASE_SCHEMA.md](./04_DATABASE_SCHEMA.md) | Data model (TODO until requirements confirmed) |
| 05 | [05_API_SPECIFICATION.md](./05_API_SPECIFICATION.md) | API contracts (TODO until requirements confirmed) |
| 06 | [06_CODING_STANDARDS.md](./06_CODING_STANDARDS.md) | Code style, naming, patterns |
| 07 | [07_UI_GUIDELINES.md](./07_UI_GUIDELINES.md) | Design system and UX rules |
| 08 | [08_BUSINESS_RULES.md](./08_BUSINESS_RULES.md) | Domain logic and policies |
| 09 | [09_USER_ROLES.md](./09_USER_ROLES.md) | Roles, permissions, access control |
| 10 | [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md) | Multi-AI responsibilities and boundaries |
| 11 | [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md) | Completion criteria per work type |
| 12 | [12_DO_NOT_TOUCH.md](./12_DO_NOT_TOUCH.md) | Protected files and change restrictions |
| 13 | [13_SECURITY_GUIDELINES.md](./13_SECURITY_GUIDELINES.md) | Security requirements and practices |
| 14 | [14_DEPLOYMENT_PLAN.md](./14_DEPLOYMENT_PLAN.md) | Environments, CI/CD, release process |
| 15 | [15_TESTING_STRATEGY.md](./15_TESTING_STRATEGY.md) | Test types, coverage, QA process |
| 16 | [16_MVP_ROADMAP.md](./16_MVP_ROADMAP.md) | Minimum viable product phases |
| 17 | [17_FEATURE_ROADMAP.md](./17_FEATURE_ROADMAP.md) | Post-MVP and stretch features |
| 18 | [18_AI_CONTEXT.md](./18_AI_CONTEXT.md) | Quick-start context for AI assistants |
| 19 | [19_DECISIONS.md](./19_DECISIONS.md) | Technical decision log |
| 20 | [20_RELEASE_NOTES.md](./20_RELEASE_NOTES.md) | Release notes per version |

### Meta Documents

| Document | Purpose |
|----------|---------|
| [PROJECT_PROGRESS.md](./PROJECT_PROGRESS.md) | Live feature completion tracker |
| [CHANGELOG.md](./CHANGELOG.md) | Brain and project change history |

---

## Mandatory Reading Order

```mermaid
flowchart TD
    A[New contributor or AI] --> B[README.md]
    B --> C[00_PROJECT_OVERVIEW.md]
    C --> D[10_AI_ASSIGNMENTS.md]
    D --> E[Role-specific docs]
    E --> F[PROJECT_PROGRESS.md]
    F --> G[Begin work]
```

1. Read this `README.md`
2. Read `00_PROJECT_OVERVIEW.md`
3. Read `10_AI_ASSIGNMENTS.md` (identify your role)
4. Read role-relevant documents (e.g., frontend → `07_UI_GUIDELINES.md`)
5. Check `PROJECT_PROGRESS.md` and `../Tasks/CURRENT_TASK.md`
6. Only then begin implementation

---

## Golden Rules

1. **Never delete the Brain.** Update it; do not remove it.
2. **Never guess business logic.** Use TODO sections and ask the project owner.
3. **Never invent database fields or APIs.** Document only what is confirmed.
4. **No AI modifies another AI's domain** without explicit permission.
5. **Update `PROJECT_PROGRESS.md`** when a feature module is complete.
6. **Open the repository root** (`School-Management-System/`), not only `Project/`.

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2026-07-11 | Cursor (Lead Architect) | Initial Brain constitution from project planning conversation |
