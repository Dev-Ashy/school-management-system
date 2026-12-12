# 02 — Tech Stack

**Version:** 1.1.0  
**Last Updated:** 2026-07-12  
**Related:** [01_ARCHITECTURE_RULES.md](./01_ARCHITECTURE_RULES.md) · [06_CODING_STANDARDS.md](./06_CODING_STANDARDS.md) · [14_DEPLOYMENT_PLAN.md](./14_DEPLOYMENT_PLAN.md)

---

## 1. Approved Stack (Confirmed)

Confirmed during Phase 1 implementation.

| Layer | Technology | Version | Status |
|-------|------------|---------|--------|
| Runtime | Node.js | 20.x LTS | ✅ Confirmed |
| Language | TypeScript | ^5.0 | ✅ Confirmed |
| Framework | Next.js (App Router) | 15.1.0 | ✅ Confirmed |
| UI Library | React | ^19.0.0 | ✅ Confirmed |
| Styling | Tailwind CSS | ^3.4.1 | ✅ Confirmed |
| ORM | Prisma | ^6.10.0 | ✅ Confirmed |
| Database | PostgreSQL (Neon) | Hosted on Neon | ✅ Confirmed |
| Package Manager | npm / Bun | npm (primary), Bun (optional) | ✅ Confirmed |
| Dev Server | Turbopack | Bundled with Next.js | ✅ Confirmed |

---

## 2. Scaffold Command

```bash
cd School-Management-System/Project
npx create-next-app@latest . --typescript --tailwind --eslint --app --src-dir=false
```

Prisma, auth, and validation libraries were added manually after scaffold.

---

## 3. Approved Supporting Libraries

| Purpose | Library | Version | Status |
|---------|---------|---------|--------|
| Validation | Zod | ^3.24.0 | ✅ Confirmed |
| Auth | Auth.js (NextAuth v5) | ^5.0.0-beta.25 | ✅ Confirmed |
| Auth Adapter | @auth/prisma-adapter | ^2.8.0 | ✅ Confirmed |
| Password Hashing | bcryptjs | ^2.4.3 | ✅ Confirmed |
| CSS Processing | PostCSS | ^8.5.17 | ✅ Confirmed |
| CSS Processing | Autoprefixer | ^10.5.2 | ✅ Confirmed |
| Forms | React Hook Form | Pending — Phase 2+ | ⏳ TODO |
| UI Components | shadcn/ui | Pending — Phase 2+ | ⏳ TODO |
| Date handling | date-fns or Day.js | Pending — Phase 2+ | ⏳ TODO |
| File uploads | Next.js + storage provider | Pending — passort module | ⏳ TODO |
| Testing | Vitest + Playwright | Pending — see [15_TESTING_STRATEGY.md](./15_TESTING_STRATEGY.md) | ⏳ TODO |
| Email | Resend / Nodemailer | Pending — notifications module | ⏳ TODO |
| SMS | TODO | Pending — notifications module | ⏳ TODO |

**Rule:** No new dependency without updating this document and `CHANGELOG.md`.

---

## 4. Development Tools

| Tool | Purpose | Status |
|------|---------|--------|
| VS Code / Cursor | Primary IDE | ✅ In use |
| Git | Version control | ✅ In use |
| ESLint | Linting | ✅ Scaffolded |
| Prettier | Formatting | ⏳ TODO |
| Prisma Studio | Database inspection | ✅ Installed |
| Bun | Optional package manager / runner | ⏳ Optional |

---

## 5. Environment Variables

| Variable | Purpose | Required |
|----------|---------|----------|
| `DATABASE_URL` | Prisma connection string (Neon PostgreSQL) | Yes |
| `AUTH_SECRET` | Auth.js JWT signing secret | Yes |
| `AUTH_URL` | Auth callback base URL (e.g. `http://localhost:3000`) | Yes |

Template stored in `Project/.env.example`. Never commit `.env` or `.env.local`.

---

## 6. Version Policy

| Policy | Rule |
|--------|------|
| Pin major versions | Document breaking upgrades in CHANGELOG |
| Security patches | Apply within 7 days of disclosure |
| Dependency additions | Require Brain update + code review |
| Node version | Use LTS only |

---

## 7. Explicitly Rejected

| Technology | Reason |
|------------|--------|
| Alternative frameworks (Vue, Angular, Svelte) | Next.js confirmed |
| MongoDB | Relational school data requires SQL |
| CSS-in-JS libraries | Tailwind is standard |
| jQuery / legacy stacks | Not aligned with modern stack |
| Node.js built-in `crypto` module | Not available in Edge Runtime; Web Crypto API used instead |

---

## 8. AI Tool Compatibility

| Tool | Stack Access |
|------|--------------|
| OpenCode | Frontend files only |
| Codex | Backend, Prisma, API |
| Kiro | Read-all, write tests and reviews |
| Cursor | Refactoring across stack with boundaries |
| Web AI | Read Brain; no direct commits |

See [10_AI_ASSIGNMENTS.md](./10_AI_ASSIGNMENTS.md).

---

## Revision History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2026-07-11 | Initial proposed stack from planning conversation |
| 1.1.0 | 2026-07-12 | Confirmed all tech choices after Phase 1; added Neon, Auth.js, bcryptjs, Zod, PostCSS, Autoprefixer; updated env vars |
