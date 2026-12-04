# Module UI Guide

How core's own pages (`Dashboard.js`, `PreferencesTab.js`, `Layout.js`, etc.) actually look, extracted from the real code — not a design system that was planned in advance, just the conventions that are already consistently there. A module matching these stays visually native instead of looking bolted-on.

There is no CSS framework or component library anywhere in core (no Bootstrap, MUI, Tailwind). Everything is plain inline `style={{...}}` objects, with a couple of small CSS Modules (`AppLayout.module.css`, `Sidebar.module.css`) for the persistent shell only. A module should do the same — inline styles matching the values below, or its own CSS Module — rather than pulling in a UI library, which would clash immediately next to everything else.

## Where a module's content actually renders

The persistent shell (header + sidebar, `Layout.js`) never unmounts between routes. Depending on which slot a module uses (`App_frontend/src/core/moduleSlots.js`):

- **`registerDashboardTab(moduleId, { key, label, component, position, sidebarEntry, pageKey, icon, focus, viewer })`** — embeds as an extra tab inside `Dashboard.js`'s existing tab bar. Your `component` renders *inside* Dashboard's content wrapper, which applies a page padding of 8 px (core v0.1.275; it was 20 px). Don't add your own outer full-page padding/background on top of that — just render your content directly, the same way `UserTab`/`Tickets`/etc. do.
  - **Add `sidebarEntry: true` if you also want a direct left-sidebar button that jumps straight to this tab** (tab bar and all) — no second component, no second route. This is almost certainly what you want if your instinct was to reach for `registerMenuPage` just to get a sidebar entry: use this instead, and your content stays inside Dashboard's shared tab bar, where users already expect to find every module. In the sidebar only the entry that is actually open is highlighted (blue): a `sidebarEntry` shortcut is highlighted only while its own dashboard tab is the one shown, the plain "Dashboard" button only when none of those shortcut tabs is selected, and a `registerMenuPage` button only on its own path. Previously every `sidebarEntry` shortcut lit up together whenever the Dashboard was open. No module change is needed.
  - A module whose menu page is listed under another module (`underModule`, below) has no permanent tab in the tab bar for users who see that module (core v0.1.240); while its page is open it has a tab of its own in the row.
- **`registerMenuPage(moduleId, { key, label, path, component, fullscreen, pageKey, onSelect, underModule, icon, focus, viewer })`** — its own route, reached via the left sidebar. From core v0.1.312 every menu page is drawn under the Dashboard tab row at its own path, with the module's tab selected; a menu page with no matching tab has a tab of its own only while it is open. It receives the `userData` prop, and its `?query` is its own (core consumes `?tab=` only on `/dashboard`). From core v0.1.313 `fullscreen` does not leave the shell: it means `viewer: true` (no padding, Focus mode). A menu page that matches a tab of its module is the same page as that tab (`docs/MFF-Core_module-core-api.md`, "One module page"). Register one `registerDashboardTab` with `sidebarEntry: true`; add `registerMenuPage` only when something links to your own path, with the same component and label.
  - **`onSelect` (optional, core v0.1.237): act on a click on the menu entry**, for example to open something in a new browser tab while your page shows in the app. It gets no arguments. The sidebar calls it inside the click, before navigating, so `window.open()` in it still counts as the user's own action. Open the window before any `await`; for an address that must be fetched first, open a blank window at once and set its address later (`window.open` with `noopener` returns `null`). It is called on every click on that button, also when the page is already open (the page is not remounted, but the browser history gets one more entry). It is not called by a reload, a typed address, a bookmark, back/forward or a navigation made in code, and Dashboard tabs do not have it. Core does not wait for it and ignores what it returns; a throw or a rejected promise is logged in the browser console and the page still opens. Anything but a function makes `registerMenuPage` throw. It is also called while a developer uses "view as" (requests that change something are still refused). Detect it with `coreApi.menuPageOnSelect === true`; an older core accepts `onSelect` and never calls it.
  - **`underModule` (optional, core v0.1.239): list your module under another module's menu entry**, e.g. `underModule: 'mx'`. The entry is listed indented, directly below that module's entry in the left sidebar (below its first one, if it has several); several entries under the same module are in alphabetical order. It stays an ordinary entry, in its usual alphabetical place, when that module is not installed, the user has no access to it, or it has no left-menu entry (neither a menu page nor a `sidebarEntry` dashboard tab). So don't add `requires` for this. **While your entry is listed under that module, your module has no permanent tab in the tab bar** (core v0.1.240); while its page is open it has a tab of its own in the row. Your Dashboard tabs are not in the tab bar and your `sidebarEntry` shortcuts are not in the menu, so your menu page must offer everything your tabs did. A menu page of yours registered without `underModule` stays an ordinary entry. A link to one of your tabs (`/dashboard?tab=<key>`: an old bookmark, a notification) opens your menu page (the first of yours listed under that module), keeping other query parameters and the `#` part; a remembered Dashboard tab never leaves the Dashboard (the first tab is shown and the saved choice is kept). When the user does not see the other module, nothing changes: you keep your tabs and your ordinary entry. Access, your page's path and its saved page state stay as they are, and access to one module gives nothing on the other. One level only: a module that uses `underModule` cannot have other modules under it, not even under its `sidebarEntry` shortcut (they are then ordinary entries), and naming your own module does nothing. The group does not collapse. It is an option of `registerMenuPage` only, not of `registerDashboardTab`, and not a manifest field. Anything but a non-empty string makes `registerMenuPage` throw. Detect it with `coreApi.menuUnderModule === true`; an older core accepts `underModule` and lists an ordinary entry.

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

