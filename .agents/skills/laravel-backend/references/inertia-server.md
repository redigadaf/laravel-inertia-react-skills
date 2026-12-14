# Server-Side Inertia.js Patterns (Laravel)

Reference for writing Inertia responses in Laravel (supports Inertia v2 and v3).

## Page Contracts & Routes

- Component names in `Inertia::render('Users/Index', [...])` must match frontend file paths and casing (`resources/js/pages/` or `Pages/`) exactly.
- Always name routes (`->name('...')`) in `routes/web.php` for Ziggy and Wayfinder compatibility.

## Shared Props (`HandleInertiaRequests`)

- Restrict `auth.user` to UI-safe columns only (e.g., `id`, `name`, `email`, `role`)—never expose the entire `$request->user()` object.
- Provide `flash` consistently:
  ```php
  'flash' => [
      'success' => fn () => $request->session()->get('success'),
      'error' => fn () => $request->session()->get('error'),
  ],
  ```

## Safe Pagination & Filtering

- Always use `paginate()` (never `get()`) for list pages, paired with `withQueryString()` so search/filter params persist across page changes:
  ```php
  $users = User::query()
      ->when($request->string('search')->toString(), fn ($q, $search) =>
          $q->where('name', 'ilike', "%{$search}%")
      )
      ->latest()
      ->paginate(15)
      ->withQueryString()
      ->through(fn ($user) => UserResource::make($user)->resolve());
  ```
- Pass active filter values back (`'filters' => $request->only(['search'])`) so frontend input state stays in sync.

## Optional & Deferred Props (v2 / v3)

- Use `Inertia::optional(fn () => ...)` for data loaded only on *partial reloads* (`only: [...]`). Avoid `Inertia::lazy()`, which was removed in Inertia v3.
- Use `Inertia::defer(fn () => ...)` for heavy data (e.g., dashboard stats) so the initial page renders immediately.

## Mutations & Redirects

- After `POST`, `PUT`, `PATCH`, or `DELETE`, always return a standard Laravel redirect with a flash message (`to_route('users.index')->with('success', 'Saved successfully.')` or `back()->with('success', ...)`).
- Never return `Inertia::render()` directly from a mutation endpoint (prevents *double-submit* on browser refresh).

## Error Pages (404 / 403 / 500 / 503 / 419)

- Render branded Inertia error pages in production instead of default Laravel error screens via `bootstrap/app.php`:
  ```php
  ->withExceptions(function (Exceptions $exceptions) {
      $exceptions->respond(function (Response $response, Throwable $e, Request $request) {
          $status = $response->getStatusCode();

          if (! app()->environment(['local', 'testing']) && in_array($status, [403, 404, 500, 503])) {
              return Inertia::render('ErrorPage', ['status' => $status])
                  ->toResponse($request)
                  ->setStatusCode($status);
          }

          if ($status === 419) {
              return back()->with('error', 'The page expired, please try again.');
          }

          return $response;
      });
  })
  ```
- Keep Laravel's detailed debug screens in `local`/`testing` environments, and never expose exception messages or stack traces in the `ErrorPage` props.

## Authentication & Authorization

- **Use Session-Based Auth (`web` guard):** For Inertia pages (standard login, Breeze/Fortify, or Socialite), use session cookies + CSRF—**never** JWTs or `localStorage` tokens.
- On manual login, call `$request->session()->regenerate()`; on logout, call `Auth::logout()`, `$request->session()->invalidate()`, and `$request->session()->regenerateToken()`.
- **Separate APIs (`routes/api.php`):** Use **Laravel Sanctum** only when serving mobile apps or third-party APIs.
- Check project conventions for roles/permissions (native `Policy`/`Gate` vs `spatie/laravel-permission`) before adding new authorization rules.

## Server Performance Optimizations

- **Select Only Needed Columns:** On list pages (`Index`), use `->select([...])` so large `text`/`jsonb` columns are not fetched when unused.
- **Cache Global Settings & Reference Data + Auto-Invalidation:** Use `Cache::remember()` for DB settings or lookup data read on every request, and invalidate the cache in the model's `booted()` (`saved` / `deleted` events) or inside the mutating Action. Guard any early DB reads (e.g. in `AppServiceProvider` or middleware) with `Schema::hasTable('...')` so `artisan migrate`, `package:discover`, and fresh tests never crash before migrations run.
- **Queue Slow Work:** Offload emails, large PDF/Excel exports, or external webhooks to **Queues** (`ShouldQueue`) so HTTP responses stay instant.
