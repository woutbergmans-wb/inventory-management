# Layout Patterns

Copy-ready snippets that use only tokens from `design-tokens.css`. Adapt the class names to the app where existing ones already work.

## 1. App shell (root component)

```vue
<template>
  <div :class="['app-shell', { 'is-icons-only': isIconsOnly, 'is-tablet': isTablet, 'is-tablet-expanded': isTablet && tabletExpanded, 'is-drawer-open': drawerOpen }]">
    <aside class="sidebar" :aria-hidden="isMobile && !drawerOpen ? 'true' : null">
      <div class="sidebar-inner">
        <div class="sidebar-brand">
          <span class="brand-mark" aria-hidden="true">A</span>
          <span class="brand-text">
            <span class="brand-name">{{ t('nav.companyName') }}</span>
            <span class="brand-sub">{{ t('nav.subtitle') }}</span>
          </span>
        </div>

        <nav class="sidebar-nav" aria-label="Main">
          <router-link
            v-for="item in navItems"
            :key="item.to"
            :to="item.to"
            class="nav-item"
            :exact-active-class="item.exact ? 'is-active' : ''"
            :active-class="item.exact ? '' : 'is-active'"
            :title="isIconsOnly ? item.label : null"
            :aria-label="item.label"
          >
            <svg class="nav-icon" viewBox="0 0 24 24" aria-hidden="true" v-html="item.icon"></svg>
            <span class="nav-label">{{ item.label }}</span>
          </router-link>
        </nav>

        <button class="sidebar-collapse" type="button" @click="toggleCollapsed"
                :aria-label="isIconsOnly ? 'Expand sidebar' : 'Collapse sidebar'"
                :aria-expanded="!isIconsOnly">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M15 18l-6-6 6-6"/></svg>
        </button>
      </div>
    </aside>

    <div class="sidebar-backdrop" @click="closeOverlays"></div>

    <div class="main-column">
      <header class="topbar">
        <button class="topbar-menu" type="button" @click="drawerOpen = true" aria-label="Open navigation">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 6h16M4 12h16M4 18h16"/></svg>
        </button>
        <h1 class="topbar-title">{{ currentTitle }}</h1>
        <div class="topbar-actions"><!-- language switcher, profile menu --></div>
      </header>
      <!-- global filter bar here, if any -->
      <main class="content"><router-view /></main>
    </div>
  </div>
</template>
```

Script essentials (Composition API):

```js
import { ref, computed, watch, onMounted, onBeforeUnmount } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()

// Two refs on purpose: `collapsed` is the persisted desktop preference, while
// `tabletExpanded` is a transient overlay state for mid-size screens, so a temporary
// expand on a tablet never overwrites the desktop choice.
const collapsed = ref(localStorage.getItem('sidebar-collapsed') === '1')
const tabletExpanded = ref(false)
const drawerOpen = ref(false)

const isMobile = ref(false)   // < 768px: off-canvas drawer
const isNarrow = ref(false)   // < 1280px: tablet range when not mobile
const isTablet = computed(() => isNarrow.value && !isMobile.value)
// Tablets are icons-only unless temporarily expanded; the mobile drawer always shows labels.
const isIconsOnly = computed(() => {
  if (isMobile.value) return false
  return isTablet.value ? !tabletExpanded.value : collapsed.value
})

const toggleCollapsed = () => {
  if (isTablet.value) { tabletExpanded.value = !tabletExpanded.value } // transient, not persisted
  else { collapsed.value = !collapsed.value; localStorage.setItem('sidebar-collapsed', collapsed.value ? '1' : '0') }
}
const closeOverlays = () => { drawerOpen.value = false; tabletExpanded.value = false }

// Close on every navigation so neither the drawer nor the overlay covers the new page.
watch(() => route.fullPath, closeOverlays)
watch(isTablet, (v) => { if (!v) tabletExpanded.value = false })

const mqMobile = window.matchMedia('(max-width: 767px)')
const mqNarrow = window.matchMedia('(max-width: 1279px)')
const syncMq = () => { isMobile.value = mqMobile.matches; isNarrow.value = mqNarrow.matches }
const onKey = (e) => { if (e.key === 'Escape') closeOverlays() }
onMounted(() => { syncMq(); mqMobile.addEventListener('change', syncMq); mqNarrow.addEventListener('change', syncMq); window.addEventListener('keydown', onKey) })
onBeforeUnmount(() => { mqMobile.removeEventListener('change', syncMq); mqNarrow.removeEventListener('change', syncMq); window.removeEventListener('keydown', onKey) })

// navItems: [{ to: '/', label: t('nav.overview'), exact: true, icon: '<path d="..."/>' }, ...]
// currentTitle: computed from navItems matching route.path
```

