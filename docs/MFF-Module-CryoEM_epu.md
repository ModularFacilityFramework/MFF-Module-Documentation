# CryoEM module: the EPU import tab

Module `cryoem`, v0.1.79. The "EPU import" tab, placed before Raw data. It takes sessions that EPU (the microscope's acquisition software) has delivered and, through Nucleo and CREMP, imports them and then copies them into a Raw data folder (`MFF-Module-CryoEM_rawdata.md`).

**Status:** tested only against stand-ins for core and Nucleo. It has not been tried with a real core or a real Nucleo.

## From module 0.1.81
The tab is **Add folder** plus a CREMP job, `epu_scan`, that documents the folders into the table `cryoem_epu_sessions`. There are no assumed places. The tab shows nothing until CREMP 1.0.838, Nucleo's grant for `epu_scan` and the database schema are in place. The sections below describe module 0.1.79; where they differ from this, this section is the newer.

## Places and session folders (module 0.1.79)
- A **place** is a folder where EPU sessions arrive. Places are added and removed in the tab (**Add folder**).
- Each direct sub-folder of a place is one **session folder**.
- Places are stored as rows of the module's added-folders table (`cryoem_added_folders`), with tab `epu`.

## States
A session folder shows one of:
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
- The Nucleo app is `cremp`. The module's manifest lists the tasks `import_epu` and `copy_epu` (besides the existing `rawdata_scan`) under `nucleoTasks`, and the quick requests `atlases.list` and `collections.list` under `nucleoQuick` (`MFF-Core_module-manifest.md`). On Nucleo's side, those two tasks and the two quick requests must be allowed for MFF.
- Job keys: `cryoem:epu:import:<hash>` for an import, and `cryoem:epu:copy:<import id>:<hash>` for a copy.

## Page rights (Setup → Preferences → Access)
- `epu`: see the tab.
- `epu_run`: add and remove places, run jobs, cancel them, and read in the history (see below).

## Tables
After updating, **Apply Schema** for CryoEM (Setup → Preferences → Database) adds the two new tables below. Nothing existing changes.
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
- The old CREMP projects are not brought into MFF.
