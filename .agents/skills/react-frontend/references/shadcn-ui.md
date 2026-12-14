# shadcn/ui & Tailwind CSS Conventions

Guidelines for using `shadcn/ui` components and Tailwind CSS consistently, accessibly, and maintainably.

## Component Priority & `shadcn/ui` Rules

1. **Reuse Project Components First, Avoid Raw Native HTML UI**:
   - Check `components/shared/*` and existing project components before creating or installing new UI primitives.
   - For base UI elements not already provided by the project, use `shadcn/ui` equivalents (`Button`, `Input`, `Select`, `Textarea`, `Checkbox`, `Switch`, `Label`, `Table`, `Card`, `Dialog`, `AlertDialog`, `DropdownMenu`, `Tabs`, `Badge`, `Pagination`, `Separator`) rather than raw `<button>`, `<input>`, `<select>`, `<textarea>`, `<table>`, or hand-rolled modals/dropdowns.
   - Native HTML elements (`div`, `section`, `main`, `header`, `form`) are for semantic layout wrappers.
2. **Do Not Modify Base `@/components/ui/*` for Single-Feature Needs**:
   - For feature-specific variations (e.g., table row action buttons or delete confirmation modals), create wrapper components in `components/shared/` or `pages/<Feature>/components/`.
3. **Install Missing `shadcn/ui` Primitives via CLI**:
   - When neither `shared/*` nor `ui/*` has the needed primitive, run `npx shadcn@latest add <component>` to keep Radix/Lucide dependencies and path aliases in sync.
4. **Use `cn()` for Dynamic Classes**:
   - Always merge conditional classes using `cn` from `@/lib/utils`, never manual string concatenation.
5. **Icon Consistency (`lucide-react`)**:
   - Use icons from `lucide-react` (standard with `shadcn/ui`); do not mix other icon libraries or raw inline SVGs.

## Forms & Accessibility Patterns

- Pair `Label` + `Input` / `Select` / `Textarea` with matching `htmlFor` and `id`.
- For `Select` / `RadioGroup`, bind via `onValueChange={(val) => setData('field', val)}`; for `Checkbox` / `Switch`, use `onCheckedChange={(checked) => setData('field', checked)}`. Never use `<SelectItem value="">` (empty strings throw a Radix UI runtime error—use a sentinel value like `"all"`).
- Render validation errors below the relevant field with `aria-invalid={Boolean(errors.field)}`.
- Disable submit buttons when `processing` is `true` and show a clear loading indicator (e.g. spinner + text).
- Always add `type="button"` to any non-submit button rendered inside a `<form>` (e.g., pagination `Prev`/`Next`, tab triggers, modal/picker buttons, or cancel actions) or place them outside the `<form>` so they never trigger form submission.
- Always use `AlertDialog` or `Dialog` for destructive confirmations—never `window.confirm()`.

## Tables & Data Display

- Extract table columns/rows or row actions into sub-components if `Index.jsx` grows large.
- Always provide an informative **Empty State** when no data exists (especially when search/filters return no matches).
- Ensure **mobile responsiveness**: wrap wide tables in `overflow-x-auto`, use adaptive grids (`grid-cols-1 md:grid-cols-...`), and apply `flex-wrap` on toolbars/filters.
- Use semantic Tailwind/shadcn color tokens (`bg-background`, `text-foreground`, `text-muted-foreground`, `text-destructive`, `border`) for automatic light/dark mode support.

## Anti-AI-Slop & UI Craft

Apply these rules so interfaces look like mature production software rather than generic AI templates:

1. **Follow Existing Project Design**:
   - Inspect existing pages/components (spacing, radius, font scale, header patterns) before designing new views for consistency.
2. **Avoid Cliché Decoration**:
   - Avoid flashy gradients (e.g., neon purple/blue), excessive *glassmorphism*, heavy *drop-shadows*, or distracting *hover bounce* animations.
   - Avoid *card-in-card* nesting when spacing, headings, or `Separator` are cleaner.
3. **Color & Typography Discipline**:
   - Keep neutrals (`background`, `muted`, `border`) dominant, with at most 1 brand accent (`primary`) for primary actions.
   - Reserve semantic colors (`destructive`, status badges) for real meaning, not decoration.
   - Maintain clear typographic hierarchy (`text-2xl font-semibold` for page titles, `text-sm text-muted-foreground` for descriptions).
4. **No Decorative Bloat or Fake Content**:
   - Do not attach icons/emojis to every heading, label, or button when text alone is clear.
   - Never invent fake stats, metrics, or placeholder marketing fluff unrelated to real data.
5. **Modern UI Polish**:
   - Use thin `border`s and soft surface contrast (`bg-muted/40`) to separate navigation/headers instead of heavy shadows.
   - Apply `tracking-tight` on main headings and `tabular-nums` on numbers in tables, prices, and metrics.
   - Use `Sheet` / `Dialog` for quick details or lightweight forms, `DropdownMenu` (three-dot menu) for crowded row actions, `Skeleton` for loading states, and actionable *empty states* with a clear CTA.
