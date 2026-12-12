# 05 — API Specification

**Version:** 1.1.0  
**Last Updated:** 2026-07-11  
**Related:** [04_DATABASE_SCHEMA.md](./04_DATABASE_SCHEMA.md) · [09_USER_ROLES.md](./09_USER_ROLES.md) · [13_SECURITY_GUIDELINES.md](./13_SECURITY_GUIDELINES.md)

---

## ⚠️ Status: Auth Module Defined — Remaining TODO

Auth API endpoints are finalized. Remaining modules are TODO.

---

## 1. API Standards

### Base URL

| Environment | Base URL |
|-------------|----------|
| Local | `http://localhost:3000/api` |
| Production | **TODO** |

### Authentication

All protected routes must:

1. Verify authentication (session cookie)
2. Verify role authorization
3. Validate input
4. Return consistent error format

### Response Envelope (Proposed)

**Success:**

```json
{
  "data": {},
  "meta": {}
}
```

**Error:**

```json
{
  "error": "Human-readable message",
  "code": "MACHINE_READABLE_CODE"
}
```

### HTTP Status Codes

| Code | Use |
|------|-----|
| 200 | OK |
| 201 | Created |
| 400 | Validation error |
| 401 | Not authenticated |
| 403 | Not authorized |
| 404 | Not found |
| 409 | Conflict |
| 500 | Server error |

---

## 2. Auth API Endpoints (Finalized)

### POST /api/auth/[...nextauth]

Auth.js catch-all route handler.

| Method | Path | Purpose | Auth |
|--------|------|---------|------|
| POST | `/api/auth/signin/credentials` | Login with email/password | Public |
| POST | `/api/auth/signout` | Logout | Authenticated |
| GET | `/api/auth/session` | Get current session | Public |

### POST /api/auth/forgot-password

Request a password reset token.

| Field | Type | Required |
|-------|------|----------|
| email | string | Yes |

**Response (200):**
```json
{
  "data": {
    "message": "If an account exists with that email, a reset link has been sent."
  }
}
```

**Note:** Always returns 200 to prevent email enumeration.

### POST /api/auth/reset-password

Reset password with token.

| Field | Type | Required |
|-------|------|----------|
| token | string | Yes |
| password | string | Yes (min 8 chars) |

**Response (200):**
```json
{
  "data": {
    "message": "Password reset successful. You can now log in."
  }
}
```

**Errors:**
- 400: Invalid or expired token
- 400: Validation error

---

## 3. Anticipated Resource Areas (Future)

| Resource Area | Module | CRUD Expected | Spec Status |
|---------------|--------|---------------|-------------|
| `/api/auth/*` | Login | Login, logout, session | ✅ Finalized |
| `/api/students` | Student Registration | List, create | TODO |
| `/api/students/[id]` | Student Registration | Read, update, delete | TODO |
| `/api/students/[id]/passport` | Student Registration | Upload passport | TODO |
| `/api/dashboard` | Dashboard | Aggregated stats | TODO |
| `/api/fees/*` | School Fees | Fee structures, payments | TODO |
| `/api/results/*` | Results | Grades, report cards | TODO |
| `/api/parents/*` | Parent Portal | Parent-scoped data | TODO |
| `/api/attendance/*` | Attendance | Mark, list, reports | TODO |
| `/api/reports/*` | Reports | Generate, export | TODO |
| `/api/notifications/*` | Notifications | List, mark read, send | TODO |

---

## 4. Authorization Matrix (Placeholder)

| Endpoint Pattern | Super Admin | Admin | Principal | Bursar | Teacher | Parent |
|------------------|-------------|-------|-----------|--------|---------|--------|
| `/api/auth/*` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| `/api/students` | TODO | TODO | TODO | TODO | TODO | TODO |
| `/api/fees/*` | TODO | TODO | TODO | TODO | TODO | TODO |
| `/api/results/*` | TODO | TODO | TODO | TODO | TODO | TODO |

---

## 5. Validation Rules

- All request bodies validated with Zod schemas
- Validation schemas live in `Project/lib/validations/`
- Schemas must mirror Brain business rules when documented

---

## 6. Pagination (Proposed)

> **TODO:** Confirm for list endpoints.

```json
{
  "data": [],
  "meta": {
    "page": 1,
    "pageSize": 20,
    "total": 100
  }
}
```

Query params: `?page=1&pageSize=20&sort=createdAt&order=desc`

---

## 7. File Upload (Passport Photo)

| Concern | Status |
|---------|--------|
| Max file size | TODO |
| Allowed MIME types | TODO (likely image/jpeg, image/png) |
| Storage location | TODO (local / S3 / Cloudinary) |
| Virus scanning | TODO |

---

## 8. API Versioning

MVP: No version prefix (`/api/...`).

Future: `/api/v2/...` if breaking changes required.

---

## 9. Checklist Before Implementing an Endpoint

- [x] Auth endpoints documented
- [ ] Business rules in [08_BUSINESS_RULES.md](./08_BUSINESS_RULES.md)
- [ ] Role permissions in [09_USER_ROLES.md](./09_USER_ROLES.md)
- [ ] Prisma models in [04_DATABASE_SCHEMA.md](./04_DATABASE_SCHEMA.md)
- [ ] Codex implements; OpenCode consumes
- [ ] Tests per [15_TESTING_STRATEGY.md](./15_TESTING_STRATEGY.md)

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.1.0 | 2026-07-11 | Auth API endpoints finalized — sign in, sign out, session, forgot/reset password |
| 1.0.0 | 2026-07-11 | API standards and placeholder resource areas only |
