---
title: cryoSPARC
audience: all
updated: 04/12/2026
---

Shows cryoSPARC's project folders, grouped by research group.

## What you see {#what-you-see}

- **Dashboard**: discs, size per group, projects by state, and how up to date the figures are.
- **Projects**: one row per project folder with files, links, size, state and who it is shared with. Search by title, folder, number or owner. Open a row for details.
- **Shared with** points out people who are not in the project's group.
- **Recount** in an opened row counts that folder again.

"No record" means MFF has seen no cryoSPARC record for a folder. It does **not** mean the folder is safe to remove.

<!-- staff -->
## Managing cryoSPARC projects {#cryosparc-manage}
These need the permission "cryoSPARC: manage".

- **Add folder** adds a folder to search for projects. **Recount all** counts every folder again.
- A group is usually taken from the folder name. Where it is not, give it by hand, also for several ticked rows at once.
- Actions on a project, when switched on. At present **Delete** and **Remove intermediate files** work only on a test project:

| Action | What happens | Can it be undone? |
|---|---|---|
| Detach | cryoSPARC stops using the project; files stay | Attach again in cryoSPARC |
| Remove intermediate files | Intermediate outputs are deleted, final results kept | No |
| Delete | Jobs, the whole folder and the records are removed | No |
| Delete records | Records of a detached project are removed; files stay, no space is freed | No |

- A greyed button says why in the opened row. Nobody should be using a project while you act on it.
- Read the confirmation carefully; some actions ask you to type a number.
- **Outcome unknown**: look in cryoSPARC, then press **Dismiss**.
<!-- /staff -->
