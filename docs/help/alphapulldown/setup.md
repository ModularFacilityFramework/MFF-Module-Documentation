---
title: Setup
audience: all
updated: 05/12/2026
---

Your own settings for the jobs of later steps; **nothing in the current tabs starts a job with them**. Precompute features does not use them.

## Environment {#environment}
- **Environment manager** and **Environment name**: the software environment the jobs use. Keep the defaults unless facility staff tell you otherwise.
- **Template cut-off date (DD/MM/YYYY)**: structure templates released after this date are not used. A different date makes a separate set of features; the old one is kept. It is today unless you set one.
- **Mail type**: optional, which job events send you an email, for example END,FAIL.

## Resources per protein {#resources}
What is asked of the cluster for each protein searched: **Partition** (**cpu** unless you change it; blank also means cpu), **CPUs**, **Memory** and **Wall time**. **Proteins searched at once** multiplies these.

**Precompute features** does not use these: it has the facility's own settings.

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

## Precompute service (staff) {#for-staff-service}
Only developers and administrators see this. It sets what the cluster jobs of **Precompute features** ask for: environment manager and name, CPUs, memory and wall time per protein. The queue cannot be chosen: these jobs always go to **bulk**, where other work goes first. The environment must work for the facility's service account. Press **Save service settings**.
<!-- /staff -->
