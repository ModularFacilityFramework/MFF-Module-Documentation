# Module UI Guide

How core's own pages (`Dashboard.js`, `PreferencesTab.js`, `Layout.js`, etc.) actually look, extracted from the real code — not a design system that was planned in advance, just the conventions that are already consistently there. A module matching these stays visually native instead of looking bolted-on.

There is no CSS framework or component library anywhere in core (no Bootstrap, MUI, Tailwind). Everything is plain inline `style={{...}}` objects, with a couple of small CSS Modules (`AppLayout.module.css`, `Sidebar.module.css`) for the persistent shell only. A module should do the same — inline styles matching the values below, or its own CSS Module — rather than pulling in a UI library, which would clash immediately next to everything else.

## Where a module's content actually renders

The persistent shell (header + sidebar, `Layout.js`) never unmounts between routes. Depending on which slot a module uses (`App_frontend/src/core/moduleSlots.js`):

- **`registerDashboardTab(moduleId, { key, label, component, position, sidebarEntry, pageKey, icon, focus, viewer })`** — embeds as an extra tab inside `Dashboard.js`'s existing tab bar. Your `component` renders *inside* Dashboard's content wrapper, which applies a page padding of 8 px (core v0.1.275; it was 20 px). Don't add your own outer full-page padding/background on top of that — just render your content directly, the same way `UserTab`/`Tickets`/etc. do.
  - **Add `sidebarEntry: true` if you also want a direct left-sidebar button that jumps straight to this tab** (tab bar and all) — no second component, no second route. This is almost certainly what you want if your instinct was to reach for `registerMenuPage` just to get a sidebar entry: use this instead, and your content stays inside Dashboard's shared tab bar, where users already expect to find every module. In the sidebar only the entry that is actually open is highlighted (blue): a `sidebarEntry` shortcut is highlighted only while its own dashboard tab is the one shown, the plain "Dashboard" button only when none of those shortcut tabs is selected, and a `registerMenuPage` button only on its own path. Previously every `sidebarEntry` shortcut lit up together whenever the Dashboard was open. No module change is needed.
  - A module whose menu page is listed under another module (`underModule`, below) has no tab in the bar for users who see that module (core v0.1.240).
- **`registerMenuPage(moduleId, { key, label, path, component, fullscreen, pageKey, onSelect, underModule, icon, focus, viewer })`** — its own route, reached via the left sidebar, but **never renders inside Dashboard or its tab bar at all** — a genuinely separate page. Use this only when your content really doesn't belong alongside Setup/Support/other modules' tabs (e.g. you need a fundamentally different layout, or `fullscreen: true`). If you're unsure which to pick, pick `registerDashboardTab` with `sidebarEntry: true` — that's the default a module should reach for, not this.
  - **`onSelect` (optional, core v0.1.237): act on a click on the menu entry**, for example to open something in a new browser tab while your page shows in the app. It gets no arguments. The sidebar calls it inside the click, before navigating, so `window.open()` in it still counts as the user's own action. Open the window before any `await`; for an address that must be fetched first, open a blank window at once and set its address later (`window.open` with `noopener` returns `null`). It is called on every click on that button, also when the page is already open (the page is not remounted, but the browser history gets one more entry). It is not called by a reload, a typed address, a bookmark, back/forward or a navigation made in code, and Dashboard tabs do not have it. Core does not wait for it and ignores what it returns; a throw or a rejected promise is logged in the browser console and the page still opens. Anything but a function makes `registerMenuPage` throw. It is also called while a developer uses "view as" (requests that change something are still refused). Detect it with `coreApi.menuPageOnSelect === true`; an older core accepts `onSelect` and never calls it.
  - **`underModule` (optional, core v0.1.239): list your module under another module's menu entry**, e.g. `underModule: 'mx'`. The entry is listed indented, directly below that module's entry in the left sidebar (below its first one, if it has several); several entries under the same module are in alphabetical order. It stays an ordinary entry, in its usual alphabetical place, when that module is not installed, the user has no access to it, or it has no left-menu entry (neither a menu page nor a `sidebarEntry` dashboard tab). So don't add `requires` for this. **While your entry is listed under that module, your module is nowhere at top level** (core v0.1.240): your Dashboard tabs are not in the tab bar and your `sidebarEntry` shortcuts are not in the menu, so your menu page must offer everything your tabs did. A menu page of yours registered without `underModule` stays an ordinary entry. A link to one of your tabs (`/dashboard?tab=<key>`: an old bookmark, a notification) opens your menu page (the first of yours listed under that module), keeping other query parameters and the `#` part; a remembered Dashboard tab never leaves the Dashboard (the first tab is shown and the saved choice is kept). When the user does not see the other module, nothing changes: you keep your tabs and your ordinary entry. Access, your page's path and its saved page state stay as they are, and access to one module gives nothing on the other. One level only: a module that uses `underModule` cannot have other modules under it, not even under its `sidebarEntry` shortcut (they are then ordinary entries), and naming your own module does nothing. The group does not collapse. It is an option of `registerMenuPage` only, not of `registerDashboardTab`, and not a manifest field. Anything but a non-empty string makes `registerMenuPage` throw. Detect it with `coreApi.menuUnderModule === true`; an older core accepts `underModule` and lists an ordinary entry.

