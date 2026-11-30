# CryoEM module: the Raw data tab

Module `cryoem` (0.1.49 and later). A record of the raw data on disc: the dataset folders, and for scanned ones
every file with its folder, size, date and a guess at what kind of file it is. Data mining is not part of this
module; the records are meant as a starting point for it later, and may change.

**The module does not scan.** A scanner outside it (CREMP, run by Nucleo) writes the records into the module's
tables; the tab shows them. What the scanner must do is in `MFF-Module-CryoEM_rawdata-contract.md`.

**State of this version:** built and tested on made-up folder trees, with stand-ins for the scanner and for MFF-core's Nucleo helper. It has not shown real data, has not run in a real core and has not sent a job to a real Nucleo.

## Read-only
The tab and its scans' records need no disc work by the module beyond checking a folder or place as it is added.
The one exception is the check behind "Export to cryoSPARC" (below), which reads only. It
writes nothing in a data folder. Of the scan records it changes only the fields people type over a dataset's
guessed ones. The scanner's rules (names, sizes and dates only; no file opened, no link followed, excluded places
never looked at) are in the contract.

## Data folders ("Add folder")
**Add folder** (module 0.1.52 and later) opens MFF-core's browser of the server's folders, which starts at `/home` and shows nothing above it, no hidden folder, no link and no excluded place. It needs MFF-core 0.1.244 or later; on an older one the button is off. There is no box for typing a path.

Expected layout: data folder / year / dataset folder. A year folder can also be added by itself. Other folders at
the top level are listed as datasets under "Year not recognised"; folders whose names start with a dot are left
out. Files lying directly in a data or year folder get a "loose files" row.

A folder can be added only if it is inside `/home` (and is not `/home` itself), a real folder (not reached through a link), on a mounted disc and not in an **excluded place** (next section). Nothing has to be set up first (module 0.1.54 and later). The module remembers the disc it was on: while
that disc is not mounted there, nothing on it is judged or marked gone. "Remove folder" only takes it off the
list; what was recorded and typed is kept and returns if the folder is added again.

## Excluded places
The list is set in the tab itself, not on the server, and is **shared by the Raw data and cryoSPARC tabs**; a user with either manage permission can change it. Each change is kept with who made it, and written to the server log. Changing it touches nothing on disc.

- **`/home` is the only root** (module 0.1.52 and later): no folder, folder where files may be removed or disc outside it is accepted. One listed earlier is marked "Not used" or "Not looked at" and nothing in it is looked at. All of `/home` is allowed (module 0.1.54 and later): there is no list of allowed places. `/home` itself cannot be added as a folder.
- **Excluded places:** never looked at in any way, not even to see whether they exist. They may be anywhere. They are matched by the path as written, so give the real path: a path that goes through a link does not exclude where the link leads. Exclude what must not be searched before adding a folder that holds it.
- Excluding a place stops the disc work under way; it is done again, if still permitted, with the new list. Folders and datasets that may no longer be looked at stay listed, shown with the reason ("Not looked at"), and nothing in them is judged or marked gone.
- Until the server has read the list, or while it cannot be relied on, nothing is looked at.

Give the two manage permissions with care: see the internal notes.

**Updating from an earlier version:** apply the module's schema (new table). The old setting
`MODULE_CRYOEM_CRYOSPARC_EXCLUDE`, if present, is copied to the excluded list once, so no protection is lost; the
list in the tab is what counts afterwards, and a place removed there stays removed. If the old line has an entry
that is not a usable full path, nothing is looked at until it is corrected or the line removed.
`MODULE_CRYOEM_FOLDER_PLACES` does nothing. Both lines can then be deleted. Allowed places set in modules 0.1.48 to 0.1.53 are ignored.

## Datasets: fields read from the folder name
- **Place:** the part before the first underscore (empty if there is none).
- **Date:** the last part, if it reads as a date; otherwise the last part that reads as a date in the folder's
  year (what follows it then joins the sample). Six or eight digits and dates with dashes are understood. A date
  that is impossible or can be read two ways, with the year folder not settling it, is left empty and marked
  **check**. A single reading outside the folder's year is filled in and marked **check**. Future dates are not
  accepted.
- **Sample:** what lies between.

Year, place, sample and date can be corrected by hand; only what differs from the guess is stored, so the rest
still follows the rules. "Back to the guess" removes the corrections.

## Scans: what the tab shows
The "Data folders" table shows, for each folder, the scanner's account of it:
- **Scan:** Not scanned yet, Scanning (since when), Scanned, Scan incomplete, Scan failed, or The scanner could
  not reach it, with the scanner's reason.
- **Last scan:** when the last one ended.
- **Scan job:** under "Scan", Nucleo's job for the folder: queued, running (with its progress), paused, failed or cancelled, with the error. "(last known)" means Nucleo cannot be asked now. This can apply to some jobs only (module 0.1.53); the tab then says not every job could be looked up and shows the others normally. A finished job is not shown when the scanner's own account says enough.
- **Adding a folder** and **Rescan** (manage permission) ask Nucleo to run the scan. A folder has one unfinished job at a time. If the request cannot be sent, the folder stays added, the tab says why, and Rescan asks again. Rescan is off while a job is under way, for a folder that may not be looked at or whose disc is away, and where MFF-core is too old to send jobs.
"Scanning" is what the scanner last wrote, not proof that it is still running.

