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

Cross-framework technical SEO guide for public-facing pages. Detect the project stack first (`package.json` / `composer.json`) before implementing.

## 1. Separate Public vs. Private Pages

- **Public Pages** (Landing Page, Articles, Catalog, Profiles): Apply all SEO standards below.
- **Private Pages** (Dashboard, Admin, Settings, Auth): Block internal paths in `robots.txt` (`/dashboard`, `/admin`, `/login`, `/register`) and add `<meta name="robots" content="noindex, nofollow" />` where appropriate (e.g. in the Blade `@else` branch when `seo` props are absent).

## 2. Meta Tags, Open Graph & SSR

- Every public page must have a unique `<title>`, `meta description`, `link[rel="canonical"]`, Open Graph (`og:title`, `og:description`, `og:image`, `og:url`, `og:type`), and Twitter Card (`twitter:card`).
- **Reverse Proxy & Social Crawler Safety:** Strip standard ports (`:443`, `:80`) injected behind Nginx/Docker from `canonical`, `og:url`, and sitemap `<loc>` URLs. Provide a `.jpg`/`.png` `og:image` fallback when primary images are `.webp` so WhatsApp and older social scrapers render previews reliably.
- **Ensure Crawlers & Social Previews (WhatsApp/X/Facebook) Read Meta Tags:**
  - **Laravel + Inertia React:** Use `<Head>` (`@inertiajs/react`), enable **Inertia SSR** (`inertia:start-ssr`), or inject primary OG fallback meta tags from `app.blade.php` on the server.
  - **Next.js (App Router):** Use `metadata` / `generateMetadata()` (built-in SSR/SSG).
  - **Svelte / SvelteKit:** Use `<svelte:head>` (with data from `+page.server.js` / `+page.js` in SvelteKit for SSR output).
- **Semantic HTML:** At most **1 `<h1>`** per page (strictly inside `<main>`), sequential headings (`h1 → h2 → h3`), never use heading tags (`<h1>`–`<h6>`) for navbar logos or footer section labels (use `<a>` / `<span>` / `<p>`), semantic landmarks (`<main>`, `<article>`, `<nav>`), descriptive `alt` text, and explicit image dimensions (`width`/`height`).

## 3. Dynamic Chunked Sitemap & `robots.txt`

- **Sitemap Index + Chunking (Required for Dynamic Content):**
  - Never dump thousands of URLs into a single `sitemap.xml` (50,000 URL / 50MB limit and timeout risk).
  - Serve a **Sitemap Index** (`/sitemap.xml`) pointing to chunked sub-sitemaps (e.g. 1,000–5,000 URLs each: `/sitemap-static.xml`, `/sitemap-posts-1.xml`).
  - Query minimal columns only (`slug`/`id`, `updated_at`) for *published* content, paginate/chunk queries, cache results, and return `Content-Type: application/xml; charset=utf-8`:
    - **Laravel:** Controller + `select(['id', 'slug', 'updated_at'])` + `chunk()` + `Cache::remember()` (invalidate on write).
    - **Next.js:** `app/sitemap.js` using `generateSitemaps()`.
    - **SvelteKit:** Server endpoints (`src/routes/sitemap.xml/+server.js` & `sitemap-[type]-[page].xml/+server.js`) returning cached XML.
- **`robots.txt`:** Allow crawling public pages, disallow private/auth areas, and always use an **absolute** `Sitemap: https://your-domain.com/sitemap.xml` URL (note: a static `public/robots.txt` file overrides any dynamic `/robots.txt` route).

## 4. Clean URLs & Structured Data (JSON-LD Schema.org)

- Use descriptive, permanent **slug-based** URLs (if a slug changes, consider a `301` redirect).
- Inject `<script type="application/ld+json">` (`@context: "https://schema.org"`) for key content pages (`Article`, `Product`, `Organization`, `BreadcrumbList`, `FAQPage`) using validated data.
- **Escape JSON-LD to prevent XSS (Mandatory):** `JSON.stringify` does not escape `</script>`, so dashboard-editable values could break out of the script tag. Always escape `<` before injecting:
  ```jsx
  const jsonLd = JSON.stringify(schema).replace(/</g, '\\u003c');
  <script type="application/ld+json" dangerouslySetInnerHTML={{ __html: jsonLd }} />
  ```
  - Apply the same escaping for Svelte `{@html}` and Next.js. On Laravel/Blade, use `json_encode($schema, JSON_HEX_TAG | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE)`.

