---
title: Genetic databases
audience: all
updated: 05/12/2026
---

This tab lists the sequence and structure databases that predictions search, shows how old they are, and lets staff update and check them. Staff see it; other people only when granted on Page Access. ABCFold shows the same databases; who may use them there is set by ABCFold's own access to its Genetic databases page.

## The table
One row per database: what it is used for, its size and number of files, its release, the date of its data and when it was last updated, and its status: up to date, update available, updating, failed, stopped, missing or unknown. A warning appears when the PDB structures and the PDB sequences are of different dates: templates can then be missed, and some proteins fail.

Databases kept for AlphaFold 2 are listed but cannot be updated from here.

## Update
Update asks you to confirm. The PDB structures and sequences are updated together: only new and changed entries are downloaded, which can take hours. The other databases are fixed releases chosen by AlphaFold 3, so Update downloads the whole file again (many are large). The old file stays in use until the new one is complete, so running jobs are not disturbed. An update goes on if you leave the page.

## Stop and Resume
Stop ends an update or check. Resume carries on from what was already downloaded.

## Progress, log and history
A running job shows its step, how much is done, the speed, the time so far and when the step should end. Log shows what it has written. History lists who started each update or check, when, and how it ended.

## Check
Check reads a database to see that it is complete, and for the PDB that the structures and sequences agree.

## An update started outside the app
It is shown as running, and Update is off until it ends.

## Redo templates {#redo-templates}
Features made before the PDB files last changed used the older templates. Redo templates computes only the template part again for those proteins and keeps the sequence searches, so it is much quicker than precomputing. Updating the PDB never makes the sequence searches run again; they are only run again if the sequence databases or the software change. It sends jobs to the cluster. Like precompute jobs, they run in the low-priority queue and may be put back to wait for other work. It is not possible while the PDB files are being updated or while that proteome is being precomputed. Only people allowed to precompute see this part.
