# Outline Presentasi Donatip (Bahasa Indonesia)

## 1) Judul
- Donatip: tip sekali bayar untuk kreator di Indonesia
- Nama, peran, kontak

## 2) Masalah & Peluang
- Kreator butuh cara simpel untuk menerima dukungan satu kali
- Metode pembayaran lokal penting untuk konversi di Indonesia
- Tujuan: tipping cepat, aman, dan alur payout yang jelas

## 3) Gambaran Produk
- Halaman publik kreator untuk menerima tip
- Dashboard kreator untuk analitik dan payout
- Monitoring internal untuk keandalan pembayaran

## 4) Alur Utama Pengguna
- Supporter: buka halaman kreator → pilih nominal → bayar → terima email
- Kreator: onboarding → atur profil → terima tip → ajukan payout
- Admin/internal: pantau pembayaran dan status payout

## 5) Fitur Utama (MVP)
- Dashboard kreator: total, tip terbaru, top supporter
- Payouts MVP: alur request, manajemen saldo, proses admin
- Keandalan pembayaran: tabel payment, webhook idempotent
- Redesign halaman kreator: banner, avatar, social links, feed supporter

## 6) Pembayaran & Keandalan
- Alur Midtrans-first, mapping status payment
- Webhook idempotent + validasi transisi status
- Internal payments monitor (akses allowlist)

## 7) Internationalization (i18n)
- Fondasi next-intl sudah siap
- Berkas pesan EN + ID
- Lanjutan: terjemahan dashboard, onboarding, tip page

## 8) Notifikasi Email
- Email struk setelah pembayaran selesai
- Rencana: retry + tracking status pengiriman

## 9) Tech Stack & Arsitektur
- Next.js App Router, React 19
- Tailwind CSS + shadcn UI
- Prisma + PostgreSQL
- better-auth
- Struktur app: server actions, route handlers, komponen bersama

## 10) Fokus Engineering
- Data layer type-safe (Prisma)
- Validasi input dengan Zod (server actions)
- Observability untuk webhook dan status pembayaran
- Pemisahan jelas: app routes, components, lib services

## 11) Status Saat Ini (Jan 2026)
- Fondasi MVP selesai: onboarding, landing, dashboard
- Payment reliability selesai + internal monitor
- Payouts MVP diimplementasi (menunggu QA)
- i18n fase 1 selesai; sisa terjemahan berjalan
- Email receipt sebagian selesai

## 12) Roadmap & Next Steps
- Selesaikan logging + tes webhook
- Lengkapi i18n + formatting
- Tracking email + retry
- Activity page + QA

## 13) Rencana Demo (Jika Ada Waktu)
- Tunjukkan landing page → halaman kreator
- Buat tip uji → lihat update di dashboard
- Tunjukkan alur payout

## 14) Pelajaran & Dampak
- Eksekusi MVP fokus pada keamanan pembayaran
- Dibuat untuk kebutuhan pasar Indonesia
- Fondasi siap untuk scale