### Restricting a tab/page to specific roles/groups/users

Pass **`pageKey`** (one of the keys your own `module.manifest.json` `"pages"` list declares — see `docs/MFF-Core_module-access.md`) and core hides the tab/sidebar entry/route entirely from anyone not granted that page, the same way an inactive whole module has no tab/route at all for anyone. Note this starts locked down, not open: a declared page with no grant configured yet defaults to developer/administrator only, so it's normal for a brand-new page to be invisible to everyone else until an admin actually grants it to other roles/groups/users at Setup → Preferences → 🔐 Access. This is done in core (`Dashboard.js`/`Sidebar.js`/`App.js` checking `isPageAllowed()` from `moduleSlots.js` against the per-user `pages` array `GET /api/modules` already returns for your module) rather than inside your own component, because `register(coreApi)` runs once at app startup, before login — your module has no way to know yet which pages this particular user can see, and nothing re-runs `register()` after login/logout to let you decide then. Don't render a "no access" message inside an always-registered tab as a substitute for this — that still leaks the tab's existence to someone who shouldn't see it. Your backend route(s) should still call `coreApi.requirePage(pageKey)` as well — the frontend hiding the tab is a UX nicety, not the actual enforcement.

Either way, you're never responsible for the header or sidebar — only your own content area.

### Where your tab sits in the bar

The Dashboard tabs, and the left-sidebar entries that come after the fixed "Dashboard" entry, are listed **alphabetically by their displayed label** (case-insensitive; a leading emoji is ignored). The one exception is a menu page with `underModule` (above), which is listed under that module's entry. So choose the `label` with that in mind. A module's `position` in `registerDashboardTab` and the admin override `MODULE_<ID>_DASHBOARD_POSITION` no longer affect the order: both are still accepted but ignored, so a module has no need to set either.

### Lists of people

Every list of people a module shows (tables, pickers, exports) is sorted by first name, then last name, case-insensitive, as core's own lists are. Where a username is shown, label the person "First Last (username)". `coreApi.listUsers()` already returns users in that order (`docs/MFF-Core_module-core-api.md`, "`listUsers()`").

### Page state

A module remembers where the user was with `coreApi.usePageState` (`docs/MFF-Core_module-core-api.md`, "`usePageState`"): every page and tab persists its selected tab or sub-tab, selection, filters, search, sort, columns, open and collapsed sections, and unsaved drafts. Test leave, return and reload.

## Theme and layout (core v0.1.275)

This section **wins** over "Color palette" and "Spacing and shape" below where they differ: those were written before v0.1.275 and still show the old hex values and 20 px padding. Modules take colours and sizes from `coreApi.theme` (`docs/MFF-Core_module-core-api.md`, "Theme and layout") and never write hex colours.

- **Header:** 32 px, navy, with the banner as a gold pill (one line, ellipsis, full text on hover; announcements change every 10 seconds).
- **One 30 px row:** the Dashboard's tabs on the left and the project picker on the right. Above a module there are 62 px in total (it was about 145).
- **Page padding:** 8 px, and none around a `viewer: true` page.
- **Left menu:** 172 px, navy, one line per entry, foldable to 48 px. The fold is kept per user (page state `core.menu.folded`). A `registerDashboardTab` / `registerMenuPage` entry can set `icon` (one short text; default the first letter of the label).
- **Focus mode:** a button in the header, or the F key when no field has focus; Esc leaves it. It hides the header, the tab row and the menu, and shows a 3 px brand line and a floating pill. It is kept per user and per module (page state `core.focus`). A page can go into Focus mode only if it registered with `focus: true`; `viewer: true` also turns Focus on.
- **ProjectTabs** is a picker in that row (on a `registerMenuPage` page it has a 30 px row of its own, and in Focus mode it is hidden).
- Feature tests: `coreApi.focusMode === true` and `coreApi.theme` exists. An older core ignores `icon`, `focus` and `viewer`.

## Color palette

Every color below is one already in real, repeated use across core — not invented for this guide.

| Purpose | Color | Used for |
|---|---|---|
| Primary / active state | `#007bff` | Active tab underline, primary buttons (Update), header accents |
| Success / positive | `#28a745` | Install button, satisfied-requirement chips, success messages |
| Danger / destructive | `#dc3545` | Remove/Reset/Log Out buttons, missing-requirement chips, error text |
| Info / secondary action | `#17a2b8` | Download-backup button |
| Neutral / secondary | `#6c757d` | Sync button, neutral secondary actions |
| Warning | `#ffc107` border / `#fff3cd` background / `#856404` text | Config-error banner, "Requirements unknown" chips |
| Panel/table header background | `#f8f9fa` | Table `<thead>`, inactive tab background, sub-tab bar background |
| Card/panel background | `#ffffff` | Content panels sitting on the `#f8f9fa` page |
| Borders | `#ddd`, `#dee2e6`, `#eee` | Table borders, tab bar borders, panel borders (roughly darkest to lightest, in that order) |
| Body text | `#333` | Primary text on light backgrounds |
| Secondary/meta text | `#666` | IDs, secondary column text |
| Muted/disabled text | `#999` | Version numbers, placeholder-ish text |

