# CrystalEye module: projects

Module `crystaleye`. Needs core v0.1.227 or later and `"requires": ["science"]`. A plate is linked to a Science project (see "Plate links"). Not deployed.

## Page
- `coreApi.ui.ProjectTabs` (`rememberAs="crystaleye.dashboard"`, `moduleId="crystaleye"`) is at the top, with the module's sub-tabs (Plates, called Overview before v0.1.26; staff also see Setup, then Page Access) below it. The chosen project and sub-tab are kept per user.
- The Plates tab shows the plates of the chosen project (see `MFF-Module-Crystaleye_views.md`). Nothing project-specific shows until the tabs are ready. Page Access is not per project.
- Page Access is applied by the server as well as by the screen (module 0.1.40): the plate routes (`/plates`, `/view/*`) need the Plates tab (page key `overview`). Facility staff (`developer`, `administrator`, `facility_manager`, `facility_staff`) always pass; anyone else needs a role ticked for it. `PUT /setup/scoring` needs one of the staff roles, and the tools still decide who may save (`backend/services/pageAccess.js`).
- With an older core the page says "Project tabs need core v0.1.227 or later."
- There are no create forms yet. When there are, they go inside `coreApi.ui.ProjectTask` and follow `selection.canCreate`.

## Menu

CrystalEye registers its left-menu entry with `underModule: 'mx'`. The module does not require MX.

With core v0.1.240 or later:
- A user who sees MX reaches CrystalEye through the entry directly below MX (`/crystaleye`). CrystalEye then has no Dashboard tab and no sidebar shortcut for its tab.
- A link to `/dashboard?tab=crystaleye` (such as a notification link) opens `/crystaleye` and keeps the other query parameters. A remembered Dashboard tab does not redirect.
- A user who does not see MX keeps the Dashboard tab and an ordinary menu entry.

The exact rules for `underModule` are in MFF-Core_module-ui-guide.md.

## Plate links (v0.1.14, list routes from v0.1.15, not deployed)
Which MFF project a crystallisation plate belongs to is kept in the module's table `crystaleye_plate_links`: one row per plate barcode, so one project at a time. The plates themselves stay in RockMaker/RockImager. The project's plate list in CrystalEye shows the linked plates. In the Project template a person sees only the plates they linked, unless they own it or are an administrator or developer. For who sees a plate's details (v0.1.26), see "Who sees a plate's details" in `MFF-Module-Crystaleye_views.md`.