Where this section differs from what follows, this section wins. Modules take colours and sizes from `coreApi.theme` (`docs/MFF-Core_module-core-api.md`, "Theme and layout") and never write hex colours.

- **Header:** 32 px, navy, with the banner as a gold pill (one line, ellipsis, full text on hover; announcements change every 10 seconds).
- **One 30 px row:** the Dashboard's tabs on the left and the project picker on the right. Above a module there are 62 px in total (it was about 145).
- **Page padding:** 8 px, and none around a `viewer: true` page.
- **Left menu:** 172 px, navy, one line per entry, foldable to 48 px. The menu has a Fold button; the fold is kept per user (page state `core.menu.folded`). A `registerDashboardTab` / `registerMenuPage` entry can set `icon` (one short text; default the first letter of the label).
- **Focus mode:** a button in the header, or the F key when no field has focus; Esc leaves it. It hides the header, the tab row and the menu, and leaves a 3 px brand-coloured line across the very top and a small dark-navy pill centred at the top (8 px from the edge). The pill shows the module name in bold, the project name after it (dimmed, only if a project is selected) and a gold "Exit" button. Clicking Exit, or pressing Esc, brings the bars back. F turns Focus on and is ignored while typing in a field. The header's Focus button appears only on pages whose module set `focus: true` or `viewer: true`. It is kept per user and per module (page state `core.focus`). A page can go into Focus mode only if it registered with `focus: true`; `viewer: true` also turns Focus on.
- **ProjectTabs** is a picker at the right end of the Dashboard tab row, on a menu page too; in Focus mode it is hidden.
- Feature tests: `coreApi.focusMode === true` and `coreApi.theme` exists. An older core ignores `icon`, `focus` and `viewer`.

## Colours (core v0.1.275)

Core ships **no** shared button, chip or table classes, only CSS variables (`App_frontend/src/core/styles/theme.css`). **No hex colours in modules.** The same variable names are redefined for dark mode (`:root[data-theme="dark"]`), so a module that uses the variables gets dark mode for free; hex colours do not. In JavaScript (canvas, inline styles), `coreApi.theme.color` gives the same values (`MFF-Core_module-core-api.md`, "Theme and layout").

