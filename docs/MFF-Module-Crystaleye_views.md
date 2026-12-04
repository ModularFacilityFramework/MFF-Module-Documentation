# CrystalEye module: the Plates tab and scoring setup

Module `crystaleye`, v0.1.26 (not deployed). For project tabs, plate links and the other routes see `MFF-Module-Crystaleye_projects.md`.

**Not in MFF yet:** pictures, manual scoring and crystal marking. These are in the desktop window only.

## Needs
- Core 0.1.247 or later.
- Nucleo 0.15.0 or later, with these quick requests allowed for MFF and listed in the module's manifest: `user.current`, `setup.saved`, `setup.save`, `usermap.list`, `usermap.set`, `plates.list`, `plate.inspections`, `plate.wells`, `plate.scores`, `plate.conditions`, `plate.location`, `links.plates`, `formats.list`, `screens.list` and `barcode.check` (`setup.get` is no longer used).
- From v0.1.32 the module installs into the MX module (core 0.1.283 or later, `mx` installed).
- Server access setup is for administrators.

## The Plates tab
The tab was called "Overview" before. The project is chosen with core's project tabs.

The left panel has:
- a plate drop-down, sorted "Latest first" (newest created first) or "By barcode" (by the last 4 characters, ignoring case);
- six view tick boxes, of which exactly one is ticked: **Plate map** (default), **Drop**, **Imaging history**, **Drop information**, **Plate list**, **Location**;
- a timeline of inspections (all imaging types), with the latest chosen;
- tick boxes for the scoring models (greyed when the model scored nothing on the plate);
- facts about the plate.

**Read again** reads again.

## Who sees a plate's details
A person sees a plate only if it is linked to a project they can read **and** CrystalEye lists it among their own RockMaker plates (the default, "Mine"; other plates are not shown, and none are shown when RockMaker cannot be read). Facility staff may choose "All" (v0.1.28) and then see every linked plate of the project. Who is staff is decided by CrystalEye's tools (v0.1.33; CrystalEye 1.0.54 or later): the developer account, or the MFF roles `developer`, `administrator` or `facility_manager` as passed by Nucleo (core 0.1.281 or later with role sending on, Nucleo 0.21.0 or later); where no roles are passed, the developer account only. In the Project template the older rule still applies (see "Backend" in `MFF-Module-Crystaleye_projects.md`).

## Plate map
Every well is drawn with its reservoir:

| Format | Layout |
|---|---|
| 3 Drop MRC | Drop 1 top left, reservoir top right, drops 2 and 3 below |
| 2 Drop MRC | Long reservoir on the left, drops stacked on the right |
| 3 Drop MiTeGen | Three in a line |
| Unknown format | Plain grid |

A drop's colour is the mean of the ticked models' counted results on the 0-9 scale, from yellow to red. Ignored classes count for nothing. A scaled result counts as 9 x the model's value. For "Manual", the newest manual score counts. A drop below the colour threshold is not coloured.

## Setup tab
The Setup tab has three pages.
- **Plate links:** see "Plate links setup screen (web)" in `MFF-Module-Crystaleye_projects.md`.
- **Scoring:** the one scoring setup, shared with the desktop window: the score list (0-9, descriptions and colours), the colour threshold and the mapping of each model's classes. It is read and saved through `setup.saved` / `setup.save`, and CrystalEye's tools decide who may save: not all facility staff, but the same staff as for "All".
- **RockMaker users** (v0.1.28; developers and administrators): which RockMaker user an MFF user is. Read and saved through `usermap.list` / `usermap.set`.

v0.1.35 registers the widgets `PlateMapWidget` and `HeatLegend` for CrystalEye's generated screens; the module has no screen tab yet.

## API (under `/api/crystaleye`)

| Route | Notes |
|---|---|
| `GET /plates?projectId` | Now also gives facts for each plate, and `factsError` |
| `GET /view/plate?projectId&barcode` | |
| `GET /view/conditions?projectId&barcode` | |
| `GET /view/location?projectId&barcode` | |
| `GET /view/setup` | Any user of the module |
| `PUT /setup/scoring` | Body `{ setup, basedOn }`. Staff as decided by CrystalEye's tools (see "Setup tab"). `409` if the setup was changed meanwhile |
| `GET /user-map`, `PUT /user-map` | The "RockMaker users" page (v0.1.28). Developers and administrators |

`POST /plate-links/folder` now uses the plate list read live from RockMaker.
