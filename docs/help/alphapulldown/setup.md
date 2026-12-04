---
title: Setup
audience: all
updated: 04/12/2026
---

Your own settings for the jobs of the later steps. **Nothing in the current tabs starts a job**, so you can leave the defaults.

## Environment {#environment}
- **Environment manager** and **Environment name**: the software environment the jobs use. Keep the defaults unless facility staff tell you otherwise.
- **Template cut-off date (DD/MM/YYYY)**: structure templates released after this date are not used. A different date makes a separate set of features; the old one is kept.
- **Mail type**: optional, which job events send you an email, for example END,FAIL.

## Resources per protein {#resources}
What is asked of the cluster for each protein searched: **Partition** (blank means the cluster's default), **CPUs**, **Memory** and **Wall time**. **Proteins searched at once** multiplies these.

## Limits {#limits}
- **Prediction jobs in flight at once**.
- **Warn when a complex is longer than (aa)**.

## From your account {#account}
Your account, email and workspace folder are shown for information and cannot be changed here.

## Saving {#save}
Press **Save settings**. These settings are yours alone.

## If something goes wrong {#problems}
- **Your workspace storage isn't available**: contact an administrator.
- A message that the databases folder is **not set**: tell facility staff.
- **Template cut-off date must be a real date**: write it as day, month, year.

<!-- staff -->
## Shared library (staff) {#for-staff}
Only developers and administrators see this section. **Feature set tag** is part of the name of every feature set. Change it whenever the genetic databases or the AlphaPulldown software are updated, so features built the old and the new way are kept apart. Press **Save library settings**.
<!-- /staff -->
