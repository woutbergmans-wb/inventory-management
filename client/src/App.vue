<template>
  <div :class="['app-shell', { 'is-icons-only': isIconsOnly, 'is-tablet': isTablet, 'is-tablet-expanded': isTablet && tabletExpanded, 'is-drawer-open': drawerOpen }]">
    <aside class="sidebar" :aria-hidden="isMobile && !drawerOpen ? 'true' : null">
      <div class="sidebar-inner">
        <div class="sidebar-brand">
          <span class="brand-mark" aria-hidden="true">C</span>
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

        <button
          class="sidebar-collapse"
          type="button"
          @click="toggleCollapsed"
          :aria-label="isIconsOnly ? 'Expand sidebar' : 'Collapse sidebar'"
          :aria-expanded="!isIconsOnly"
        >
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M15 18l-6-6 6-6" /></svg>
        </button>
      </div>
    </aside>

    <div class="sidebar-backdrop" @click="closeOverlays"></div>

    <div class="main-column">
      <header class="topbar">
        <button class="topbar-menu" type="button" @click="drawerOpen = true" aria-label="Open navigation">
          <svg viewBox="0 0 24 24" aria-hidden="true"><path d="M4 6h16M4 12h16M4 18h16" /></svg>
        </button>
        <h1 class="topbar-title">{{ currentTitle }}</h1>
        <div class="topbar-actions">
          <LanguageSwitcher />
          <ProfileMenu
            @show-profile-details="showProfileDetails = true"
            @show-tasks="showTasks = true"
          />
        </div>
      </header>
      <FilterBar />
      <main class="content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount, computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    // --- Layout state (visual shell only) ---
    const route = useRoute()

    // Two refs on purpose: `collapsed` is the persisted desktop preference, while
    // `tabletExpanded` is a transient overlay state for mid-size screens. Keeping them
    // separate means a temporary expand on a tablet never overwrites the desktop choice.
    const collapsed = ref(localStorage.getItem('sidebar-collapsed') === '1')
    const tabletExpanded = ref(false)

    // Mobile drawer
    const drawerOpen = ref(false)

    const isMobile = ref(false) // < 768px: off-canvas drawer
    const isNarrow = ref(false) // < 1280px: tablet range when not mobile
    const isTablet = computed(() => isNarrow.value && !isMobile.value)

    // Effective icons-only state: tablets are icons-only unless temporarily expanded;
    // mobile drawer always shows labels; desktop follows the persisted preference.
    const isIconsOnly = computed(() => {
      if (isMobile.value) return false
      return isTablet.value ? !tabletExpanded.value : collapsed.value
    })

    const toggleCollapsed = () => {
      if (isTablet.value) {
        tabletExpanded.value = !tabletExpanded.value // transient: not persisted
      } else {
        collapsed.value = !collapsed.value
        localStorage.setItem('sidebar-collapsed', collapsed.value ? '1' : '0')
      }
    }

    const closeOverlays = () => {
      drawerOpen.value = false
      tabletExpanded.value = false
    }

    // Closed on every navigation so neither the drawer nor the overlay covers the new page.
    watch(() => route.fullPath, closeOverlays)
    watch(isTablet, (v) => { if (!v) tabletExpanded.value = false })

    const mqMobile = window.matchMedia('(max-width: 767px)')
    const mqNarrow = window.matchMedia('(max-width: 1279px)')
    const syncMq = () => {
      isMobile.value = mqMobile.matches
      isNarrow.value = mqNarrow.matches
    }
    const onKey = (e) => { if (e.key === 'Escape') closeOverlays() }
    onMounted(() => {
      syncMq()
      mqMobile.addEventListener('change', syncMq)
      mqNarrow.addEventListener('change', syncMq)
      window.addEventListener('keydown', onKey)
    })
    onBeforeUnmount(() => {
      mqMobile.removeEventListener('change', syncMq)
      mqNarrow.removeEventListener('change', syncMq)
      window.removeEventListener('keydown', onKey)
    })

    // Icons are static developer-authored SVG markup (never user data), so v-html is safe.
    const navItems = computed(() => [
      { to: '/', label: t('nav.overview'), exact: true, icon: '<rect x="3" y="3" width="7" height="9" rx="1"/><rect x="14" y="3" width="7" height="5" rx="1"/><rect x="14" y="12" width="7" height="9" rx="1"/><rect x="3" y="16" width="7" height="5" rx="1"/>' },
      { to: '/inventory', label: t('nav.inventory'), icon: '<path d="M21 8l-9-5-9 5v8l9 5 9-5z"/><path d="M3 8l9 5 9-5M12 13v8"/>' },
      { to: '/orders', label: t('nav.orders'), icon: '<path d="M9 6h11M9 12h11M9 18h11"/><circle cx="4.5" cy="6" r="1"/><circle cx="4.5" cy="12" r="1"/><circle cx="4.5" cy="18" r="1"/>' },
      { to: '/spending', label: t('nav.finance'), icon: '<rect x="2" y="6" width="20" height="12" rx="2"/><circle cx="12" cy="12" r="3"/>' },
      { to: '/demand', label: t('nav.demandForecast'), icon: '<path d="M3 17l6-6 4 4 8-8"/><path d="M14 7h7v7"/>' },
      { to: '/reports', label: t('nav.reports'), icon: '<path d="M14 3H6a2 2 0 00-2 2v14a2 2 0 002 2h12a2 2 0 002-2V9z"/><path d="M14 3v6h6M8 13h8M8 17h5"/>' }
    ])

    // Top bar title comes from the nav item matching the current route.
    const currentTitle = computed(() => {
      const match = navItems.value.find(i =>
        i.exact ? route.path === i.to : route.path === i.to || route.path.startsWith(i.to + '/')
      )
      return match ? match.label : ''
    })

    onMounted(loadTasks)

    return {
      t,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask,
      isIconsOnly,
      isTablet,
      tabletExpanded,
      toggleCollapsed,
      closeOverlays,
      drawerOpen,
      isMobile,
      navItems,
      currentTitle
    }
  }
}
</script>

