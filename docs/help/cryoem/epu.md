---
title: EPU import
audience: all
updated: 04/12/2026
---

This tab lists the sessions that arrived from the microscope (EPU) and what has happened to each. You can search and filter by state and folder.

## States {#states}

| State | Meaning |
|---|---|
| Arrived | The session is there; nothing has been done with it |
| Importing, Imported, Import failed | The import step |
| Copying, Copied, Copy failed | The copy step |
| In Raw data | The copy is a dataset in the Raw data tab; **Open in Raw data** shows it |

## Import and copy {#what-to-do}

If you may run these steps:

1. Press **Import from EPU** on the session and wait until it is **Imported**.
2. Press **Copy from EPU…**. Tick the atlases and collections you want, choose the data folder to copy into and give the new folder a name.
3. Leave **CREMP settings** as they are unless facility staff say otherwise. **Dry run** is meant to copy nothing.
4. Press **Copy**. **Cancel** on the session stops a job that is waiting or running.

**Other past events** lists imports and copies from the earlier system that match no session here.

<!-- staff -->
## Setting up EPU import {#epu-setup}
- **Add folder** adds a place where sessions arrive, and asks for it to be scanned. **Rescan** scans it again. **Remove folder** only takes it off the list.
- A folder shown as "not recognised as an EPU session" was found but does not look like a session.
- **Read in old CREMP events…** takes a prepared JSON file of past events.
- Running the steps needs the permission "EPU import: run".
<!-- /staff -->
