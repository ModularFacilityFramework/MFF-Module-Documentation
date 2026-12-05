---
title: Questions and answers
audience: all
updated: 05/12/2026
---

## I cannot see a tab. Why? {#missing-tab}
Tabs are shown only to people who have access. Ask facility staff.

## Why is my sample or proposal greyed? {#greyed}
You can read the project but not change it, or the project is archived. The reason is shown with the record.

## Where is the sample I added before? {#old-records}
Check the project tab at the top. Records made before projects existed are under **Project template**.

## I left the page half way through a form. Is it lost? {#drafts}
No. Unsaved sample and proposal forms are kept until you save or cancel them. Your choices in the export window are kept for the datasets you worked on last.

## My dataset is not in Raw data. {#no-dataset}
It appears once its data folder has been added and scanned. Clear your filters first, then ask facility staff.

## Why is the Export button off? {#export-off}
Hover over it, or read the list under the button in the export window. Common reasons: the dataset is not scanned, a scan is still running, no gain is chosen, or a value or the project folder is missing.

## Why are pixel size or dose empty? {#empty-values}
MFF fills them only from the acquisition values file of the copied session. Older datasets do not have it. Type the values yourself.

## There is no gain file. What now? {#no-gain}
Use **Gain from another folder…**. Choose **None** only if the movies are already gain-corrected. If you are not sure, ask facility staff.

## I did not get an e-mail about my export. {#no-email}
The finished e-mail goes only when all jobs have finished. Look at the export's history in the export window: it shows the state and any e-mail problem.

## Can I export the same dataset twice? {#export-twice}
Yes. If the dataset already has a cryoSPARC project, the window offers to add a workspace to it instead.

## Can the AI chat start an export? {#ai-export}
Where the AI chat is installed it can prepare one for you. It shows what it will do and starts only after you confirm. Such an export is marked "Started from AI chat".

## Can the AI chat run cryoSPARC jobs? {#ai-jobs}
Where the AI chat is installed it can queue one cryoSPARC job at a time for you, in a workspace that already exists. It can queue these: Blob Picker, Extract From Micrographs, 2D Classification, Select 2D Classes, Ab-Initio Reconstruction, Non-Uniform Refinement (O symmetry), Global CTF Refinement, Local CTF Refinement and Local Resolution. It first shows you what it will queue. Nothing is made until you answer "Yes, queue it", within 15 minutes.
- Its inputs must be completed jobs of the same workspace. Only a few settings can be chosen; the rest are cryoSPARC's own.
- You can have at most 4 jobs from the AI chat queued or running at a time.
- For Select 2D Classes you name the classes to keep. cryoSPARC counts them from 0. Check in cryoSPARC that the right classes were selected.
- The AI chat never stops, clears, deletes, moves, copies or shares anything. If a job could not be queued, you are told, and a job that was already made stays in the workspace, not queued.
- At present only the person whose cryoSPARC account MFF itself uses can queue jobs this way. Others are told so.
- The chat can also read a job's results: its state, numbers of particles, resolution, FSC and B-factor, where cryoSPARC has them.