<style>
:root {
  /* Spacing (4px base) */
  --space-1: 0.25rem;   /*  4px */
  --space-2: 0.5rem;    /*  8px */
  --space-3: 0.75rem;   /* 12px */
  --space-4: 1rem;      /* 16px */
  --space-5: 1.25rem;   /* 20px */
  --space-6: 1.5rem;    /* 24px */
  --space-8: 2rem;      /* 32px */
  --space-10: 2.5rem;   /* 40px */
  --space-12: 3rem;     /* 48px */

  /* Typography */
  --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, Consolas, "Liberation Mono", monospace;
  --text-xs: 0.75rem;     /* 12px - labels, badges */
  --text-sm: 0.875rem;    /* 14px - body, tables */
  --text-base: 1rem;      /* 16px */
  --text-lg: 1.125rem;    /* 18px - card titles */
  --text-xl: 1.5rem;      /* 24px - page titles */
  --text-2xl: 1.875rem;   /* 30px - stat values */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --weight-medium: 500;
  --weight-semibold: 600;
  --weight-bold: 700;

  /* Radii */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-full: 999px;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
  --shadow-md: 0 4px 6px -1px rgba(15, 23, 42, 0.08), 0 2px 4px -2px rgba(15, 23, 42, 0.05);
  --shadow-lg: 0 10px 15px -3px rgba(15, 23, 42, 0.1), 0 4px 6px -4px rgba(15, 23, 42, 0.05);

  /* Layout */
  --sidebar-width: 240px;
  --sidebar-collapsed: 64px;
  --topbar-height: 56px;
  --content-max: 1400px;
  /* Fluid: 16px on phones, growing to 32px; --gap-fluid drives grid gaps */
  --content-padding: clamp(1rem, 0.5rem + 2.5vw, 2rem);
  --gap-fluid: clamp(0.75rem, 0.5rem + 1vw, 1.5rem);

  /* Layering: FilterBar 90 < top bar 100 < backdrop 150 < sidebar 200.
     Dropdowns (1000) and modals (1000/2000) must stay above the whole shell. */
  --z-topbar: 100;
  --z-sidebar: 200;
  --z-backdrop: 150;

  /* Color roles - REMAP to the app's brand */
  --color-bg: #f8fafc;              /* page background */
  --color-surface: #ffffff;         /* cards, top bar */
  --color-surface-muted: #f1f5f9;   /* table headers, hover */
  --color-border: #e2e8f0;
  --color-text: #0f172a;
  --color-text-secondary: #334155;
  --color-text-muted: #64748b;

  --color-accent: #2563eb;
  --color-accent-hover: #1d4ed8;
  --color-accent-soft: #eff6ff;
  --color-focus: rgba(37, 99, 235, 0.35);

  /* Sidebar (dark variant; for a light sidebar use surface/border/text) */
  --sidebar-bg: #0f172a;
  --sidebar-text: #cbd5e1;
  --sidebar-text-muted: #64748b;
  --sidebar-hover-bg: rgba(255, 255, 255, 0.06);
  --sidebar-active-bg: rgba(37, 99, 235, 0.16);
  --sidebar-active-text: #ffffff;
  --sidebar-border: rgba(255, 255, 255, 0.08);

  /* Status */
  --color-success: #16a34a;
  --color-success-soft: #dcfce7;
  --color-info: #2563eb;
  --color-info-soft: #dbeafe;
  --color-warning: #ca8a04;
  --color-warning-soft: #fef9c3;
  --color-danger: #dc2626;
  --color-danger-soft: #fee2e2;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', var(--font-sans);
  background: var(--color-bg);
  color: var(--color-text-secondary);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

:where(a, button, select, input):focus-visible {
  outline: 2px solid var(--color-accent);
  outline-offset: 2px;
}

/* ---------- App shell ---------- */
.app-shell {
  display: grid;
  grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
  min-height: 100vh;
  background: var(--color-bg);
  transition: grid-template-columns 0.2s ease;
}

.app-shell.is-icons-only {
  grid-template-columns: var(--sidebar-collapsed) minmax(0, 1fr);
}

.sidebar {
  /* Grid item stretches the full grid row (no fixed height), so the dark column
     always runs the whole page. The inner wrapper is what sticks to the viewport. */
  align-self: stretch;
  background: var(--sidebar-bg);
  color: var(--sidebar-text);
  border-right: 1px solid var(--sidebar-border);
  z-index: var(--z-sidebar);
  width: var(--sidebar-width);
  transition: width 0.2s ease;
}

/* Overflow must stay visible on the aside, otherwise it becomes the scroll
   container and the sticky inner wrapper would never stick. */
.sidebar-inner {
  position: sticky;
  top: 0;
  height: 100vh;
  height: 100dvh;
  display: flex;
  flex-direction: column;
  overflow-x: hidden;
  overflow-y: auto;
}

.is-icons-only .sidebar {
  width: var(--sidebar-collapsed);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: var(--topbar-height);
  flex: none;
  padding: 0 var(--space-4);
  border-bottom: 1px solid var(--sidebar-border);
}

.brand-mark {
  flex: none;
  width: 32px;
  height: 32px;
  border-radius: var(--radius-md);
  display: grid;
  place-items: center;
  background: var(--color-accent);
  color: #fff;
  font-weight: var(--weight-bold);
}

.brand-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.brand-name {
  color: #fff;
  font-weight: var(--weight-semibold);
  font-size: var(--text-sm);
  white-space: nowrap;
}

.brand-sub {
  color: var(--sidebar-text-muted);
  font-size: var(--text-xs);
  white-space: nowrap;
}

.sidebar-nav {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
  padding: var(--space-4) var(--space-3);
  overflow-y: auto;
}

.nav-item {
  position: relative;
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--sidebar-text);
  text-decoration: none;
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  white-space: nowrap;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.nav-item:hover {
  background: var(--sidebar-hover-bg);
  color: #fff;
}

.nav-item.is-active {
  background: var(--sidebar-active-bg);
  color: var(--sidebar-active-text);
}

/* 3px accent indicator sits on the sidebar edge (nav padding is --space-3) */
.nav-item.is-active::before {
  content: "";
  position: absolute;
  left: calc(-1 * var(--space-3));
  top: 6px;
  bottom: 6px;
  width: 3px;
  border-radius: 0 3px 3px 0;
  background: var(--color-accent);
}

.nav-icon {
  flex: none;
  width: 20px;
  height: 20px;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.75;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.is-icons-only .brand-text,
.is-icons-only .nav-label {
  display: none;
}

.is-icons-only .nav-item {
  justify-content: center;
}

.is-icons-only .sidebar-brand {
  justify-content: center;
  padding: 0;
}

.is-icons-only .sidebar-collapse svg {
  transform: rotate(180deg);
}

.sidebar-collapse {
  flex: none;
  margin: var(--space-3);
  padding: var(--space-2);
  background: transparent;
  border: 1px solid var(--sidebar-border);
  border-radius: var(--radius-md);
  color: var(--sidebar-text);
  cursor: pointer;
}

.sidebar-collapse:hover {
  background: var(--sidebar-hover-bg);
  color: #fff;
}

.sidebar-collapse svg {
  width: 16px;
  height: 16px;
  fill: none;
  stroke: currentColor;
  stroke-width: 2;
  display: block;
  margin: 0 auto;
}

.main-column {
  min-width: 0;
  display: flex;
  flex-direction: column;
}

/* Layering: FilterBar (90) < top bar (100) < backdrop (150) < sidebar (200); dropdowns/modals are >= 1000 */
.topbar {
  position: sticky;
  top: 0;
  z-index: var(--z-topbar);
  display: flex;
  align-items: center;
  gap: var(--space-4);
  height: var(--topbar-height);
  padding: 0 var(--content-padding);
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}

.topbar-title {
  margin: 0;
  font-size: var(--text-lg);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
}

.topbar-actions {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: var(--space-3);
}

.topbar-menu {
  display: none;
}

.content {
  flex: 1;
  width: 100%;
  max-width: var(--content-max);
  margin: 0 auto;
  padding: var(--space-6) var(--content-padding) var(--space-12);
}

.sidebar-backdrop {
  display: none;
}

/* Tablet (768-1279px): icons-only grid column; expanding overlays the content instead of reflowing.
   The sidebar keeps its 64px grid cell but widens past it, above the content (z-index 200)
   with a backdrop (150) and shadow. */
@media (min-width: 768px) and (max-width: 1279px) {
  /* Grid column stays 64px regardless of the transient expand */
  .app-shell,
  .app-shell.is-icons-only {
    grid-template-columns: var(--sidebar-collapsed) minmax(0, 1fr);
  }

  .is-tablet-expanded .sidebar {
    width: var(--sidebar-width);
    box-shadow: var(--shadow-lg);
  }

  .is-tablet-expanded .sidebar-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.45);
    z-index: var(--z-backdrop);
  }
}

