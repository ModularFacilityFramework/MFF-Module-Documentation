# CryoEM "Raw data": table contract for an outside scanner (module 0.1.59, commit e4d3f21, 30/11/2026; Rescan rules added for module 0.1.66, commit a5606bb)

For whoever writes the scanner that fills the Raw data tables (module 0.1.49 and later).

The module **does not scan**. It adds and removes folders, shows what the scanner writes, and keeps
people's typed corrections. The scanner is the only writer of the scan records. Table definitions are the module's
schema (`backend/db/schema.sql`, which is the authority); the module owns it.

## 1. Final table definitions
```sql
CREATE TABLE IF NOT EXISTS cryoem_added_folders (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  tab VARCHAR(12) NOT NULL,
  path_hash CHAR(64) NOT NULL,
  path VARCHAR(4096) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL,
  disc_point VARCHAR(4096) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL,
  disc_source VARCHAR(500) NOT NULL,
  added_by BIGINT NOT NULL,
  added_by_name VARCHAR(200) NOT NULL DEFAULT '',
  added_at BIGINT NOT NULL,
  removed_at BIGINT NULL,
  scan_state VARCHAR(12) NOT NULL DEFAULT 'never',
  scan_started_at BIGINT NULL,
  scan_finished_at BIGINT NULL,
  scan_error TEXT NULL,
  UNIQUE KEY uq_tab_path (tab, path_hash)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS cryoem_rd_datasets (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  folder_id BIGINT NOT NULL,
  path_hash CHAR(64) NOT NULL,
  path VARCHAR(4096) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL,
  container VARCHAR(10) NOT NULL DEFAULT '',
  name VARCHAR(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL,
  path_key VARBINARY(1500) NOT NULL,
  folder_year SMALLINT NULL,
  loose TINYINT(1) NOT NULL DEFAULT 0,
  year_edit SMALLINT NULL,
  place_edit VARCHAR(200) NULL,
  sample_edit VARCHAR(255) NULL,
  date_edit VARCHAR(10) NULL,
  edited_by BIGINT NULL,
  edited_at BIGINT NULL,
  first_seen BIGINT NOT NULL,
  gone_since BIGINT NULL,
  run INT NOT NULL DEFAULT 0,
  run_open TINYINT(1) NOT NULL DEFAULT 0,
  run_mode VARCHAR(8) NULL,
  run_started BIGINT NULL,
  scan_state VARCHAR(12) NOT NULL DEFAULT 'never',
  scanned_at BIGINT NULL,
  scan_seconds INT NULL,
  scanned_mode VARCHAR(8) NULL,
  rules_version INT NULL,
  files BIGINT NULL,
  links BIGINT NULL,
  bytes BIGINT NULL,
  dirs BIGINT NULL,
  gone_files BIGINT NULL,
  kinds TEXT NULL,
  unknown_ext TEXT NULL,
  problems TEXT NULL,
  UNIQUE KEY uq_path (path_hash),
  KEY idx_folder (folder_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS cryoem_rd_dirs (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  dataset_id BIGINT NOT NULL,
  parent_id BIGINT NOT NULL DEFAULT 0,
  name VARBINARY(255) NOT NULL,
  rel VARCHAR(4096) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin NOT NULL,
  name_key VARBINARY(768) NOT NULL,
  path_key VARBINARY(1500) NOT NULL,
  mtime_ns VARCHAR(24) NULL,
  mtime BIGINT NULL,
  run INT NOT NULL DEFAULT 0,
  state VARCHAR(12) NOT NULL DEFAULT 'new',
  gone_since BIGINT NULL,
  files BIGINT NOT NULL DEFAULT 0,
  links BIGINT NOT NULL DEFAULT 0,
  bytes BIGINT NOT NULL DEFAULT 0,
  UNIQUE KEY uq_child (dataset_id, parent_id, name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE IF NOT EXISTS cryoem_rd_files (
  dir_id BIGINT NOT NULL,
  name VARBINARY(255) NOT NULL,
  name_key VARBINARY(768) NOT NULL,
  size BIGINT NOT NULL,
  mtime BIGINT NOT NULL,
  kind TINYINT UNSIGNED NOT NULL,
  gone_since BIGINT NULL,
  PRIMARY KEY (dir_id, name)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```
A database that had 0.1.49 or 0.1.50 applied still has a column `rescan_requested_at`; it is not used.
Ask the module's owner for any further column.
`cryoem_added_folders` holds what people set; you never insert or delete in it.

