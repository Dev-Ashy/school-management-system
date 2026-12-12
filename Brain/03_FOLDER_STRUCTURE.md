# 03 — Folder Structure

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md) · [02_TECH_STACK.md](./02_TECH_STACK.md)

---

## 1. Repository Root

Open **the entire repository** in your IDE — not only `Project/`:

```text
School-Management-System/
├── Brain/                  # Project constitution (this folder)
├── Project/                # Application source code
├── Documents/              # Contracts, specs, ADRs, meeting notes
├── Designs/                # UI mockups, wireframes, Figma exports
├── Assets/                 # Logos, images, fonts, media
├── Database/               # DB documentation, backup notes, seed data
├── Tasks/                  # Sprint and task tracking for AI team
├── .gitignore
└── README.md               # Root readme (optional — Brain/README is primary)
```

---

## 2. Brain/ Structure

```text
Brain/
├── README.md
├── 00_PROJECT_OVERVIEW.md
├── 01_ARCHITECTURE_RULES.md
├── 02_TECH_STACK.md
├── 03_FOLDER_STRUCTURE.md
├── 04_DATABASE_SCHEMA.md
├── 05_API_SPECIFICATION.md
├── 06_CODING_STANDARDS.md
├── 07_UI_GUIDELINES.md
├── 08_BUSINESS_RULES.md
├── 09_USER_ROLES.md
├── 10_AI_ASSIGNMENTS.md
├── 11_DEFINITION_OF_DONE.md
├── 12_DO_NOT_TOUCH.md
├── 13_SECURITY_GUIDELINES.md
├── 14_DEPLOYMENT_PLAN.md
├── 15_TESTING_STRATEGY.md
├── 16_MVP_ROADMAP.md
├── 17_FEATURE_ROADMAP.md
├── 18_AI_CONTEXT.md
├── PROJECT_PROGRESS.md
└── CHANGELOG.md
```

**Rule:** Brain lives **outside** `Project/`. Never nest Brain inside application code.

---

## 3. Tasks/ Structure

```text
Tasks/
├── TODO.md                 # Backlog items
├── CURRENT_TASK.md         # Active sprint task
└── NEXT_TASK.md            # Queued task
```

### CURRENT_TASK.md Template

```markdown
# Current Sprint

## Task
[Feature name]

## Requirements
- [ ] Requirement 1
- [ ] Requirement 2

## Assigned AI
- OpenCode → UI
- Codex → Backend
- Kiro → Review

## Status
In Progress | Blocked | Done
```

---

## 4. Project/ Structure (Expected After Scaffold)

> **TODO:** Update exact paths after `create-next-app` runs. Below is the target layout.

```text
Project/
├── app/
│   ├── (auth)/             # Login, register (if applicable)
│   ├── (dashboard)/        # Authenticated layouts
│   ├── api/                # REST API routes
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── ui/                 # Reusable UI primitives
│   ├── forms/              # Form components
│   └── modules/            # Feature-specific components
│       ├── students/
│       ├── fees/
│       ├── results/
│       ├── attendance/
│       ├── parents/
│       ├── reports/
│       └── notifications/
├── lib/
│   ├── services/           # Business logic
│   ├── validations/        # Zod schemas
│   ├── auth/               # Auth helpers
│   └── utils/              # Shared utilities
├── hooks/                  # Custom React hooks
├── prisma/
│   ├── schema.prisma
│   └── migrations/
├── public/                 # Static assets served by Next.js
├── middleware.ts           # Auth / route protection
├── package.json
├── tsconfig.json
├── tailwind.config.ts
└── .env.example
```

---

## 5. Feature Module Convention

Each module under `components/modules/{name}/` should mirror API and service structure:

```text
components/modules/students/
├── StudentList.tsx
├── StudentForm.tsx
└── StudentDetail.tsx

lib/services/students/
└── student.service.ts

lib/validations/students/
└── student.schema.ts

app/api/students/
├── route.ts                # GET list, POST create
└── [id]/route.ts           # GET, PUT, DELETE
```

---

## 6. Folder Ownership Matrix

| Folder | OpenCode | Codex | Kiro | Cursor |
|--------|----------|-------|------|--------|
| `Brain/` | Read | Read | Read/Propose | Read |
| `Project/app/` (pages) | Write | Read | Read | Refactor |
| `Project/components/` | Write | Read | Read | Refactor |
| `Project/app/api/` | Read | Write | Read | Refactor |
| `Project/prisma/` | **Forbidden** | Write | Read | Read |
| `Project/lib/services/` | Read | Write | Read | Refactor |
| `Project/lib/auth/` | **Forbidden** | Write | Read | Refactor |
| `Tasks/` | Read/Update status | Read/Update status | Read/Update | Read |
| `Designs/` | Read | Read | Read | Read |
| `Assets/` | Read/Add UI assets | Read | Read | Read |

---

## 7. Git Workflow

### Branching Strategy

```mermaid
gitGraph
    commit id: "main"
    branch develop
    checkout develop
    commit id: "scaffold"
    branch feature/student-registration
    checkout feature/student-registration
    commit id: "ui"
    commit id: "api"
    checkout develop
    merge feature/student-registration
```

| Branch | Purpose |
|--------|---------|
| `main` | Production-ready releases |
| `develop` | Integration branch (optional — use if team grows) |
| `feature/{module-name}` | One feature module per branch |
| `fix/{issue}` | Bug fixes |
| `docs/brain-{topic}` | Brain-only updates |

> **TODO:** Confirm whether `develop` branch is used or trunk-based `main` only.

### Commit Message Convention

Format: `{type}({scope}): {description}`

| Type | Use |
|------|-----|
| `feat` | New feature module |
| `fix` | Bug fix |
| `docs` | Brain or documentation |
| `refactor` | Code restructure (no behavior change) |
| `test` | Tests only |
| `chore` | Tooling, deps |

Examples:

```text
docs(brain): initial project constitution
chore(project): scaffold next.js application
feat(students): add student registration form and API
fix(auth): correct session expiry redirect
```

### Pull Request Rules

- [ ] One module per PR when possible
- [ ] PR description links to Brain sections affected
- [ ] `PROJECT_PROGRESS.md` updated if feature complete
- [ ] No secrets in diff
- [ ] Reviewer: Kiro (architecture) or project owner
- [ ] CI passes (when configured)

### Code Review Process

1. Author self-checks against [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md)
2. Reviewer verifies Brain compliance
3. Reviewer checks role boundaries ([10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md))
4. Approve or request changes
5. Squash or merge per team preference

### Release Process

> **TODO:** Define after deployment target is chosen. See [14_DEPLOYMENT_PLAN.md](./14_DEPLOYMENT_PLAN.md).

### Versioning

| Artifact | Scheme |
|----------|--------|
| Brain docs | Semantic doc version in file header (e.g., 1.0.0) |
| Application | Semantic versioning `MAJOR.MINOR.PATCH` |
| Database | Prisma migration timestamps |

---

## 8. Sprint Planning

| Activity | Location | Owner |
|----------|----------|-------|
| Backlog | `Tasks/TODO.md` | Project owner |
| Current work | `Tasks/CURRENT_TASK.md` | Active AI team |
| Progress tracking | `Brain/PROJECT_PROGRESS.md` | Any completing AI |
| Roadmap | `16_MVP_ROADMAP.md`, `17_FEATURE_ROADMAP.md` | Project owner |

**Cadence:** One feature module per sprint cycle (commit when module meets Definition of Done).

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial folder structure and git workflow |
