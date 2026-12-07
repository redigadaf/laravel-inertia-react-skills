# Project Rules: Laravel + Inertia + React JS

Aturan ini selalu aktif untuk menjaga struktur kode tetap bersih, aman, dan modular.

## 1. Batas Ukuran File (Maksimal 200 Baris — Preventif)
- Setiap file kode (`.php`, `.js`, `.jsx`) **maksimal 200 baris**.
- Pecah secara modular **sejak awal pembuatan fitur**, jangan menunggu file membengkak:
  - **Laravel:** Jaga Controller tetap tipis. Pindahkan validasi ke `FormRequest`, logika bisnis/mutasi ke `Action` (`app/Actions/...`), dan transformasi props ke `Resource`.
  - **React JS / Inertia:** Pisahkan sub-komponen khusus 1 fitur ke `pages/<Fitur>/components/`, logika/state ke `pages/<Fitur>/hooks/`, dan komponen lintas banyak halaman ke `components/shared/`.
- **Pengecualian:** Komponen dasar vendor (`resources/js/components/ui/*`), file generated (Wayfinder/Ziggy), serta file konfigurasi/seeder bawaan.

## 2. Clean Code & Arsitektur
- Gunakan *early return* untuk menjaga *nesting* tetap dangkal dan mudah dibaca.
- Hindari duplikasi logika; ekstrak helper atau komponen reusable jika pola yang sama muncul berulang.
- Pertahankan komentar dan docstring yang sudah ada jika tidak terkait perubahan.

## 3. Keamanan & Performa Dasar
- **Backend adalah sumber kebenaran:** Selalu lakukan validasi (`FormRequest`) dan otorisasi (`Policy`/`Gate`/middleware) di sisi server.
- **Anti Mass Assignment & Upload Aman:** Gunakan `$request->validated()` (dilarang `$request->all()`) dengan `$fillable` eksplisit; validasi MIME & ukuran file upload; pasang `throttle` pada endpoint auth/publik.
- **Anti XSS & Kebocoran Data:** Dilarang `dangerouslySetInnerHTML` tanpa sanitasi; pilih kolom secara eksplisit atau gunakan `Resource` agar data sensitif tidak bocor ke Inertia props.
- **Query aman & efisien:** Gunakan Eloquent/Query Builder berparameter (tanpa raw SQL dengan string interpolasi) dan cegah *N+1 query* dengan *eager loading* (`with()`).
- Jangan pernah hardcode API key, password, atau secret di dalam kode.

## 4. Konteks Spesifik Proyek *(Sesuaikan di Tiap Repo)*
- **Frontend:** `React JS (.jsx/.js, tanpa TypeScript), Tailwind CSS, full shadcn/ui`
- **Design System:** Ikuti `DESIGN.md` / `PRODUCT.md` dan aktifkan skill `impeccable` (jika tersedia) untuk pekerjaan UI.
- **Inertia Version:** `v3` *(ubah ke `v2` jika proyek memakai v2)*
- **Route Helper Frontend:** `Ziggy` *(atau `Wayfinder`)*
- **Database:** `PostgreSQL`
- **Testing:** `Pest` *(atau `PHPUnit`)*
- **Git Hygiene:** Pastikan `.agents/`, `GEMINI.md`, dan `.docs/` tercantum di `.gitignore` proyek aplikasi agar tidak ikut ter-commit.
