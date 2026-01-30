Shortie - Project Outline (EN)

1) One-liner
- Shortie is a full-stack URL shortener with auth, custom aliases, optional password/expiry, and analytics.

2) Problem
- Sharing long URLs is noisy and hard to track.
- Users want branded short links with basic security and insights.

3) Goals
- Create short links fast.
- Provide user dashboard for management.
- Track clicks and referrers without extra setup.

4) Target Users
- Individuals and teams who share links and want visibility.

5) Key Features
- Short code generator + custom alias.
- Alias validation + reserved keyword protection.
- Optional password protection and expiry date.
- Redirect endpoint with click tracking.
- Dashboard: search, status filter, pagination, edit, delete.
- Analytics: time series + top referrers/devices/browsers/OS.

6) Tech Stack
- Backend: Fastify + TypeScript.
- Auth: Better Auth.
- DB: Prisma ORM + PostgreSQL schema.
- Frontend: React + Vite + TypeScript.
- UI: Tailwind + shadcn/ui.
- Charts: Chart.js.

7) Architecture
- Monorepo with npm workspaces (backend, frontend).
- Backend serves SPA build + API.
- SPA routing with fallback for unknown paths.

8) Data Model Highlights
- User/Session/Account/Verification for auth.
- Url for short links (shortCode, customAlias, passwordHash, expiresAt).
- Click for analytics (visitedAt, referrer, device/browser/OS).

9) Demo Flow (3-5 minutes)
- Create link on Home (alias, expiry, password).
- Open short link and show redirect.
- Login and show dashboard list with search/filter.
- Open analytics and highlight charts.

10) Coding Showcase Flow (5 minutes)
- Show API route file: create + analytics logic.
- Highlight validation (alias regex, reserved keywords, expiry parsing).
- Show redirect handler: tracking + 410 expired logic.
- Show frontend analytics page: chart config + bucket switch.
- Close with Prisma schema for Url + Click.

11) Status and Next Steps
- Core flows complete: shorten, manage, analytics.
- Next: optional IP geo enrichment, QR endpoint, and email support.

12) Takeaways
- Production-ready architecture for a modern shortener.
- Strong focus on usability and observability.
