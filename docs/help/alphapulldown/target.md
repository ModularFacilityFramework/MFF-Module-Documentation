---
title: Bait
audience: all
updated: 04/12/2026
---

Here you say what your protein or complex of interest is, check which organism it comes from, and confirm it.

## Before you start {#before-you-start}
- A project you can write in. Without write access the page is read-only and says so.

## Choosing a bait {#choosing-a-bait}
- The **Bait** list at the top shows the project's baits, each marked *draft* or *confirmed*.
- **+ New bait** starts another. **Delete bait** asks you to press once more before it deletes.
- **Bait name** is the name shown in the list. A new bait starts with the project's name.

## Chains {#chains}
A bait has one chain or several (at most 20). **+ Add a chain** adds one. For each chain choose:

- **From a UniProt ID**: type the accession and press **Fetch sequence**, or search by gene or protein name and press **Use**. Add the organism to narrow the search. Reviewed matches are listed first; tick **Reviewed only** to hide the rest.
- **My own sequence**: paste a sequence or FASTA, or use **Load FASTA file**. Only the first sequence of a FASTA is used.

Also give a **Name** and the number of **Copies** (1 to 24) in the complex.

## The sequence box {#sequence}
**What is in the box is exactly what is used.** Edit it if you need to, for example to remove a signal peptide (there is a button when UniProt knows one). **Reset to UniProt** undoes your edits. Your edit is recorded.

Sequences must be 10 to 20,000 residues, using the 20 amino acid letters and X. The different sequences of a bait add up to at most 50,000 residues (identical chains count once).

## Genome (source organism) {#genome}
The genome is the UniProt proteome your bait comes from. The candidates will later be picked from it.

- It is taken automatically from the **first chain started from a UniProt ID**, and the page says why that proteome was chosen.
- If the library does not have it, it is downloaded at once. The button shows **Downloading…**, then **Up to date**.
- To choose another, search by organism name, taxon id or proteome id (**Search genomes**), or press **Suggest from my chains**, then **Use**. Your choice is never changed for you. **Use that proteome** goes back to the automatic one.
- If UniProt lists no proteome for your entry, the page says so: choose by hand.

## What the check says {#check}
Each chain is checked against the genome.

- **Confirmed in the genome**: for a UniProt chain, UniProt places it in that proteome or organism. For your own sequence, the proteome holds a protein that is identical, contains it, is contained in it, or is very similar (at least 90% identical).
- **Not found in the genome**: check the genome and the sequence.
- **Not checked**: there is no genome yet, or your own sequence needs the proteome to be in the library first.

**(not saved yet)** means you see the result before saving.

## Chimeric complex {#chimera}
If a bait has two or more different chains and one is not confirmed in the genome, it is called **chimeric**: the chains may never meet in a real organism. You may go ahead, but treat the results with great caution. To confirm, tick the box saying you understand.

## 3D model (optional) {#model}
Save the bait first. Then fetch a model from the PDB or the AlphaFold database, or upload an mmCIF or PDB file (up to 60 MB, 500 protein chains and 500,000 protein residues), for example one you made with ABCFold. The table shows how its chains match yours. Press **Accept this model**, or **Remove model**. The model is kept with the bait; it is **not** used for the predictions.

## Save and confirm {#confirm}
1. Press **Save bait**. A draft can be saved even if something is not confirmed. The button is greyed while a chain has no sequence or nothing has changed.
2. Look at the check of each chain. **Check against the genome again** repeats it.
3. Press **Confirm bait**. You need a genome, and any model must be accepted or removed.

The Candidates tab then opens. If you later change the chains or the genome and save, the bait becomes a draft again and must be confirmed again.

## For your methods {#methods}
**Record for the methods** is a paragraph written from what was recorded: the chains, your edits, the genome and how it was chosen, the model. **History** lists what happened, with dates.

## Earlier runs {#runs}
**Earlier runs** lists the project's jobs from an earlier version of the module. New jobs cannot be started yet.

## If something goes wrong {#problems}
- **… is not a UniProt accession** or **UniProt has no entry …**: check the code.
- **UniProt could not be reached**: try again later.
- A strain with no entries in the search: use **My own sequence**.
