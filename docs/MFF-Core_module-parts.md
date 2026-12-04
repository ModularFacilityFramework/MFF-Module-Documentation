# A module inside another module (`parent`, `hostsParts`)

Core v0.1.283 or later. A module whose manifest says `"parent": "<module id>"` is a **part** of that module: for
example `crystaleye` in `mx`. It stays a module of its own, with its own repository, version, database, Update, Remove
and access grants. `parent` only decides where it is shown, and that it cannot be installed without its parent. It is
not `requires`, and gives no right to call the parent.

### What the user sees

- The parent's page gets a row of sub-tabs: the parent's own content first, then one for each page or tab of its parts,
  in alphabetical order. The chosen sub-tab is kept per user.
- A part's tab and menu page with the **same label** are one sub-tab (the tab's page is shown, with the `viewer` and
  `focus` settings of either). Different labels give two sub-tabs.
- In the left menu a part's entry is indented under the parent's entry and opens inside the parent's page. A hosted
  part has no Dashboard tab of its own. Its old addresses lead to the new place.
- A menu page registered with `fullscreen` is put inside the parent too, as a viewer sub-tab (no padding, Focus
  mode) (core v0.1.313).

### Access

Access is per module, as before; a part's access does not depend on the parent's. A user who has the part but not the
parent (or when the parent has no page to show it on) sees the part as an ordinary module, with its own tab or menu
entry. `GET /api/modules` gives each module its `parent`.

### `hostsParts`: which of the parent's pages shows the parts

Optional. `registerDashboardTab(id, { ..., hostsParts: true })` or `registerMenuPage(id, { ..., hostsParts: true })`.
A parent has **one** hosting page:

1. a dashboard tab with `hostsParts: true`;
2. otherwise, if no menu page has it, the parent's first dashboard tab;
3. otherwise a menu page with `hostsParts: true`, or else the first menu page.

From core v0.1.312, when a parent's `hostsParts` menu page matches one of its tabs, the two are one page and the parts are hosted on the tab (`MFF-Core_module-core-api.md`, "One module page").

So a menu page flagged `hostsParts` wins over an unflagged dashboard tab that it does not match. If both are flagged, the dashboard tab is
used. A parent with a single page needs nothing.

### Install, Update, Remove

- One level only: a part cannot have parts.
- Install is refused with one of these messages:
  - `'<id>' installs into the module '<parent>', which is not installed. Install '<parent>' first, then retry.`
  - `'<id>' cannot install into '<parent>': '<parent>' is itself a part of '<other>', and a part cannot have parts of its own.`
  - `'<id>' cannot become a part of '<parent>': other modules (<ids>) are parts of it.`
- Update makes the same check on the new manifest; a single Update answers `Pulled '<id>', but <message>`, and Update
  all marks that module as failed with the message.
- Update all updates parents before their parts.
- A parent cannot be removed while a part is installed. Remove the parts first:
  `'<id>' cannot be removed - the following installed module(s) depend on it: '<part>' (<label>). Remove those first, one at a time, then retry removing '<id>'.`
