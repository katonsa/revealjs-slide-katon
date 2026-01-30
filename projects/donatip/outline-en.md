# Donatip Presentation Outline (English)

## 1) Title
- Donatip: One-time tips for creators in Indonesia
- Your name, role, contact

## 2) Problem & Opportunity
- Creators need a simple way to receive one-time support
- Local payment methods matter for conversion in Indonesia
- Goal: fast, trustworthy tipping with clear payout flow

## 3) Product Overview
- Public creator page for supporters to tip
- Creator dashboard for analytics and payouts
- Internal monitoring for payment reliability

## 4) Core User Journeys
- Supporter: visit creator page → choose amount → pay → receipt
- Creator: onboard → customize profile → receive tips → request payout
- Admin/internal: monitor payments and payout status

## 5) Feature Highlights (MVP scope)
- Creator dashboard: totals, recent tips, top supporters
- Payouts MVP: request flow, balance handling, admin processing
- Payment robustness: payment table, idempotent webhooks
- Creator page redesign: banner, avatar, social links, supporter feed

## 6) Payments & Reliability
- Midtrans-first workflow, payment status transitions
- Idempotent webhook processing and state mapping
- Internal payments monitor (allowlist protected)

## 7) Internationalization (i18n)
- next-intl foundation in place
- English + Indonesian message files
- Ongoing: dashboard/onboarding/tip page translations

## 8) Email Notifications
- Receipt email on completed payment
- Retry + delivery tracking planned (backoff + email log)

## 9) Tech Stack & Architecture
- Next.js App Router, React 19
- Tailwind CSS + shadcn UI
- Prisma + PostgreSQL
- better-auth
- App structure: server actions, route handlers, shared components

## 10) Engineering Focus
- Type-safe data layer (Prisma)
- Validation with Zod (server actions)
- Observability for webhooks and payment states
- Clear separation: app routes, components, lib services

## 11) Current Status (Jan 2026)
- MVP foundations complete: onboarding, landing, dashboard
- Payment reliability complete + internal monitor
- Payouts MVP implemented (pending QA)
- i18n Phase 1 done; remaining translations in progress
- Email receipts partially complete

## 12) Roadmap & Next Steps
- Finish logging + webhook tests
- Complete i18n translations + formatting
- Email delivery tracking + retries
- Activity page + QA verification

## 13) Demo Plan (if time)
- Show landing page → creator page
- Make a test tip → show dashboard updates
- Show payout request flow

## 14) Lessons & Impact
- Focused MVP execution with payment safety
- Built for Indonesian market specifics
- Scalable foundation for creator growth

