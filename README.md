# Laravel + Inertia.js + React JS — AI Agent Rules & Skills

A collection of *always-on rules* (`AGENTS.md`) and *custom skills* (`.agents/skills/`) for building modular, secure, responsive, and well-tested **Laravel + Inertia.js + React JS + shadcn/ui + PostgreSQL** applications.

## Repository Structure

```text
.
├── AGENTS.md                              # Always-on project rules
├── CLAUDE.md                              # Imports AGENTS.md for Claude Code
└── .agents/
    └── skills/
        ├── react-frontend/                # React JS (.jsx), full shadcn/ui, Inertia client, UI craft
        ├── laravel-backend/               # Laravel Action/Request/Resource/Policy, Inertia server, PostgreSQL
        ├── seo/                           # Multi-framework SEO, dynamic chunked sitemap, JSON-LD, dashboard SEO
        └── testing/                       # Pest/PHPUnit, security checks, Pint/PHPStan, .docs/testing/ reports
```

### Overview of Rules & Skills

1. **`AGENTS.md` (Always-On Rule)**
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

### Option A: Use All Rules & Skills

Run in your new project's root directory (PowerShell):

```powershell
git clone --depth 1 git@github.com:redigadaf/laravel-inertia-react-skills.git _temp_skills
Copy-Item -Recurse -Force _temp_skills\.agents .
Copy-Item -Force _temp_skills\AGENTS.md .
Copy-Item -Force _temp_skills\CLAUDE.md .
Remove-Item -Recurse -Force _temp_skills
```

### Option B: Grab Only a Single Skill (e.g., `seo` or `react-frontend`)

Each skill is self-contained. Replace `seo` below with `react-frontend`, `laravel-backend`, `seo`, or `testing`:

```powershell
git clone --depth 1 git@github.com:redigadaf/laravel-inertia-react-skills.git _temp_skills
New-Item -ItemType Directory -Force -Path .agents\skills | Out-Null
Copy-Item -Recurse -Force _temp_skills\.agents\skills\seo .agents\skills\
Remove-Item -Recurse -Force _temp_skills
```

### Post-Setup Steps

1. *(Optional)* Add the `impeccable` skill to `.agents/skills/` if used.
2. *(Optional — For Claude Code)* Link `.claude\skills` to `.agents\skills` without duplicating files (PowerShell):
   ```powershell
   New-Item -ItemType Directory -Force -Path .claude | Out-Null
   New-Item -ItemType Junction -Path .claude\skills -Target (Resolve-Path .agents\skills)
   ```
3. Adjust the **Project-Specific Context** section in `AGENTS.md` (if copied), e.g. Inertia `v3` vs `v2`, `Ziggy` vs `Wayfinder`.
4. Add the following entries to your **application project's** `.gitignore` so AI configs and local QA logs are not committed:

```gitignore
.agents/
.claude/
AGENTS.md
CLAUDE.md
.docs/
```
