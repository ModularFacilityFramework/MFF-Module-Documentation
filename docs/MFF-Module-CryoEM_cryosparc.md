# CryoEM module: the cryoSPARC page

Module `cryoem`. A page for managing cryoSPARC's project folders: what there is, how big it is, and (once
switched on) detaching and removing projects by cryoSPARC's own calls.

**State of this version** (module 0.1.45 and later). Reading and managing groups is complete. The actions are built and tested against a stand-in cryoSPARC only; **none has been run on a real cryoSPARC**. All are switched off by default. "Delete" (of an attached project) and "Remove intermediate files" check the job settings of every other project, which means reading every job and takes minutes. How the module should do that is not decided yet, so until then **these two work only on the throwaway test folder** (`TEST_PATH`), even when switched on. The tested cryoSPARC version is 5.1.2; with any other, including a patched one, all actions switch off.

## What the page shows
- **Projects:** one table per research group ("Not assigned" first), one row per project folder: files, links
  (broken ones apart), size on disc, cryoSPARC's project number and the state from cryoSPARC's records. Folders
  are matched to records by their real path, never by number. "Deleted" is shown only when MFF saw the record
  earlier and cryoSPARC now answers "not found". A folder never seen with a record shows "No record", which does
  not mean it is safe to remove. While a disc is not mounted or records cannot be read, nothing is concluded.
- **Dashboard:** discs, sizes by group (chart), states, and how complete the figures are. Figures are read again
  when the page comes into focus; folders counted more than 6 hours ago are counted again in the background.
- **Which folders** (module 0.1.59 and later; fixed, nothing to set): MFF looks nowhere outside `/home`, and nothing inside it is left out. It looks at every project folder cryoSPARC records there, and searches the folders added with "Add folder" for more. A recorded folder outside `/home` is listed from the record only.
- **Add folder:** a user with the manage permission can add folders to search. The folder is chosen in MFF-core's browser (MFF-core 0.1.244 or later), which starts at `/home`; it must be inside `/home`, not `/home` itself, a real folder (no link), on a mounted disc, and not overlapping one already added. Projects found there are listed and their links count in the link check. While an added folder's disc is away nothing on it is concluded. Removing a folder stops the search there and narrows the link check; the confirmation says so. Projects cryoSPARC records stay listed.
- **A missing disc is noticed by itself.** MFF keeps the disc on which it last saw cryoSPARC's files in each project folder. While that disc is not mounted at the same place, nothing in the folder is judged, counted over or forgotten; its last figures stay, and the page names the missing disc. A folder without cryoSPARC's files that MFF has never seen is judged missing only if cryoSPARC project folders beside it are on the disc mounted there now; otherwise it shows as unknown. If a disc once seen inside a project folder is gone, the earlier figures are kept and the count is marked incomplete.
- **Research groups:** see "Groups" below.
- Kept per user: view, filters, folded tables, open and ticked rows, chart selection and each table's sort. An
  open confirmation and anything typed in it are not kept.
  Also kept: whether the folder panel is open, and whether the folder browser is open.

## Groups
Module 0.1.62.
- A project inside the folder that holds one folder per research group gets its group from the first folder below that one. The folder name is matched to: the group's name; otherwise the name without words such as "lab", or one word of it; otherwise a PI's last name. Groups in use come before archived ones. If two groups fit, none is given.
- A group given this way cannot be changed by hand. An older, different hand choice is shown and can be forgotten.
- Where a folder names no group, a user with the manage permission can give one by hand. Other projects in the same folder follow when all hand choices there agree.
- Projects elsewhere get a group by hand only.
- A project with no group is "Not assigned".

## "Shared with" column
Module 0.1.62. A sortable column showing everybody a project is shared with besides the account MFF signs in with, checked against the project's group. It only reads.
- A person is a member if it is their group, or they are one of its PIs.
- Their MFF account is matched by user name, otherwise by a unique e-mail address.
- People who are not in the group, have no MFF account, or whom cryoSPARC cannot name are shown. A banner can show only the projects with such people.
- For a project with no group, nothing is judged.

To match accounts, the module keeps cryoSPARC users' names and e-mail addresses with its last reading. The addresses are not sent to the browser.

## Permissions (Setup → Preferences → Access)
- `cryosparc`: see the page and recount a folder.
- `cryosparc_manage`: also assign groups, recount everything, add and remove folders, and use the actions. Give it with care.
Calls by other modules, background calls and AI are refused. Under "view as" no action can be started.
The Raw data tab's "Export to cryoSPARC" has its own permission, `cryosparc_export`. See `MFF-Module-CryoEM_cryosparc-export.md`.

## Actions
| Action | Offered on | What cryoSPARC does | Undo |
|---|---|---|---|
| Detach | attached | takes the project out of use; files stay | attach again in cryoSPARC (new number) |
| Remove intermediate files | attached | deletes intermediate outputs, always keeping final results | none |
| Delete | attached | removes jobs, the whole folder and the records | none |
| Delete records | detached | removes records only; **files stay, no space is freed** | none |