@media (prefers-reduced-motion: reduce) {
  .app-shell,
  .sidebar,
  .sidebar-backdrop {
    transition: none;
  }
}

/* Mobile (<768px): the sidebar becomes an off-canvas drawer */
@media (max-width: 767px) {
  .app-shell,
  .app-shell.is-icons-only {
    grid-template-columns: minmax(0, 1fr);
  }

  .sidebar,
  .is-icons-only .sidebar {
    position: fixed;
    inset: 0 auto 0 0;
    height: 100vh;
    height: 100dvh;
    width: var(--sidebar-width);
    transform: translateX(-100%);
    transition: transform 0.2s ease;
  }

  .is-drawer-open .sidebar {
    transform: translateX(0);
  }

  .sidebar-collapse {
    display: none;
  }

  /* The fixed aside already has the viewport height */
  .sidebar-inner {
    height: 100%;
  }

  .sidebar-backdrop {
    display: block;
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.45);
    z-index: var(--z-backdrop);
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.2s;
  }

  .is-drawer-open .sidebar-backdrop {
    opacity: 1;
    pointer-events: auto;
  }

  .topbar-menu {
    display: inline-flex;
    padding: var(--space-2);
    background: none;
    border: 0;
    cursor: pointer;
    color: var(--color-text);
  }

  .topbar-menu svg {
    width: 22px;
    height: 22px;
    fill: none;
    stroke: currentColor;
    stroke-width: 2;
  }

  /* Keep the top bar on one line at 375px: ellipsis title, tighter gaps */
  .topbar {
    gap: var(--space-2);
  }

  .topbar-title {
    min-width: 0;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .topbar-actions {
    flex: none;
    gap: var(--space-2);
  }
}

