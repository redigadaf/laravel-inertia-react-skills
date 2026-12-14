# Client-Side Inertia.js + React Patterns

Reference for Inertia.js on the React client (compatible with Inertia v2 and v3).

## Navigation & Head

- **Internal navigation**: Use `<Link href={...}>` from `@inertiajs/react` for internal app routes (avoids full-page reloads).
- **External links & downloads**: Use plain `<a>` for external URLs, `mailto:`/`tel:` links, and file downloads; add `target="_blank" rel="noopener noreferrer"` when opening external sites in a new tab.
- **Programmatic navigation**: Use `router.visit()`, `router.get()`, `router.post()`, etc. with the project's route helper (Ziggy `route()` or Wayfinder).
- **Non-navigation async lookups**: For lazy-loading modal content, media pickers, or async autocomplete without changing the Inertia page/URL, use `useHttp` (Inertia v3) or `fetch` / `axios` against a JSON endpoint.
- **Title & Meta**: Use `<Head title="Page Title" />` in every Page component.
- **Persistent Layout**:
  ```jsx
  Index.layout = (page) => <AppLayout title="Users">{page}</AppLayout>;
  ```

## Form Handling (`useForm`)

- Use `useForm` for all forms interacting with the backend:
  ```jsx
  const { data, setData, post, put, processing, errors, reset } = useForm({
      name: user?.name ?? '',
      email: user?.email ?? '',
  });
  ```
- On `e.preventDefault()`, submit using the project's route helper:
  - **Ziggy**: `post(route('users.store'))` or `put(route('users.update', user.id))`
  - **Wayfinder**: `submit(UserController.store())` or `post(store.url())`
- Use `onSuccess` callbacks to close modals, reset forms, or trigger toasts.
- For file uploads with `PUT`/`PATCH`, submit as `POST` with `_method: 'put'` (PHP multipart limitation) or use `router.post(url, { _method: 'put', ... })`.

## Shared Props & Flash Messages

- Access `auth`, `flash`, or other shared props via `usePage().props`:
  ```jsx
  const { auth, flash } = usePage().props;
  ```
- Always use optional chaining (`auth?.user`, `flash?.success`) to guard against missing props.
- For *flash message* notifications (e.g. in `AppLayout`), watch `flash` with `useEffect`:
  ```jsx
  useEffect(() => {
      if (flash?.success) toast.success(flash.success);
      if (flash?.error) toast.error(flash.error);
  }, [flash]);
  ```

## Pagination & Partial Reloads

- For list/table pages, always render **pagination** controls when the backend returns a Laravel paginator (`links`, `meta`, or `prev_page_url`/`next_page_url`).
- Use `<Link href={link.url} preserveScroll preserveState>` for page buttons to preserve scroll position and active filters, and disable buttons when `link.url` is `null`.
- Create a reusable pagination component at `components/shared/Pagination.jsx` instead of duplicating it across pages.
- For table search/filtering:
  ```jsx
  // Example with Ziggy (adjust if the project uses Wayfinder)
  router.get(route('users.index'), { search }, {
      preserveState: true,
      preserveScroll: true,
      replace: true,
      only: ['users', 'filters'],
  });
  ```
- Always debounce search inputs (e.g. 300ms) before calling `router.get` to avoid flooding the server.
- Leverage modern Inertia features (`<Deferred>`, `<WhenVisible>`, `prefetch`, `usePoll`, plus `useHttp` and *optimistic updates* on Inertia v3) instead of manual fetch calls without clear reason.

## Error Page (`pages/ErrorPage.jsx`)

- Create a single `ErrorPage.jsx` that receives `status` and maps it to a clear title, short helpful message, and recovery action (e.g., *"Back to dashboard"* / *"Go to homepage"*) using `shadcn/ui` components.
- Cover `403` (no access), `404` (not found), `500` (server error), and `503` (maintenance); never render raw exception details.
- Match the app's visual identity so error screens feel part of the product, not a default framework page.

## Frontend Performance Optimizations

- **Prefetch Navigation:** Use `<Link prefetch>` (Inertia v2/v3) on primary sidebar/menu links so pages feel instant on click.
- **Code Splitting Heavy Components:** Use `React.lazy()` + `Suspense` for heavy libraries not needed on initial render (e.g., charts, rich-text editors, PDF viewers).
- **Media Optimization:** Use lightweight image formats (`WebP`/`AVIF`), `loading="lazy"`, and explicit `width`/`height` attributes.