## Typography

No custom font stack — the browser default. Sizes used consistently:

- **16px, bold-ish via `<h1>`** — the one page-level title (header banner). A module should not need another one of these.
- **14px** — body copy, descriptive paragraph text above a table/section (e.g. `color: '#666', fontSize: '14px'`).
- **12–13px** — the default for almost everything interactive: table cell text, button labels, tab labels.
- **11px** — small/meta text: sidebar nav buttons, status chips, version strings, per-item counters.
- **Bold** (`fontWeight: 'bold'` or `600`) marks the active/selected state (active tab, active sidebar button) — not used for general emphasis.

## Spacing and shape

- **Border radius: `4px`** almost everywhere (buttons, panels, table containers). Small chips/badges use a slightly tighter `3px`. Sidebar nav buttons use `5px`.
- **Table cells: `padding: 12px`.**
- **Buttons: `padding: '4px 10px'`** for compact action buttons (table row actions), `'5px 10px'` to `'6px 14px'` for standalone buttons (Sync, Log Out).
- **Panels/cards: `padding: 20px'`**, `border: '1px solid #dee2e6'`, sitting on a `#f8f9fa` background.
- Buttons in a row get `marginLeft: '6px'` between them, not a flex `gap` — matches the existing pattern, though either reads fine.

## Recurring layout patterns

**Tab bar** (top-level, e.g. Dashboard's Setup/Support/Users tabs):
```js
{ display: 'flex', borderBottom: '1px solid #ddd' }
// each tab:
{
  padding: '15px 25px', cursor: 'pointer',
  backgroundColor: isActive ? '#f8f9fa' : 'transparent',
  borderBottom: isActive ? '2px solid #007bff' : 'none',
  fontWeight: isActive ? 'bold' : 'normal'
}
```

**Sub-tab bar** (e.g. Setup's Preferences/File Upload):
```js
{ display: 'flex', borderBottom: '1px solid #dee2e6', marginBottom: '20px', backgroundColor: '#f8f9fa' }
// each sub-tab:
{
  padding: '10px 20px', cursor: 'pointer',
  backgroundColor: isActive ? '#ffffff' : 'transparent',
  borderBottom: isActive ? '2px solid #007bff' : 'none',
  fontWeight: isActive ? 'bold' : 'normal',
  border: isActive ? '1px solid #dee2e6' : 'none'
}
// content panel below it:
{ backgroundColor: '#ffffff', padding: '20px', border: '1px solid #dee2e6', borderRadius: '0 0 4px 4px' }
```

**Table** (the dominant pattern for any list of things — see `PreferencesTab.js`'s Modules tab):

Tables: every column header with data must offer ascending and descending sort buttons, with natural sorting and the choice saved per user. Use core's coreApi.useSortedRows and coreApi.ui.SortHeader rather than writing your own; see 'Sortable tables' in MFF-Core_module-core-api.md.

```js
// wrapper: { border: '1px solid #ddd', borderRadius: '4px', overflow: 'auto' }
// table: { width: '100%', borderCollapse: 'collapse' }
// thead: { backgroundColor: '#f8f9fa' }
// th/td: { padding: '12px', textAlign: 'left', borderBottom: '1px solid #ddd' }  // #eee for td
```

**Status/requirement chips** (small colored pill, e.g. green="satisfied", red="missing", amber="unknown"):
```js
{
  display: 'inline-block', padding: '2px 6px', margin: '1px 3px 1px 0',
  borderRadius: '3px', fontSize: '11px', color: 'white',
  backgroundColor: '#28a745' /* or #dc3545, or #fff3cd with color: '#856404' for warning */
}
```

**Buttons**, colored by intent, not by position — pick the color for what the action *does*:
```js
{ padding: '4px 10px', color: 'white', border: 'none', borderRadius: '4px', cursor: 'pointer', fontSize: '12px', backgroundColor: /* see palette */ }
```
Green = create/install/positive. Blue = primary/update. Red = destructive (remove/reset/logout). Teal = download/info. Gray = neutral/secondary (sync, refresh).

**Loading/empty states:**
```js
{ textAlign: 'center', padding: '20px' }  // "Loading..." text
// empty state:
{ padding: '20px', color: '#999', fontStyle: 'italic', border: '1px solid #ddd', borderRadius: '4px' }
```

**Error banners:**
```js
{ textAlign: 'center', padding: '20px', color: 'red', backgroundColor: '#ffeeee', borderRadius: '4px', margin: '10px 0' }
```

## What not to bring in

- No CSS-in-JS libraries, no UI component kits — plain inline styles or your own CSS Module, matching the values above.
- No custom fonts/font-loading — the app doesn't set one, don't introduce one.
- No full-page background/padding inside a `registerDashboardTab` component — Dashboard's own wrapper already provides that (8 px since core v0.1.275); adding your own doubles it up visually.
