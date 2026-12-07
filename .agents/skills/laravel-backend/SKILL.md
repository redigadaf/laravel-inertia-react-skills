---
name: laravel-backend
description: >-
  Use this skill when building, modifying, refactoring, or debugging Laravel
  backend features, including migrations, Eloquent models, FormRequests,
  Actions, Controllers, Policies, PostgreSQL queries, API endpoints, and
  server-side Inertia.js responses.
---

# Laravel + Inertia Server + PostgreSQL Backend

Backend development guide for Laravel + Inertia.js applications (and supporting APIs) using PostgreSQL.

## Core Principles

1. **Modular from the Start (Max 200 Lines per File)**:
   - Keep every `.php` file ≤ 200 lines from the start of feature development.
   - **Thin Controllers**: Controllers only receive requests (via `FormRequest`), check authorization, invoke an `Action` / query, and return `Inertia::render(...)` or `redirect()`.
   - **Action Classes (`app/Actions/<Feature>/`)**: Move business logic, multi-table mutations, or external integrations into single-responsibility Action classes (`handle()` / `execute()`).
   - **FormRequests (`app/Http/Requests/<Feature>/`)**: Keep all input validation inside `FormRequest`, never in Controllers.
   - **API/Inertia Resources (`app/Http/Resources/`)**: Transform model data explicitly so sensitive attributes never leak to the frontend.
2. **Security & Authorization**:
   - Use `Policy` / `Gate` / middleware on every protected resource.
   - Never pass raw models (`User::all()`, `$request->user()`) into Inertia props without explicit column selection (`select` / `only` / `Resource`).
3. **Inertia Server & PostgreSQL**:
   - See Inertia response, pagination, and shared prop patterns in [inertia-server.md](./references/inertia-server.md).
   - See PostgreSQL query, indexing, and transaction conventions in [postgresql.md](./references/postgresql.md).

## Recommended Directory Structure

```text
app/
├── Actions/                 # Feature business logic (CreateUserAction, UpdateStockAction)
├── Http/
│   ├── Controllers/         # Thin: orchestrates request -> Action/Query -> response
│   ├── Middleware/
│   │   └── HandleInertiaRequests.php
│   ├── Requests/            # Feature validation (StoreUserRequest, UpdateUserRequest)
│   └── Resources/           # Safe data transformation for Inertia / JSON APIs
├── Models/                  # Relationships, casts, and lightweight query scopes
└── Policies/                # Resource access authorization
```

## Backend Feature Workflow

1. **Database & Model**:
   - Create clear migrations with proper indexes and foreign key constraints.
   - Define `$fillable` (or `$guarded`), `casts()`, and relationships on Models.
2. **Authorization & Validation**:
   - Create a `Policy` whenever a resource has ownership or role rules.
   - Create `Store...Request` and `Update...Request` with complete validation rules; ensure `authorize()` checks real `Policy`/permissions for protected endpoints (never blindly `return true;`).
3. **Business Logic (`Action`)**:
   - For write operations involving 2+ steps/tables or non-trivial logic, create a class under `app/Actions/<Feature>/` wrapped in `DB::transaction(...)`.
4. **Controller & Routes**:
   - Use named routes (`->name('users.index')`) for Ziggy and Wayfinder compatibility.
   - For list pages, use Laravel's paginator (`paginate()->withQueryString()`) and eager loading (`with()`) to prevent *N+1 queries*.
   - Return `Inertia::render('Users/Index', [...])` or `to_route(...)->with('success', '...')`.
   - For **JSON API endpoints** (outside Inertia), place routes in `routes/api.php` and return `JsonResource` with proper HTTP status codes (`201`, `204`, `422`)—never mix with `Inertia::render()`.
5. **Verification**:
   - Verify no new/edited `.php` file exceeds 200 lines.
   - Run tests, formatter, and static analysis (see the `testing` skill for full QA):
     - `php artisan test`
     - `./vendor/bin/pint --test`
     - `./vendor/bin/phpstan analyse` *(required—install `larastan/larastan` and set up `phpstan.neon` if missing)*
