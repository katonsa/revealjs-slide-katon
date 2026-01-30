# CI4 CRUD Blog — Outline Wawancara (5 menit)

## 1) Ringkasan proyek (20–30 dtk)
- Satu kalimat: Blog publik + panel admin berbasis role dengan CodeIgniter 4.
- Stack: PHP 8.1, CodeIgniter 4, MySQL, PHPUnit.

## 2) Masalah + pendekatan (30–40 dtk)
- Tujuan: CMS sederhana untuk publikasi post dengan akses terkontrol.
- Pendekatan: routing eksplisit, pemisahan MVC, auth berbasis session, dan role filter.

## 3) Fitur utama (60–75 dtk)
- Halaman beranda publik dan detail post (hanya yang published).
- CRUD post di admin dengan alur draft/publish.
- CRUD user di admin dengan penetapan role (admin vs writer).
- Slug unik otomatis untuk URL yang rapi.

## 4) Arsitektur + data (60 dtk)
- Controller: public (Home), auth (Auth), admin (Dashboard/Posts/Users).
- Model: PostModel, UserModel, RoleModel dengan allowed fields dan validation.
- Filter: AuthFilter + RoleFilter untuk proteksi admin routes.
- Tabel: posts, users, roles, roles_users.

## 5) Alur demo (60 dtk)
- Login -> dashboard stats.
- Buat post -> publish.
- Buka home publik + detail post.
- Tunjukkan dashboard admin dan akses berbasis role.

## 6) Testing + kualitas (20–30 dtk)
- Validasi server-side, hashing password, flash errors.
- Scaffold PHPUnit dengan SQLite in-memory.

## 7) Peningkatan berikutnya (20–30 dtk)
- Tambah migrations/seeders untuk setup lebih mudah.
- Tambah pagination dan search untuk posts/users.
- Perluas RBAC dan audit logging.
