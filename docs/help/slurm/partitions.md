---
title: Partitions
audience: all
updated: 04/12/2026
---

One panel for each partition, to help you choose where a job can run.

## What each panel shows {#partitions-panel}
- The partition's name and state. **UP** means it accepts jobs.
- A small line showing how much of its CPUs was in use over the last 24 hours.
- Nodes: idle, in use, down and other.
- **CPUs in use (this partition)**: only CPUs used by jobs sent to this partition.
- **Max wall time**: the longest a job may run, in minutes.
- **Max nodes/job**: the most nodes one job may use.
- **Oversubscribe**: whether jobs may share the same CPUs.
- **Priority tier**: a higher tier is served first.
- A table of the nodes in the partition.

## Good to know {#partitions-notes}
A node can belong to more than one partition. A node can be busy with work from another partition even when this partition shows little use.
