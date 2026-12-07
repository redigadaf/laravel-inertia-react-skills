---
name: react-frontend
description: >-
  Use this skill when building, modifying, refactoring, or debugging React
  frontend pages, components, layouts, forms, and UI in a Laravel + Inertia.js +
  React + shadcn/ui application.
---

# React + Inertia + shadcn/ui Frontend

Panduan pengembangan frontend untuk aplikasi Laravel + Inertia.js menggunakan React JS, Tailwind CSS, dan shadcn/ui.

## Prinsip Utama

1. **Modular Sejak Awal (Maksimal 200 Baris per File)**:
   - Jangan tunggu sampai file membesar; langsung pecah sejak awal pembuatan fitur agar setiap `.js`/`.jsx` tetap ≤ 200 baris.
   - Komponen/hook khusus satu fitur taruh di `pages/<Fitur>/components/` atau `hooks/`. Promosikan ke `components/shared/` atau `hooks/` global hanya jika dipakai di 2+ fitur.
2. **Kode JavaScript Bersih & Konsisten**:
   - Gunakan ES modules, destructuring props yang jelas, dan default value untuk mencegah runtime error `undefined`.
   - Jaga struktur props yang diterima dari backend tetap konsisten dengan `Inertia::render(...)`.
3. **Full shadcn/ui (Tanpa Elemen UI HTML Native)**:
   - **Dilarang** memakai elemen UI HTML native (`<button>`, `<input>`, `<select>`, `<textarea>`, `<table>`, `<label>`) atau membuat modal/dropdown/tabs manual.
   - Semua komponen UI **wajib** memakai `shadcn/ui` dari `@/components/ui/*`. Jika belum ada, install via `npx shadcn@latest add <component>`.
   - Ikuti standar desain bersih, berkarakter, dan UX yang solid:
     - Teknis komponen & *anti-AI-slop*: [shadcn-ui.md](./references/shadcn-ui.md)
     - Arah desain, tipografi, warna & standar UX: [ui-design-craft.md](./references/ui-design-craft.md)
4. **Navigasi & Form via Inertia**:
   - Jangan gunakan `fetch` atau `axios` untuk navigasi halaman atau submit form standar Inertia; gunakan `<Link>`, `router`, dan `useForm`.
   - Lihat pola detail di [inertia-client.md](./references/inertia-client.md).

## Struktur Direktori yang Disarankan

```text
resources/js/
├── components/
│   ├── ui/                 # Komponen dasar shadcn/ui (jangan ubah sembarangan)
│   └── shared/             # Komponen reusable lintas halaman
├── hooks/                  # Custom hooks global
├── layouts/                # Persistent layouts (AppLayout, AuthLayout, GuestLayout)
├── lib/                    # Helper & utilities (cn, formatters)
├── pages/                  # Halaman Inertia (cocokkan dengan Inertia::render)
│   └── Users/
│       ├── Index.jsx       # Entry page (ringkas, komposisi komponen)
│       ├── Create.jsx
│       ├── Edit.jsx
│       ├── components/     # Sub-komponen khusus fitur Users (Table, Form, Modal)
│       └── hooks/          # Custom hooks khusus fitur Users
```

## Alur Kerja Pembuatan / Perubahan Halaman

1. **Cek Kontrak Props, Casing Folder & Route Helper**:
   - Cek struktur `resources/js/app.jsx` atau folder yang ada (`pages/` vs `Pages/`) sebelum membuat halaman baru agar casing cocok di Linux/Windows.
   - Pastikan nama file di `pages/...` (atau `Pages/...`) sama persis dengan target `Inertia::render(...)` dari backend.
   - Cek route helper yang dipakai proyek (dari `package.json` / halaman yang sudah ada):
     - **Ziggy**: gunakan `route('nama.route', params)`.
     - **Wayfinder**: import action/route dari `@/actions/...` atau `@/routes/...`.
   - Hindari hardcode string URL jika salah satu helper di atas tersedia.
2. **Tentukan Layout**:
   - Gunakan persistent layout (`Page.layout = (page) => <AppLayout>{page}</AppLayout>`) agar state layout (sidebar, scroll, audio/notifikasi) tidak reset saat navigasi.
3. **Bangun UI dari Komposisi Kecil**:
   - Buat komponen presentational kecil (tabel, filter bar, form fields, dialog konfirmasi, pagination).
   - Untuk halaman daftar/tabel, selalu sertakan kontrol **pagination** (gunakan komponen shared seperti `Pagination.jsx`) jika data dari backend dipaginasi.
   - Pastikan tampilan **mobile-first & responsif di semua ukuran layar** (mobile, tablet, desktop) tanpa *horizontal overflow* halaman.
   - Gunakan `cn()` untuk penggabungan class Tailwind yang kondisional.
   - Tangani semua state UI: *loading/processing*, *empty state*, *validation error*, dan *disabled state* saat submit.
4. **Tangani Form & Feedback**:
   - Gunakan `useForm` untuk form state, `processing`, dan `errors`.
   - Tampilkan error validasi per field dan feedback toast/alert dari *flash props* jika tersedia.
5. **Verifikasi**:
   - Pastikan tidak ada file baru/edit yang melebihi 200 baris (kecuali file vendor `components/ui/`).
   - Jalankan build (dan lint jika tersedia di proyek):
     - `npm run build`
