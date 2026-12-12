# Release Notes

**Version:** 0.1.0  
**Status:** Development (pre-release)  
**Last Updated:** 2026-07-12  
**Related:** [19_DECISIONS.md](./19_DECISIONS.md) · [16_MVP_ROADMAP.md](./16_MVP_ROADMAP.md) · [PROJECT_PROGRESS.md](./PROJECT_PROGRESS.md)

---

## Purpose

This document records release notes for each completed phase. Major changes, breaking changes, and upgrade instructions are documented here.

---

## Version 0.1.0 — Authentication System

**Release Date:** 2026-07-12 (pending testing)

### New Features

- Auth.js (NextAuth v5) authentication with Credentials provider
- 6 user roles: Super Admin, Admin, Principal, Bursar, Teacher, Parent
- Secure password hashing with bcrypt (12 rounds)
- JWT-based session management (30-day expiry)
- Route protection via Next.js middleware

### API Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/auth/[...nextauth]` | GET, POST | Public/Protected | Auth.js handler (sign in, sign out, session) |
| `/api/auth/forgot-password` | POST | Public | Request password reset |
| `/api/auth/reset-password` | POST | Public | Reset password with token |

### UI Pages

| Page | Route | Description |
|------|-------|-------------|
| Login | `/login` | Email/password login with validation |
| Forgot Password | `/forgot-password` | Email input for reset request |
| Reset Password | `/reset-password?token=` | New password entry with token |

### New Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `next-auth` | ^5.0.0-beta.25 | Authentication framework |
| `@auth/prisma-adapter` | ^2.8.0 | Prisma adapter for Auth.js |
| `@prisma/client` | ^6.10.0 | Database ORM |
| `zod` | ^3.24.0 | Input validation |
| `bcryptjs` | ^2.4.3 | Password hashing |
| `prisma` | ^6.10.0 | Dev: Prisma CLI |
| `@types/bcryptjs` | ^2.4.6 | Dev: bcryptjs types |

### Breaking Changes

- None. This is the first application release.

### Upgrade Instructions

1. Copy `.env.example` to `.env.local`
2. Configure `DATABASE_URL` with PostgreSQL connection string
3. Generate and set `AUTH_SECRET`
4. Set `AUTH_URL` to the application URL

### Seed Data

Default login credentials created by seed:

| Role | Email | Password |
|------|-------|----------|
| Super Admin | admin@school.com | Admin@123 |
| Principal | principal@school.com | Principal@123 |
| Bursar | bursar@school.com | Bursar@123 |
| Teacher | teacher@school.com | Teacher@123 |
| Parent | parent@school.com | Parent@123 |

**⚠️ Change these passwords before production use.**

### Known Issues

1. Forgot password email sending not yet configured (pluggable service ready)
2. `/dashboard` route is protected but page not yet built (Phase 3)
3. Running `npm install` requires Windows Terminal (WSL performance issue)

### Schema Changes

First database migration with initial schema. Models created:
- User
- Account
- Session
- VerificationToken
- PasswordReset

---

## Revision History

| Version | Date | Description |
|---------|------|-------------|
| 0.1.0 | 2026-07-12 | Authentication system complete (pending testing) |
