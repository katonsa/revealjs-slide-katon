# CI4 CRUD Blog — Interview Outline (5 minutes)

## 1) Project snapshot (20–30s)
- One‑liner: Public blog + role‑based admin panel built with CodeIgniter 4.
- Stack: PHP 8.1, CodeIgniter 4, MySQL, PHPUnit.

## 2) Problem + approach (30–40s)
- Goal: provide a simple CMS for publishing posts with controlled access.
- Approach: explicit routing, MVC separation, session‑based auth, and role filters.

## 3) Core features (60–75s)
- Public home page and post detail pages (published only).
- Admin CRUD for posts with draft/publish workflow.
- Admin CRUD for users with role assignment (admin vs writer).
- Unique slug generation for clean URLs.

## 4) Architecture + data (60s)
- Controllers: public (Home), auth (Auth), admin (Dashboard/Posts/Users).
- Models: PostModel, UserModel, RoleModel with allowed fields and validation.
- Filters: AuthFilter + RoleFilter to protect admin routes.
- Tables: posts, users, roles, roles_users.

## 5) Demo flow (60s)
- Login → dashboard stats.
- Create a post → publish.
- Visit public home + post detail.
- Show admin dashboard and role‑based access.

## 6) Testing + quality (20–30s)
- Server‑side validation, password hashing, flash errors.
- PHPUnit scaffold with SQLite in‑memory config.

## 7) What I’d improve next (20–30s)
- Add migrations/seeders for easier setup.
- Add pagination and search for posts/users.
- Expand RBAC and audit logging.
