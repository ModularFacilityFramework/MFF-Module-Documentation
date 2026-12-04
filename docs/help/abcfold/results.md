---
title: Results: your jobs
audience: all
updated: 04/12/2026
---

Follow your jobs, read the report and get the files.

## Your jobs {#results}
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

You see **Resubmit**, **Edit** and **Clone** only if you have the **Run** tab, and **Go to Setup** only if you have the **Setup** tab.

Download anything you want to keep before you use Resubmit, Rerun or Delete.

## If something goes wrong {#problems}
Open the job: **Why it failed** and the **stderr** tab usually give the reason. See also the questions page.
