# 17 — Feature Roadmap

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [16_MVP_ROADMAP.md](./16_MVP_ROADMAP.md) · [08_BUSINESS_RULES.md](./08_BUSINESS_RULES.md)

---

## 1. Roadmap Horizons

| Horizon | Timeframe | Focus |
|---------|-----------|-------|
| MVP | Phase 1 | Core modules — see [16_MVP_ROADMAP.md](./16_MVP_ROADMAP.md) |
| v1.1 | Post-MVP | Enhancements, polish, reporting depth |
| v2.0 | Medium-term | Multi-school productization |
| Future | Long-term | Stretch goals, integrations |

---

## 2. Post-MVP Enhancements (v1.1)

> **TODO:** Prioritize with project owner.

| Feature | Description | Priority |
|---------|-------------|----------|
| Advanced reports | PDF export, custom date ranges, class comparisons | TODO |
| Bulk import | CSV student import | TODO |
| Email notifications | Fee reminders, result published | TODO |
| Audit log | Admin action history | TODO |
| Dark mode | UI theme toggle | TODO |
| Dashboard widgets | Configurable per role | TODO |

---

## 3. Multi-School Productization (v2.0)

From planning conversation — architectural intent:

| Feature | Description |
|---------|-------------|
| Tenant isolation | `schoolId` on all tenant data |
| Per-school branding | Logo, colors, name |
| Configurable fee templates | Per-school fee structures |
| Per-school role assignments | Staff belong to schools |
| Super admin console | Manage all schools |

> **TODO:** Confirm timeline and MVP vs v2.0 split.

---

## 4. Integrations (Future)

| Integration | Use Case | Status |
|-------------|----------|--------|
| Payment gateway | Online fee payment | Stretch |
| SMS gateway | Attendance/fee alerts | Stretch |
| Email provider | Transactional email | Proposed |
| Calendar sync | Google/Outlook school calendar | Future |
| LMS integration | Learning management | Future |
| Government reporting | Regulatory export formats | TODO — region dependent |

---

## 5. Stretch Goals

| Goal | Description | Effort |
|------|-------------|--------|
| Native mobile app | iOS/Android parent app | High |
| Offline attendance | Sync when connected | High |
| Biometric attendance | Fingerprint/face | High |
| AI report insights | Trend analysis | Medium |
| Multi-language UI | i18n | Medium |
| Library management | Book tracking | Medium |
| Transport module | Bus routes | Medium |
| Staff payroll | Salary management | High |

**None of these are approved** — brainstorming only until owner confirms.

---

## 6. Feature Request Process

```mermaid
flowchart LR
    A[Idea] --> B[Log in Tasks/TODO.md]
    B --> C[Owner prioritizes]
    C --> D{MVP?}
    D -->|Yes| E[Add to 16_MVP_ROADMAP]
    D -->|No| F[Add to this doc]
    E --> G[Update Brain business rules]
    F --> G
```

---

## 7. Deprecation Policy

When features are removed or replaced:

1. Announce in CHANGELOG
2. Migration path documented
3. Minimum 1 sprint notice before removal (post-MVP)

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial feature roadmap |