/* ---------- Page header ---------- */
.page-header {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--space-4);
  margin-bottom: var(--space-6);
}

.page-header h2 {
  margin: 0;
  font-size: clamp(1.25rem, 1rem + 1vw, 1.5rem);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
  letter-spacing: -0.01em;
}

.page-header p {
  margin: var(--space-1) 0 0;
  color: var(--color-text-muted);
  font-size: var(--text-sm);
}

/* ---------- Stat tiles ---------- */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr));
  gap: var(--gap-fluid);
  margin-bottom: var(--space-6);
}

.stat-card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  padding: var(--space-5) var(--space-6);
  transition: box-shadow 0.2s ease, border-color 0.2s ease;
}

.stat-card:hover {
  border-color: #cbd5e1;
  box-shadow: var(--shadow-md);
}

.stat-label {
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  color: var(--color-text-muted);
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.stat-value {
  margin-top: var(--space-2);
  font-size: clamp(1.375rem, 1.1rem + 1vw, 1.875rem);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
  letter-spacing: -0.02em;
}

.stat-card.warning .stat-value { color: var(--color-warning); }
.stat-card.success .stat-value { color: var(--color-success); }
.stat-card.danger .stat-value { color: var(--color-danger); }
.stat-card.info .stat-value { color: var(--color-info); }

/* ---------- Card ---------- */
.card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-sm);
  padding: var(--space-6);
  margin-bottom: var(--space-6);
  min-width: 0;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--space-3);
  margin-bottom: var(--space-4);
}

