---
name: saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with a left vertical sidebar replacing the top nav, a consistent spacing scale, and polished professional styling. Use when asked to modernize, restyle, or "SaaS-ify" a Vue 3 app's layout or navigation.
---

# SaaS Redesign for Vue 3 Apps

Turn a Vue 3 + vue-router app into a modern SaaS interface: a vertical sidebar on the left, a slim top bar, consistent spacing from design tokens, and clean card-based content. This is a **visual redesign only**. The app must behave exactly as it did before.

Supporting files:
- `references/design-tokens.css`: drop-in `:root` token set (spacing, type, radii, shadows, layout, color roles)
- `references/layout-patterns.md`: copy-ready markup and CSS for the shell, sidebar, drawer, top bar, page header, cards, stat tiles, tables, badges and buttons

## Ground rules

- **Markup and styles only.** Do not change script logic, API calls, props, emits, `v-for` keys, i18n keys (except adding missing ones for nav labels), routes or data flow.
- **No new runtime dependencies.** Icons are small inline SVGs. No UI kits, no icon packages, no CSS frameworks.
- **Keep the brand.** Map tokens onto the app's existing colors and fonts. Do not invent a new palette unless the user asks for one.
- **Follow the repo's rules.** Read `CLAUDE.md` (root and subfolders) first. If it requires a subagent for `.vue` edits (for example `vue-expert`), delegate to it and pass along this skill's rules, tokens and patterns in the brief. Respect any no-emoji or design-system rules.
- **Comment non-obvious logic**, such as collapse persistence, closing the drawer on route change, and z-index layering.

## Workflow

### 1. Discover
Before editing, build a short inventory:
- The entry point (`createApp(...)`, usually `src/main.js` or `main.ts`) and the router config with its full route list
- The root component (usually `App.vue`): the current nav markup, and any header-level widgets (language switcher, user menu, notifications, global filters)
- Where the global styles live (unscoped `<style>` in `App.vue`, `src/assets/*.css`, `style.css`)
- The existing palette, font stack, and recurring classes (`.card`, `.page-header`, tables, badges, buttons)
- The i18n approach. Nav labels must keep using it, so note any hard-coded labels.
- Modals and overlays, and their z-index values, because the sidebar must not cover them

### 2. Confirm design choices
Unless the request already answers them, ask the user (with AskUserQuestion if available):
- Sidebar theme: **dark** (brand-dark background, light text) or **light** (white with a border)
- Where the utility widgets go: a **slim top bar** (page title on the left, utilities on the right) or the **sidebar footer**
- Accent color for the active nav item, primary buttons and focus rings

### 3. Baseline
Start the dev server if it isn't running. With Playwright (or whatever browser tooling the repo prescribes), screenshot every route at 1440px and 375px wide, and record the console errors that already exist so they aren't blamed on the redesign later.

### 4. Tokens
Add the `:root` block from `references/design-tokens.css` to the global stylesheet. Replace the default color roles with the app's real colors and the user's accent. Keep the spacing scale on a 4px base.

### 5. App shell
Restructure the root layout following `references/layout-patterns.md`:
- A CSS Grid shell with the sidebar (`--sidebar-width`, 240px) beside a main column
- **Sidebar:** brand block, then a `<nav aria-label="Main">` built from the existing `router-link`s, each with an inline-SVG icon and a label, then an optional footer. Style the active state with `.router-link-exact-active` for `/` and `.router-link-active` for the rest, and remove manual `$route.path ===` checks. Add `aria-current="page"` (router-link sets it on exact matches).
- **Collapse:** a toggle shrinks the sidebar to `--sidebar-collapsed` (64px) with labels hidden and a `title` tooltip on each link. Persist the state in `localStorage`.
- **Responsive widths:** >= 1280px expanded by default (manual toggle persisted in `localStorage`); 768-1279px icons-only automatically (native `title` plus `aria-label` on each link), where the toggle expands temporarily as an overlay with backdrop and shadow (transient state, never persisted, closed on route change, backdrop click and Escape); below 768px the drawer. Use separate `collapsed` and `tabletExpanded` refs and `matchMedia` listeners; disable the width transition under `prefers-reduced-motion`.
- **Mobile (below 768px):** the sidebar becomes an off-canvas drawer opened by a hamburger button in the top bar, with a backdrop. It closes on backdrop click, on Escape and on route change.
- **Main column:** the top bar (`--topbar-height`), then any global filter bar, then `<router-view>` inside a padded content container capped at `--content-max`.
- **Layering:** sidebar and top bar below modals. Check the existing modal z-index and stay under it.

