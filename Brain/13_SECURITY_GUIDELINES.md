# 13 — Security Guidelines

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [09_USER_ROLES.md](./09_USER_ROLES.md) · [05_API_SPECIFICATION.md](./05_API_SPECIFICATION.md) · [12_DO_NOT_TOUCH.md](./12_DO_NOT_TOUCH.md)

---

## 1. Security Principles

| Principle | Implementation |
|-----------|----------------|
| Least privilege | Roles get minimum required permissions |
| Defense in depth | Auth at middleware + route + service layers |
| Fail secure | Deny access on error or ambiguity |
| No security by obscurity | Document threats; don't rely on hidden endpoints |
| Secrets never in repo | Environment variables only |

---

## 2. Authentication

> **TODO:** Select and document auth library (NextAuth.js / Auth.js proposed).

| Requirement | Status |
|-------------|--------|
| Secure password hashing | TODO (bcrypt/argon2) |
| Session management | TODO |
| Session expiry | TODO |
| Brute force protection | TODO |
| Password reset flow | TODO |
| MFA | TODO — confirm if required |

---

## 3. Authorization

| Rule | Description |
|------|-------------|
| Server-side only | Every API route checks role per [09_USER_ROLES.md](./09_USER_ROLES.md) |
| Parent scoping | Parents access only linked children |
| IDOR prevention | Verify resource ownership before return/update |
| Admin actions logged | **TODO** — audit log |

---

## 4. Input Validation

| Layer | Method |
|-------|--------|
| API | Schema validation (proposed: Zod) |
| File upload | MIME type, size, extension checks |
| SQL | Prisma parameterized queries only |
| XSS | React escaping; sanitize rich text if added |

---

## 5. File Upload Security (Passport Photos)

| Control | Status |
|---------|--------|
| Max file size limit | TODO |
| Allowed types whitelist | TODO (image/jpeg, image/png) |
| Store outside web root or use signed URLs | TODO |
| Virus/malware scanning | TODO |
| Unique filenames (no user-controlled paths) | Required |

---

## 6. Data Protection

| Concern | Status |
|---------|--------|
| HTTPS in production | Required |
| Database encryption at rest | TODO — hosting dependent |
| PII handling (student data) | TODO — legal compliance |
| Backup encryption | TODO |
| Data export/deletion requests | TODO |

---

## 7. API Security

| Control | Status |
|---------|--------|
| Rate limiting | TODO |
| CORS policy | TODO |
| CSRF protection | TODO (framework-dependent) |
| Security headers (CSP, HSTS, etc.) | TODO |
| No sensitive data in URLs | Required |

---

## 8. Dependency Security

| Practice | Frequency |
|----------|-----------|
| `npm audit` / dependency scan | Each sprint |
| Pin critical dependencies | Ongoing |
| Review new packages | Before adding per [02_TECH_STACK.md](./02_TECH_STACK.md) |

---

## 9. Environment & Secrets

| Rule | Description |
|------|-------------|
| `.env` in `.gitignore` | Required |
| `.env.example` without values | Required |
| Rotate secrets on compromise | Immediate |
| Different secrets per environment | Required |

---

## 10. Logging & Monitoring

| Log | Do | Don't |
|-----|-----|-------|
| Auth failures | Log count + IP | Log passwords |
| Errors | Log stack server-side | Expose stack to client |
| Student PII | Minimize | Log full records unnecessarily |

> **TODO:** Select logging/monitoring provider.

---

## 11. Security Checklist (Pre-Release)

- [ ] Auth implemented and tested
- [ ] All routes have authorization checks
- [ ] Input validation on all mutations
- [ ] File upload controls in place
- [ ] HTTPS configured
- [ ] Secrets in environment only
- [ ] Dependency audit clean (or documented exceptions)
- [ ] Parent/student data isolation verified

---

## 12. Incident Response

> **TODO:** Define with project owner.

1. Identify and contain
2. Rotate compromised secrets
3. Notify owner
4. Document in `Documents/incidents/`
5. Post-mortem and Brain update if process gap found

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial security guidelines — mostly TODO pending stack selection |
