---
name: react-frontend
description: >-
  Use this skill when building, modifying, refactoring, or debugging React
  frontend pages, components, layouts, forms, and UI in a Laravel + Inertia.js +
  React + shadcn/ui application.
---

# React + Inertia + shadcn/ui Frontend

Frontend development guide for Laravel + Inertia.js applications using React JS, Tailwind CSS, and shadcn/ui.

## Core Principles

1. **Modular & Proportional (Target ≤ 200 Lines per File)**:
   - Split modules by natural responsibility from the start (`Page` composition, `Table`/`Filters`, `Form` fields, `hooks/use*.js` for complex state/effects) so `.js`/`.jsx` files stay ≤ 200 lines.
   - Avoid over-fragmentation: do not split a cohesive component into tiny micro-files just to chase a line count. Place feature-specific sub-components in `pages/<Feature>/components/` or `hooks/`, and promote to `components/shared/` only when reused across 2+ features.
2. **Clean & Consistent JavaScript**:
   - Use ES modules, clear prop destructuring, and default values to prevent `undefined` runtime errors.
   - Keep prop shapes aligned with `Inertia::render(...)` from the backend.
3. **Project Design System First, Then `shadcn/ui` (Avoid Raw Native UI)**:
   - **Check `components/shared/*` and existing project UI components first** before adding new primitives. Use `@/components/ui/*` (`shadcn/ui`) for missing base UI elements instead of raw `<button>`, `<input>`, `<select>`, `<textarea>`, `<table>`, or hand-rolled modals/dropdowns.
   - Only install missing `shadcn/ui` primitives via `npx shadcn@latest add <component>` when neither `shared/*` nor `ui/*` provides them.
   - Follow clean, distinctive design and UX standards:
     - Component rules & *anti-AI-slop*: [shadcn-ui.md](./references/shadcn-ui.md)
     - Visual direction, typography, color & UX standards: [ui-design-craft.md](./references/ui-design-craft.md)
4. **Navigation vs. Async Lookups**:
   - Use `<Link>`, `router`, and `useForm` for all Inertia page navigation and standard form submissions.
   - Use `useHttp` (Inertia v3) or `fetch` / `axios` only for non-navigation JSON lookups (e.g., modal lazy-loading, media pickers, or async autocomplete).
   - Always set `type="button"` on non-submit buttons inside `<form>` (such as pagination `Prev`/`Next`, tab switchers, or secondary actions) to prevent accidental form submission.
   - See detailed patterns in [inertia-client.md](./references/inertia-client.md).

## Recommended Directory Structure

```text
resources/js/
├── components/
│   ├── ui/                 # Base shadcn/ui components (avoid arbitrary edits)
│   └── shared/             # Reusable components shared across multiple pages
├── hooks/                  # Global custom hooks
├── layouts/                # Persistent layouts (AppLayout, AuthLayout, GuestLayout)
├── lib/                    # Helpers & utilities (cn, formatters)
├── pages/                  # Inertia pages (match Inertia::render targets)
│   └── Users/
│       ├── Index.jsx       # Entry page (concise, composes components)
│       ├── Create.jsx
│       ├── Edit.jsx
│       ├── components/     # Feature-specific sub-components (Table, Form, Modal)
│       └── hooks/          # Feature-specific custom hooks
```

## Page Creation / Modification Workflow

1. **Check Prop Contracts, Folder Casing & Route Helper**:
   - Check `resources/js/app.jsx` or existing directories (`pages/` vs `Pages/`) before creating new pages so casing matches on both Linux and Windows.
   - Ensure file paths under `pages/...` (or `Pages/...`) match `Inertia::render(...)` targets exactly.
   - Detect the project's route helper (from `package.json` / existing pages):
     - **Ziggy**: use `route('route.name', params)`.
     - **Wayfinder**: import actions/routes from `@/actions/...` or `@/routes/...`.
   - Avoid hardcoded URL strings when either helper is available.
2. **Set Persistent Layout**:
   - Use persistent layouts (`Page.layout = (page) => <AppLayout>{page}</AppLayout>`) so layout state (sidebar, scroll, notifications) persists across visits.
3. **Compose Small UI Components**:
   - Build small presentational components (tables, filter bars, form fields, confirmation dialogs, pagination).
   - For list/table pages, always include **pagination** controls (e.g. shared `Pagination.jsx`) when backend data is paginated.
   - Ensure **mobile-first responsiveness across all screen sizes** (mobile, tablet, desktop) with zero horizontal page overflow.
   - Use `cn()` for conditional Tailwind class merging.
   - Handle all UI states: *loading/processing*, *empty state*, *validation errors*, and *disabled state* during submission.
4. **Handle Forms & Feedback**:
   - Use `useForm` for form state, `processing`, and `errors`.
   - Display per-field validation errors and toast/alert feedback from *flash props* when available.
5. **Verification**:
   - Verify no new/edited file exceeds 200 lines (except vendor `components/ui/`).
   - Run the build (and lint if configured):
     - `npm run build`