Inline icons are static, developer-authored SVG path strings, so `v-html` on them is safe. Never feed it user data.

## 2. Shell CSS

```css
.app-shell {
  display: grid;
  grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
  min-height: 100vh;
  background: var(--color-bg);
  transition: grid-template-columns 0.2s ease;
}
.app-shell.is-icons-only { grid-template-columns: var(--sidebar-collapsed) minmax(0, 1fr); }

.sidebar {
  /* Grid item stretches the whole grid row (no fixed height): the dark column always
     runs the full page length, even on long or zoomed-out pages. */
  align-self: stretch;
  background: var(--sidebar-bg); color: var(--sidebar-text);
  border-right: 1px solid var(--sidebar-border);
  z-index: var(--z-sidebar);
  width: var(--sidebar-width);
  transition: width 0.2s ease;
}
/* The inner wrapper is what sticks to the viewport. Keep overflow visible on the aside,
   or it becomes the scroll container and sticky never engages. */
.sidebar-inner {
  position: sticky; top: 0;
  height: 100vh; height: 100dvh;
  display: flex; flex-direction: column;
  overflow-x: hidden; overflow-y: auto;
}
.is-icons-only .sidebar { width: var(--sidebar-collapsed); }
.sidebar-brand {
  display: flex; align-items: center; gap: var(--space-3);
  height: var(--topbar-height); padding: 0 var(--space-4);
  border-bottom: 1px solid var(--sidebar-border);
}
.brand-mark {
  flex: none; width: 32px; height: 32px; border-radius: var(--radius-md);
  display: grid; place-items: center;
  background: var(--color-accent); color: #fff; font-weight: var(--weight-bold);
}
.brand-text { display: flex; flex-direction: column; min-width: 0; }
.brand-name { color: #fff; font-weight: var(--weight-semibold); font-size: var(--text-sm); white-space: nowrap; }
.brand-sub { color: var(--sidebar-text-muted); font-size: var(--text-xs); white-space: nowrap; }

.sidebar-nav { flex: 1; display: flex; flex-direction: column; gap: var(--space-1); padding: var(--space-4) var(--space-3); }
.nav-item {
  position: relative;
  display: flex; align-items: center; gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--sidebar-text); text-decoration: none;
  font-size: var(--text-sm); font-weight: var(--weight-medium);
  white-space: nowrap;
}
.nav-item:hover { background: var(--sidebar-hover-bg); color: #fff; }
.nav-item.is-active { background: var(--sidebar-active-bg); color: var(--sidebar-active-text); }
.nav-item.is-active::before {
  content: ""; position: absolute; left: calc(-1 * var(--space-3)); top: 6px; bottom: 6px;
  width: 3px; border-radius: 0 3px 3px 0; background: var(--color-accent);
}
.nav-icon { flex: none; width: 20px; height: 20px; fill: none; stroke: currentColor; stroke-width: 1.75; stroke-linecap: round; stroke-linejoin: round; }

.is-icons-only .brand-text,
.is-icons-only .nav-label { display: none; }
.is-icons-only .nav-item { justify-content: center; }
.is-icons-only .sidebar-brand { justify-content: center; padding: 0; }
.is-icons-only .sidebar-collapse svg { transform: rotate(180deg); }

.sidebar-collapse {
  margin: var(--space-3); padding: var(--space-2);
  background: transparent; border: 1px solid var(--sidebar-border); border-radius: var(--radius-md);
  color: var(--sidebar-text); cursor: pointer;
}
.sidebar-collapse svg { width: 16px; height: 16px; fill: none; stroke: currentColor; stroke-width: 2; display: block; margin: 0 auto; }

:where(a, button, select, input):focus-visible { outline: 2px solid var(--color-accent); outline-offset: 2px; }

.main-column { min-width: 0; display: flex; flex-direction: column; }

.topbar {
  position: sticky; top: 0; z-index: var(--z-topbar);
  display: flex; align-items: center; gap: var(--space-4);
  height: var(--topbar-height); padding: 0 var(--content-padding);
  background: var(--color-surface); border-bottom: 1px solid var(--color-border);
}
.topbar-title { margin: 0; font-size: var(--text-lg); font-weight: var(--weight-semibold); color: var(--color-text); }
.topbar-actions { margin-left: auto; display: flex; align-items: center; gap: var(--space-3); }
.topbar-menu { display: none; }

.content { width: 100%; max-width: var(--content-max); margin: 0 auto; padding: var(--space-6) var(--content-padding) var(--space-12); }

.sidebar-backdrop { display: none; }

/* Mobile: the sidebar becomes an off-canvas drawer */
@media (max-width: 767px) {
  .app-shell, .app-shell.is-icons-only { grid-template-columns: minmax(0, 1fr); }
  .sidebar {
    position: fixed; inset: 0 auto 0 0; height: 100vh; height: 100dvh; width: var(--sidebar-width);
    transform: translateX(-100%); transition: transform 0.2s ease;
  }
  .is-drawer-open .sidebar { transform: translateX(0); }
  .sidebar-collapse { display: none; }
  .sidebar-inner { height: 100%; } /* the fixed aside already has the viewport height */
  .sidebar-backdrop {
    position: fixed; inset: 0; background: rgba(15, 23, 42, 0.45);
    z-index: var(--z-backdrop); opacity: 0; pointer-events: none; transition: opacity 0.2s;
    display: block;
  }
  .is-drawer-open .sidebar-backdrop { opacity: 1; pointer-events: auto; }
  .topbar-menu { display: inline-flex; padding: var(--space-2); background: none; border: 0; cursor: pointer; color: var(--color-text); }
  .topbar-menu svg { width: 22px; height: 22px; fill: none; stroke: currentColor; stroke-width: 2; }
  /* --content-padding is fluid (clamp), so no mobile override is needed */
}
```

