Shortie - Outline Project (ID)

1) Ringkas
- Shortie adalah URL shortener full-stack dengan auth, custom alias, opsi password/expired, dan analytics.

2) Masalah
- URL panjang sulit dibagikan dan tidak mudah dilacak.
- Pengguna butuh link pendek yang mudah diingat dan bisa dipantau.

3) Tujuan
- Membuat short link dengan cepat.
- Menyediakan dashboard untuk manajemen link.
- Memberikan analytics tanpa setup tambahan.

4) Target Pengguna
- Individu atau tim yang sering membagikan link dan butuh insight.

5) Fitur Utama
- Generator short code + custom alias.
- Validasi alias + proteksi reserved keyword.
- Opsi password protection dan expiry date.
- Redirect endpoint dengan click tracking.
- Dashboard: search, filter status, pagination, edit, delete.
- Analytics: time series + top referrer/device/browser/OS.

6) Tech Stack
- Backend: Fastify + TypeScript.
- Auth: Better Auth.
- DB: Prisma ORM + schema PostgreSQL.
- Frontend: React + Vite + TypeScript.
- UI: Tailwind + shadcn/ui.
- Charts: Chart.js.

7) Arsitektur
- Monorepo dengan npm workspaces (backend, frontend).
- Backend melayani SPA build + API.
- SPA routing dengan fallback untuk path tidak dikenal.

8) Highlight Data Model
- User/Session/Account/Verification untuk auth.
- Url untuk short link (shortCode, customAlias, passwordHash, expiresAt).
- Click untuk analytics (visitedAt, referrer, device/browser/OS).

9) Alur Demo (3-5 menit)
- Buat link di Home (alias, expiry, password).
- Buka short link dan tunjukkan redirect.
- Login dan tampilkan dashboard list + search/filter.
- Buka analytics dan highlight chart.

10) Alur Coding Showcase (5 menit)
- Tunjukkan file route API: create + analytics.
- Highlight validasi (regex alias, reserved keywords, expiry parsing).
- Tunjukkan handler redirect: tracking + logic 410 expired.
- Tunjukkan halaman analytics frontend: chart config + switch bucket.
- Tutup dengan Prisma schema untuk Url + Click.

11) Status dan Next Steps
- Core flow selesai: shorten, manage, analytics.
- Next: enrichment IP geo, endpoint QR, dan dukungan email.

12) Takeaways
- Arsitektur siap produksi untuk URL shortener modern.
- Fokus kuat pada usability dan observability.
