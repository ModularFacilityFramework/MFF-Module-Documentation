---
title: Candidates
audience: all
updated: 04/12/2026
---

Candidates are the proteins that will be screened against your bait. A whole genome costs too much to screen, so this tab narrows the bait's genome to a shorter list.

## Before you start {#before-you-start}
- A **confirmed** bait. Until then the tab shows **(locked)**.
- The bait's proteome downloaded in the **Library** tab.

## What you see {#what-you-see}
The **starting proteome** (how many reviewed and unreviewed proteins), the bait's genes, the filters, the candidate list and your saved lists. Each filter says how many proteins are left, reviewed and unreviewed.

## Genome annotation {#annotation}
The first time, the gene positions (NCBI) and the protein annotation (UniProt) are fetched. This takes a short while. Some proteomes have no annotation: then only gene neighbourhood, same operon, pasted ids and hand picks work.

## The bait's genes {#bait-genes}
The genes your bait's proteins come from. If one is not found, or you want to measure from another gene, search for it and press **Use as bait gene**.

## Filters {#filters}
Switch on the ones you need. A protein must pass **all** that are on. With none on, nothing is taken from the genome by itself.

## Gene neighbourhood {#neighbourhood}
Genes within a number of genes, or a distance in kb, of the bait gene. You can keep only the same strand.

## Same operon (predicted) {#operon}
Genes in an unbroken run on the same strand as the bait gene, each close to the next. This is a prediction. If it finds nothing, try a longer gap.

## Function, keywords, GO and families {#function}
Type words, or search for keywords, GO terms, InterPro or Pfam entries and add them. Matching any one is enough. The count says how many matched on curated and on automatic annotation.

## Subcellular location {#location}
Tick places, transmembrane helices or signal peptide. Any ticked one is enough.

## Name or gene; reviewed only {#name}
Search the protein or gene name, or keep only reviewed entries.

## Pasted or uploaded ids {#ids}
UniProt accessions, gene names or locus tags. Either add them to the list or keep only these. Ids not found are listed.

## Add by hand {#hand}
Search for one protein and add it.

## The candidate list {#list}
Sortable. It shows where each gene is and why the protein was included. **Remove** takes one out; **Put them back** undoes it. Export as CSV or FASTA.

## Saving and methods {#save}
Name the list and press **Save list**. A saved list can be opened, updated, exported or deleted. A list can hold up to 3,000 proteins. The **methods text** records every filter and its settings.
