---
name: laravel-backend
description: >-
  Use this skill when building, modifying, refactoring, or debugging Laravel
  backend features, including migrations, Eloquent models, FormRequests,
  Actions, Controllers, Policies, PostgreSQL queries, API endpoints, and
  server-side Inertia.js responses.
---

# Laravel + Inertia Server + PostgreSQL Backend

Panduan pengembangan backend Laravel untuk aplikasi Inertia.js (atau API pendukung) dengan database PostgreSQL.

## Prinsip Utama

1. **Modular Sejak Awal (Maksimal 200 Baris per File)**:
   - Jaga setiap file `.php` tetap ≤ 200 baris sejak awal pembuatan fitur.
   - **Controller Tipis**: Controller hanya menerima request (via `FormRequest`), mengecek otorisasi, memanggil `Action` / query, dan mengembalikan `Inertia::render(...)` atau `redirect()`.
   - **Action Classes (`app/Actions/<Fitur>/`)**: Pindahkan logika bisnis, mutasi multi-tabel, atau integrasi eksternal ke Action single-responsibility (`handle()` / `execute()`).
   - **FormRequest (`app/Http/Requests/<Fitur>/`)**: Semua validasi input wajib di `FormRequest`, bukan di Controller.
   - **API/Inertia Resource (`app/Http/Resources/`)**: Transformasikan data model secara eksplisit agar atribut sensitif tidak bocor ke frontend.
2. **Keamanan & Otorisasi**:
   - Gunakan `Policy` / `Gate` / middleware untuk setiap resource yang dilindungi.
   - Jangan pernah mengirim raw model (`User::all()`, `$request->user()`) ke Inertia props tanpa memilih kolom (`select` / `only` / `Resource`).
3. **Inertia Server & PostgreSQL**:
   - Lihat pola respons Inertia, pagination, dan shared props di [inertia-server.md](./references/inertia-server.md).
   - Lihat konvensi query, indexing, dan transaksi PostgreSQL di [postgresql.md](./references/postgresql.md).

## Struktur Direktori yang Disarankan

```text
app/
├── Actions/                 # Logika bisnis per fitur (CreateUserAction, UpdateStockAction)
├── Http/
│   ├── Controllers/         # Tipis: orkestrasi request -> Action/Query -> response
│   ├── Middleware/
│   │   └── HandleInertiaRequests.php
│   ├── Requests/            # Validasi per fitur (StoreUserRequest, UpdateUserRequest)
│   └── Resources/           # Transformasi data aman untuk Inertia / JSON API
├── Models/                  # Relasi, casts, dan query scope ringan
└── Policies/                # Otorisasi akses resource
```

## Alur Kerja Pembuatan Fitur Backend

1. **Database & Model**:
   - Buat migration yang jelas beserta index dan foreign key constraint.
   - Definisikan `$fillable` (atau `$guarded`), `casts()`, dan relasi pada Model.
2. **Otorisasi & Validasi**:
   - Buat `Policy` jika resource punya aturan kepemilikan/role.
   - Buat `Store...Request` dan `Update...Request` dengan pesan/aturan validasi lengkap; pastikan `authorize()` mengecek `Policy`/permission nyata untuk endpoint yang dilindungi (tidak asal `return true;`).
3. **Logika Bisnis (`Action`)**:
   - Untuk operasi tulis yang melibatkan 2+ langkah/tabel atau logika non-trivial, buat class di `app/Actions/<Fitur>/` dan bungkus dengan `DB::transaction(...)`.
4. **Controller & Route**:
   - Gunakan route bernama (`->name('users.index')`) agar kompatibel dengan Ziggy dan Wayfinder.
   - Untuk halaman daftar, gunakan paginator Laravel (`paginate()->withQueryString()`) dan eager loading (`with()`) untuk mencegah *N+1 query*.
   - Kembalikan `Inertia::render('Users/Index', [...])` atau `to_route(...)->with('success', '...')`.
   - Jika membuat **API JSON endpoint** (di luar Inertia), taruh di `routes/api.php` dan kembalikan `JsonResource` dengan HTTP status yang tepat (`201`, `204`, `422`)—jangan dicampur dengan `Inertia::render()`.
5. **Verifikasi**:
   - Pastikan tidak ada file `.php` baru/edit yang melebihi 200 baris.
   - Jalankan test & linter yang tersedia:
     - `php artisan test`
     - `./vendor/bin/pint --test` *(jika Pint terpasang)*