Before sending anything the server reads the record and folder again and requires: the tested cryoSPARC version;
the same project as confirmed; an idle project (queued jobs also block all but Detach); no other MFF cryoSPARC
action under way. **A check that cannot be made counts as failed.** For Delete and Remove intermediate files it
also requires: files are removed only by cryoSPARC's own call, in that project's own folder: strictly inside `/home`, really where the record says (no link), not a whole disc, no other project folder or mounted disc inside it, inside no other project folder, and no data folder of the Raw data tab is it or lies inside it; a complete link check not older than 24 hours ("Recount
all") showing no link from another project folder into it; and no job of another project naming a file in it.

After updating to 0.1.59, link counts made by earlier versions no longer count: the folders are counted again first.

These checks have limits (see the internal notes). Nobody should use a project while it is acted on.

"Job settings" means each job's path settings and any result files it records by a full path. The confirmation also lists paths that point into folders that hold projects, at places that are no longer there (for example a project's folder before it was moved): the module cannot tell what they meant and does not call them safe.

The confirmation lasts 5 minutes. Remove intermediate files asks for the project number; Delete and Delete records
ask for `DELETE <number>`. Each request is written to a log before it is sent and **is never sent twice**.
"Accepted" is not "done": the module watches until cryoSPARC shows the result, and notifies the requester. With no
clear answer, after a restart, or without a result in time, the action shows **Outcome unknown** and that project's
buttons stay off until it resolves or a manager, having looked in cryoSPARC, presses **Dismiss** (from module 0.1.72; before, "Mark as checked"), with no extra question. After removing
intermediate files cryoSPARC does not report whether every job succeeded. Each folder's log shows under its row.

## Configuration (the backend's single `.env`, restart needed)
All names start `MODULE_CRYOEM_CRYOSPARC_`:

| Name | Meaning |
|---|---|
| `URL` | cryoSPARC's API address: `https`, or `http` only to the same machine |
| `EMAIL` | a cryoSPARC administrator account's sign-in. The Raw data tab's export uses it too, and that account owns what the export makes |
| `PASSWORD_SHA256` | SHA-256 (hex) of its password. How to handle it: see the internal notes |
| `EXPORT_ACCOUNT` | optional: the cryoSPARC user name that exported jobs are to belong to. Set: an export stops if MFF's sign-in is any other account. Empty: no account is insisted on |
| `WEB_URL` | optional (module 0.1.77), normally left empty. MFF works out where cryoSPARC's web pages are from `URL` (module 0.1.78): the same machine, cryoSPARC's web port; when `URL` points at the same machine (127.0.0.1), MFF uses that machine's full name. If the address cannot be worked out (for example `URL` has no port), the Raw data export's e-mails carry no "Open in cryoSPARC" link. Setting `WEB_URL` (scheme, host, port, no path) replaces it |
| `GROUP_FOLDERS` | optional (module 0.1.98; key `CRYOSPARC_GROUP_FOLDERS`): folders holding one folder per research group, comma-separated full paths under `/home`. A project's folder under one names its group. Empty: no folder is taken as such by its place alone (folders named for a group, and a lab's own `cryosparc` folder, still work) |
| `READONLY_NAME` | optional (module 0.1.98; key `CRYOSPARC_READONLY_NAME`): where the site's cryoSPARC can share a project read-only, the name of that call and of the project record's field (small letters, digits, `_`). Empty: full access only, and no read-only users are shown |
| `ACTIONS` | actions switched on: `detach`, `clear`, `delete` (also covers Delete records). **Empty: all off** |
| `TEST_PATH` | one throwaway project's folder, where actions work while not switched on. Remove after testing |

Apart from `GROUP_FOLDERS`, no folder or disc is a setting: the folder rules are fixed. **Updating to 0.1.59:** apply the schema (a new column on `cryoem_cs_folders`). Old `ROOTS`, `MOUNTS` and `EXCLUDE` lines do nothing and can be deleted. The tables `cryoem_places` and `cryoem_rd_state` are no longer used; MFF-core never drops a table, so an existing database keeps them until an administrator drops them by hand. A folder that was only on the list of folders where files may be removed is no longer searched: add it with "Add folder" if it holds projects cryoSPARC has no record of.

The module makes only the cryoSPARC calls it needs. More about this account: see the internal notes.

## Before an action is switched on
Try it on a throwaway project made for the purpose, with dummy or copied data and some intermediate files, using
`TEST_PATH`. There is no test cryoSPARC: never try an action on real data. Switch on one action at a time.

## Tables
`cryoem_cs_folders`, `cryoem_cs_links`, `cryoem_cs_state`, `cryoem_cs_actions` (the action log), `cryoem_added_folders`, `cryoem_cs_ai_jobs` (new in 0.1.100: single jobs queued from the AI chat, see `MFF-Module-CryoEM_ai-routes.md`).
Created when the module is updated and its schema applied.
