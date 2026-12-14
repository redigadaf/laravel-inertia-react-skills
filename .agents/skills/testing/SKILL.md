---
name: testing
description: >-
  Use this skill when writing, running, or reviewing tests (Pest, PHPUnit,
  Inertia assertions, frontend build checks, or E2E/QA verification) and when
  documenting test results into .docs/testing/.
---

# Testing & QA Reporting

Guide for writing and executing tests in **Laravel + Inertia.js + React JS + PostgreSQL** applications, plus reporting standards in `.docs/testing/`.

## 1. Setup Detection & Folder Structure

Inspect `composer.json` / `tests/Pest.php` to detect **Pest** or **PHPUnit**. Use this structure:

```text
tests/
├── Feature/
│   └── <Feature>/           # HTTP, auth, validation, DB, & assertInertia tests
└── Unit/                    # Isolated Action / helper unit tests
.docs/
└── testing/                 # QA/testing reports (optional, per request)
```

- Keep every test file **≤ 200 lines** (split by scenario/feature if it grows).

## 2. Mandatory Test Coverage per Feature

For every CRUD feature or critical flow, cover these 5 areas:
1. **Authentication & Authorization:** Guests redirect to login; unauthorized users receive `403` (test `Policy`/middleware).
2. **Happy Path & Inertia Contract:** `GET` endpoints pass `assertInertia()` with the exact page component name (`Users/Index`) and expected props (including pagination & filters).
3. **Strict Security Testing:**
   - **IDOR / Broken Access Control:** Verify User A receives `403`/`404` when attempting to view, edit, or delete User B's resources.
   - **Mass Assignment:** Submit forbidden fields (e.g., `role: 'admin'`, `is_admin: true`, foreign `user_id`) to `POST`/`PUT` and verify they remain unchanged in the database.
   - **Inertia Props Leak:** Use `assertInertia()` (`->missing(...)`) to ensure sensitive attributes (`password`, `remember_token`, secrets/tokens) never leak to frontend props.
   - **Upload & Rate Limiting:** Verify invalid MIME/extension/oversized uploads are rejected, and `throttle`-protected endpoints return `429`.
   - **JSON-LD Escaping (if SEO is used):** Verify a record containing `</script>` in a dashboard-editable field renders escaped (`\u003c/script>`) on public pages.
4. **Validation & Database Side Effects:** Use `RefreshDatabase` + Factories; assert `assertSessionHasErrors([...])`, DB transactions, flash messages, and cache invalidation.
5. **Public / SEO (if public-facing):** Assert HTTP `200`, `Content-Type: application/xml` for `/sitemap.xml` & sub-sitemaps, and `/robots.txt`.

See Pest examples (`assertInertia`, IDOR, Mass Assignment, Prop Leak) and the report template in [inertia-pest.md](./references/inertia-pest.md).

## 3. Execution & Verification Workflow

1. Run backend tests:
   - `php artisan test` *(use `--filter=...` while iterating, then run the full suite at the end)*.
2. Run build & security/quality checks:
   - `npm run build` *(and `npm run lint` if configured)*
   - `composer audit` and `npm audit` *(during major feature QA or before release)*
   - `./vendor/bin/pint --test` *(if Pint is installed)* and `./vendor/bin/phpstan analyse` *(optional—run only if Larastan/PHPStan is already configured in the project; never install it mid-task unless requested)*
3. If browser verification is requested, check for zero console/runtime errors and verify both desktop and mobile viewports.

## 4. Reporting to `.docs/testing/`

- **When to write reports:** Create or update files under `.docs/testing/` **only for full feature testing, QA audits, or when requested by the user**—never create new report files for minor edits.
- Save to `.docs/testing/<feature-name>.md` (or `.docs/testing/latest-report.md` for general summaries) following the template in [inertia-pest.md](./references/inertia-pest.md).
- **Fact-based reporting only:** Only report commands actually executed and real terminal outputs. If a scenario was skipped or failed, state it honestly under *Findings / Notes*.
