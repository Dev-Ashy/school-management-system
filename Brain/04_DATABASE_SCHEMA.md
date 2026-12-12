# 04 — Database Schema

**Version:** 1.1.0  
**Last Updated:** 2026-07-11  
**Related:** [08_BUSINESS_RULES.md](./08_BUSINESS_RULES.md) · [09_USER_ROLES.md](./09_USER_ROLES.md) · [05_API_SPECIFICATION.md](./05_API_SPECIFICATION.md)

---

## ⚠️ Status: Partially Finalized — Auth Module Defined

Auth module schema is finalized and ready for implementation. Remaining modules are TODO.

---

## 1. Design Principles

| Principle | Description |
|-----------|-------------|
| Normalization | Avoid redundant data; use relations |
| Tenant readiness | `schoolId` on core tables for future multi-school |
| Audit fields | `createdAt`, `updatedAt`, `createdBy`, `updatedBy` on all tables |
| Soft delete | `deletedAt` timestamp — null = active, non-null = soft-deleted |
| UUIDs | All primary keys use UUID (`@default(uuid())`) |
| SaaS architecture | No school-specific hardcoding — everything configurable |

---

## 2. Auth Module Schema (Finalized)

### User Model

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| id | UUID | Auto | Primary key |
| email | String | Yes | Unique, login identifier |
| name | String | Yes | Full name |
| password | String | Yes | bcrypt hashed |
| role | Enum | Yes | SUPER_ADMIN, ADMIN, PRINCIPAL, BURSAR, TEACHER, PARENT |
| phone | String? | No | Optional contact |
| avatar | String? | No | Profile photo URL |
| emailVerified | DateTime? | Null until verified | |
| isActive | Boolean | Yes | Default true |
| schoolId | UUID? | No | Future multi-school support |
| createdAt | DateTime | Auto | |
| updatedAt | DateTime | Auto | |
| createdBy | UUID? | No | Who created this record |
| updatedBy | UUID? | No | Who last updated |
| deletedAt | DateTime? | Null = active | Soft delete |

### Account Model (Auth.js)

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| userId | UUID | FK to User |
| type | String | "oauth" or "credentials" |
| provider | String | "credentials" |
| providerAccountId | String | Provider-specific ID |
| refresh_token | String? | OAuth only |
| access_token | String? | OAuth only |
| expires_at | Int? | OAuth only |
| token_type | String? | OAuth only |
| scope | String? | OAuth only |
| id_token | String? | OAuth only |
| session_state | String? | OAuth only |

### Session Model (Auth.js)

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| sessionToken | String | Unique |
| userId | UUID | FK to User |
| expires | DateTime | Session expiry |

### VerificationToken Model (Auth.js + Password Reset)

| Field | Type | Notes |
|-------|------|-------|
| identifier | String | Email or token type |
| token | String | Unique, hashed |
| expires | DateTime | Token expiry |

### PasswordReset Model

| Field | Type | Notes |
|-------|------|-------|
| id | UUID | Primary key |
| userId | UUID | FK to User |
| token | String | Unique, hashed |
| expires | DateTime | 1 hour expiry |
| usedAt | DateTime? | Null = unused |
| createdAt | DateTime | Auto |

---

## 3. Auth Module Entity Relationship

```mermaid
erDiagram
    USER ||--o{ ACCOUNT : has
    USER ||--o{ SESSION : has
    USER ||--o{ PASSWORD_RESET : requests
    USER {
        uuid id PK
        string email UK
        string name
        string password
        enum role
        string phone
        string avatar
        boolean isActive
        uuid schoolId
        datetime createdAt
        datetime updatedAt
        uuid createdBy
        uuid updatedBy
        datetime deletedAt
    }
    ACCOUNT {
        uuid id PK
        uuid userId FK
        string provider
        string providerAccountId
    }
    SESSION {
        uuid id PK
        string sessionToken UK
        uuid userId FK
        datetime expires
    }
    VERIFICATION_TOKEN {
        string identifier
        string token UK
        datetime expires
    }
    PASSWORD_RESET {
        uuid id PK
        uuid userId FK
        string token UK
        datetime expires
        datetime usedAt
    }
```

---

## 4. Role Enum Values

```typescript
enum Role {
  SUPER_ADMIN
  ADMIN
  PRINCIPAL
  BURSAR
  TEACHER
  PARENT
}
```

---

## 5. Anticipated Entities (Future Modules)

| Entity | Module | Schema Status |
|--------|--------|---------------|
| Student | Registration | TODO |
| Guardian / Parent | Parent Portal | TODO |
| FeeStructure | School Fees | TODO |
| FeePayment | School Fees | TODO |
| AcademicTerm | Results | TODO |
| Result / Grade | Results | TODO |
| AttendanceRecord | Attendance | TODO |
| Notification | Notifications | TODO |
| School | Config | TODO |

---

## 6. Migration Policy

| Rule | Description |
|------|-------------|
| M1 | All schema changes via Prisma migrations |
| M2 | No manual production DB edits |
| M3 | Seed data in `prisma/seed.ts` — document in `Database/` |
| M4 | Brain `04_DATABASE_SCHEMA.md` updated before migration merge |

---

## 7. Indexing Strategy

| Table | Index | Reason |
|-------|-------|--------|
| User | `email` (unique) | Login lookup |
| User | `role` | Role-based queries |
| User | `schoolId` | Multi-school queries |
| Session | `sessionToken` (unique) | Session lookup |
| Session | `userId` | User sessions |
| PasswordReset | `token` (unique) | Token lookup |
| PasswordReset | `userId` | User resets |

---

## 8. Soft Delete Pattern

All queries must filter `deletedAt IS NULL` unless explicitly including deleted records.

Prisma middleware or custom find methods will enforce this.

---

## 9. Checklist Before First Migration

- [x] Auth module schema finalized
- [x] User roles defined (6 roles)
- [x] Entity fields documented
- [x] ER diagram finalized
- [x] Indexing strategy defined
- [ ] Remaining module schemas (after auth)

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-07-11 | Auth module schema finalized — User, Account, Session, PasswordReset |
| 1.0.0 | 2026-07-11 | Placeholder schema — entities only, no fields |
