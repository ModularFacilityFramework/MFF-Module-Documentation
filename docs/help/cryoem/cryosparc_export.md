---
title: Export to cryoSPARC
audience: all
updated: 04/12/2026
---

One click makes a cryoSPARC project or workspace for a dataset, imports the movies and queues the processing.

## Before you start {#export-before}
- You need the export permission. The button is in the last column of the Raw data tab.
- The dataset must be scanned and its disc available. If the button is off, hover over it to see why.
- MFF can only make an export for a person it can act as in cryoSPARC. If it cannot do so for you, the window says why: ask facility staff.

## What to do {#export-steps}
1. Press **Export to cryoSPARC** on the dataset. The window is filled in as far as possible.
2. **Movies to import**: check which set of files is chosen.
3. **Gain reference**: check the choice (see [gain](cryoem/cryosparc_export#export-gain)).
4. **Where**: a new project (choose its folder) or a new workspace in an existing project. Check the titles.
5. **Import Movies**: check pixel size, total dose, voltage and Cs. Fill in any that are empty.
6. **Processing**: leave the jobs ticked, or untick those you do not want.
7. **Sharing** (new project only): choose who gets **Full** access, or **Read-only** where it can be chosen. If the form says that cryoSPARC cannot share read-only, only full access can be given. Nobody is chosen for you.
8. Press **Export to cryoSPARC** at the bottom. If it is off, the reasons are listed under it.

The window closes when the export is accepted. Open it again to follow progress under **Exports of this dataset**.

**Reset** drops your changes and goes back to the filled-in values. **Read cryoSPARC again** reads projects and people afresh.

## Gain reference {#export-gain}
- MFF picks a gain file when it knows one. You can choose another.
- A gain marked **estimated (RELION)** was worked out from the images, not supplied with the microscope. It is only picked when no supplied gain is recorded.
- **Gain from another folder…** looks for gain files elsewhere.
- Choose **None** only if your movies are already gain-corrected.
- MFF sets no flip or rotation. Set them if your gain needs it.

## Acquisition values {#export-values}
Pixel size, total dose, voltage and Cs are read only from the acquisition values file that is written when a session is copied. If the dataset has no such file, or its entries disagree, the box is left empty and you type the value.

## Processing jobs {#export-jobs}
Import Movies, Patch Motion Correction, Patch CTF Estimation, Curate Exposures, Micrograph Denoiser and Micrograph Junk Detector run one after the other. Unticking one also turns off those that need it.

- **Only this many movies** gives a quick trial on part of the data.
- **CTF fit resolution cut-off**: micrographs with a worse (larger) value are left out. If you leave it empty, 7 Å is used.
- The number of GPUs per job follows your cluster limit, at most 4.
- **Queue the jobs at once** is ticked. Untick it to have the jobs built but not started.

## Sharing and e-mails {#export-sharing}
- A new project is shared **after** the last job has finished, not when it is made.
- When all is done, one e-mail goes to you and to everyone given access.
- If a job fails, you are e-mailed and the project is not shared by itself. In the export's history, **Share now** shares it.
- **Send the finished e-mail again** is in the history of a finished export, for the person who made it, administrators and developers. Others do not see the button.

## If something goes wrong {#export-problems}
| In the history | What to do |
|---|---|
| Failed | Read the message, correct what it says and export again |
| Failed: followed by a job name | That job failed in cryoSPARC: look there. The project is not shared by itself |
| Stopped | **Continue** makes only what is missing |
| Outcome unknown | Look in cryoSPARC first; **Continue** is possible after a few minutes |
| Left unfinished | You closed it with **Close export**; nothing in cryoSPARC was changed |
| Not shared | Read the reason, then use **Share now** |
