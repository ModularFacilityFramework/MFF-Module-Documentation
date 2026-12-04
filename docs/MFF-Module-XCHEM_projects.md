# XCHEM: projects and campaigns

State at XCHEM v0.1.18. Needs MFF-core 0.1.227 or later and the Science module (manifest `"requires": ["science"]`). XCHEM is for fragment-screening campaigns; so far they can only be listed, not created.

## Access
- The manifest declares one page, `"pages": [{ "key": "overview", "label": "Overview" }]`, closed by default: it is granted under Setup, Preferences, Access (`docs/MFF-Core_module-access.md`).
- `GET /campaigns` takes `coreApi.requirePage('overview')`; the dashboard tab and menu page carry `pageKey: 'overview'`.
- Which projects' campaigns a user can read is decided separately by project membership (`coreApi.projects.access`). Both are needed.

## Screen
- Core's `coreApi.ui.ProjectTabs` (`rememberAs="xchem.dashboard"`, `moduleId="xchem"`) is at the top of the XCHEM page. XCHEM's own tab (Overview) is shown inside it. See `docs/MFF-Core_module-core-api.md`, "Projects".
- Overview lists the campaigns of the selected project (columns Campaign, Status, Created; sortable). Nothing project-specific is shown until the project selection has loaded.
- Kept per user: the selected project, the XCHEM tab (`xchem.dashboard.tab`) and the sort of the campaign table (`xchem.campaigns.table`).

## Backend
- `GET /api/xchem/campaigns?project_id=N`: needs a logged-in user with the `overview` page. 200 with the project's campaigns (`id, project_id, title, status, created_at`, newest first) when `coreApi.projects.access` gives `can_read`; 403 without the page; 404 `Project not found` when the project cannot be read; 400 without a valid `project_id`; 503 when projects are not available; 500 on an error (a short message; the detail goes to the server log).
- Table `xchem_campaigns` (`backend/db/schema.sql`): `id, project_id, title, status, created_by, created_at`. `project_id` is Science's project id.
- Database credentials come from `coreApi.getModuleConfig()`. XCHEM has no config keys of its own.

## Science project items
`backend/services/projectItems.js` has `registerCampaignItem` and `removeCampaignItem` (item type `campaign`, link `/dashboard?tab=xchem`), following `docs/MFF-Module-Science_projects.md`. No route calls them yet.

## Rule for future create or change routes
Such a route takes `coreApi.requirePage` for its page. The browser lock is only a screen aid: the server must also check `coreApi.projects` (write access; refuse the Project template and archived projects) before creating or changing a campaign, and the forms go inside `coreApi.ui.ProjectTask`.
