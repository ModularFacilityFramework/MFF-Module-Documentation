---
title: ABCFold
audience: all
updated: 05/12/2026
---

ABCFold predicts the 3D structure of proteins, and of proteins with ligands, using several prediction programs at once: AlphaFold3, Boltz, Chai-1, OpenFold3 and Protenix. You enter your sequences once, pick the programs, and compare the results in one report. Jobs run on the facility's computing cluster.

## Before you start {#before-you-start}
- Access to ABCFold, and an account that is allowed to run cluster jobs.
- A Science project that you can write in. Every job belongs to a project.
- Your protein sequences, and for ligands a SMILES string or a CCD code.

## How to start {#how-to-start}
1. Open ABCFold and choose your project in the **Project** picker.
2. On the **Setup** tab, check the settings and press **Save settings** if you change them. Most people can keep what is there.
3. On the **Run** tab, name the job, enter the sequences and press **Run job**.
4. On the **Results** tab, follow the job and open its report when it has finished.

See [Setup](abcfold/setup#setup), [Run](abcfold/run#run) and [Results](abcfold/results#results).

Those with the right also have a [Genetic databases](abcfold/databases#table) tab, for the data the searches use.

## Who sees your jobs {#privacy}
Your ABCFold jobs are shown only to you in ABCFold. Each job also appears as an item of its Science project, with its number, name and status.

**Use MMseqs2** is ticked unless you or your Setup defaults change it. While it is ticked, your protein sequences are sent over the internet to the public ColabFold service to search for related sequences. Untick it if your sequences must not leave the facility.

If the facility has a shared MSA library, your protein sequences and their MSAs are added to it and other users of the library can read and reuse them. Your name and job name are not stored there.
