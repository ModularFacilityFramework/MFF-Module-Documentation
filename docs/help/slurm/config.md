---
title: Config
audience: staff
updated: 04/12/2026
---

Edit the cluster's configuration files. Only administrators and developers see this tab. A mistake here can affect every job, so read each review carefully.

## What to do {#config-change}
1. Choose the file and make your edit.
2. Press **Review changes**. Nothing is changed yet.
3. Read the differences and warnings, then press **Apply to the cluster...**.
4. Tick that you have read the change, and apply it.
5. Keep the page open until the result appears. It can take several minutes.

The previous file is saved first. If the cluster is not healthy afterwards, it is put back automatically.

## History {#config-history}
**Details** shows who changed what and each step. You can restore the version from before a change. Some settings cannot be changed here.

## If something goes wrong {#config-problems}
- **rolled_back**: the change failed and the previous file was restored.
- **rollback_failed** or **interrupted**: check the cluster by hand before doing anything else.