## 2. How a scan is asked for
**Decided (30/11/2026):** on **Add folder** and on **Rescan** the module sends the scan request to Nucleo through MFF-core. Nothing watches the tables.

- The job: app `cremp`, task `rawdata_scan`, params `{"folder_id": <cryoem_added_folders.id>}`, key `cryoem:folder:<id>:<added_at>`. While a job with that key has not finished, submitting again returns it and starts no second one. `added_at` is in the key so that a folder removed and added again gets a new job, not the old one, which stops without writing on the row (one exception: section 3). On "Remove folder" the module cancels the folder's unfinished job, after setting `removed_at`; if it cannot, the task must still stop on seeing `removed_at`.
- The task scans the folder it is given, if that row has `tab='rawdata'` and `removed_at IS NULL`.
- **Add folder** (also adding a removed one again, on the same row and id) writes `scan_state='never'`, the other `scan_*` columns NULL, `removed_at` NULL and `added_at` = now.
- **Sending needs MFF-core 0.1.245 or later with Nucleo set up (Nucleo 0.10.0 or later). Every request names the MFF user who made it (see "Nucleo jobs" in `MFF-Core_module-core-api.md`).** If a request cannot be sent, the folder is still added and the tab says why; "Rescan" asks again. A task must not assume that every added folder has a job.
- There is no Stop and no nightly switch, and the module schedules nothing. Stopping a job is Nucleo's cancel; removing the folder (`removed_at`) also means stop. A periodic rescan, if wanted, is for Nucleo or CREMP to schedule.
- **A folder scan covers all its datasets.** Quick or full is the scanner's choice, recorded in `scanned_mode`: full for a dataset never scanned, else quick, and a full now and then, because quick misses a file rewritten in place.

