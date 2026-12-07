# PostgreSQL Conventions in Laravel

Practical guidelines for PostgreSQL queries, migrations, and transactions in Laravel.

## Queries & Search

- **Case-insensitive search**: In PostgreSQL, `LIKE` is *case-sensitive*. Always use **`ILIKE`** for text search:
  ```php
  $query->where('name', 'ilike', "%{$search}%");
  ```
- **Parameter binding**: Never interpolate variables directly into `DB::raw()` / `whereRaw()`. Always use binding arrays (`whereRaw('...', [$val])`) or standard Query Builder methods.
- **Prevent N+1**: Always use `with([...])` or `loadMissing([...])` before mapping data into Resources or Inertia props.

## Schema Design & Primary Keys

- **Primary Keys (`UUIDv7` or `bigint`):** Prefer time-ordered **UUIDv7** (`$table->uuid('id')->primary()` with Laravel's `HasUuids`, stored as native 16-byte `uuid`—avoid random UUIDv4 primary keys to prevent B-Tree fragmentation), or `bigint` (`$table->id()`) paired with `slug`/`uuid` for public URLs via `getRouteKeyName()`.
- **Foreign Keys & Naming:** Always define `foreignUuid('..._id')->constrained()` (or `foreignId()`) with explicit `restrictOnDelete()` or `cascadeOnDelete()`. Use plural `snake_case` table names, alphabetical singular pivot tables (`post_tag`), `is_`/`has_` booleans, and `*_at` timestamps.
- **Precision & Soft Deletes:** Use `decimal(15, 2)` or `bigInteger` for currency/amounts (never `float`/`double`). Use `softDeletes()` on core business entities (users, transactions, articles).

## Migrations & Indexing

- **Never edit deployed migrations:** Always create a new migration to alter existing tables rather than modifying migrations already run in shared/production environments.
- **Database-level constraints:** Enforce `unique()`, `NOT NULL` for required columns (use `->nullable()` only for truly optional fields), and `default()` in migrations—never rely solely on `FormRequest` validation for data integrity under concurrent requests.
- Add `->index()` on columns frequently used in `WHERE`, `ORDER BY`, or filters (e.g., `status`, `created_at`, `foreignId()->constrained()`), and use **composite indexes** (`$table->index(['status', 'created_at'])` — filter columns first, sort columns last) for combined queries.
- Use `jsonb` (not `json`) when indexing or querying JSON paths.
- For unique constraints on models with `SoftDeletes`, consider partial unique indexes (`WHERE deleted_at IS NULL`) in migrations if deleted records' values may be reused.

## Transactions & Concurrency

- Wrap multi-table writes or consistency-critical operations in `DB::transaction(function () { ... })`.
- When decrementing balances, quotas, or stock prone to *race conditions*, use `lockForUpdate()` inside `DB::transaction(...)`.