| Purpose | Variable | Used for |
|---|---|---|
| Primary button | background `var(--brand)`, text `var(--on-chrome)` (white); hover `var(--brand-light)`, pressed `var(--brand-dark)` | The main action |
| Danger / delete | `var(--danger)` | Delete buttons and error text **only**, never warnings |
| Secondary button | transparent, 1 px `var(--line)` border, text `var(--ink)`; hover `var(--surface-hover)` | Other actions |
| Link | `var(--brand)` | Links |
| Focus ring | 2 px `var(--brand-light)`, offset 1 px | Core sets it globally for `:focus-visible` |
| Info chip | `var(--info)` | Information badges |
| Status chips | `var(--status-ok)` (green), `var(--status-warn)` (amber), `var(--status-danger)` (red) | Separate from the brand colours |
| Highlight | `var(--accent)`, text on it `var(--on-accent)` | Highlights, the active icon, the banner |
| Page and card background | `var(--surface)`; alternative panels `var(--surface-alt)` | |
| Text | `var(--ink)`; secondary text `var(--ink-muted)` | |
| Lines | `var(--line)` | Borders and separators |
| Chrome (header, left menu) | background `var(--chrome)`, text `var(--on-chrome)`, muted text `var(--on-chrome-muted)`, hover `var(--chrome-hover)`, lines `var(--chrome-line)` | Core's own bars |

## Typography

No custom font stack — the browser default. Sizes used consistently:

- **16px, bold-ish via `<h1>`** — the one page-level title (header banner). A module should not need another one of these.
- **14px** — body copy, descriptive paragraph text above a table/section (e.g. `color: 'var(--ink-muted)', fontSize: '14px'`).
- **12–13px** — the default for almost everything interactive: table cell text, button labels, tab labels.
- **11px** — small/meta text: sidebar nav buttons, status chips, version strings, per-item counters.
- **Bold** (`fontWeight: 'bold'` or `600`) marks the active/selected state (active tab, active sidebar button) — not used for general emphasis.

## Spacing and shape

- **Border radius: `4px`** almost everywhere (buttons, panels, table containers). Small chips/badges use a slightly tighter `3px`. Sidebar nav buttons use `5px`.
- **Table cells: `padding: 12px`.**
- **Buttons: `padding: '4px 10px'`** for compact action buttons (table row actions), `'5px 10px'` to `'6px 14px'` for standalone buttons (Sync, Log Out).
- **Panels/cards:** `padding: 20px`, `border: '1px solid var(--line)'`, on `var(--surface)` (alternative panels `var(--surface-alt)`).
- Buttons in a row get `marginLeft: '6px'` between them, not a flex `gap` — matches the existing pattern, though either reads fine.

## Recurring layout patterns

The page has **no title**: the tab already names it, so no big `h1` or `h2` page headings. Content starts right under the 62 px of bars (header 32 px plus tab row 30 px). The page padding is `var(--page-padding)`, 8 px (0 around a viewer).

**Tab** (in the 30 px row, 13 px text): text `var(--ink)`, hover background `var(--surface-hover)`. The **active** tab has a 2 px bottom border `var(--brand)`, background `var(--surface)`, text `var(--brand)` and weight 600. The row has background `var(--surface-alt)` and a 1 px `var(--line)` bottom border.

**Sub-tabs** inside a module: core has not set separate values for them; use the same rules as the tab above.

**Table** (core has no table class): header background `var(--surface-alt)`, row separators 1 px `var(--line)`, row hover `var(--surface-hover)`, text `var(--ink)`, secondary text `var(--ink-muted)`. Every column header with data must offer ascending and descending sort buttons, with natural sorting and the choice saved per user: use `coreApi.useSortedRows` and `coreApi.ui.SortHeader` (see "Sortable tables" in `docs/MFF-Core_module-core-api.md`).

**Status chips**: a small coloured pill (`border-radius: 3px`, 11 px) with the background `var(--status-ok)`, `var(--status-warn)` or `var(--status-danger)`; an info chip uses `var(--info)`.

**Buttons**, by what the action does: primary and danger as in the table under "Colours". Compact row buttons use `padding: 4px 10px`, 12 px text, `border-radius: 4px`.

**Loading and empty states**: a centred "Loading..." with `padding: 20px`; an empty state with `padding: 20px`, text `var(--ink-muted)`, italic, border 1 px `var(--line)`, `border-radius: 4px`.

**Error text** uses `var(--danger)` (and only errors do).

## What not to bring in

- No CSS-in-JS libraries, no UI component kits — plain inline styles or your own CSS Module, matching the values above.
- No custom fonts/font-loading — the app doesn't set one, don't introduce one.
- No full-page background/padding inside a `registerDashboardTab` component — Dashboard's own wrapper already provides that (8 px since core v0.1.275); adding your own doubles it up visually.