.card-title {
  margin: 0;
  font-size: var(--text-lg);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
}

/* ---------- Table ---------- */
/* Tables live inside cards, so the container only scrolls; the card supplies the border */
.table-container {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  max-width: 100%;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: var(--text-sm);
}

thead {
  background: var(--color-surface-muted);
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

th {
  text-align: left;
  padding: var(--space-3) var(--space-4);
  color: var(--color-text-muted);
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

td {
  padding: var(--space-3) var(--space-4);
  border-top: 1px solid var(--color-surface-muted);
  color: var(--color-text-secondary);
  font-size: var(--text-sm);
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: var(--color-bg);
}

/* ---------- Badge ---------- */
.badge {
  display: inline-flex;
  align-items: center;
  padding: 2px var(--space-2);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  font-weight: var(--weight-semibold);
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success,
.badge.increasing { background: var(--color-success-soft); color: #166534; }
.badge.warning,
.badge.medium { background: var(--color-warning-soft); color: #854d0e; }
.badge.danger,
.badge.decreasing,
.badge.high { background: var(--color-danger-soft); color: #991b1b; }
.badge.info,
.badge.low { background: var(--color-info-soft); color: #1e40af; }
.badge.stable { background: #e0e7ff; color: #3730a3; }

/* ---------- Buttons ---------- */
.btn {
  display: inline-flex;
  align-items: center;
  gap: var(--space-2);
  padding: var(--space-2) var(--space-4);
  border-radius: var(--radius-md);
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  font-family: inherit;
  border: 1px solid transparent;
  cursor: pointer;
}

.btn-primary { background: var(--color-accent); color: #fff; }
.btn-primary:hover { background: var(--color-accent-hover); }
.btn-secondary { background: var(--color-surface); color: var(--color-text); border-color: var(--color-border); }
.btn-secondary:hover { background: var(--color-surface-muted); }

/* ---------- States ---------- */
.loading {
  text-align: center;
  padding: var(--space-12);
  color: var(--color-text-muted);
  font-size: var(--text-sm);
}

.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: var(--space-4);
  border-radius: var(--radius-md);
  margin: var(--space-4) 0;
  font-size: var(--text-sm);
}
</style>
