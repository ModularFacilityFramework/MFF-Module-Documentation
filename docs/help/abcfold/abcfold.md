---
title: Using ABCFold
audience: all
updated: 04/12/2026
---

ABCFold has three tabs: **Setup** (your own default settings), **Run** (start a job) and **Results** (follow your jobs and get the files). The page remembers where you were and what you had typed. You may not see all three tabs: that depends on your access.

## Choosing a project {#project}
Use the **Project** picker to choose the project you are working in. **Results** shows only that project's jobs, and **Run** starts jobs in it. **Setup** is the same for all projects.

You cannot run a job in a project that is read-only or archived, or in "Project template". Older jobs, made before projects existed, are listed under "Project template"; to run one again, choose another project.

## Setup: your default settings {#setup}
1. Check the **Environment** settings. Leave them as they are unless facility staff tell you otherwise.
2. Check the **Resource request**: partition (which group of computers), CPUs per task, memory and wall time (the longest the job may run).
3. Choose whether new jobs use MMseqs2 and templates by default.
4. Press **Save settings**. You see "Settings saved."

**From your core account** shows your account, e-mail and workspace folder. You cannot change them here.

The **sbatch script preview** shows the kind of job script your settings produce, using an example job. Typing in this box does not change your saved settings. **Reset to generated preview** brings the generated text back.

## Run: starting a job {#run}
1. Type a **Job name**.
2. Set the **GPU count**. Keep 1 unless facility staff advise otherwise.
3. Under **Sequences**, give each entry a short, different id (for example A, B). For a protein, paste the sequence. For a ligand, give a SMILES string or a CCD code.
4. Use **+ Protein** or **+ Ligand** to add more entries, and **Remove** to take one out.
5. Check **Model seeds**, tick the **Models** you want (at least one) and set **MSA & templates**.
6. Press **Run job**. You are taken to the Results tab.

**Download files** saves the job script and the input file to your computer without running anything.

## Homo-oligomers {#homo-oligomer}
To predict several identical chains together, set the number next to the **Homo-oligomer** button to the number of copies of your first protein, from 1 to 50. Every program you ticked gets that many copies. Other proteins and ligands stay as you entered them. The button switches between one copy and your last number.

Large numbers of copies make a much bigger prediction, which takes longer and may run out of memory.

## Ligand affinity scoring {#affinity}
This part is optional and is for Boltz-2 only. It asks for an affinity score for one ligand. It is separate from the ligands you list under **Sequences**.

## Advanced options and the job script {#advanced}
Most people can leave **Advanced** alone. The **sbatch script** box shows the script that will be run.  The input file with your sequences still comes from the form. **Reset to generated script** undoes your edits.

## Results: your jobs {#results}
Each card is one job, with its number (J1, J2 and so on), name, status, project, programs and date. Click a card to open it, and use **Back to list** to return.

| Status | What it means |
|---|---|
| queued | Waiting for your earlier job to end |
| SUBMITTED or PENDING | Sent to the cluster, not started yet |
| RUNNING | Running now |
| COMPLETED | Finished normally |
| FAILED, TIMEOUT, OUT_OF_MEMORY and similar | Stopped with a problem |
| CANCELLED | Cancelled |
| draft | Could not be sent to the cluster |

## One job at a time {#queue}
Only one of your jobs is with the cluster at a time. Others wait in your queue and are sent automatically, oldest first, even if you close your browser. While a job is queued you can **Edit** it or **Cancel (leave the queue)**. A job that has already been sent cannot be cancelled from ABCFold.

## Looking inside a job {#job-tabs}
- **sbatch script**: the script that was run.
- **stdout** and **stderr**: the messages from the job. They update by themselves while it runs.
- **Report**: ABCFold's comparison of the predictions, when the job has finished. You can open it in a new tab.
- **Job definition**: the input file and the command.
- **Files**: download one file, or **Download all** for the whole job as one zip file.

## Running a job again {#again}
- **Resubmit**: opens the job on the Run tab so you can change it. Running it again first clears the job's old files.
- **Rerun**: runs the same job again at once, unchanged. This also clears the old files.
- **Clone**: copies the settings into a new job. The old job is kept.
- **Delete**: removes the job and its files. You are asked to confirm.

Download anything you want to keep before you use Resubmit, Rerun or Delete.

## If something goes wrong {#problems}
Open the job: **Why it failed** and the **stderr** tab usually give the reason. See also the questions page.
