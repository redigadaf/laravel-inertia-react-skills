---
name: testing
description: >-
  Use this skill when writing, running, or reviewing tests (Pest, PHPUnit,
  Inertia assertions, frontend build checks, or E2E/QA verification) and when
  documenting test results into .docs/testing/.
---

# Testing & QA Reporting

Panduan pembuatan dan eksekusi test untuk aplikasi **Laravel + Inertia.js + React JS + PostgreSQL**, serta standar penulisan laporan ke `.docs/testing/`.

## 1. Deteksi Setup & Struktur Folder

Cek `composer.json` / `tests/Pest.php` untuk mendeteksi **Pest** atau **PHPUnit**. Gunakan struktur berikut:

```text
tests/
├── Feature/
│   └── <Fitur>/             # Test HTTP, auth, validasi, DB, & assertInertia
└── Unit/                    # Test Action / helper terisolasi
.docs/
└── testing/                 # Laporan hasil QA/testing (opsional, sesuai permintaan)
```

- Jaga setiap file test tetap **≤ 200 baris** (pecah berdasarkan skenario/fitur bila mulai panjang).

## 2. Cakupan Test Wajib per Fitur

Untuk setiap fitur CRUD atau alur penting, uji minimal 4 skenario berikut:
1. **Authentication & Authorization:** Guest diarahkan ke login; user tanpa izin mendapat `403` (uji `Policy`/middleware).
2. **Happy Path & Inertia Contract:** Endpoint `GET` mengembalikan `assertInertia()` dengan nama komponen halaman yang tepat (`Users/Index`) dan props yang diharapkan (termasuk paginasi & filter).
3. **Security Testing (Wajib Ketat):**
   - **IDOR / Broken Access Control:** Uji bahwa User A mendapat `403`/`404` saat mencoba mengakses, mengubah, atau menghapus resource milik User B.
   - **Mass Assignment:** Kirim field terlarang (misal `role: 'admin'`, `is_admin: true`, `user_id` lain) ke `POST`/`PUT` dan pastikan tidak berubah di database.
   - **Inertia Props Leak:** Gunakan `assertInertia()` (`->missing(...)`) untuk memastikan atribut sensitif (`password`, `remember_token`, secret/token) tidak pernah terkirim ke props frontend.
   - **Upload & Rate Limiting:** Uji penolakan MIME/ekstensi/ukuran file upload yang tidak sah, serta status `429` pada endpoint yang diproteksi `throttle`.
4. **Validation & Database Side Effects:** Gunakan `RefreshDatabase` + Factory; uji `assertSessionHasErrors([...])`, transaksi DB, serta flash message/cache invalidation.
5. **Public / SEO (jika halaman publik):** Uji status `200`, `Content-Type: application/xml` untuk `/sitemap.xml` & sub-sitemap, serta `/robots.txt`.

Lihat contoh pola Pest (`assertInertia`, IDOR, Mass Assignment, Prop Leak) dan template laporan di [inertia-pest.md](./references/inertia-pest.md).

## 3. Alur Eksekusi & Verifikasi

1. Jalankan test backend:
   - `php artisan test` *(atau filter spesifik `php artisan test --filter=...` selama iterasi, lalu jalankan full suite di akhir)*.
2. Jalankan verifikasi build & audit keamanan:
   - `npm run build` *(dan `npm run lint` jika tersedia)*
   - `composer audit` dan `npm audit` *(saat QA fitur besar atau sebelum rilis)*
   - `./vendor/bin/pint --test` dan `./vendor/bin/phpstan analyse` *(wajib terpasang—jika `larastan/larastan` belum ada di proyek, install dan siapkan `phpstan.neon` terlebih dahulu)*
3. Jika diminta verifikasi tampilan di browser, periksa tidak ada console/runtime error dan cek tampilan desktop maupun mobile.

## 4. Aturan Laporan ke `.docs/testing/`

- **Kapan menulis laporan:** Buat atau perbarui file di `.docs/testing/` **hanya saat testing fitur lengkap, audit QA, atau saat diminta user**—jangan membuat file baru untuk setiap perbaikan kecil.
- Simpan ke `.docs/testing/<nama-fitur>.md` (atau `.docs/testing/latest-report.md` untuk ringkasan umum) sesuai template di [inertia-pest.md](./references/inertia-pest.md).
- **Berbasis fakta aktual:** Hanya tulis command yang benar-benar dijalankan dan hasil nyata dari terminal. Jika ada skenario yang tidak dijalankan atau gagal, catat secara jujur di bagian *Catatan / Belum Diuji*.
