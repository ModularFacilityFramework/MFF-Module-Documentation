---
title: CryoEM tabs
audience: all
updated: 04/12/2026
---

The CryoEM page has one row of tabs. Which ones you see depends on your access.

## The tabs {#tabs}
- [Projects at the top of the page](cryoem/cryoem#projects)
- [Sample](cryoem/cryoem#sample)
- [Proposal](cryoem/cryoem#proposal)
- [EPU import](cryoem/cryoem#epu-import)
- [Raw data](cryoem/cryoem#raw-data)
- [Export to cryoSPARC](cryoem/cryoem#export)
- [cryoSPARC](cryoem/cryoem#cryosparc)
- [Overview](cryoem/cryoem#overview-tab)

## Projects at the top of the page {#projects}
Samples and proposals belong to a project. Pick the project in the tabs at the top; the Sample and Proposal tabs then show that project's records, and a new record is saved in it.

- If you can only read a project, its records are greyed and the reason is shown.
- To move a saved record, open it, press **Move to another project…**, pick the project and save.
- Records made before projects existed are under the **Project template** tab.
- EPU import, Raw data and cryoSPARC show the facility's discs and are not filtered by project.

## Sample {#sample}
Tell the facility what you are bringing.

1. Pick a project, then press **+ New Sample**.
2. Give an **Acronym** (the only field you must fill in).
3. Add each part of your sample with **+ DNA**, **+ RNA** or **+ Protein**, with its name, size in kDa, number of copies, function and sequence. A part without a name is not saved.
4. Fill in what you know: assembly size, symmetry, buffer and pH, quantity, concentration, what happens to leftover sample, your scientific question and what you expect from the microscope.
5. Press **Save**.

The **Nomenclature** line (for example *Heterotetramer, A2B2*) is worked out from the parts and their copies. Type in **Override** if you want other words.

In the list, **Edit** opens a sample again.

## Proposal {#proposal}
Write the BAG time request step by step and export it as a Word file.

1. Pick a project, then press **+ New proposal**.
2. Give a **Proposal title**. It is only for finding your draft; it is not printed.
3. Check the **Applicant**, job status and group. You can pick from the list or type your own.
4. Fill in the safety declaration (protein acronym, function, expression organism) and the nature of the sample. **Insert** copies in the details of a sample from the Sample tab.
5. Add pictures: atlas, screening micrographs, 2D classes and 3D maps.
6. Give particle size, mass and symmetry, the pixel size you want, how many particles per micrograph and micrographs (or how many tomograms), number of samples and grid type.
7. Press **Save draft**, or **Save and export .docx** to download the filled form.

### Pictures {#proposal-pictures}
- Click a picture area, then paste with Ctrl+V; or drop files on it; or press **Upload files…**.
- PNG, JPEG or GIF, up to 8 MB each and 12 per area.
- Click a picture to see it at full size; **×** removes it.
- A new proposal is saved first when you add its first picture.

**Delete** in the list removes a proposal, after asking you.

## EPU import {#epu-import}
This tab lists the sessions that arrived from the microscope (EPU) and what has happened to each. You can search and filter by state and folder.

| State | Meaning |
|---|---|
| Arrived | The session is there; nothing has been done with it |
| Importing, Imported, Import failed | The import step |
| Copying, Copied, Copy failed | The copy step |
| In Raw data | The copy is a dataset in the Raw data tab; **Open in Raw data** shows it |

If you may run these steps:

1. Press **Import from EPU** on the session and wait until it is **Imported**.
2. Press **Copy from EPU…**. Tick the atlases and collections you want, choose the data folder to copy into and give the new folder a name.
3. Leave **CREMP settings** as they are unless facility staff say otherwise. **Dry run** is meant to copy nothing.
4. Press **Copy**. **Cancel** on the session stops a job that is waiting or running.

**Other past events** lists imports and copies from the earlier system that match no session here.

<!-- staff -->
### Setting up EPU import {#epu-setup}
- **Add folder** adds a place where sessions arrive, and asks for it to be scanned. **Rescan** scans it again. **Remove folder** only takes it off the list.
- A folder shown as "not recognised as an EPU session" was found but does not look like a session.
- **Read in old CREMP events…** takes a prepared JSON file of past events.
- Running the steps needs the permission "EPU import: run".
<!-- /staff -->

## Raw data {#raw-data}
A record of the datasets on the facility's discs. MFF shows file names, sizes and dates; it does not change your data.

### Datasets {#datasets}
- Datasets are grouped by year. Filter by year, place, kind of file, or search by place, sample, date or folder name.
- Place, sample and date are guessed from the folder name. **check** beside a date means it is not certain.
- Click a folder name to browse inside it: folders, files, their kind (a guess from the name), size and date.
- **Search files** finds files in all datasets: give part of a name, a kind or a dataset.

| State | Meaning |
|---|---|
| Never scanned | No file is recorded yet |
| Scanning… | A scan is running |
| Waiting for rescan | A new scan was asked for; what you see is from before |
| Not rescanned | The new scan did not reach this dataset |
| Complete | The last scan went through |
| Incomplete | The last scan did not finish, or could not read everything |
| Folder not found, Disc not available, Not looked at | The data cannot be reached now; earlier records are kept |

<!-- staff -->
### Managing data folders {#data-folders}
- **Add folder** adds a data folder and asks for a scan. The expected layout is data folder, then year, then dataset.
- **Rescan** makes all datasets of that folder wait until they are really scanned again. It does not list again folders whose date has not changed.
- **Remove folder** takes it off the list; what was recorded and typed is kept.
- **Edit** on a dataset corrects year, place, sample or date. **Back to the guess** removes your corrections.
- These need the permission "Raw data: manage".
<!-- /staff -->

## Export to cryoSPARC {#export}
One click makes a cryoSPARC project or workspace for a dataset, imports the movies and queues the processing.

### Before you start {#export-before}
- You need the export permission. The button is in the last column of the Raw data tab.
- The dataset must be scanned and its disc available. If the button is off, hover over it to see why.
- MFF can only make an export for a person it can act as in cryoSPARC. If it cannot do so for you, the window says why: ask facility staff.

### What to do {#export-steps}
1. Press **Export to cryoSPARC** on the dataset. The window is filled in as far as possible.
2. **Movies to import**: check which set of files is chosen.
3. **Gain reference**: check the choice (see [gain](cryoem/cryoem#export-gain)).
4. **Where**: a new project (choose its folder) or a new workspace in an existing project. Check the titles.
5. **Import Movies**: check pixel size, total dose, voltage and Cs. Fill in any that are empty.
6. **Processing**: leave the jobs ticked, or untick those you do not want.
7. **Sharing** (new project only): choose who gets read-only or full access. Nobody is chosen for you.
8. Press **Export to cryoSPARC** at the bottom. If it is off, the reasons are listed under it.

The window closes when the export is accepted. Open it again to follow progress under **Exports of this dataset**.

**Reset** drops your changes and goes back to the filled-in values. **Read cryoSPARC again** reads projects and people afresh.

### Gain reference {#export-gain}
- MFF picks a gain file when it knows one. You can choose another.
- A gain marked **estimated (RELION)** was worked out from the images, not supplied with the microscope. It is only picked when no supplied gain is recorded.
- **Gain from another folder…** looks for gain files elsewhere.
- Choose **None** only if your movies are already gain-corrected.
- MFF sets no flip or rotation. Set them if your gain needs it.

### Acquisition values {#export-values}
Pixel size, total dose, voltage and Cs are read only from the acquisition values file that is written when a session is copied. If the dataset has no such file, or its entries disagree, the box is left empty and you type the value.

### Processing jobs {#export-jobs}
Import Movies, Patch Motion Correction, Patch CTF Estimation, Curate Exposures, Micrograph Denoiser and Micrograph Junk Detector run one after the other. Unticking one also turns off those that need it.

- **Only this many movies** gives a quick trial on part of the data.
- **CTF fit resolution cut-off**: micrographs with a worse (larger) value are left out. If you leave it empty, 7 Å is used.
- The number of GPUs per job follows your cluster limit, at most 4.
- **Queue the jobs at once** is ticked. Untick it to have the jobs built but not started.

### Sharing and e-mails {#export-sharing}
- A new project is shared **after** the last job has finished, not when it is made.
- When all is done, one e-mail goes to you and to everyone given access.
- If a job fails, you are e-mailed and the project is not shared by itself. In the export's history, **Share now** shares it.
- **Send the finished e-mail again** is in the history of a finished export, for the person who made it and administrators.

### If something goes wrong {#export-problems}
| In the history | What to do |
|---|---|
| Failed | Read the message, correct what it says and export again |
| Failed: followed by a job name | That job failed in cryoSPARC: look there. The project is not shared by itself |
| Stopped | **Continue** makes only what is missing |
| Outcome unknown | Look in cryoSPARC first; **Continue** is possible after a few minutes |
| Left unfinished | You closed it with **Close export**; nothing in cryoSPARC was changed |
| Not shared | Read the reason, then use **Share now** |

## cryoSPARC {#cryosparc}
Shows cryoSPARC's project folders, grouped by research group.

- **Dashboard**: discs, size per group, projects by state, and how up to date the figures are.
- **Projects**: one row per project folder with files, links, size, state and who it is shared with. Search by title, folder, number or owner. Open a row for details.
- **Shared with** points out people who are not in the project's group.
- **Recount** in an opened row counts that folder again.

"No record" means MFF has seen no cryoSPARC record for a folder. It does **not** mean the folder is safe to remove.

<!-- staff -->
### Managing cryoSPARC projects {#cryosparc-manage}
These need the permission "cryoSPARC: manage".

- **Add folder** adds a folder to search for projects. **Recount all** counts every folder again.
- A group is usually taken from the folder name. Where it is not, give it by hand, also for several ticked rows at once.
- Actions on a project, when switched on. At present **Delete** and **Remove intermediate files** work only on a test project:

| Action | What happens | Can it be undone? |
|---|---|---|
| Detach | cryoSPARC stops using the project; files stay | Attach again in cryoSPARC |
| Remove intermediate files | Intermediate outputs are deleted, final results kept | No |
| Delete | Jobs, the whole folder and the records are removed | No |
| Delete records | Records of a detached project are removed; files stay, no space is freed | No |

- A greyed button says why in the opened row. Nobody should be using a project while you act on it.
- Read the confirmation carefully; some actions ask you to type a number.
- **Outcome unknown**: look in cryoSPARC, then press **Dismiss**.
<!-- /staff -->

## Overview {#overview-tab}
This tab is not in use yet.

<!-- staff -->
## Page Access {#page-access}
Choose which roles see the **Sample**, **Proposal** and **Overview** tabs, then press **Save**. Staff with user management always see them. Changing needs the administrator or developer role. Access to EPU import, Raw data, cryoSPARC, export and TemControl is set in Setup, Preferences, Access.
<!-- /staff -->
