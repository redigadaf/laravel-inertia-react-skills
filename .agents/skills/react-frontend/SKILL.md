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

1. **Modular from the Start (Max 200 Lines per File)**:
   - Never wait for files to grow large; split components from the start so every `.js`/`.jsx` file stays ≤ 200 lines.
   - Place feature-specific components/hooks in `pages/<Feature>/components/` or `hooks/`. Promote to `components/shared/` or global `hooks/` only when reused across 2+ features.
2. **Clean & Consistent JavaScript**:
   - Use ES modules, clear prop destructuring, and default values to prevent `undefined` runtime errors.
   - Keep prop shapes aligned with `Inertia::render(...)` from the backend.
3. **Full shadcn/ui (Zero Native HTML UI Elements)**:
   - **Never** use native HTML UI elements (`<button>`, `<input>`, `<select>`, `<textarea>`, `<table>`, `<label>`) or hand-rolled modals/dropdowns/tabs.
   - All UI elements **must** use `shadcn/ui` from `@/components/ui/*`. If missing, install via `npx shadcn@latest add <component>`.
   - Follow clean, distinctive design and UX standards:
     - Component rules & *anti-AI-slop*: [shadcn-ui.md](./references/shadcn-ui.md)
     - Visual direction, typography, color & UX standards: [ui-design-craft.md](./references/ui-design-craft.md)
4. **Navigation & Forms via Inertia**:
   - Never use `fetch` or `axios` for standard Inertia page navigation or form submissions; use `<Link>`, `router`, and `useForm`.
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