### 6. Normalize spacing and components
Work through the global styles first, then each view:
- Replace hard-coded px padding, margin and gap values with `--space-*` tokens, and font sizes with `--text-*` tokens.
- Unify the page header, cards, stat tiles, tables, badges and buttons to the patterns in `layout-patterns.md`.
- Keep scoped class names where you can, so templates change as little as possible.
- Restyle header widgets that were designed for the old nav (for example white-on-dark dropdowns now sitting in a light top bar).

### 7. Verify
- Run the production build (`npm run build` or the equivalent). It must pass.
- With Playwright, visit every route at 1440, 1024, 768 and 375px. Compare against the baseline and check for:
  - no new console errors
  - the correct active nav item on each route, including deep links
  - collapse working and surviving a reload
  - the drawer opening and closing on mobile, with no horizontal scroll
  - at 375px on every route, `document.documentElement.scrollWidth <= innerWidth` (evaluate it in Playwright; an overflowing page makes phone browsers zoom out and scatters the cards); at 768px and up, the sidebar's bottom edge reaches the document height
  - modals and dropdowns appearing above the sidebar and top bar
  - i18n: switch the language and confirm the nav labels change
- Report before and after screenshots to the user, and do not commit until they approve.

## Common pitfalls
- `/` always matches `.router-link-active`, so use `exact-active-class` or style `.router-link-exact-active` for the home link.
- A `position: fixed` sidebar plus `margin-left` on the main column breaks when the sidebar collapses. Prefer the grid shell and a `.is-collapsed` class on the root.
- **Sidebar must be full page height.** Do not give the sticky `<aside>` `height: 100vh`: its dark column ends after one viewport on tall or zoomed-out pages. Let the aside stretch the grid row (`align-self: stretch`, carries the background and border) and put the contents in a `.sidebar-inner` wrapper that is `position: sticky; top: 0; height: 100dvh; overflow-y: auto`. No `overflow: hidden` on the aside, or sticky stops working. On mobile the aside stays `position: fixed; inset: 0 auto 0 0`.
- **Overflow-safe grids.** Use `repeat(auto-fit, minmax(min(100%, N), 1fr))`, never `minmax(N, 1fr)` with a fixed N or `repeat(2, 1fr)`. The `min(100%, N)` caps a column at its container width, so cards stack on phones and flow into more columns as space grows. Add `min-width: 0` to grid and flex children holding tables or charts.
- **Fluid spacing tokens.** Define `--content-padding: clamp(1rem, 0.5rem + 2.5vw, 2rem)` and `--gap-fluid: clamp(0.75rem, 0.5rem + 1vw, 1.5rem)` in `:root` and use them for the content, top bar and filter bar padding and for grid gaps. No per-breakpoint padding override is needed.
- Fixed-width search boxes, donuts (200px) and label columns (120px) overflow phones: use `width: min(100%, 300px)`, `max-width: 200px; aspect-ratio: 1` and `clamp()` widths, and let card headers `flex-wrap`.
- Charts with fixed pixel widths overflow the narrower content area. Check SVG `viewBox` and `width: 100%`.
- Sticky filter bars need `top: var(--topbar-height)` once a sticky top bar exists.
- Dropdowns anchored to the right edge of the top bar need `right: 0` so they don't overflow the viewport.
