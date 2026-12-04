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
- status: Reference is the proteome UniProt chose to represent its species, usually the best annotated.
- proteins: Number of protein entries UniProt has for the proteome.
- reviewed_unreviewed: Curator-checked entries, then automatically annotated ones.
- busco: How complete the proteome looks, judged by genes expected in such organisms.
- assembly: The genome assembly the proteome comes from.
- size: An estimate. UniProt does not give the size of a download.
- in_library: UniProt releases already held. Anyone can use them.
- download: Starts at once and goes on if you leave the page. It cannot be started twice.
- isoforms: Adds the alternative versions of genes. This tick also applies to the download buttons in the lists.
- release: The UniProt release the copy was taken from, as year_number.
- feature_sets: Prepared inputs for predictions built from this release.
- warnings: Things to know about the proteome. They never stop a download.
- remove_release (staff): Removes the release and its feature sets for everyone. Not possible while a project uses its proteins.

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

## setup
- env_manager: How the software environment is started.
- env_name: The software environment the jobs use.
- max_template_date: Templates released after this date are not used.
- mail_type: Optional. Job events that send an email, for example END,FAIL.
- partition: Cluster queue. Blank uses the default.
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