Columns: `barcode`, `rockmaker_plate_id`, `project_id` (MFF project id, not the P-0001 number), `source` (`folder` | `plate` | `mx_request`), `source_ref` (folder: `"<RockMaker TreeNode.ID>:<readable path>"`; mx_request: MX's request id), `linked_by` (MFF user id; empty when a desktop tool wrote the row), `linked_by_name`, `linked_at`, `removed_at`, `removed_by_name`. Times are UTC. Rows are never deleted. The CrystalEye desktop tools are to write the same table through Nucleo (not built). Their writes do not update Science's project item list; how else they differ from MFF's own: see the internal notes.

**Which link replaces which:** a folder link (bulk) never replaces a plate or mx_request link to another project. A plate link (by hand) replaces any link to another project. An mx_request link replaces folder and plate links, never another request's.

**Routes for facility staff** (`developer`, `administrator`, `facility_manager`, `facility_staff`), who also need write access to the target project and to the project a plate is moved or removed from:
- `GET /crystaleye/plate-links?projectId=&source=`
- `POST /crystaleye/plate-links` `{projectId, source: "folder"|"plate", folder: {id, path} (folder only), plates: [{barcode, rockmakerPlateId?}]}`, at most 500 plates
- `DELETE /crystaleye/plate-links/:barcode`
- Further staff routes for the web setup screen: see "Plate links setup screen (web)".

Links to archived projects and to the Project template are refused.

**Routes for the MX module only** (MX's tab is named "Register plate for imaging"; MX lists `crystaleye` in `"requires"` and uses `coreApi.callModule`; MX decides who may fulfil a request):
- `POST /external/plate-links` `{requestId, projectId, requesterUserId, plates: [{barcode, rockmakerPlateId?}]}`, at most 100 plates. The requester must be able to write in the project; the calling user is recorded as `linked_by`.
- `GET /external/plate-links?requestId=`
- `DELETE /external/plate-links/:barcode?requestId=` (only the link that request made)

Answers: `{linked: [barcode], skipped: [{barcode, reason, projectId}], itemsNotUpdated}`. Reasons: `linked_individually`, `in_another_request`, `no_write_access_to_current_project`.

## Plate links setup screen (web) (v0.1.20, not deployed)
CrystalEye module, "Setup" tab, page "Plate links". Shown to facility staff (`developer`, `administrator`, `facility_manager`, `facility_staff`). It does not follow the project tabs at the top.

From v0.1.26 the folders and plates are read live from RockMaker. A user whom CrystalEye's tools do not count as staff is listed their own plates only (staff: see "Who sees a plate's details" in `MFF-Module-Crystaleye_views.md`). If RockMaker cannot be read, linked plates are still shown.

- Left: the RockMaker folder tree with a search box. Each folder shows its number of plates (subfolders included) and its project(s): "P-0007", "P-0007 (2 of 3)" or "2 projects".
- Right: the plates of the chosen folder and its subfolders (all plates when none is chosen), searchable over every column and sortable: barcode, name, owner, folder, created, MFF project, how linked ("Folder", "This plate", "MX request"). At most 1000 rows are drawn; search or choose a folder to see the rest.
- Bottom: a searchable, sortable list of the projects that take plates (writable by you, not archived, not the Project template) and the buttons "Link folder", "Link selected plates", "Unlink". The last two act only on ticked plates that are in the table. The screen asks for confirmation before a folder link, before moving plates from another project and before unlinking.
- Kept per user: chosen folder, open folders, the three searches, ticked plates, chosen project, and the sort of both tables.
- Dates are shown `dd/MM/yyyy` through core's `coreApi.dates` (core 0.1.247 or later); on an older core the screen leaves dates blank and says so.

Routes (staff):
- `GET /crystaleye/setup/plate-links` -> `{ folders:[{id,parentId,name,path}], plates:[{barcode,rockmakerPlateId,name,ownerName,folderId,folderPath,createdAt,link|null}], listedAt, listError, seesAllPlates, projects:[{id,number,title,ownerLabel,takesPlates}] }`. From v0.1.26: `listedAt` is the time RockMaker was read for this answer (an API value, ISO 8601 UTC). It is null when RockMaker could not be read, and `listError` `{error, reason}` then says why; `listError` is null otherwise. `listedAt` can also be null if the tools' answer carries no read time. `seesAllPlates` is true only when the list was read and CrystalEye's tools count the caller as staff; otherwise false.
- `POST /crystaleye/plate-links/folder` `{ projectId, folderId }` -> `{ linked, skipped, itemsNotUpdated, itemsPending? }`. Links every plate in the folder and its subfolders, as listed live from RockMaker (v0.1.26), as a folder link; plates linked one by one or by an MX request keep their project (reason `linked_individually`); barcodes that cannot be linked are skipped (`invalid_barcode`). 404 unknown folder; 400 no plates or more than 5000.
- `POST /crystaleye/plate-links/unlink` `{ barcodes: 1-500 }` -> `{ unlinked, skipped:[{barcode,reason,projectId}], itemsNotUpdated, itemsPending? }`. Reasons: `not_linked`, `no_write_access_to_current_project`, `changed_meanwhile`.
- Link and unlink calls that change more than 100 Science project listings now answer first and finish the listings afterwards; `itemsPending` says how many. This also applies to `POST /crystaleye/plate-links`.

From v0.1.26 no copy of RockMaker's plates and folders is used. The tables `crystaleye_plates` and `crystaleye_folders` remain, unused.

## Plate format and screen lists (for MX), read live from RockMaker (v0.1.21, not deployed)
CrystalEye does not copy or store these lists. Each call to its routes runs a Nucleo quick request through `coreApi.nucleo.quick` (needs core 0.1.246 or later), for the calling user. The module manifest declares them under `"nucleoQuick"`: app `crystaleye`, requests `formats.list`, `screens.list`, `barcode.check`. Nucleo 0.15.0 or later must also allow them (server setup). v0.1.26 uses more quick requests: see "Needs" in `MFF-Module-Crystaleye_views.md`.

Routes, callable only by the MX module:
- `GET /crystaleye/external/containers` -> `{ containers:[{id,name,rows,columns,drops}], listedAt }`. Formats that RockMaker has disabled or that take no drop are left out.
- `GET /crystaleye/external/screens` -> `{ screens:[{id,name,folder}], listedAt }`. Screen names repeat between folders, so show the folder too.
- `GET /crystaleye/external/barcode-check?barcode=` -> `{ exists, plates:[{barcode,rockmakerPlateId,format}], checkedAt }`. RockMaker ignores case and may have more than one plate for a barcode; link a plate under the returned barcode. `exists` false does not mean the barcode is free. The plate's owner is not returned. 400 for a barcode that is not 1-64 of `A-Z a-z 0-9 _ . -` (but not just `.` or `..`).

`listedAt` and `checkedAt` are when RockMaker was read. A failed read answers 503 (Nucleo not set up or unreachable, or core too old) or 502 (any other failure) with `{ error, reason }`, never an empty list.

## Scores, crystal marks and scoring setup (v0.1.17, not deployed)
Three tables for the CrystalEye desktop window, which is to write them through Nucleo (not built yet). Manual scoring and crystal marking are not in MFF yet. The scoring setup has a page and routes from v0.1.26 (see `MFF-Module-Crystaleye_views.md`). Rows are never deleted; times are UTC.
- `crystaleye_drop_scores`: one row per score a person gives, only ever added (level 0-9, the level's description at the time, the drop, imaging batch, imaging type and picture seen, who and when). A drop's manual result in a batch is its newest row.
- `crystaleye_crystal_marks`: one row per crystal marked on a picture (position as fractions of width and height, crystal number within the drop, sample name, who and when; removal is recorded, not deleted). Crystal numbers are not guaranteed unique if two people mark the same drop at the same moment.
- `crystaleye_setup`: one row, "default", shared by the desktop window and the module: a JSON document with the score list (0-9, descriptions and colours), the colour threshold and the mapping of each scoring model's results to the list. With no row, the window's built-in default applies. A level's description is at most 64 characters, because it is stored with each score; anything that edits the setup must enforce this.

Each mapping of a model's result also says whether it is scaled. For the heat map and a drop's best score, a scaled result counts as 9 x the model's own score value (kept within 0-9); otherwise it counts as the mapped level, which also gives the colour of a single result. In the desktop window the heat map is a continuous ramp over 0-9 (`#ffffb2`, `#fecc5c`, `#fd8d3c`, `#f03b20`, `#bd0026`), with no colour below the threshold. This is as reported by the desktop window's session. For the module's own plate map, see "Plate map" in `MFF-Module-Crystaleye_views.md`.

## Backend
- `GET /api/crystaleye/plates?projectId=N` (signed in) returns `{ projectId, project, canWrite, plates }` (`plates`: the linked plates; from v0.1.26 with facts for each plate, and the answer also has `factsError`). 400 for a bad id; 404 when the user cannot read the project (`coreApi.projects.access`); 503 when projects are not available.
- When plate creation is added, the server must check: `access.can_write`, the project is neither `is_template` nor archived, and `coreApi.projects.hasWritableProject(req.user)`. In the Project template a person must see only their own plates, unless they own it or are an administrator or developer.

## Project items
- `backend/services/projectItems.js` registers (`item_type` `plate`, link `/dashboard?tab=crystaleye`) and removes plate items through Science's `/external` routes (`docs/MFF-Module-Science_projects.md`).
