# 06 — Coding Standards

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [02_TECH_STACK.md](./02_TECH_STACK.md) · [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md) · [11_DEFINITION_OF_DONE.md](./11_DEFINITION_OF_DONE.md)

---

## 1. Language & Runtime

| Rule | Standard |
|------|----------|
| Language | TypeScript (strict mode enabled) |
| Module system | ES modules |
| Node | LTS version per [02_TECH_STACK.md](./02_TECH_STACK.md) |
| No `any` | Avoid; use `unknown` and narrow types |

---

## 2. Naming Conventions

| Artifact | Convention | Example |
|----------|------------|---------|
| Files (components) | PascalCase | `StudentForm.tsx` |
| Files (utilities) | camelCase or kebab-case | `student.service.ts` |
| React components | PascalCase | `StudentList` |
| Functions | camelCase | `getStudentById` |
| Constants | UPPER_SNAKE_CASE | `MAX_UPLOAD_SIZE` |
| Types / Interfaces | PascalCase | `Student`, `CreateStudentInput` |
| API routes | kebab-case folders | `app/api/students/` |
| CSS classes | Tailwind utilities | `className="flex gap-4"` |
| Database tables | PascalCase models (Prisma) | `Student`, `FeePayment` |
| Enums | PascalCase name, PascalCase values | `Role.Admin` |

---

## 3. File Organization

```text
# Import order (recommended)
1. External packages (react, next, etc.)
2. Internal absolute imports (@/lib, @/components)
3. Relative imports
4. Types (import type { ... })
5. Styles (if any)
```

Use `@/` path alias (Next.js default) for internal imports.

---

## 4. React / Next.js Standards

| Rule | Description |
|------|-------------|
| Server Components default | Use Client Components only when needed (`'use client'`) |
| Colocate | Keep module components near `components/modules/{name}/` |
| Props | Define explicit TypeScript interfaces for component props |
| No business logic in UI | Delegate to services/hooks |
| Forms | Controlled components with validation feedback |
| Loading states | Show skeleton/spinner for async operations |
| Error boundaries | Handle UI errors gracefully |

---

## 5. API Route Standards

```typescript
// Pattern (illustrative — not for copy without real types)
export async function POST(request: Request) {
  // 1. Auth check
  // 2. Parse & validate body
  // 3. Call service
  // 4. Return JSON response
}
```

| Rule | Description |
|------|-------------|
| Thin handlers | Routes delegate to `lib/services/` |
| No Prisma in routes | Use service layer |
| Consistent errors | Follow [05_API_SPECIFICATION.md](./05_API_SPECIFICATION.md) |
| Status codes | Use correct HTTP semantics |

---

## 6. Service Layer Standards

| Rule | Description |
|------|-------------|
| Single responsibility | One service file per domain area |
| Pure where possible | Side effects isolated |
| Typed returns | Never return raw Prisma objects to UI without mapping if needed |
| Domain errors | Throw typed errors (`NotFoundError`, `ValidationError`) |

---

## 7. Prisma Standards

| Rule | Description |
|------|-------------|
| Schema changes | Only Codex (per AI assignments) |
| Migrations | Always committed with schema change |
| Queries | Use `select` to avoid over-fetching |
| Transactions | Use for multi-table writes |
| No raw SQL | Unless documented exception |

---

## 8. Comments & Documentation

| When to comment | When not to |
|-----------------|-------------|
| Non-obvious business rules | Obvious code |
| Workarounds with ticket reference | Restating variable names |
| Public API JSDoc on services | Every line |

**Prefer self-documenting code over excessive comments.**

---

## 9. Error Handling

```typescript
// UI: user-friendly
// Server: log full error, return safe message
// Never expose stack traces to clients in production
```

---

## 10. Git Hygiene

| Rule | Description |
|------|-------------|
| Small commits | One logical change per commit |
| No secrets | Never commit `.env`, keys, passwords |
| No generated junk | Respect `.gitignore` |
| Format before commit | ESLint + Prettier when configured |

---

## 11. AI-Specific Coding Rules

| AI | Coding Focus |
|----|--------------|
| OpenCode | JSX/TSX quality, accessibility, responsive Tailwind |
| Codex | Type-safe services, validated APIs, secure auth |
| Kiro | Test quality, edge cases, performance notes |
| Cursor | Safe refactors, no behavior change unless fixing bug |

**No AI should modify another AI's assigned layer without permission.**

---

## 12. Code Review Checklist

- [ ] TypeScript compiles without errors
- [ ] ESLint passes
- [ ] Follows naming conventions
- [ ] No secrets in code
- [ ] Brain business rules respected
- [ ] Role boundaries respected
- [ ] Tests added/updated if required by DoD

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial coding standards |
