---
title: Questions and answers
audience: all
updated: 05/12/2026
---

## Why can't I press Run job? {#cannot-run}
Choose a project you can write in: not a read-only or archived project, and not "Project template". If a message says your workspace storage is not available, or that you do not have access to the cluster, ask facility staff.

## Why is my job queued? {#queued}
You already have a job with the cluster. The next one is sent when that one ends. You do not need to keep the page open.

## Why is my job pending for a long time? {#pending}
The cluster is waiting for free computers of the kind you asked for. Asking for more GPUs or memory can make the wait longer.

## Can I stop a running job? {#stop}
Not from ABCFold yet. A queued job can be cancelled. For a running job, ask facility staff.

## Why is there no report? {#no-report}
The report is written when the job finishes, and only if at least one program produced a structure. There is also no report if **Skip visualizations** was ticked. Look at the **stdout** and **stderr** tabs.

## The report link no longer works {#report-expired}
Open the **Report** tab again to get a new link. For **Download all**, press the button again.

## My job failed. What should I do? {#failed}
Open the job and read **Why it failed** and the **stderr** tab. If it ran out of time or memory, raise the wall time or memory on the Setup tab, save, then use **Resubmit**, check the form and run it. If you do not understand the message, send the job number to facility staff.

A job that was waiting in your queue during an update may ask you to **Resubmit** or **Rerun** it.

## Where did my old jobs go? {#old-jobs}
Jobs made before projects existed are under "Project template" in the Project picker. You can also check that the right project is chosen.

## Can other people see my jobs? {#who-sees}
In ABCFold only you see your jobs. Their number, name and status appear as items in the Science project.

If the facility has a shared MSA library, your protein sequences and their MSAs are added to it and other users of the library can read and reuse them. Your name and job name are not stored there.

## It says the job may or may not be in the queue {#maybe-queued}
Slurm did not answer when the job was sent, so ABCFold does not know whether it was accepted and does not send it again. Check your jobs in the Slurm queue first. If it is not there, press **Resubmit**. Do not Resubmit or Delete while the job is still in the queue or running.

## Some files cannot be read or removed {#unreadable}
Now and then a program makes a file or folder that only you can open. It is then left out of **Files** and **Download all**, and **Delete** or **Resubmit** may say the job folder could not be removed. Remove or change it yourself in your workspace, in module-ABCFold, then try again.

## Why did my job search for an MSA again? {#msa-again}
Open **MSAs & methods**. The library is used only for an exact sequence or an exact piece of at least 30 residues, made with matching databases. A single changed residue counts as a new protein. Custom templates, templates with programs besides AlphaFold 3, or a facility without a library also mean a normal search.

Updating the PDB databases does not make stored MSAs old. A job that uses templates keeps the stored MSA and searches only for new templates; if that cannot be done, it searches in full.

## Why can't I see or use the Genetic databases tab? {#databases-access}
It is closed until granted. Ask facility staff for ABCFold's Genetic databases page. If the tab says AlphaPulldown is not installed or did not answer, tell facility staff.
