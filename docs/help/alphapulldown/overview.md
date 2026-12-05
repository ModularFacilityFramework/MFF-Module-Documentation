---
title: AlphaPulldown: overview
audience: all
updated: 05/12/2026
---

AlphaPulldown screens one protein or complex of interest, the **bait**, against a list of other proteins, the **candidates**, to predict which of them may interact with it.

**The module is still being built.** Today you can fill the shared library with proteomes, define and confirm a bait and pick candidates. Running the predictions and reading the results are not available yet.

## The tabs {#tabs}
| Tab | What it is for | Ready? |
|---|---|---|
| Library | UniProt proteomes shared by all users | Yes |
| Bait | Your protein or complex of interest | Yes |
| Candidates | The proteins to screen against the bait | Opens once the bait is confirmed |
| AlphaPulldown | Running the screen | Not yet |
| Modelling (ABCFold) | Further modelling of promising pairs | Not yet |
| Summary | The ranked results | Not yet |
| Setup | Your own job settings, for the later steps | Settings can be saved |
| Genetic databases | The sequence and structure databases predictions search: their age, updates and checks | Yes, for staff and granted roles |

Facility staff decide which tabs you see. A tab shown as **(locked)** opens when the step before it is done.

## How to start {#start}
1. Pick a project with the project tabs at the top, or ask for one. Projects belong to the Science module.
2. Go to **Bait**, give your protein as a UniProt ID or paste its sequence, and press **Save bait**.
3. Check what the page says about the genome (the organism your protein comes from).
4. Press **Confirm bait**.

You can also visit **Library** first to get the proteome you need.

## Projects {#projects}
Baits belong to a project, and one project can hold several baits. Everyone with write access to the project can change them. The **Project template** only shows older work, which can be read but not changed. The Library is not tied to a project.

## Leaving and coming back {#your-place}
The page remembers, for you, the tab, the project, the bait, your searches, your sorting and your unsaved changes. You can leave or reload without losing them.

## Reviewed and unreviewed proteins {#reviewed}
UniProt entries are either **reviewed** (Swiss-Prot: checked by a curator) or **unreviewed** (TrEMBL: annotated automatically). Unreviewed does not mean the sequence is doubtful: it is translated from the genome. It means the name, function and location are predictions. Wherever the module shows a set of proteins, it gives both numbers.