There are no Scan, Stop, "Find datasets" or nightly controls. "Remove folder" cancels the folder's unfinished job. Datasets appear once the scanner records them.

## File kinds
The scanner guesses each file's kind from its name, extension and enclosing folders only: movie, micrograph, gain
or defect reference, tilt series, metadata, overview image, processing file, log or text, archive, link, other.
The commonest unrecognised extensions are listed in the tab, to improve the rules (in the contract).

## Using the tab
- **Data folders:** the table above the datasets, with each folder's scan state, last scan and Rescan.
- **Datasets:** grouped by year, with filters, files, size, movies, other kinds, links, last scan and state.
- **Inside a dataset:** one folder at a time. Folders with more than 20,000 files are sorted, filtered and paged
  by the server.
- **Search files:** by part of a name, kind or dataset, optionally narrowed by year. Counts stop at 100,000. A
  search that takes the database too long asks you to narrow it.

Kept per user: view, open dataset and folder, filters, folded years, search, page, each table's sort, and an
unsaved correction of a dataset's fields.
Also kept: whether the excluded places and the folder list are open, a path typed under "Excluded places" but not added, and whether the folder browser is open. MFF-core keeps the browser's last folder and sort.
The export pop-up also reopens as it was left: which dataset, the choices and last check for the 10 most recent datasets, folded sections and its tables' sorting.

## Export to cryoSPARC (check only)
Module 0.1.58 and later. **Only the check is built: it creates, changes and queues nothing in cryoSPARC and writes nothing on disc.** Creating, queueing and sharing are not built. It has been tested on made-up files and a stand-in cryoSPARC only, never on a real cryoSPARC or real raw data.

Each dataset row has an **Export to cryoSPARC** button (permission `cryosparc_export`). It is off, with the reason, for loose files, a dataset that may not be looked at or was not found, a disc that is away, a scan still open, or no recorded file. In the pop-up the user picks which movies to import (patterns made from the scan's records, never typed), a gain reference from the records, and optionally an existing folder for a new project. **Check** then:
- reads cryoSPARC's version, and signs in only to a tested one (5.1.2); the account must be a cryoSPARC administrator (and the one named in `EXPORT_ACCOUNT`, if set); the cluster lane must start each job as its creator;
- lists the pattern's matches itself, following links one by one. A match is refused if it leads outside the dataset, into an excluded place or into a folder named "excluded"; those are not looked at. Only if nothing is refused does it ask cryoSPARC to list the same pattern, and compares the two. On large sets this takes minutes;
- opens three files read-only (one EPU XML file, one movie header, the gain header) and shows the values an import would be given, each with its source; some are marked to be confirmed or asked;
- checks the chosen project folder (inside `/home`, not excluded, not inside a raw data folder or a cryoSPARC project, reached through no link) and shows its free space. Whether it can be written to is not checked.

Signing in is the only request it sends to cryoSPARC that is not a read. Adding an excluded place stops a check under way. A person has one check running at a time (two in all); results are not kept over a restart of MFF.

## Permissions (Setup → Preferences → Access)
- `rawdata`: see the tab, browse and search.
- `rawdata_manage`: also change the excluded places, add and remove folders, ask for a rescan and
  correct fields.
- `cryosparc_export` ("Export to cryoSPARC"), together with `rawdata` or `rawdata_manage`: use the export button and run its check. Developers and administrators have it until it is granted. It gives none of the cryoSPARC page's powers. Only a signed-in person acting as themselves: not other modules, background calls, AI or "view as". Checking signs in to cryoSPARC with the account in the server settings.
Calls by other modules, background calls and AI are refused. Under "view as" nothing can be changed.

## Configuration
The tab itself has no module setting: what it must not look at is set in the tab ("Excluded places"). The export check uses the cryoSPARC page's `URL`, `EMAIL` and `PASSWORD_SHA256` settings and the optional `EXPORT_ACCOUNT` (see "Configuration" in `MFF-Module-CryoEM_cryosparc.md`). Adding a folder needs MFF-core 0.1.244 or later. To send scans it needs MFF-core 0.1.245 or later with Nucleo set up there (see "Nucleo jobs" in `MFF-Core_module-core-api.md`), Nucleo 0.10.0 or later, and CREMP's scan task installed in it. Nucleo may refuse the person asking; the tab then shows why.

## Tables
`cryoem_places`, `cryoem_added_folders`, `cryoem_rd_datasets`, `cryoem_rd_dirs`, `cryoem_rd_files`, `cryoem_rd_state`. Created
when the module is updated and its schema applied. The year, place, sample and date typed by users are
hand-made data, as are the places and added folders; the directory and file records can be rebuilt by scanning.
Updating from 0.1.46–0.1.48: apply the schema (new columns on `cryoem_added_folders`). Columns no longer used stay
in the database. From 0.1.49 or 0.1.50 to 0.1.51 the schema needs no change. From 0.1.51 to 0.1.54 the schema needs no change.
