# MX module: the Raw data tab

Module `mx` (0.1.5 and later; scan requests from 0.1.8). A record of the MX raw data on disc, display only: MX never looks at the disc itself. guida-MX scans, run by Nucleo, which writes the records into MX's database (`mff_module_mx`). MX asks for the scans (see Scans).

**State of this version:** built and tested on made-up records in a scratch MariaDB. It has not run in a real core, and no real scan has written to it yet. Scan requests were tested against a stand-in for core's Nucleo helper, not a real Nucleo.

## What it shows
- **Datasets:** one per visit folder (BAG and experiment, such as `lbNNNNN-NN`), with year, trip (such as `dls`), files, size, image series, images, formats, last change, last scan and state. Filters: year, trip, text, show gone.
- **Inside a dataset:** its facts, its image series (folder, prefix, run, format, first and last image, images, size), and its folders one at a time. A folder with more than 20,000 files is sorted, filtered and paged by the server, 500 at a time.
- **Search files:** by part of a file name or visit, kind and year; 200 per page, counts stop at 100,000; a search that takes the database more than 10 seconds asks you to narrow it.
- **Folders:** the scanned folders and the excluded places, with each folder's scan state.
- A line at the top shows when the scanner last reported.

Year folders kept as archives (`.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tbz2`, `.tar.xz`, `.txz`, `.tar.zst`) are listed inside without being unpacked, and open like folders (shown as `archive ▸ path inside`). An image count the scanner cannot know (h5) is left empty.

## Gone records
Nothing is deleted. A file, folder, series or dataset that has gone is kept and marked gone (hidden unless "show gone" is ticked). Everything below a gone folder or dataset is shown as gone. A folder that could not be read, or a disc that is not mounted, changes nothing.

## Folders (managers)
Add folder, Remove and Exclude are done in the tab; folders never come from configuration or `.env`. Only folders inside `/home` are accepted, never `/home` itself or anything above it. **Add folder…** opens core's server-folder browser (core 0.1.244 or later), which shows `/home` and the folders below it as the MFF server sees them, without links, hidden folders or excluded places; the chosen folder is checked again by the server before it is added. A refused choice is shown in the browser, which stays open. Excluded places are typed (a path inside `/home`, which may point inside an archive, such as `<archive path>/<path inside>`). On an older core the folder path is typed too. Scanned folders may not lie inside each other, and a folder inside an excluded place is refused. Remove only takes a folder off the list: its records stay and come back if it is added again.

## Scans
Adding a folder, or pressing **Rescan** on it, asks Nucleo to run guida-MX's scan of that one folder (app `guidamx`, task `rawscan`, through core's Nucleo helper, core 0.1.242 or later). Which account the scan runs as: see the internal notes (Nucleo 0.10.0, core 0.1.245). That account must be able to read the folder on the machine where Nucleo runs. If Nucleo does not accept the MFF user who asks, the tab shows its reason and no scan starts. A scan started by one person is shown to everyone; another person pressing Rescan meanwhile sees the same scan. One scan per folder at a time: asking again while it is unfinished shows the same scan. The Folders view shows each folder's latest scan job (waiting, running with its progress and current path, done, failed, stopped), who asked for it, and refreshes every 5 seconds while one is unfinished. **Stop scan** ends it; what it recorded so far is kept and the folder is marked incomplete. Removing a folder stops its unfinished scan. If Nucleo cannot be reached the last known states are shown and marked; on an older core, or where Nucleo is not set up, the tab says why scans cannot be started.

## Permissions (Setup → Preferences → Access)
- `rawdata`: see the tab, browse and search.
- `rawdata_manage`: also add, remove and exclude folders, and start or stop scans.
Calls by other modules and background calls cannot change the folder list or start or stop scans; under "view as" nothing can be changed.

## Kept per user
View, open dataset and folder, dataset filters, search and its page, the big-folder filter and page, open or folded sections, the unsaved Add folder form, each table's sort, and whether the folder browser is open, and the last folder opened in it.

## Tables
`mx_added_folders`, `mx_rd_dirs`, `mx_rd_files`, `mx_rd_datasets`, `mx_rd_series`, `mx_rd_state`, created when the module is installed or updated. MX's `backend/db/schema.sql` is the contract with the scanner: MX writes only the folder list (not its `scan_*` columns); the scanner writes the rest. All times are stored in UTC. Nucleo's service needs its own database account: SELECT and UPDATE of the four `scan_*` columns on `mx_added_folders`; SELECT, INSERT and UPDATE on the five `mx_rd_*` tables; no DELETE.
