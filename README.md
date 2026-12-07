# Laravel + Inertia.js + React JS — Antigravity Rules & Skills

A collection of *always-on rules* (`GEMINI.md`) and *custom skills* (`.agents/skills/`) for building modular, secure, responsive, and well-tested **Laravel + Inertia.js + React JS + shadcn/ui + PostgreSQL** applications.

## Repository Structure

```text
.
├── GEMINI.md                              # Always-on project rules
└── .agents/
    └── skills/
        ├── react-frontend/                # React JS (.jsx), full shadcn/ui, Inertia client, UI craft
        ├── laravel-backend/               # Laravel Action/Request/Resource/Policy, Inertia server, PostgreSQL
        ├── seo/                           # Multi-framework SEO, dynamic chunked sitemap, JSON-LD, dashboard SEO
        └── testing/                       # Pest/PHPUnit, security checks, Pint/PHPStan, .docs/testing/ reports
```

### Overview of Rules & Skills

1. **`GEMINI.md` (Always-On Rule)**
   - Preventive **200-line max per file** (`.php`, `.js`, `.jsx`) from the start of feature work.
   - Clean code standards (*early return*, DRY) and core security (`FormRequest`, `Policy`, `$request->validated()`, `throttle`, anti-XSS, anti-N+1).
2. **`react-frontend`**
   - React JS (`.jsx`/`.js`), **full `shadcn/ui`** with zero native HTML UI elements, flexible **Ziggy / Wayfinder** routing, pagination, flash toasts, full responsiveness across all screen sizes, and *UI design craft* (*Dashboard* vs *Landing Page*).
3. **`laravel-backend`**
   - Thin Controllers, `Action` classes, `FormRequest`, `Resource`, `Policy`, session-based auth, server optimizations (*select*, *cache*, *queue*), and PostgreSQL conventions (`ilike`, indexing, `DB::transaction`).
4. **`seo`**
   - Supports **Laravel + Inertia React, Next.js, Svelte, and SvelteKit**: meta tags/SSR, *dynamic chunked sitemaps*, `robots.txt`, JSON-LD Schema.org, and full dynamic SEO & sitemap management via dashboard.
5. **`testing`**
   - Pest/PHPUnit (`assertInertia`, IDOR, Mass Assignment, Prop Leak), required `pint` & `phpstan`, dependency audits (`composer audit`, `npm audit`), `npm run build`, and QA report templates in `.docs/testing/`.

## Usage in a New Project

1. Copy `GEMINI.md` and the `.agents/` folder to your application's root directory *(optionally add the `impeccable` skill to `.agents/skills/` if used)*.
2. Adjust the **Project-Specific Context** section in `GEMINI.md` (e.g., Inertia `v3` or `v2`, `Ziggy` or `Wayfinder`).
3. Add the following entries to your **application project's** `.gitignore` so AI configs and local QA logs are not committed:

```gitignore
.agents/
GEMINI.md
.docs/
```
