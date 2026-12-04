---
title: Run: starting a job
audience: all
updated: 04/12/2026
---

Enter your sequences and start a job in the chosen project.

## Starting a job {#run}
1. Type a **Job name**.
2. Set the **GPU count**. Keep 1 unless facility staff advise otherwise.
3. Under **Sequences**, give each entry a short, different id (for example A, B). For a protein, paste the sequence. For a ligand, give a SMILES string or a CCD code.
4. Use **+ Protein** or **+ Ligand** to add more entries, and **Remove** to take one out.
5. Check **Model seeds**, tick the **Models** you want (at least one) and set **MSA & templates**.
6. Press **Run job**. You are taken to the Results tab.

**Download files** saves the job script and the input file to your computer without running anything.

If the facility has a shared MSA library, the job looks there before searching. See the results page, MSAs and the shared library.

## Homo-oligomers {#homo-oligomer}
To predict several identical chains together, set the number next to the **Homo-oligomer** button to the number of copies of your first protein, from 1 to 50. Every program you ticked gets that many copies. Other proteins and ligands stay as you entered them. The button switches between one copy and your last number.

Large numbers of copies make a much bigger prediction, which takes longer and may run out of memory.

## Ligand affinity scoring {#affinity}
This part is optional and is for Boltz-2 only. It asks for an affinity score for one ligand. It is separate from the ligands you list under **Sequences**.

## Advanced options and the job script {#advanced}
Most people can leave **Advanced** alone. The **sbatch script** box shows the script that will be run. It is built from the form and cannot be edited. A custom template must be a file inside your own workspace.
