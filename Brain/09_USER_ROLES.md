# 09 — User Roles

**Version:** 1.1.0  
**Last Updated:** 2026-07-11  
**Related:** [08_BUSINESS_RULES.md](./08_BUSINESS_RULES.md) · [05_API_SPECIFICATION.md](./05_API_SPECIFICATION.md) · [13_SECURITY_GUIDELINES.md](./13_SECURITY_GUIDELINES.md)

---

## 1. Role Overview

```mermaid
flowchart TD
    subgraph Roles
        SA[Super Admin]
        A[Admin]
        P[Principal]
        B[Bursar]
        T[Teacher]
        PA[Parent]
    end
    subgraph Modules
        M1[Dashboard]
        M2[Students]
        M3[Fees]
        M4[Results]
        M5[Attendance]
        M6[Reports]
        M7[Notifications]
        M8[Parent Portal]
        M9[Settings]
    end
    SA --> M1 & M2 & M3 & M4 & M5 & M6 & M7 & M9
    A --> M1 & M2 & M3 & M4 & M5 & M6 & M7 & M9
    P --> M1 & M2 & M4 & M5 & M6
    B --> M1 & M3 & M6
    T --> M1 & M2 & M4 & M5
    PA --> M8 & M3 & M4 & M7
```

---

## 2. Role Definitions

| Role | Description | Status |
|------|-------------|--------|
| **Super Admin** | Platform-level management, all schools, system config | Confirmed |
| **Admin** | School-level management, all modules, user management | Confirmed |
| **Principal** | School leadership, academic oversight, reports, approvals | Confirmed |
| **Bursar** | Financial operations, fees, payments, financial reports | Confirmed |
| **Teacher** | Student data entry, attendance, results, class management | Confirmed |
| **Parent** | View child's fees, results, notifications (read-only) | Confirmed |

---

## 3. Permission Model

| Permission | Description |
|------------|-------------|
| `create` | Add new records |
| `read` | View records |
| `update` | Edit existing records |
| `delete` | Remove records |
| `export` | Download reports |
| `configure` | Change school settings |

**Enforcement:** Server-side on every API route and server action. Never rely on UI-only hiding.

**RBAC Implementation:** Permission boundaries will be implemented using role-based access control (RBAC) in later phases. For Phase 1, roles are stored only.

---

## 4. Permission Matrix (Placeholder — RBAC TODO)

Legend: ✅ Allowed · ❌ Denied · 🔶 TODO · 👁 Read-only

| Module / Action | Super Admin | Admin | Principal | Bursar | Teacher | Parent |
|-----------------|-------------|-------|-----------|--------|---------|--------|
| **Login** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Dashboard** | ✅ | ✅ | ✅ | ✅ | ✅ | 👁 |
| **Students — List** | ✅ | ✅ | ✅ | ❌ | 🔶 | ❌ |
| **Students — Create** | ✅ | ✅ | 🔶 | ❌ | 🔶 | ❌ |
| **Students — Edit** | ✅ | ✅ | 🔶 | ❌ | 🔶 | ❌ |
| **Students — Delete** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Passport Upload** | ✅ | ✅ | 🔶 | ❌ | 🔶 | ❌ |
| **Fees — View** | ✅ | ✅ | 👁 | ✅ | 🔶 | 👁 |
| **Fees — Manage** | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ |
| **Fees — Pay** | ✅ | ✅ | ❌ | ✅ | ❌ | 🔶 |
| **Results — Enter** | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| **Results — View** | ✅ | ✅ | ✅ | ❌ | ✅ | 👁 |
| **Results — Publish** | ✅ | ✅ | ✅ | ❌ | 🔶 | ❌ |
| **Attendance — Mark** | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| **Attendance — View** | ✅ | ✅ | ✅ | ❌ | ✅ | 👁 |
| **Reports — Generate** | ✅ | ✅ | ✅ | 🔶 | 🔶 | ❌ |
| **Notifications — Receive** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Notifications — Send** | ✅ | ✅ | 🔶 | ❌ | 🔶 | ❌ |
| **School Settings** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| **User Management** | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |

---

## 5. Parent Portal Scoping

| Rule | Status |
|------|--------|
| Parent can only access data for linked children | Proposed — must implement |
| Parent cannot see other students' data | Proposed — must implement |
| Linking mechanism (invite code, admin assign) | **TODO** |

---

## 6. Multi-School Roles (Future)

| Role | Scope |
|------|-------|
| Super Admin | All schools on platform |
| Admin | Single school |
| Principal | Single school |
| Bursar | Single school |
| Teacher | Single school |
| Parent | Single school (linked children) |

---

## 7. Authentication Identity

| Concern | Status |
|---------|--------|
| Login identifier | Email (confirmed for Phase 1) |
| One user, multiple roles? | No — one role per user (MVP) |
| Parent with multiple children | Proposed — supported |
| Teacher across multiple classes | **TODO** |

---

## 8. Role Implementation Checklist

- [x] Roles enumerated in Prisma schema (6 roles)
- [ ] Middleware checks role on protected routes
- [ ] API routes verify permissions per matrix above
- [ ] UI nav filtered by role
- [ ] Tests for unauthorized access (403)

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-07-11 | Added Super Admin, Principal, Bursar roles; updated permission matrix |
| 1.0.0 | 2026-07-11 | Placeholder roles and permission matrix |
