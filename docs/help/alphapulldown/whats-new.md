---
title: What's new
audience: all
updated: 05/12/2026
---

## 05/12/2026 (version 0.1.74)
- Precompute and Redo templates now always give way to other work. A job that is put back in the queue starts again by itself and is not counted as failed.

## 05/12/2026 (version 0.1.73)
- Someone given the Genetic databases page in ABCFold can now use it there without access in AlphaPulldown.

## 05/12/2026 (version 0.1.72)
- Updating the PDB structures never makes stored sequence searches run again. Only the templates need redoing.

## 05/12/2026 (version 0.1.70)
- New tab Genetic databases: see the databases and their dates, update and check them, and redo templates of older features.
- A precompute run is no longer stopped when the PDB files are updated.

## 05/12/2026 (version 0.1.68)
- Job output of new runs no longer starts with two "bash:" warnings.

## 04/12/2026 (version 0.1.67)
- A precompute run shows how long it has been going and an estimated end time.

## 04/12/2026 (version 0.1.66)
- The progress of Precompute features counts proteins and cluster jobs separately. Removing a proteome release now keeps the features computed from it.

## 04/12/2026 (version 0.1.65)
- Precompute features now runs as a facility service on the cpu partition. Templates go up to today's date unless you choose another. If the cluster refuses the job you see why, and no run is left behind.

## 04/12/2026 (version 0.1.64)
- Proteomes table: a downloaded proteome shows its real size on disk; sorting by Size and by Reviewed, unreviewed follows the numbers; "Up to date" is shown once. Fixed: Precompute features was refused by the cluster for every job; press Resume on a run that was refused.

## 04/12/2026 (version 0.1.62)
- Sequence searches now run on the cpu partition unless you choose another in Setup.

## 04/12/2026 (version 0.1.60)
- The Candidates tab: narrow the bait's genome to a list of proteins to screen, save and export it.
- Precompute a whole proteome's features from the Library, with stop, resume, log and statistics.

## 04/12/2026 (version 0.1.50)
- New limits: downloads at once and per day, the total length of a bait's sequences, and the size of a 3D model.

## 04/12/2026 (version 0.1.49)
- The Library is one table, **Proteomes**, with a **Status** column. EMBL's organisms carry an **EMBL** mark.
- Click a row to open the ID card in a window; close it with ✕ or Esc.
- Typing in the search box narrows the table; **Search UniProt** adds what it finds.

## 04/12/2026 (version 0.1.48)
- Help in the module: a **?** by headings and short tips on fields and columns.

## 04/12/2026 (version 0.1.47)
- Speed statistics, removing a library release and the library settings are shown only to developers and administrators.

## 04/12/2026 (version 0.1.46)
- Page Access is read-only for those who cannot save it.

## 04/12/2026 (version 0.1.45)
- Screens no longer mention stages that are not there. The runs list is now **Earlier runs**.

## 04/12/2026 (version 0.1.44)
- A download starts on the click, whatever the size; nothing asks first.
- The button says **Downloading…** until it ends and cannot be pressed twice. A failure shows its reason.

## 04/12/2026 (version 0.1.43)
- **Library** is now the first tab. The tab you used last still opens.

## 04/12/2026 (version 0.1.42)
- New list of the 16 **EMBL model organisms** in the Library.

## 04/12/2026 (version 0.1.41)
- The download button says whether the library is up to date or a newer UniProt release exists.

## 04/12/2026 (version 0.1.40)
- A bait's genome is taken from its first UniProt chain, checked and downloaded without extra steps.

## 04/12/2026 (version 0.1.39)
- The protein search for a chain also lists unreviewed entries, after the reviewed ones.

## 04/12/2026 (version 0.1.38)
- Reviewed and unreviewed numbers are shown wherever proteins are listed, with an explanation of the choice.

## 04/12/2026 (version 0.1.37)
- New Library: search UniProt, download in the background, warnings and an ID card for each proteome.

## 04/12/2026 (version 0.1.35)
- The protein of interest is now called the **bait**, and the proteins screened against it the **candidates**.