## 3. Page header

```css
.page-header { display: flex; flex-wrap: wrap; align-items: flex-end; justify-content: space-between; gap: var(--space-4); margin-bottom: var(--space-6); }
.page-header h2 { margin: 0; font-size: clamp(1.25rem, 1rem + 1vw, 1.5rem); font-weight: var(--weight-semibold); color: var(--color-text); letter-spacing: -0.01em; }
.page-header p { margin: var(--space-1) 0 0; color: var(--color-text-muted); font-size: var(--text-sm); }
```

## 4. Card

```css
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  padding: var(--space-6);
}
.card + .card { margin-top: var(--space-6); }
.card { min-width: 0; } /* lets cards holding tables or charts shrink inside grids */
.card-header { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: var(--space-3); margin-bottom: var(--space-4); }
.card-title { margin: 0; font-size: var(--text-lg); font-weight: var(--weight-semibold); color: var(--color-text); }
```

## 5. Stat tiles

```css
.stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr)); gap: var(--gap-fluid); margin-bottom: var(--space-6); }
.stat-card { background: var(--color-surface); border: 1px solid var(--color-border); border-radius: var(--radius-lg); box-shadow: var(--shadow-sm); padding: var(--space-5) var(--space-6); }
.stat-label { font-size: var(--text-xs); font-weight: var(--weight-medium); color: var(--color-text-muted); text-transform: uppercase; letter-spacing: 0.04em; }
.stat-value { margin-top: var(--space-2); font-size: clamp(1.375rem, 1.1rem + 1vw, 1.875rem); font-weight: var(--weight-semibold); color: var(--color-text); letter-spacing: -0.02em; }
```

## 6. Table

```css
.table-container { overflow-x: auto; border: 1px solid var(--color-border); border-radius: var(--radius-lg); background: var(--color-surface); }
.table-container table { width: 100%; border-collapse: collapse; font-size: var(--text-sm); }
.table-container th {
  text-align: left; padding: var(--space-3) var(--space-4);
  background: var(--color-surface-muted); color: var(--color-text-muted);
  font-size: var(--text-xs); font-weight: var(--weight-semibold); text-transform: uppercase; letter-spacing: 0.04em;
  border-bottom: 1px solid var(--color-border);
}
.table-container td { padding: var(--space-3) var(--space-4); border-bottom: 1px solid var(--color-border); color: var(--color-text-secondary); }
.table-container tr:last-child td { border-bottom: 0; }
.table-container tbody tr:hover { background: var(--color-surface-muted); }
```

## 7. Badge

```css
.badge { display: inline-flex; align-items: center; padding: 2px var(--space-2); border-radius: var(--radius-full); font-size: var(--text-xs); font-weight: var(--weight-semibold); }
.badge.success { background: var(--color-success-soft); color: var(--color-success); }
.badge.info    { background: var(--color-info-soft);    color: var(--color-info); }
.badge.warning { background: var(--color-warning-soft); color: var(--color-warning); }
.badge.danger  { background: var(--color-danger-soft);  color: var(--color-danger); }
```

