---
name: seo
description: >-
  Use this skill when building or optimizing public-facing pages, landing pages,
  blog/catalog routes, meta tags, Open Graph, JSON-LD structured data,
  robots.txt, dynamic chunked sitemaps, or SSR SEO in Laravel + Inertia React,
  Next.js, Svelte, or SvelteKit applications. Skip for private
  authenticated-only dashboard pages unless setting noindex rules.
---

# Technical SEO (Multi-Framework)

Panduan SEO teknis lintas framework untuk halaman publik. Deteksi stack proyek terlebih dahulu (`package.json` / `composer.json`) sebelum menulis implementasi.

## 1. Pisahkan Halaman Publik vs Privat

- **Halaman Publik** (Landing Page, Artikel, Katalog, Profil): Wajib menerapkan seluruh standar SEO di bawah.
- **Halaman Privat** (Dashboard, Admin, Settings, Auth): Blokir path internal di `robots.txt` (`/dashboard`, `/admin`) dan tambahkan `<meta name="robots" content="noindex, nofollow" />` bila perlu.

## 2. Meta Tags, Open Graph & SSR

- Setiap halaman publik wajib memiliki `<title>` unik, `meta description`, `link[rel="canonical"]`, Open Graph (`og:title`, `og:description`, `og:image`, `og:url`, `og:type`), dan Twitter Card (`twitter:card`).
- **Pastikan Crawler & Preview Sosmed (WA/X/Facebook) Membaca Meta:**
  - **Laravel + Inertia React:** Gunakan `<Head>` (`@inertiajs/react`), aktifkan **Inertia SSR** (`inertia:start-ssr`), atau kirim meta OG *fallback* dari server via `app.blade.php`.
  - **Next.js (App Router):** Gunakan `metadata` / `generateMetadata()` (SSR/SSG bawaan).
  - **Svelte / SvelteKit:** Gunakan `<svelte:head>` (dengan data dari `+page.server.js` / `+page.js` pada SvelteKit agar ter-render SSR).
- **HTML Semantik:** Maksimal **1 `<h1>`** per halaman, heading berurutan (`h1 → h2 → h3`), tag semantik (`<main>`, `<article>`, `<nav>`), serta `alt` deskriptif dan dimensi gambar (`width`/`height`) yang jelas.

## 3. Dynamic Chunked Sitemap & `robots.txt`

- **Sitemap Index + Chunking (Wajib untuk Konten Dinamis):**
  - Jangan menumpuk ribuan URL dalam 1 file `sitemap.xml` (batas protokol 50.000 URL / 50MB dan rawan timeout).
  - Buat **Sitemap Index** (`/sitemap.xml`) yang menunjuk ke sub-sitemap ter-chunk (misal per 1.000–5.000 URL: `/sitemap-static.xml`, `/sitemap-posts-1.xml`).
  - Query hanya kolom minimal (`slug`/`id`, `updated_at`) untuk konten *published*, gunakan chunking/pagination, cache hasilnya, dan kembalikan `Content-Type: application/xml; charset=utf-8`:
    - **Laravel:** Controller + `select(['id', 'slug', 'updated_at'])` + `chunk()` + `Cache::remember()` (invalidate saat data berubah).
    - **Next.js:** `app/sitemap.js` dengan `generateSitemaps()`.
    - **SvelteKit:** Server endpoint (`src/routes/sitemap.xml/+server.js` & `sitemap-[type]-[page].xml/+server.js`) mengembalikan XML ter-cache.
- **`robots.txt`:** Izinkan crawl halaman publik, blokir area privat, dan cantumkan `Sitemap: https://domain-anda.com/sitemap.xml`.

## 4. Clean URL & Structured Data (JSON-LD Schema.org)

- Gunakan URL berbasis **slug** yang deskriptif dan permanen (jika slug berubah, pertimbangkan redirect `301`).
- Sisipkan `<script type="application/ld+json">` (`@context: "https://schema.org"`) untuk halaman konten utama (`Article`, `Product`, `Organization`, `BreadcrumbList`, `FAQPage`) menggunakan data tervalidasi.

## 5. Manajemen SEO & Sitemap via Dashboard *(Jika Ada Admin/CMS)*

Jika proyek memiliki halaman admin/dashboard untuk mengelola SEO secara dinamis:

- **Global, Halaman Statis & Per-Record SEO (Full Override + Auto-Default):**
  - Simpan pengaturan global (`site_name`, `title_separator`, `meta_description`, `og_image`, `robots_txt`), SEO **halaman statis** (Home, About, Contact), serta metadata **per-record** (`meta_title`, `meta_description`, `og_title`, `og_description`, `og_image`, `canonical_url`, `noindex`, dan **override JSON-LD**).
  - Terapkan **fallback otomatis** ke judul/ringkasan/gambar konten & template global jika field override belum diisi.
- **Pengaturan Sitemap di Dashboard:**
  - Sediakan kontrol untuk mengaktifkan/menonaktifkan tipe konten di sitemap, mengatur `chunk_size`, `changefreq`/`priority` default, mengecualikan item bertanda `noindex` secara otomatis, serta melihat status jumlah URL & tombol **"Clear / Regenerate Sitemap Cache"**.
- **UI Dashboard (`shadcn/ui`):**
  - Tampilkan status kelengkapan SEO per item (`Badge`), input dengan penghitung karakter (`meta_title` ≤ 60, `meta_description` ≤ 160), `Switch` untuk `noindex`, dan **Live SERP Preview**.
- **Cache Invalidation & Keamanan:**
  - Validasi semua input via `FormRequest` (otorisasi admin), sanitasi konten `robots.txt`/JSON-LD, dan otomatis *clear/refresh* cache SEO & sitemap setiap kali pengaturan disimpan.

## 6. Verifikasi

- Pastikan file kode tetap modular dan ringkas.
- Uji `/sitemap.xml`, sub-sitemap, dan `/robots.txt` (HTTP `200`, `application/xml` valid).
- Pastikan `<title>`, `meta description`, `canonical`, `og:*`, dan JSON-LD terbaca di HTML/SSR output halaman publik.
