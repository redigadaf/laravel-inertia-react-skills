# PostgreSQL Conventions in Laravel

Practical guidelines for PostgreSQL queries, migrations, and transactions in Laravel.

## Queries & Search

- **Case-insensitive search**: In PostgreSQL, `LIKE` is *case-sensitive*. Always use **`ILIKE`** for text search:
  ```php
  $query->where('name', 'ilike', "%{$search}%");
  ```
- **Parameter binding**: Never interpolate variables directly into `DB::raw()` / `whereRaw()`. Always use binding arrays (`whereRaw('...', [$val])`) or standard Query Builder methods.
- **Prevent N+1**: Always use `with([...])` or `loadMissing([...])` before mapping data into Resources or Inertia props.

## Migrations & Indexing

- Add `->index()` on columns frequently used in `WHERE`, `ORDER BY`, or filters (e.g., `status`, `created_at`, `foreignId()->constrained()`).
- Use `jsonb` (not `json`) when indexing or querying JSON paths.
- For unique constraints on models with `SoftDeletes`, consider partial unique indexes (`WHERE deleted_at IS NULL`) in migrations if deleted records' values may be reused.

## Transactions & Concurrency

- Wrap multi-table writes or consistency-critical operations in `DB::transaction(function () { ... })`.
- When decrementing balances, quotas, or stock prone to *race conditions*, use `lockForUpdate()` inside `DB::transaction(...)`.
