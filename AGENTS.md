# Project Rules: Laravel + Inertia + React JS

These rules are always active to keep the codebase clean, secure, and modular.

## 1. File Size Limit (Max 200 Lines — Preventive)
- Every code file (`.php`, `.js`, `.jsx`) must be **at most 200 lines**.
- Split modules **from the start of feature development**, never wait for files to bloat:
  - **Laravel:** Keep Controllers thin. Move validation to `FormRequest`, business logic/mutations to `Action` (`app/Actions/...`), and prop formatting to `Resource`.
  - **React JS / Inertia:** Move feature-specific sub-components to `pages/<Feature>/components/`, state/logic to `pages/<Feature>/hooks/`, and cross-page reusable components to `components/shared/`.
- **Exceptions:** Base vendor components (`resources/js/components/ui/*`), generated files (Wayfinder/Ziggy), and default config/seeder files.

## 2. Clean Code & Architecture
- Use *early returns* to keep nesting shallow and readable.
- Avoid logic duplication; extract shared helpers or reusable components when patterns repeat.
- Preserve existing comments and docstrings unrelated to your changes.

## 3. Security & Basic Performance
- **Backend is the source of truth:** Always enforce validation (`FormRequest`) and authorization (`Policy`/`Gate`/middleware) on the server.
- **Anti Mass Assignment & Safe Uploads:** Always use `$request->validated()` (never `$request->all()`) with explicit `$fillable`; validate MIME types & max file size on uploads; apply `throttle` middleware on auth/public endpoints.
- **Anti XSS & Data Leaks:** Never use `dangerouslySetInnerHTML` without sanitization (sole exception: JSON-LD scripts, which must escape `<` as `\u003c`—see the `seo` skill); select columns explicitly or use `Resource` so sensitive attributes never leak into Inertia props.
- **Safe & Efficient Queries:** Use parameterized Eloquent/Query Builder queries (no raw SQL string interpolation) and prevent *N+1 queries* with eager loading (`with()`).
- Never hardcode API keys, passwords, or secrets in code.

## 4. Project-Specific Context *(Adjust per Repository)*
- **Frontend:** `React JS (.jsx/.js, no TypeScript), Tailwind CSS, full shadcn/ui`
- **Design System:** Follow `DESIGN.md` / `PRODUCT.md` and activate the `impeccable` skill (if available) for UI work.
- **Inertia Version:** `v3` *(change to `v2` if the project uses v2)*
- **Frontend Route Helper:** `Ziggy` *(or `Wayfinder`)*
- **Database:** `PostgreSQL`
- **Testing:** `Pest` *(or `PHPUnit`)*
- **Git Hygiene:** Ensure `.agents/`, `.claude/`, `AGENTS.md`, `CLAUDE.md`, and `.docs/` are listed in the application project's `.gitignore` so they are not committed.