## 5. Dashboard SEO & Sitemap Management *(If Admin/CMS Exists)*

When the application includes an admin dashboard to manage SEO dynamically:

- **Global, Static Pages & Per-Record SEO (Full Override + Auto-Default):**
  - Store global settings (`site_name`, `title_separator`, `meta_description`, `og_image`, `google_site_verification`, organization contact/address for `Schema.org`, `robots_txt`), **static page** SEO (Home, About, Contact, etc.), and **per-record** metadata (`meta_title`, `meta_description`, `og_title`, `og_description`, `og_image`, `canonical_url`, `noindex`, plus **JSON-LD overrides**).
  - Apply **automatic fallbacks** to content title/summary/image and global templates when override fields are empty, and **pre-fill** dashboard forms—including each static page's active default **JSON-LD schema** (`Organization`/`WebSite` on Home, `BreadcrumbList` on other pages)—so admins see live values instead of blank inputs.
- **Dashboard UI Layout Blueprint (Use Project CSS Colors & Tokens):**
  - **Header + 4 KPI Cards:** `Total Indexed URLs`, `Published Content` (all dynamic content types combined), `Incomplete Content SEO`, `Sitemap Chunk Size`.
  - **SEO Health Card:** `0–100` score badge box on the left + **Improvement Suggestions** list with `Fix` jump-to-tab buttons on the right.
  - **Pill Tab Bar:** `Global & Social`, `Page Meta Overrides`, `Sitemap & Robots.txt`, `Content SEO Audit`.
  - **Global & Social (3-col grid):** 2-col brand/meta/Schema.org form on the left + **Live Google SERP Preview** and **OG Image Preview (`1200×630`)** on the right.
  - **Page Meta Overrides (3-col grid):** 1-col vertical landing page selector on the left + 2-col editor, **Live SERP Preview**, and **OG Image Preview** on the right.
  - **Sitemap & Robots.txt (2-col grid):** Dynamic sub-sitemaps config on the left + `robots.txt` editor on the right.
  - Inherit all colors from the project's CSS (`app.css`) and ensure consistent rounded corners (`rounded-xl` / `rounded-2xl`) on buttons (avoiding `0px` square fallback when CSS radius tokens like `--radius-md` are unset).
- **Content SEO Audit, Sorting & Scoring:**
  - Include a **Content SEO Audit** tab covering **all** dynamic content types (not only articles) with pagination, status filters (`All`, `Auto Fallback`, `Missing Meta`), and inline **Quick Edit** with character counters (`meta_title` ≤ 60, `meta_description` ≤ 160).
  - Sort audit items across pagination so **`Incomplete`** and **`Too Long`** items always appear at the top, followed by remaining items sorted by latest `updated_at ?? created_at`.
  - Do not penalize records in the SEO Score when covered by automatic title/excerpt/category fallbacks, **but do** penalize and surface **`Too Long`** items (`title > 60` or `description > 160`) across all dynamic content types.
- **Sitemap Controls in Dashboard:**
  - Provide controls to enable/disable content types, customize sub-sitemap path slugs, configure `chunk_size` and `changefreq`/`priority` per group, edit included/excluded/custom URLs directly per sub-sitemap, view URL counts, and trigger **"Clear / Regenerate Sitemap Cache"**.
- **Form Safety:**
  - Display SEO completeness status (`Badge`), `Switch`/`Checkbox` for `noindex`, and ensure pagination/filter/action buttons use `type="button"` (and keep audit tables outside settings `<form>`) so clicking `Next` never submits settings.
- **Cache Invalidation & Security:**
  - Validate all inputs via `FormRequest` (admin-authorized), sanitize `robots.txt`/JSON-LD values, and automatically clear/refresh SEO and sitemap caches on save.

## 6. Verification

- Ensure all code files remain modular and concise.
- Test `/sitemap.xml`, sub-sitemaps, and `/robots.txt` (HTTP `200`, valid `application/xml`).
- Confirm `<title>`, `meta description`, `canonical`, `og:*`, and JSON-LD appear in HTML/SSR output on public pages.
