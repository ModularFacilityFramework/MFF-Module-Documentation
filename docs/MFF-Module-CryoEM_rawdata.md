# CryoEM module: the Raw data tab

Module `cryoem` (0.1.49 and later). A record of the raw data on disc: the dataset folders, and for scanned ones
every file with its folder, size, date and a guess at what kind of file it is. Data mining is not part of this
module; the records are meant as a starting point for it later, and may change.

**The module does not scan.** A scanner outside it (CREMP, run by Nucleo) writes the records into the module's
tables; the tab shows them. What the scanner must do is in `MFF-Module-CryoEM_rawdata-contract.md`.

**State of this version:** built and tested on made-up folder trees, with stand-ins for the scanner and for MFF-core's Nucleo helper. It has not shown real data, has not run in a real core and has not sent a job to a real Nucleo. Module 0.1.66 was tested with stand-ins for CREMP and Nucleo only.

## Read-only
The tab and its scans' records need no disc work by the module beyond checking a folder as it is added.
The one exception is "Export to cryoSPARC" (below): it checks, which only reads, and then writes to cryoSPARC. The tab
writes nothing in a data folder. Of the scan records it changes only the fields people type over a dataset's
guessed ones. The scanner's rules (names, sizes and dates only; no file opened, no link followed, nothing outside `/home`) are in the contract.

## Data folders ("Add folder")
**Add folder** (module 0.1.52 and later) opens MFF-core's browser of the server's folders, which starts at `/home` and shows nothing above it, no hidden folder and no link. It needs MFF-core 0.1.244 or later; on an older one the button is off. There is no box for typing a path.

Expected layout: data folder / year / dataset folder. A year folder can also be added by itself. Other folders at
the top level are listed as datasets under "Year not recognised"; folders whose names start with a dot are left
out. Files lying directly in a data or year folder get a "loose files" row.

A folder can be added only if it is inside `/home` (and is not `/home` itself), a real folder (not reached through a link) and on a mounted disc. Which folders may be added: see the internal notes. The module remembers the disc it was on: while
that disc is not mounted there, nothing on it is judged or marked gone. "Remove folder" only takes it off the
list; what was recorded and typed is kept and returns if the folder is added again.

## What may be looked at
Fixed in the module (0.1.59 and later): nothing outside `/home`, everything inside it. A folder added earlier that is outside `/home` stays listed as "Not looked at". A missing disc is noticed by itself: while the disc a folder was added from is not mounted at the same place, nothing in it is judged or marked gone.

Give the two manage permissions with care: see the internal notes.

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
In the folder's own "Scan" column, "Scanning" is what the scanner last wrote, not proof that it is still running.

**Rescan and the datasets** (module 0.1.66; needs CREMP 1.0.834 or later, because earlier versions could show a dataset complete that was not rescanned):
- Pressing **Rescan** makes **all** datasets of that folder show "Waiting for rescan" at once. Each shows its scan result (for example Complete) again only after the scanner has started a later scan of that dataset and that scan has ended. While that scan is open, the dataset shows "Scanning". Adding a removed folder back does the same for its earlier records.
- If no scan job of the folder is unfinished (it ended, failed, was cancelled or never started) and a dataset was not scanned, the dataset shows "Not rescanned"; the note says when Rescan was asked for. Press **Rescan** again. While Nucleo cannot be asked, it keeps waiting. A few tens of seconds are allowed for the job or its last records to appear.
- From module 0.1.67, records under the folder's path that were left by a folder taken off the list (one replaced by its parent, say) wait too, so they do not show an old result when the scanner moves them into this folder.
- A scan left open with no unfinished job (a killed job) shows as Incomplete, not Scanning.
- If no scan was asked for, nothing changes in what the datasets show. If the answer to the request was lost, they wait. If a job that is already scanning is found, it does not go back over what it has done, and the tab says to press **Rescan** again when it has finished; a job still queued covers everything.
- A dataset waiting for a rescan can still be exported from its earlier records, unless a scan of it is open.
- Rescan is a quick scan, as before. It does not list again folders whose date is unchanged, so a file rewritten in place can be missed (CREMP's note).

There are no Scan, Stop, "Find datasets" or nightly controls. "Remove folder" cancels the folder's unfinished job. Datasets appear once the scanner records them.

## File kinds
The scanner guesses each file's kind from its name, extension and enclosing folders only: movie, micrograph, gain
or defect reference, tilt series, metadata, overview image, processing file, log or text, archive, link, other.
From module 0.1.75 the page also labels kind 11, "Acquisition values".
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
Also kept: whether the folder list is open, and whether the folder browser is open. MFF-core keeps the browser's last folder and sort.
The export pop-up also reopens as it was left: which dataset, the choices for the 10 most recent datasets, folded sections and its tables' sorting.

## Export to cryoSPARC
Module 0.1.61 and later. Each dataset row (not loose files) has an **Export to cryoSPARC** button, where one click on Export checks the export and makes it in cryoSPARC (module 0.1.72; who may use it is in the export doc). **The export is tested against a stand-in cryoSPARC, and its writing steps have run on a real one (on 01/12/2026, with a version before 0.1.74); see the status in the export doc.** Everything about it is in `MFF-Module-CryoEM_cryosparc-export.md`.

## Permissions (Setup → Preferences → Access)
- `rawdata`: see the tab, browse and search.
- `rawdata_manage`: also add and remove folders, ask for a rescan and correct fields.
- `cryosparc_export` ("Export to cryoSPARC"), together with `rawdata`: use the export. See "Permissions" in `MFF-Module-CryoEM_cryosparc-export.md`.
Calls by other modules, background calls and AI are refused. Under "view as" nothing can be changed.

## Configuration
The tab itself has no module setting. The export uses the cryoSPARC page's `URL`, `EMAIL` and `PASSWORD_SHA256` settings and the optional `EXPORT_ACCOUNT` (see "Configuration" in `MFF-Module-CryoEM_cryosparc.md`). Adding a folder needs MFF-core 0.1.244 or later. To send scans it needs MFF-core 0.1.245 or later with Nucleo set up there (see "Nucleo jobs" in `MFF-Core_module-core-api.md`), Nucleo 0.10.0 or later, and CREMP's scan task installed in it. Nucleo may refuse the person asking; the tab then shows why.

## Tables
`cryoem_added_folders`, `cryoem_rd_datasets`, `cryoem_rd_dirs`, `cryoem_rd_files` and, from 0.1.66, `cryoem_rd_rescans` (the module's own: for each dataset, the scan number when Rescan was asked for). Created
when the module is updated and its schema applied. The year, place, sample and date typed by users are
hand-made data, as are the added folders; the directory and file records can be rebuilt by scanning.
Updating from 0.1.46–0.1.48: apply the schema (new columns on `cryoem_added_folders`). Columns no longer used stay
in the database. From 0.1.49 or 0.1.50 to 0.1.51 the schema needs no change. From 0.1.51 to 0.1.54 the schema needs no change. Updating to 0.1.59: `cryoem_places` and `cryoem_rd_state` are no longer used and stay in an existing database until dropped by hand. Updating to 0.1.61: apply the schema (the export's tables, see `MFF-Module-CryoEM_cryosparc-export.md`). Updating to 0.1.65: apply the schema again (a new export table for pending shares). Updating to 0.1.66: apply the schema again (`cryoem_rd_rescans`). Without it the tab still shows and folders can be added, but Rescan says to apply the schema. From 0.1.66 to 0.1.67 the schema needs no change. Version 0.1.72 adds the export table `cryoem_cs_export_mails`, and `cryoem_cs_export_switch` is no longer used; the module's Update applies the schema.
