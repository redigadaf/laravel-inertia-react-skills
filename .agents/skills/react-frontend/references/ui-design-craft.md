# UI Design Craft & UX Standards

Distilled design principles from *frontend-design* and *ui-ux-pro-max* so **Laravel + Inertia + React JS + shadcn/ui** interfaces look clean, modern, distinctive, and production-grade.

---

## 1. Set Visual Direction Before Coding (2-Minute Design Plan)

Never write JSX blindly. For each new page or feature, establish these 4 decisions first:

1. **Page Mode**:
   - **Operate** *(Dashboard, Admin, CRUD, Settings)*: Prioritize fast scanability, action hierarchy, and workflow efficiency.
   - **Persuade** *(Landing Page, Pricing, Auth)*: Prioritize visual appeal, generous breathing room, and CTA clarity.
   - **Read** *(Docs, Reports, Articles)*: Prioritize comfortable reading width (`max-w-3xl`), text contrast, and heading structure.
2. **Color Identity & Atmosphere (Domain-Driven)**:
   - Never leave projects in plain default black-and-white. Define a neutral character (`slate`, `stone`, or `zinc`) and **1 brand accent** (`--primary`, `--ring`) in `app.css` suited to the domain (e.g., *emerald/teal* for healthcare, *indigo/blue* for SaaS, *amber/stone* for retail/F&B).
   - Style semantic statuses with *subtle tints* (e.g., `bg-emerald-500/10 text-emerald-600 border-emerald-500/20`) for a refined, non-glaring look.
3. **Characterful Typography**:
   - Use clean modern UI fonts (**Plus Jakarta Sans**, **Geist**, **DM Sans**, or **Instrument Sans**) paired with a monospace font (**Geist Mono** / **JetBrains Mono**) for IDs, codes, or technical numbers.
   - Apply a crisp scale: `text-2xl font-semibold tracking-tight` for page titles, `text-sm text-muted-foreground` for subtitles, and `tabular-nums` on all table/metric/price figures.
4. **One *Signature Element***:
   - Choose **1 memorable focal point** per page (e.g., a *quick-view Sheet*, `Cmd+K` *command palette*, vertical *status timeline*, or asymmetric metric summary), and keep surrounding areas quiet and disciplined.

---

## 2. Layout, Depth & Spatial Rhythm (*Spatial Craft*)

- **3 Surface Layers**:
  - Separate shell background (`bg-muted/30`), work area/cards (`bg-card` + subtle `border-border/60`), and floating overlays (`Popover`/`Dialog`/`Sheet`) without heavy *drop-shadows*.
- **Proportions & Layout Variety (Anti-Monotony)**:
  - **Dashboard / List Pages (*Operate* Mode)**: Use a `Sidebar` + compact *breadcrumb* topbar with tighter density (`space-y-6`, `gap-4`). Structure: *Page Header* (title + 1-line description + primary CTA on the right) → *KPI/Summary Cards* (if relevant) → *Filter Toolbar* → *Table / List* with compact row actions (`DropdownMenu`) → *Pagination*.
  - **Landing / Marketing Pages (*Persuade* Mode)**: Use a minimal *Top Navbar* (no sidebar), `max-w-6xl`/`max-w-7xl` container, and generous section rhythm (`py-16`–`py-24`). Open with a strong *Hero* (bold headline + concise subtitle + primary CTA + product *visual/live preview*), followed by *Feature Showcase* / *Social Proof* / *Pricing* sections that never look like admin dashboard cards.
  - **Form / Settings Pages**: Constrain width (`max-w-2xl`) or use a *2-column split* (section title & description on left, input `Card` on right) so inputs never stretch across wide screens.
  - **Quick Details**: Use `Sheet` (*slide-over drawer*) for quick inspection or lightweight edits without forcing full page transitions.
- **Consistent Padding & Gaps**:
  - Maintain uniform spacing rhythm per page (e.g. `space-y-6` between sections, `gap-4` between cards, `p-5` or `p-6` inside `Card`s).

---

## 3. Micro-Craft, Interactions & Copywriting

- **Clear Headers & Active Buttons**:
  - Use specific, active verbs on buttons (*"Save changes"*, *"Add patient"*, *"Publish"*, not *"Submit"* or *"OK"*).
  - Keep `lucide-react` button icons at `size-4` with `gap-2`.
- **Purposeful Loading & Empty States**:
  - For loading states (`<Deferred>` or transitions), use `Skeleton`s matching the real content layout—never just a centered spinner on an empty screen.
  - For *empty states*, show an icon in a soft container (`rounded-full bg-muted p-3`), a clear title, 1 helpful sentence, and a direct CTA button.
- **Measured Motion**:
  - Use subtle `transition-colors duration-150` on table row hovers, buttons, and navigation. Avoid bouncy or decorative animations that slow users down, and respect `prefers-reduced-motion`.

---

## 4. Mandatory UX Quality Standards

1. **Accessibility**: Minimum 4.5:1 text contrast in light & dark mode; never remove *focus rings*; icon-only buttons must have `aria-label` or `sr-only`.
2. **Responsive Across All Screen Sizes (Mobile → Tablet → Desktop)**:
   - Build **mobile-first** (`sm:`, `md:`, `lg:`, `xl:`); avoid rigid fixed pixel widths (e.g. `w-[500px]`)—use `w-full max-w-...`.
   - **Shell & Navigation:** On mobile, `Sidebar` / topbar menus must collapse into a clean `Sheet` / drawer; on wide screens (`xl`/`2xl`), constrain content width (`max-w-7xl mx-auto`).
   - **Tables, Dialogs & Long Text:** Wrap tables in `overflow-x-auto`, constrain `Dialog`/`Sheet` height (`max-h-[90vh] overflow-y-auto`), apply `flex-wrap` to toolbars/action buttons, and use `truncate`/`break-words` to prevent horizontal page scroll.
   - **Touch & Mobile:** Comfortable tap targets (≥ 44×44px on mobile, ≥ 8px gap between buttons); never hide essential actions behind `hover` only.
3. **Layout Stability**: Reserve space on dynamic images/content to prevent *layout shift* (CLS).
4. **Forms & Errors**: `Label` must always be visible (never replace labels with `placeholder`); show error messages directly below the relevant field.
5. **Data Visualization / Charts**: Always include tooltips, legends, and text/icon labels so meaning never relies on color alone.
