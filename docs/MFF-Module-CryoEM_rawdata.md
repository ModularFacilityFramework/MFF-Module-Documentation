# CryoEM module: the Raw data tab

Module `cryoem` (0.1.46 and later). A record of the raw data on disc: the dataset folders, and for scanned ones
every file with its folder, size, date and a guess at what kind of file it is. Data mining is not part of this
module; the records are meant as a starting point for it later, and may change.

**State of this version:** built and tested on made-up folder trees. It has not scanned real data, so scan
times and database size are not known yet, and it has not run in a real core.

## Read-only
Scanning lists folders and asks for each entry's size and date. **No file is opened, no link is followed, and
nothing is written, moved or deleted** in a data folder. A link is recorded as a link. Excluded places are never
looked at. Another disc mounted inside a folder is passed over and reported.

## Data folders ("Add folder")
Expected layout: data folder / year / dataset folder. A year folder can also be added by itself. Other folders at
the top level are listed as datasets under "Year not recognised"; folders whose names start with a dot are left
out. Files lying directly in a data or year folder get a "loose files" row.

A folder can be added only if it is a real folder (not reached through a link), on a mounted disc, not excluded,
and inside one of the places the server's configuration allows. The module remembers the disc it was on: while
that disc is not mounted there, nothing on it is judged or marked gone. "Remove folder" only takes it off the
list; what was recorded and typed is kept and returns if the folder is added again.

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

## Scanning
Listing the dataset folders does not scan them; a user chooses which to scan.
- **Quick refresh** lists only folders whose date has changed. It finds files added, removed or renamed, but
  not a file rewritten in place. A dataset's first scan is always full.
- **Full scan** reads every size and date again.

Scans run in the background (two at once, one per file server), can be stopped, and go on after a restart. A
file or folder is marked **gone** (its record kept) only when the folder that held it was listed without it. A
folder that cannot be read, or a disc that leaves during a scan, leaves records unchanged and the dataset
"incomplete", with the reason shown.

**Nightly refresh** is off until switched on in the tab; do that once a first scan has shown how long it takes.
It runs once a night, started between 01:00 and 05:00 server time: it looks for new dataset folders, then queues
a quick refresh of the current year's datasets.

## File kinds
Guessed from the name, extension and enclosing folders only: movie, micrograph, gain or defect reference, tilt
series, metadata, overview image, processing file, log or text, archive, link, other. The commonest
unrecognised extensions are listed in the tab, to improve the rules. When the rules change, kinds are worked out
again from the stored names, without a new scan.

## Using the tab
- **Datasets:** grouped by year, with filters, files, size, movies, other kinds, links, last scan and state.
- **Inside a dataset:** one folder at a time. Folders with more than 20,000 files are sorted, filtered and paged
  by the server.
- **Search files:** by part of a name, kind or dataset, optionally narrowed by year. Counts stop at 100,000. A
  search that takes the database too long asks you to narrow it.

Kept per user: view, open dataset and folder, filters, folded years, search, page, each table's sort, and an
unsaved correction of a dataset's fields.

## Permissions (Setup → Preferences → Access)
- `rawdata`: see the tab, browse and search.
- `rawdata_manage`: also add and remove folders, look for datasets, scan, stop, switch the nightly refresh and
  correct fields.
Calls by other modules, background calls and AI are refused. Under "view as" nothing can be changed.

## Configuration (the backend's single `.env`, restart needed)
| Name | Meaning |
|---|---|
| `MODULE_CRYOEM_FOLDER_PLACES` | places folders may be added from, comma-separated. **Empty: nothing can be added** |
| `MODULE_CRYOEM_CRYOSPARC_EXCLUDE` | places never looked at in any way (shared with the cryoSPARC page) |

## Tables
`cryoem_added_folders`, `cryoem_rd_datasets`, `cryoem_rd_dirs`, `cryoem_rd_files`, `cryoem_rd_state`. Created
when the module is updated and its schema applied. The year, place, sample and date typed by users are the only
hand-made data; the directory and file records can be rebuilt by scanning.
