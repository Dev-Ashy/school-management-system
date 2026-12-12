# 07 — UI Guidelines

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [06_CODING_STANDARDS.md](./06_CODING_STANDARDS.md) · [09_USER_ROLES.md](./09_USER_ROLES.md) · [Designs/](../Designs/)

---

## 1. Design Philosophy

SMS UI should feel **professional, trustworthy, and efficient** — appropriate for school administrators, teachers, and parents who use the system daily.

| Principle | Description |
|-----------|-------------|
| Clarity | Labels and actions must be unambiguous |
| Consistency | Same patterns across all modules |
| Efficiency | Minimize clicks for frequent tasks |
| Accessibility | Usable by diverse users and devices |
| Responsiveness | Works on desktop, tablet, and mobile |

---

## 2. Design System Status

> **TODO:** Confirm with project owner:
> - Brand colors (primary, secondary, accent)
> - Logo and school branding placement
> - Typography (font families)
> - Whether to use shadcn/ui or custom components
> - Reference designs in `Designs/` folder

---

## 3. Layout Structure

### Authenticated Layout (Proposed)

```text
┌─────────────────────────────────────────────┐
│ Header: Logo | School Name | User Menu      │
├──────────┬──────────────────────────────────┤
│ Sidebar  │ Main Content Area                │
│ Nav      │                                  │
│          │  [Page Title]                    │
│ - Dash   │  [Breadcrumbs]                   │
│ - Students│  [Content]                      │
│ - Fees   │                                  │
│ - ...    │                                  │
└──────────┴──────────────────────────────────┘
```

### Role-Based Navigation

| Role | Visible Nav Items | Status |
|------|-------------------|--------|
| Admin | All modules | TODO — confirm |
| Teacher | Students, Attendance, Results | TODO |
| Parent | Dashboard, Child info, Fees, Results | TODO |
| Student | TODO | TODO — confirm role exists |

---

## 4. Tailwind CSS Standards

| Rule | Standard |
|------|----------|
| Utility-first | Use Tailwind classes; avoid custom CSS unless necessary |
| Spacing scale | Tailwind default (4px base) |
| Responsive | Mobile-first: `sm:`, `md:`, `lg:` breakpoints |
| Dark mode | **TODO** — confirm if required |
| Custom theme | Extend in `tailwind.config.ts` when brand colors confirmed |

---

## 5. Component Patterns

### Forms

| Element | Requirement |
|---------|-------------|
| Labels | Always visible; associate with inputs |
| Validation | Inline error messages below fields |
| Required fields | Mark with `*` and `aria-required` |
| Submit | Primary button; disabled while submitting |
| Cancel | Secondary button where applicable |

**Student registration form** (known fields TBD) must include:

- [ ] All required student fields (TODO — define in business rules)
- [ ] Passport photo upload with preview
- [ ] Client-side validation before submit
- [ ] Server error display

### Tables / Lists

| Element | Requirement |
|---------|-------------|
| Headers | Sortable where useful |
| Actions | Edit, view, delete per row (role-gated) |
| Empty state | Friendly message + CTA |
| Pagination | For lists > 20 items |
| Search/filter | On student, fee, attendance lists |

### Dashboard

| Widget Type | Purpose | Status |
|-------------|---------|--------|
| Summary cards | Key metrics (student count, fees owed, etc.) | TODO |
| Recent activity | Latest registrations, payments | TODO |
| Quick actions | Add student, record attendance | TODO |

> **TODO:** Define role-specific dashboard widgets.

---

## 6. File Upload UI (Passport Photo)

| Requirement | Status |
|-------------|--------|
| Drag-and-drop or file picker | Proposed |
| Image preview before upload | Required |
| File type/size validation message | Required |
| Progress indicator | Recommended |
| Max dimensions guidance | TODO |

---

## 7. Color & Typography (Placeholder)

> **TODO:** Replace when brand guidelines provided.

| Token | Placeholder | Use |
|-------|-------------|-----|
| Primary | `#2563EB` (blue-600) | Buttons, links, active nav |
| Success | `#16A34A` (green-600) | Confirmations, paid status |
| Warning | `#CA8A04` (yellow-600) | Pending, overdue |
| Error | `#DC2626` (red-600) | Validation, failures |
| Neutral | Gray scale | Text, borders, backgrounds |

---

## 8. Accessibility

| Requirement | Standard |
|-------------|----------|
| Keyboard navigation | All interactive elements focusable |
| Focus indicators | Visible focus rings |
| Color contrast | WCAG AA minimum |
| Screen readers | Semantic HTML, `aria-*` where needed |
| Form errors | `aria-invalid`, `aria-describedby` |

> **TODO:** Formal accessibility audit before production.

---

## 9. Responsive Breakpoints

| Breakpoint | Target |
|------------|--------|
| `< 640px` | Mobile — collapsed sidebar, stacked layouts |
| `640–1024px` | Tablet — adapted sidebar |
| `> 1024px` | Desktop — full sidebar layout |

---

## 10. Icons & Assets

- Store project assets in `Assets/`
- Serve public assets via `Project/public/`
- Use consistent icon set (e.g., Lucide — **TODO confirm**)

---

## 11. UI Ownership

**OpenCode** owns all UI implementation per [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md).

OpenCode must **not** change API contracts or business logic — request backend changes in writing.

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial UI guidelines with TODOs for brand |
