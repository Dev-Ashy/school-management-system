# Changelog

All notable changes to the **Brain** and **project** are documented here.

Format based on [Keep a Changelog](https://keepachangelog.com/).  
Brain versioning is per-document header; this file tracks project-level history.

---

## [Unreleased]

### Added — Phase 2: Admin ERP Module
- Full professional admin dashboard with 12 stat cards, quick actions, recent payments, admissions, notifications, and calendar
- Sidebar navigation with 6 sections: Main, Management, Academic, Finance, Administration
- Mobile-responsive sidebar with overlay pattern
- **Performance Optimization:**
  - `next.config.ts` with Turbopack config, image optimization, security headers
  - `loading.tsx` with skeleton placeholders for dashboard
  - `error.tsx` with retry button
  - Suspense boundaries in dashboard layout
  - Optimized Prisma client with conditional logging
  - Cleaned up Tailwind config with primary color palette
- **Database Schema (full):** Student, Teacher, Guardian, StudentGuardian, SchoolClass, Stream, StudentHouse, Department, Subject, AcademicSession, AcademicTerm, FeeStructure, FeePayment, FeeDiscount, Scholarship (9 types + DEATH_BENEFIT), GradingSystem, Grade, Assessment, Result, Attendance, Announcement, AuditLog, SchoolSetting, SessionLog
- **Student Management:** List with search/filter, registration form with 20+ fields, detail view with quick actions
- **Teacher Management:** List with class/subject assignment, class teacher indicators, suspend/activate
- **Parent Management:** List with linked children count, activate/deactivate
- **User Management:** 9 roles (SUPER_ADMIN, ADMIN, PRINCIPAL, VICE_PRINCIPAL, BURSAR, TEACHER, PARENT, RECEPTIONIST, LIBRARIAN), suspend/activate/delete
- **Role Management:** Permission card view per role
- **Fee Management:** Fee structures, payment tracking, collection/outstanding stats
- **Scholarship System:** 9 types including FULL, TUITION, EXAM, WAEC, NECO, SIBLING, PARTIAL, CUSTOM, DEATH_BENEFIT with sponsor tracking
- **Special School Rule:** Death Benefit scholarship auto-calculation (Nursery → nursery grad, Primary → primary grad, Secondary → graduation)
- **Class/Stream/House Management:** Class listing with student/teacher counts
- **Subject Management:** Subjects by department with teacher assignment
- **Exam Management:** Exam scheduling with status tracking
- **Results Management:** Score entry, publishing workflow, locking/unlocking
- **Attendance:** Daily tracking with class-level stats
- **Announcements:** Priority-based (LOW/NORMAL/HIGH/URGENT), audience targeting
- **Reports:** 9 report types with Generate/Export CSV/Print buttons
- **Settings:** School profile, academic session config, security policies, data management
- Updated middleware to protect all new routes
- Updated seed script with 7 user roles and academic data
- 2 new role enums: VICE_PRINCIPAL, RECEPTIONIST, LIBRARIAN

### Fixed
- Root layout now uses consistent bg-gray-50 for smoother auth → dashboard transition
- Auth layout uses SessionProvider for proper client-side session access
- Dashboard layout properly uses SessionProvider for Header sign out functionality
- Middleware protects all new admin routes

### Technical Debt / Remaining
- API routes for CRUD operations (currently using mock data)
- Real Prisma queries replacing mock data in dashboard pages
- Testing suite
- CI pipeline
- Git commits

---

## [1.0.0] — 2026-07-11

### Added — Brain
- `00_PROJECT_OVERVIEW.md` — vision, scope, requirements classification
- `01_ARCHITECTURE_RULES.md` — modular monolith, layers, module boundaries
- `02_TECH_STACK.md` — proposed Next.js + Prisma stack
- `03_FOLDER_STRUCTURE.md` — repo layout, git workflow, branching
- `04_DATABASE_SCHEMA.md` — placeholder entities (no fields yet)
- `05_API_SPECIFICATION.md` — API standards, placeholder resources
- `06_CODING_STANDARDS.md` — TypeScript, naming, patterns
- `07_UI_GUIDELINES.md` — layout, forms, accessibility
- `08_BUSINESS_RULES.md` — partial rules, extensive TODOs
- `09_USER_ROLES.md` — placeholder permission matrix
- `10_AI_ASSIGNMENTS.md` — OpenCode, Codex, Kiro, Cursor, web AI
- `11_DEFINITION_OF_DONE.md` — completion criteria
- `12_DO_NOT_TOUCH.md` — protected files and boundaries
- `13_SECURITY_GUIDELINES.md` — security baseline
- `14_DEPLOYMENT_PLAN.md` — environment placeholders
- `15_TESTING_STRATEGY.md` — test pyramid and conventions
- `16_MVP_ROADMAP.md` — phased delivery plan
- `17_FEATURE_ROADMAP.md` — post-MVP and stretch goals
- `18_AI_CONTEXT.md` — copy-paste AI prompts
- `README.md` — Brain index and golden rules

### Notes
- No application code in this release
- Business logic intentionally incomplete pending owner requirements

---

## Version History

| Version | Date | Description |
|---------|------|-------------|
| 0.2.0 | 2026-07-12 | Phase 2 Admin Module — full ERP dashboard UI |
| 1.0.0 | 2026-07-11 | Initial Brain |
