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
- **Add folder:** a user with the manage permission can add folders to search (module 0.1.46 and later). From module 0.1.52 the folder is chosen in MFF-core's browser (MFF-core 0.1.244 or later), which starts at `/home`; it must be inside `/home` and not `/home` itself. It must not be in an excluded place; that list is set in the tab and shared with the Raw data
  tab (see "Excluded places" in `MFF-Module-CryoEM_rawdata.md`). The
  projects in added folders are listed and their links count in the link check. **Delete and Remove intermediate
  files are never offered in an added folder**: files are removed only inside the folders listed under "Folders
  where files may be removed" (next bullet).
  While an added folder's disc is away nothing on it is concluded. Removing a folder stops the search there and
  narrows the link check; the confirmation says so. A folder still listed that may no longer be looked at is a gap
  in the link check, so no files can be removed while it is there.
- **Folders where files may be removed** and **Discs that must be mounted** (module 0.1.49 and later): two lists
  in the tab, replacing the server settings `ROOTS` and `MOUNTS`. Only `cryosparc_manage` can change them; each
  change is kept with who made it, and logged. A folder listed for removals is searched for projects too. To be listed it must be inside `/home` and not `/home` itself, a real folder (no link), on a mounted disc, not excluded, and not overlapping one already listed or one added to be searched (remove that first). Its disc is added to the disc list with it.
  Only a mount point of that moment, in `/home`, can be listed as a disc. While a
  listed disc is not mounted, nothing on it is judged or acted on; take a disc off the list only if it is no longer
  used. Listing a folder does not switch any action on. With folders listed and no disc listed, the page warns. A folder or disc listed earlier that is outside `/home` is marked "Not used" and not looked at. For a folder where files may be removed the page also says to take it off the list, and it is a gap in the link check.
- Folders start "Not assigned"; a user with the manage permission assigns research groups.
- Kept per user: view, filters, folded tables, open and ticked rows, chart selection and each table's sort. An
  open confirmation and anything typed in it are not kept.
  Also kept: each panel (folders, the two lists above, excluded places: open or closed, and a path typed but not added), and whether the folder browser is open.

## Permissions (Setup → Preferences → Access)
- `cryosparc`: see the page and recount a folder.
- `cryosparc_manage`: also assign groups, recount everything, change the excluded places, the folders
  where files may be removed and the discs that must be mounted, add and remove folders, and use the actions.
  Give it with care: it decides where files may be removed.
Calls by other modules, background calls and AI are refused. Under "view as" no action can be started.
The Raw data tab's "Export to cryoSPARC" has its own permission, `cryosparc_export` (see `MFF-Module-CryoEM_rawdata.md`).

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
also requires: the folder really is where the record says, inside a searched place; no project folder or mounted
disc inside it, and it is inside no other project folder; a complete link check not older than 24 hours ("Recount
all") showing no link from another project folder into it; and no job of another project naming a file in it.

An excluded place inside a project folder also stops its files being removed (what is in it cannot be checked).
After a place is taken off the excluded list, link counts made before that no longer count: the folders are
counted again first.

**These checks cannot see** file paths written inside cryoSPARC's own result files, users of the files outside the
searched project folders, or a job queued just after the check. Nobody should use a project while it is acted on.

"Job settings" means each job's path settings and any result files it records by a full path. The confirmation also lists paths that point into the searched folders at places that are no longer there (for example a project's folder before it was moved): the module cannot tell what they meant and does not call them safe.

The confirmation lasts 5 minutes. Remove intermediate files asks for the project number; Delete and Delete records
ask for `DELETE <number>`. Each request is written to a log before it is sent and **is never sent twice**.
"Accepted" is not "done": the module watches until cryoSPARC shows the result, and notifies the requester. With no
clear answer, after a restart, or without a result in time, the action shows **Outcome unknown** and that project's
buttons stay off until it resolves or a manager, having looked in cryoSPARC, marks it checked. After removing
intermediate files cryoSPARC does not report whether every job succeeded. Each folder's log shows under its row.

## Configuration (the backend's single `.env`, restart needed)
All names start `MODULE_CRYOEM_CRYOSPARC_`:

| Name | Meaning |
|---|---|
| `URL` | cryoSPARC's API address: `https`, or `http` only to the same machine |
| `EMAIL` | a cryoSPARC administrator account's sign-in. The Raw data tab's export check uses it too |
| `PASSWORD_SHA256` | SHA-256 (hex) of its password. How to handle it: see the internal notes |
| `EXPORT_ACCOUNT` | optional: the cryoSPARC user name that exported jobs are to belong to. The export check then fails for any other account; empty, it only shows which account signed in |
| `ACTIONS` | actions switched on: `detach`, `clear`, `delete` (also covers Delete records). **Empty: all off** |
| `TEST_PATH` | one throwaway project's folder, where actions work while not switched on. Remove after testing |

No folder or disc is a server setting: all the lists are set in the tab (see above). **Updating:** apply the
schema. Old `ROOTS` and `MOUNTS` lines (and an old `EXCLUDE` line) are copied to their lists once; the lists in the
tab are what counts afterwards, and an entry removed there stays removed. If an old line has an entry that is not a
usable full path, nothing is looked at until it is corrected or the line removed. The lines can then be deleted.

The module makes only the cryoSPARC calls it needs. More about this account: see the internal notes.

## Before an action is switched on
Try it on a throwaway project made for the purpose, with dummy or copied data and some intermediate files, using
`TEST_PATH`. There is no test cryoSPARC: never try an action on real data. Switch on one action at a time.

## Tables
`cryoem_cs_folders`, `cryoem_cs_links`, `cryoem_cs_state`, `cryoem_cs_actions` (the action log), `cryoem_added_folders`, `cryoem_places`.
Created when the module is updated and its schema applied.
