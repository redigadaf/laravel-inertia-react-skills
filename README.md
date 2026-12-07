# Laravel + Inertia.js + React JS — Antigravity Rules & Skills

Kumpulan *always-on rules* (`GEMINI.md`) dan *custom skills* (`.agents/skills/`) untuk pengembangan aplikasi **Laravel + Inertia.js + React JS + shadcn/ui + PostgreSQL** yang modular, aman, responsif, dan teruji.

## Isi Repository

```text
.
├── GEMINI.md                              # Rule wajib yang selalu aktif
└── .agents/
    └── skills/
        ├── react-frontend/                # React JS (.jsx), full shadcn/ui, Inertia client, UI craft
        ├── laravel-backend/               # Laravel Action/Request/Resource/Policy, Inertia server, PostgreSQL
        ├── seo/                           # Multi-framework SEO, dynamic chunked sitemap, JSON-LD, dashboard SEO
        └── testing/                       # Pest/PHPUnit, security checks, Pint/PHPStan, laporan .docs/testing/
```

### Ringkasan Rule & Skills

1. **`GEMINI.md` (Always-On Rule)**
   - Batas **maksimal 200 baris per file** (`.php`, `.js`, `.jsx`) secara preventif sejak awal pembuatan fitur.
   - Standar *clean code* (*early return*, anti-duplikasi) dan keamanan inti (`FormRequest`, `Policy`, `$request->validated()`, `throttle`, anti-XSS, anti-N+1).
2. **`react-frontend`**
   - React JS (`.jsx`/`.js`), **full `shadcn/ui`** tanpa elemen UI HTML native, fleksibel **Ziggy / Wayfinder**, *pagination*, *flash* toast, responsif semua ukuran layar, dan panduan *UI design craft* (*Dashboard* vs *Landing Page*).
3. **`laravel-backend`**
   - Controller tipis, `Action` classes, `FormRequest`, `Resource`, `Policy`, autentikasi *session-based*, optimasi server (*select*, *cache*, *queue*), dan konvensi PostgreSQL (`ilike`, indexing, `DB::transaction`).
4. **`seo`**
   - Mendukung **Laravel + Inertia React, Next.js, Svelte, dan SvelteKit**: meta tags/SSR, *dynamic chunked sitemap*, `robots.txt`, JSON-LD Schema.org, serta manajemen SEO & sitemap dinamis lewat dashboard.
5. **`testing`**
   - Pengujian Pest/PHPUnit (`assertInertia`, IDOR, Mass Assignment, Prop Leak), verifikasi wajib `pint` & `phpstan`, audit dependensi (`composer audit`, `npm audit`), `npm run build`, dan template laporan QA ke `.docs/testing/`.

## Cara Pakai di Proyek Baru

1. Salin `GEMINI.md` dan folder `.agents/` ke root proyek aplikasimu *(opsional: tambahkan skill `impeccable` ke `.agents/skills/` jika dipakai)*.
2. Sesuaikan bagian **Konteks Spesifik Proyek** di `GEMINI.md` (misalnya versi Inertia `v3` atau `v2`, serta `Ziggy` atau `Wayfinder`).
3. Tambahkan baris berikut ke `.gitignore` **proyek aplikasimu** agar file konfigurasi AI dan log QA lokal tidak ikut ter-commit:

```gitignore
.agents/
GEMINI.md
.docs/
```