## 8. Buttons

```css
.btn { display: inline-flex; align-items: center; gap: var(--space-2); padding: var(--space-2) var(--space-4); border-radius: var(--radius-md); font-size: var(--text-sm); font-weight: var(--weight-medium); border: 1px solid transparent; cursor: pointer; }
.btn-primary { background: var(--color-accent); color: #fff; }
.btn-primary:hover { background: var(--color-accent-hover); }
.btn-secondary { background: var(--color-surface); color: var(--color-text); border-color: var(--color-border); }
.btn-secondary:hover { background: var(--color-surface-muted); }
```

## Icon set (24x24, stroke-based, for `v-html` in `.nav-icon`)

| Use | Path markup |
|-----|-------------|
| Overview / dashboard | `<rect x="3" y="3" width="7" height="9" rx="1"/><rect x="14" y="3" width="7" height="5" rx="1"/><rect x="14" y="12" width="7" height="9" rx="1"/><rect x="3" y="16" width="7" height="5" rx="1"/>` |
| Inventory / box | `<path d="M21 8l-9-5-9 5v8l9 5 9-5z"/><path d="M3 8l9 5 9-5M12 13v8"/>` |
| Orders / list | `<path d="M9 6h11M9 12h11M9 18h11"/><circle cx="4.5" cy="6" r="1"/><circle cx="4.5" cy="12" r="1"/><circle cx="4.5" cy="18" r="1"/>` |
| Finance / money | `<rect x="2" y="6" width="20" height="12" rx="2"/><circle cx="12" cy="12" r="3"/>` |
| Forecast / trend | `<path d="M3 17l6-6 4 4 8-8"/><path d="M14 7h7v7"/>` |
| Reports / document | `<path d="M14 3H6a2 2 0 00-2 2v14a2 2 0 002 2h12a2 2 0 002-2V9z"/><path d="M14 3v6h6M8 13h8M8 17h5"/>` |
| Settings | `<circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.7 1.7 0 00.3 1.8l.1.1a2 2 0 11-2.8 2.8l-.1-.1a1.7 1.7 0 00-2.9 1.2V21a2 2 0 11-4 0v-.1a1.7 1.7 0 00-2.9-1.2l-.1.1a2 2 0 11-2.8-2.8l.1-.1A1.7 1.7 0 003 15.1H3a2 2 0 110-4h.1a1.7 1.7 0 001.2-2.9l-.1-.1a2 2 0 112.8-2.8l.1.1A1.7 1.7 0 009 4.6V4.5a2 2 0 114 0v.1a1.7 1.7 0 002.9 1.2l.1-.1a2 2 0 112.8 2.8l-.1.1a1.7 1.7 0 001.2 2.9h.1a2 2 0 110 4h-.1a1.7 1.7 0 00-1.5 1z"/>` |

## 9. Responsive rules (overflow-safe grids)

```css
/* Every card or stat grid: a column can never be wider than its container, so cards
   stack to one column on phones and flow to 2, 3, 4+ columns as width grows.
   Suggested N: stat/KPI tiles 200px, chart/summary cards 360px, trend cards 300px,
   large panels 420px, report tiles 240px. */
.grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 360px), 1fr)); gap: var(--gap-fluid); }
.grid > * { min-width: 0; }                 /* children with tables or charts must be allowed to shrink */

/* Fixed-size SVG charts scale down instead of overflowing */
.donut { width: 100%; max-width: 200px; height: auto; aspect-ratio: 1; }

/* Search boxes never force width; card headers wrap so the box drops under the title */
.search-box { width: min(100%, 300px); }
```

- Never use `minmax(<fixed px>, 1fr)` without `min(100%, ...)`, never `repeat(2, 1fr)` for card grids, and never a `min-width` on form controls in a row that can sit on a phone.
- Wide tables live in `.table-container { overflow-x: auto }` inside the card. Apply fixed column widths or `table-layout: fixed` only at `@media (min-width: 1024px)`.
- Top bar on phones (below 768px): hide text labels of utility widgets (keep icon or avatar plus `aria-label`) and truncate the title with `min-width: 0; overflow: hidden; text-overflow: ellipsis; white-space: nowrap`.
- Bar charts with many columns get `min-width` on the chart and `overflow-x: auto` on the wrapper.
