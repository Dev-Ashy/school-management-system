# 14 — Deployment Plan

**Version:** 1.0.0  
**Last Updated:** 2026-07-11  
**Related:** [02_TECH_STACK.md](./02_TECH_STACK.md) · [13_SECURITY_GUIDELINES.md](./13_SECURITY_GUIDELINES.md) · [15_TESTING_STRATEGY.md](./15_TESTING_STRATEGY.md)

---

## ⚠️ Status: TODO — Deployment Target Not Selected

---

## 1. Environments

| Environment | Purpose | URL | Status |
|-------------|---------|-----|--------|
| Local | Developer machines | `localhost:3000` | Default |
| Staging | Pre-production testing | TODO | Not configured |
| Production | Live school usage | TODO | Not configured |

---

## 2. Hosting Candidates

> **TODO:** Project owner to select.

| Provider | Pros | Considerations |
|----------|------|----------------|
| Vercel | Native Next.js support | Serverless limits |
| Railway | Easy DB + app | Pricing |
| AWS / Azure | Enterprise scale | Complexity |
| VPS (DigitalOcean, etc.) | Full control | Ops overhead |

---

## 3. Database Hosting

> **TODO:** Confirm PostgreSQL provider.

| Option | Status |
|--------|--------|
| Neon | Candidate |
| Supabase | Candidate |
| Railway PostgreSQL | Candidate |
| Self-hosted | TODO |

---

## 4. CI/CD Pipeline (Proposed)

```mermaid
flowchart LR
    A[Push to branch] --> B[Lint + Typecheck]
    B --> C[Unit Tests]
    C --> D[Build]
    D --> E{Branch?}
    E -->|main| F[Deploy Production]
    E -->|develop/feature| G[Deploy Preview]
```

| Stage | Tool | Status |
|-------|------|--------|
| CI | GitHub Actions | TODO |
| Lint | ESLint | From scaffold |
| Test | Vitest | TODO |
| Build | `next build` | From scaffold |
| Deploy | TBD | TODO |

---

## 5. Environment Variables per Environment

| Variable | Local | Staging | Production |
|----------|-------|---------|------------|
| `DATABASE_URL` | Local/Dev DB | Staging DB | Production DB |
| Auth secrets | Dev | Staging | Production |
| File storage keys | Dev | Staging | Production |

**Never share production secrets with local `.env` commits.**

---

## 6. Release Process

| Step | Action | Owner |
|------|--------|-------|
| 1 | All module DoD met | Team |
| 2 | Kiro security/architecture sign-off | Kiro |
| 3 | Version bump in `Project/package.json` | Codex |
| 4 | Brain CHANGELOG updated | Cursor/owner |
| 5 | Git tag `vX.Y.Z` | Owner |
| 6 | Deploy to staging | CI |
| 7 | Smoke test checklist | Owner |
| 8 | Deploy to production | CI |
| 9 | Post-deploy monitoring | Owner |

---

## 7. Rollback Strategy

> **TODO:** Define per hosting provider.

| Scenario | Action |
|----------|--------|
| Bad deploy | Redeploy previous git tag |
| Bad migration | Run down migration or restore backup |
| Data corruption | Restore from backup |

---

## 8. Backup Strategy

| Asset | Frequency | Retention | Status |
|-------|-----------|-----------|--------|
| Database | Daily | TODO | TODO |
| Uploaded files | Daily | TODO | TODO |
| Brain/docs | Git (continuous) | Infinite | Active |

---

## 9. Domain & SSL

> **TODO:** Confirm domain name and DNS provider.

- SSL via hosting provider (Let's Encrypt or managed)
- Force HTTPS redirect in production

---

## 10. Pre-Deploy Checklist

- [ ] Environment variables set
- [ ] Database migrations applied
- [ ] Seed data (if first deploy)
- [ ] HTTPS active
- [ ] Error monitoring configured
- [ ] Backup verified

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial deployment plan — placeholders only |
