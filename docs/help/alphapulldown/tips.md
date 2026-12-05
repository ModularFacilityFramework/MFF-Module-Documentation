---
title: Tips
audience: all
updated: 04/12/2026
---

## common
- project: Baits belong to a project. Everyone with write access to the project can change them.
- reviewed: Reviewed (Swiss-Prot) entries were checked by a curator. Unreviewed (TrEMBL) ones are real sequences with automatic annotation.

## library
- search: An organism name, a taxon id, or a proteome id starting with UP.
- reviewed_unreviewed: Curator-checked entries, then automatically annotated ones.
- size: On disk for a downloaded proteome; otherwise an estimate of the download.
- status: What the library has of this proteome.
- isoforms: Adds the alternative versions of genes. This tick also applies to the table.
- remove_release (staff): Removes the release for everyone; features already computed from it are kept. Not possible while a project uses its proteins.

## target
- bait: The protein or complex you are interested in.
- bait_name: The name shown in the list of baits.
- chain_name: A short name for this chain.
- copies: How many times this chain is in the complex, 1 to 24.
- accession: A UniProt code such as P0AEX9.
- reviewed_only: Hide unreviewed matches in the protein search.
- sequence: What is in this box is exactly what is used. Edit it if you need to.
- genome: The UniProt proteome your bait comes from. Taken from the first UniProt chain unless you choose another.
- check: Whether the chain can be confirmed as coming from the genome.
- chimera: The chains may never meet in a real organism. Treat any result with great caution.
- model: Optional. Kept with the bait and compared with its chains. Not used for the predictions.
- confirm: Opens the Candidates tab. Changing chains or genome later means confirming again.
- methods: A paragraph from what was recorded, for your paper.
- runs: Jobs from an earlier version of the module. New ones cannot be started yet.

## baits
- starting_proteome: The proteins the candidates will be picked from.
- annotation: Where the gene positions and protein annotation came from.
- filters: A protein must pass every filter that is switched on.
- operon_gap: The most bases allowed between two neighbouring genes of one predicted operon.
- reviewed_only: Keep only entries checked by UniProt curators (Swiss-Prot).
- locus_tag: The gene's systematic name in the genome annotation.
- position: Where the gene is, its strand, and how far it is from the bait gene.
- why: The filter or action that put this protein in the list.
- save: Keeps the list and its filter settings for this bait.

## setup
- env_manager: How the software environment is started.
- env_name: The software environment the jobs use.
- max_template_date: Templates released after this date are not used.
- mail_type: Optional. Job events that send an email, for example END,FAIL.
- partition: Cluster queue for the searches. cpu unless you change it.
- cpus: Processor cores for each protein.
- memory: Memory for each protein, for example 64G.
- wall_time: Longest time allowed for each protein, for example 10:00:00.
- at_once: Proteins searched at the same time. Multiplies the resources of one job.
- cofold_parallel: Most prediction jobs running or waiting at once.
- warn_length: Warn when a complex has more residues than this.
- feature_set_tag (staff): Change it when databases or software change, so old and new features stay apart.

## speed
- confidence (staff): No estimate under 5 finished jobs, Low from 5 to 29, Good from 30.

## page-access
- roles (staff): Tick to let a role see a tab. Only developers and administrators can change it.

## databases
- name: The database, what it holds and where it is in the database folder.
- usedBy: Which step of a prediction reads it.
- bytes: Space it takes on disk.
- files: How many files it holds.
- release: The version named by its source.
- dataDate: How recent the entries in it are.
- updatedAt: When the files here last changed.
- status: Whether it is current, being updated, or needs attention.
