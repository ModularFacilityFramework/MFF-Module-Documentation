# CryoEM module: the EPU import tab

Module `cryoem`, v0.1.85 (the tab was last changed in 0.1.81). The "EPU import" tab, placed before Raw data. It takes sessions that EPU (the microscope's acquisition software) has delivered and, through Nucleo and CREMP, imports them and then copies them into a Raw data folder (`MFF-Module-CryoEM_rawdata.md`).

**Status:** still only tested against stand-ins (core, Nucleo, and a synthetic fixture for the history script). Nothing has run with a real CREMP scan yet.

## From module 0.1.81
The tab is **Add folder** plus a CREMP job, `epu_scan`, that documents the folders into the table `cryoem_epu_sessions`. There are no assumed places. The tab shows nothing until CREMP 1.0.838, Nucleo's grant for `epu_scan` and the database schema are in place.

## Folders and sessions
- **Add folder** adds a folder to look in: a row of `cryoem_added_folders` with tab `epu`, chosen with the shared folder picker (under /home). A folder not on MFF's disc list or not mounted is shown as away. **Remove** only takes it off the list; what was found is kept for if it returns. **Rescan** asks for a new scan.
- Adding a folder, or Rescan, asks Nucleo for the CREMP task `epu_scan` for that folder. The scan documents what the folder holds into `cryoem_epu_sessions`: one row per session found (a session is a folder holding EpuSession.dm or ScreeningSession.dm), with files, directories, bytes, movie count, newest file time and what was recognised. A folder that was not recognised as a session is stored with `is_epu` = 0. The module assumes no layout and offers no places of its own; it shows only what the scan wrote. A row whose folder is no longer found is kept with `gone_since` set. The scan writes only these rows; what Nucleo's database user needs for that: see the internal notes.
- The table's "folders" are those session rows, with the states below. Filters: search, state, place; every column has the shared sort buttons; the tab, filters and sort are kept per user.

## States
A session row shows one of:
- **Arrived**.
- **Importing**, **Import failed**, **Imported**: the state of its import.
- **Copying**, **Copy failed**, **Copied**: the state of its copy.
- **In Raw data**: the copy's destination matches the path of a Raw data dataset.

## Buttons
**Import from EPU** runs CREMP's task `import_epu`, with the parameter `source_dirs`.

**Copy from EPU** runs CREMP's task `copy_epu`. Its parameters:
- `source_import_job`: the import's Nucleo job number, written `J<n>`.
- `dest_dir`: a folder inside a Raw data folder.
- `atlas_picker` and `collection_picker`: chosen from the lists that the Nucleo quick requests `atlases.list` and `collections.list` return for the import job.
- `copy_threads`: 1 to 32 (default 6).
- `dose_floor`: 0 to 75 (default 30).
- `dose_k_lo`: 1 to 10 (default 4). `dose_k_hi`: 1 to 10 (default 2.5).
- `dry_run`: CREMP's own `copy_epu` option, off by default. A dry run is still a real Nucleo job, shown like any other. The tab labels it "Dry run (copies nothing)", on the strength of CREMP's description; this has not been tested.

A **Cancel** button cancels a job.

## How the jobs run
- Jobs run as the signed-in user, through `coreApi.nucleo` (see "Nucleo jobs" in `MFF-Core_module-core-api.md`).
- The Nucleo app is `cremp`. The module's manifest lists the tasks `rawdata_scan`, `epu_scan`, `import_epu` and `copy_epu` under `nucleoTasks`, and the quick requests `atlases.list` and `collections.list` under `nucleoQuick` (`MFF-Core_module-manifest.md`). On Nucleo's side, `epu_scan` as well as `import_epu` and `copy_epu`, and the two quick requests, must be allowed for MFF. The scan needs CREMP 1.0.838 or later.
- Job keys: `cryoem:epu:import:<hash>` for an import, and `cryoem:epu:copy:<import id>:<hash>` for a copy.

## Page rights (Setup → Preferences → Access)
- `epu`: see the tab.
- `epu_run`: add and remove folders, run jobs, cancel them, and read in the history (see below).

## Tables
After updating, **Apply Schema** for CryoEM (Setup → Preferences → Database) adds the three tables below. Nothing existing changes.
- `cryoem_epu_sessions`: written by the scan (see "Folders and sessions").
- `cryoem_epu_jobs`: the jobs the module asked for. Nucleo's final state is kept once a job has finished.
- `cryoem_epu_events`: old CREMP events, for display only.

## Old CREMP history
A manager button, **Read old CREMP events…**, takes a JSON file. It is a file format, so its dates are ISO 8601:
```json
{
  "format": "cryoem_epu_history",
  "version": 1,
  "events": [
    {
      "project": "...", "job": "...",
      "kind": "import",
      "state": "succeeded",
      "started": "...", "ended": "...",
      "source": "...", "dest": "...",
      "files": 0, "failed": 0, "bytes": 0,
      "error": "..."
    }
  ]
}
```
- `kind` is `import` or `copy`. `state` is `succeeded`, `failed` or `cancelled`. `started` and `ended` are ISO 8601 dates and times.
- An event shows on the session folder whose path matches. The others show under "Other past events".
- Besides the button, a one-time script in the module repo, `tools/epu_history_from_old_cremp.py`, is run by whoever has access to the old CREMP database (arguments `--storage`, `--db`, `--apply`, `--user-id`).
- The old CREMP projects are still not brought into MFF; only events are shown.