## 3. Folder scan state (`cryoem_added_folders`, shown in the tab)
| `scan_state` | Meaning (the tab's wording in brackets) |
|---|---|
| `never` | set only by the module ("Not scanned yet") |
| `running` | set at the start ("Scanning… since <scan_started_at>") |
| `ok` | ended, nothing to report ("Scanned") |
| `incomplete` | ended with problems, or stopped; reason in `scan_error` ("Scan incomplete") |
| `error` | the task could not do the scan; reason in `scan_error` ("Scan failed") |
| `unreachable` | disc not available or file server not answering; nothing judged ("The scanner could not reach it") |

- At the start: `scan_state='running'`, `scan_started_at`=now, `scan_error`=NULL. **Leave `scan_finished_at`**: the
  tab shows it as "Last scan".
- At the end: the state, `scan_finished_at`=now, `scan_error` = NULL for `ok`, else plain sentences for a person.
- A scan that cannot run (for example, a table cannot be read) sets the folder's `scan_state` to `error`, puts the reason in `scan_error` and sets `scan_finished_at`, where it can still write the row.
- A job cancelled before it looked at anything sets `incomplete` with `scan_error` "The scan was stopped before it started: nothing was looked at."
- `running` is not proof of life: a killed job can leave it. `running` itself only says since when. Rescan stays possible.
- The folder's row cannot show every failure: a job that never starts leaves it unchanged, and a killed job, or a record write that Nucleo refuses, leaves `running`. Only the Nucleo job tells these apart; the module's tab shows the job's state beside the scanner's own account.
- **A job must not write on a folder removed, or removed and added again, while it ran** (one exception below).
  Every write to a folder's row requires its `id`, `tab = 'rawdata'`, `removed_at IS NULL` and the `added_at` the job read.
  One exception, only when the job's first read of the row did not succeed, so it does not know `added_at`: it may write
  the `error`, or the `incomplete` of a job cancelled during that read, on `id`, `tab` and `removed_at IS NULL` alone.
  Once a job has read the row, every write to it requires `added_at`.

## 4. What may be looked at
**Changed in module 0.1.59: the lists of places are gone.** There is no `cryoem_places` table and no `cryoem_rd_state` table or `places` row, and no allowed or excluded places. **Do not read either table**, even where an older database still has them. A scanner that waits for the `places` row, or requires an `allowed` row, would scan nothing: it must change.

**Deploy together:** module 0.1.59 and a scanner changed to these rules must go live together. A scanner that still reads the two tables fails or looks at nothing without them, and a changed one used with an older module would ignore that module's excluded places.

- Only folders in `cryoem_added_folders` with `tab='rawdata'` and `removed_at IS NULL`.
- **Nothing outside `/home`**: a data folder is inside `/home` and never `/home` itself. Compare the path text ('/' boundary) before any disc call, whatever a row says (rows made by earlier versions may point elsewhere). Everything inside such a folder may be looked at, subject to the rules below.
- A stored dataset path outside the added folder is passed over and never judged gone.
- A missing disc is found by the disc identity rules below.
- **Read the folder's row again before each batch of disc work (finding the datasets, or a batch of at most 500 directories or about 20,000 entries; not before every single listing). If it cannot be read, look at nothing.** If the folder is removed, stop the work on it.

### Disc identity and file servers
- Mounts are read from `/proc/self/mountinfo` (reading it cannot hang on a dead disc). The mount of a path is the
  one with the longest mount point that holds it; of two on the same point the later one counts.
- A folder stores its mount point and mount source at the time it was added. It is available only while its path's
  mount has the same two strings. Check **before** a piece of disc work and **again after** it; if it changed,
  discard what was read. A disc that is away is never an empty folder: nothing on it is judged.
- File server: for a type starting `nfs` whose source has a ':', the text before the ':'; otherwise the whole
  source (so mounts that share one source string count as one server).
- Time limits the module used: 5 minutes for finding datasets, 15 for a batch of up to 500 directories or about
  20,000 entries. A disc process that cannot be killed marks its server stuck: no more work until it ends.
- The module ran at most 2 scans at once and 1 per file server, and disc work in a separate process with the time
  limits above. Keep these protections or better.
- The folder row's disc is `disc_point` and `disc_source`. If they do not match: `unreachable`, nothing judged.

### Only ever read
List directories and `lstat` entries. Open no file, follow no link, write nothing in a data folder. Before listing
a directory, check that the whole way to it is real directories with no link. A link is recorded as a file row of
kind link; its target is never asked for.

## 5. Meaning of the columns
### Common
- Times: integer **milliseconds since 1970 (UTC)**. Only `cryoem_rd_dirs.mtime_ns` is different: the directory's
  own modification time in **nanoseconds, as a decimal string**.
- `path_hash`: SHA-256, lower-case hex, of the UTF-8 path. For a "loose files" dataset it is the hash of
  `loose`, one NUL byte, then the path.
- Stored paths are absolute, normalised, without a trailing slash. Names are stored as their UTF-8 bytes.
- **A name that is not valid UTF-8 is not recorded.** It is counted and reported in `problems`, and that directory
  is treated as not fully listed (`mtime_ns` NULL, `run` 0). Linux names (255 bytes at most) fit the columns.
  A folder path typed into the app is refused above 2000 bytes. There is no special handling of a deeper path that
  would exceed 4096 characters.
- The `VARBINARY` columns (names and sort keys) hold those UTF-8 bytes unchanged: they must compare byte for byte.


### Natural sort key (`name_key`, `path_key`)
Unicode NFKD; drop combining marks U+0300–U+036F; lower-case; replace each run of digits by: two decimal digits
giving its length after leading zeros are stripped (a lone zero stays; length capped at 99), then those stripped
digits. UTF-8 bytes, cut to 768 for a name, 1500 for a path. Datasets: `path_key` is of the full path. Directories:
`name_key` of the name, `path_key` of `rel`. Files: `name_key` of the name.

### cryoem_rd_datasets
| Column | Meaning |
|---|---|
| folder_id, container, name, folder_year, loose | set each time the folder is found. container = year folder's name relative to the added folder, '' if directly in it. loose row: name '' and path = the folder that holds the loose files |
| first_seen / gone_since | first found (never change it) / set while not found (keep the first value) |
| year_edit, place_edit, sample_edit, date_edit, edited_by, edited_at | **typed by people; never write them** (the grants do not allow it) |
| run | the dataset's scan number. From module 0.1.66 the module relies on it: see "What the module relies on for Rescan" in section 6 |
| run_mode, run_started | your bookkeeping; the page ignores them |
| run_open | 1 while you are scanning this dataset (page: "Scanning"), 0 when done. Reset one left at 1 by a killed job |
| scan_state | 'never', 'complete', 'incomplete' (no other values) |
| scanned_at, scan_seconds, scanned_mode | of the last scan that reached its end; the page shows them |
| rules_version | the kind rules used |
| files, links, bytes, dirs, gone_files, kinds, unknown_ext | totals, below. NULL until scanned |
| problems | JSON array of sentences, or NULL; at most 20, the last then "And N more." |

Required on insert (no default): folder_id, path_hash, path, name, path_key, first_seen. The page works out place,
sample and date from `name` itself; do not store guesses. Unique key: path_hash.

### cryoem_rd_dirs
Unique key (dataset_id, parent_id, name). Required on insert: dataset_id, name, rel, name_key, path_key.
parent_id 0 = the dataset folder itself (name '', rel ''). rel = path from the dataset folder, '/'-separated.
mtime = its modification time in ms, for display. state 'new', 'ok', 'unreadable'. run = the scan that last dealt
with it fully. mtime_ns NULL = list it again.

### cryoem_rd_files
Primary key (dir_id, name); no dataset id: a file belongs to a dataset through its directory. All columns but
gone_since are required. One row per non-directory entry, links included. size and mtime are the entry's own
(`lstat`; mtime in whole ms, rounded down): for a link, those of the link. kind = number below.

### Totals
Worked out from rows with `gone_since IS NULL`.
- Per directory, including everything under it: `files` = entries that are not links, `links` = links, `bytes` =
  sum of sizes of non-links. Added up deepest first over directories that are not gone; gone ones hold zeros.
- Dataset: files, links, bytes = those of the root directory; dirs = number of directories not gone (root
  included); gone_files = number of file rows with gone_since set.
- `kinds`: JSON object, kind key -> [count, bytes], only kinds present; "link" has bytes 0.
- `unknown_ext`: JSON array of [extension, count] for kind "other", 20 commonest. Extension = '.' plus the
  lower-cased text after the last '.', or '' if the name has no '.' after its first character (a name that
  starts with '.' gives ''); cut to 40 characters.

### Kinds (stored numbers; never reuse one). Rules version 2
1 movie, 2 micrograph, 3 reference (gain or defect), 4 tilt, 5 metadata, 6 overview, 7 processing, 8 text,
9 archive, 10 link, 11 acquisition (key "acquisition"), 0 other.

**Kind 11** (rules version 2; from CREMP's report on its 1.0.837 change, not yet checked against a real scan): a file named exactly `cremp_acquisition.json`. Other spellings or suffixes do not count, and a link with that name stays kind 10. It takes such a file before rule 9 below would. The page labels it "Acquisition values" (module 0.1.75).
- A dataset's `kinds` totals gain the key "acquisition".
- Scanners up to CREMP 1.0.835 record the file as kind 5 (metadata). At the first scan under rules version 2, the kinds are worked out again from the stored names.
- No schema or grant change. A scan does not flag a dataset that lacks the file.

From names only, case-insensitive; extension = text after the last '.', empty if the only '.' is first.
"image" = tif tiff mrc mrcs dm3 dm4 eer. "Folders" = every folder name from the dataset folder down.
First rule that matches wins:
1. a link -> link
2. ext gz zip tar tgz bz2 tbz2 xz txz 7z rar zst -> archive
3. ext gain -> reference
4. (image or ext txt) and the name matches `(^|[^a-z])(gain|defects?)(s|ref|reference|map|norm)?([^a-z]|$)|gainref|countref|superref`,
   or an image in a folder matching `^gains?(ref)?$` -> reference
5. ext eer -> movie
6. image and name matches `fractions|frames|movie` -> movie
7. ext st, rawtlt or tlt; or image and name matches `tilt[ _-]?series|(^|[ _.-])ts[ _-]?\d+([ _.-]|$)` -> tilt
8. other images: in a folder named exactly one of processing processed relion cryosparc motioncorr motioncor2
   ctffind extract import class2d class3d refine3d postprocess picking autopick topaz particles -> processing;
   else mrcs -> processing; else micrograph
9. ext mdoc xml sxml star json yaml yml dm -> metadata
10. ext jpg jpeg png gif bmp -> overview
11. ext cs map ccp4 pkl npy npz pdb cif mrcc bild ctf rec ali -> processing
12. ext log txt csv tsv out err pdf doc docx xls xlsx ppt pptx md rtf html htm -> text
13. other

The rules are yours to apply (the module only shows the numbers). If you change them, raise `rules_version`, work
the kinds out again from stored names (folders = `rel` split at '/'), and tell the module's owner: a **new** number needs a
module change before the page can name it.

## 6. Scan rules
**Never delete a row.** What is no longer there gets `gone_since`.

### Finding datasets
- Year folder name: `^(19[89]\d|20\d\d)$`.
- If the added folder's own name is a year, its subfolders are datasets, with that folder_year.
- Otherwise: its subfolders with year names are year folders (their subfolders are datasets); its other subfolders
  are datasets with folder_year NULL ("year not recognised").
- At both levels: folders whose name starts with '.' are left out;  a folder that is
  a mount point is not listed and is reported; any non-directory (a link to a folder too) counts as a loose
  entry, and a level with loose entries gets one "loose" dataset.
- Found: insert, or update folder_id, container, name, folder_year, loose and clear gone_since (hand edits and
  scan columns stay).
- A known dataset becomes gone only if it was not found, its stored path is inside the added folder, it is not on another disc mounted inside, and either its own container was listed successfully, or the added folder itself
  was listed and that year folder is no longer in it. Marking gone also sets run_open 0.
- Problems met while finding datasets belong in the folder's `scan_error` (state `incomplete`).

### Scanning one dataset
- **No resuming an old run** (changed for module 0.1.66): each dataset a job starts gets run + 1, together with run_open 1 (see below).
- Walk directory by directory from the root row. A loose dataset records only the files directly in the folder.
- Quick: a directory whose current mtime in ns equals the stored mtime_ns is not listed; mark it ok with this run
  and queue its known children that are not gone. (So a file rewritten in place is not noticed by a quick scan.)
- Take the directory's mtime **before** listing it. Store mtime_ns only if it is older than 10 minutes, nothing
  vanished during the listing, no name was unreadable and nothing was passed over; otherwise NULL.
- Passed over and reported in problems: a subfolder that is a mount point.
- Each directory's changes are one transaction. If something was passed over or a name unreadable, its run is
  stored as 0: it was not dealt with fully.
- **Gone** is set only from a successful listing of the directory that held the thing: a stored file not in it, or
  a child directory not in it (then its whole subtree and files). Never for what was passed over. A file row never gets a new gone_since once it has one.
- **Revived:** a file seen again is updated with gone_since NULL. A directory seen again gets gone_since NULL and
  mtime_ns NULL; its files stay gone until it is listed.
- A directory that is unreadable (state 'unreadable', mtime_ns NULL) or disappeared during the scan keeps its
  records; it is reported and the scan ends 'incomplete'.
- End: recompute totals; run_open 0; scan_state 'incomplete' if there is any problem, else 'complete'; set
  scanned_at, scan_seconds, scanned_mode, rules_version, problems.
- A dataset scan that cannot go on (disc away, dataset folder cannot be opened, error, stopped):
  recompute totals; scan_state 'incomplete', problems = reason first; run_open 0. What was written stays.
- Do not scan a dataset that is gone, or whose folder is removed or not available.

### What the module relies on for Rescan (module 0.1.66)
The module writes none of the scanner's scan columns for this. It keeps its Rescan marks in its own table `cryoem_rd_rescans`, which the scanner never writes. It relies on this:
- Each dataset a job starts gets `run` + 1 with `run_open` = 1 in one commit before any change to its directories, files or totals. Finding datasets comes first: the job upserts the row of every dataset it finds (including `folder_id`, `container`, `name`, `folder_year`, `loose`, and `gone_since` cleared) before it starts any of them. If a later rules version changes the kinds of stored files, those updates go in the same commit as the new run. The same commit also sets `scan_state` 'incomplete' unless it is 'never'.
- `run_open` = 0 and the final `scan_state` are written in one update at the end of a dataset's scan;
- A run left open by a killed job and closed by a later one gets `run_open` = 0 in one update with `scan_state` 'incomplete' and a `problems` sentence ('never' stays 'never'). Marking a dataset gone writes only `gone_since` and `run_open` = 0.
- `'complete'` is written only by a run that finished without problems;
- the scanner never deletes, replaces or re-inserts dataset rows.

## 7. Rights the scanner's database account needs
Nothing more than: read `cryoem_added_folders`; update only the four
`scan_*` columns of `cryoem_added_folders`; read, insert and update `cryoem_rd_datasets` (never the six typed
columns, granted column by column), `cryoem_rd_dirs` and `cryoem_rd_files`; temporary tables if the writing tool
needs them. No delete, no schema changes. Rights given earlier on `cryoem_places` and `cryoem_rd_state` are no longer needed.
