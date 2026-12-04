---
title: Library
audience: all
updated: 04/12/2026
---

The Library holds UniProt proteomes. There is one copy of each, shared by everyone, so a proteome someone else downloaded is already there for you.

## Before you start {#before-you-start}
- Everyone who can see the tab can search and read.
- To download, you need a project you can write in. If you have none, the buttons are greyed and say why.

## Finding a proteome {#find}
- The page opens with two suggested lists: **Suggested proteomes** and **EMBL model organisms**.
- To find another, type an organism name, a taxon id or a proteome id (it starts with UP) and press **Search**.
- **Back to the suggested list** clears the search.

## Reading the table {#table}
- **Status**: *Reference* is the proteome UniProt chose to represent its species, usually the best annotated.
- **Proteins**, then **Reviewed, unreviewed**, with a suggested set where there is one.
- **BUSCO**: how complete the proteome looks, as a percentage.
- **Assembly**: the genome assembly it comes from.
- **Download**: the size. It is an **estimate**, because UniProt does not give it.
- **In the library**: the UniProt releases already held, or *no*.

## Warnings {#warnings}
Warnings tell you what to expect. They never stop a download.

- **Not a reference proteome**: its annotation may be thinner.
- **No or few reviewed entries**: functions and locations are mostly automatic.
- **Held only as sequences (UniParc)**: no gene names, descriptions or annotation.
- **Low BUSCO completeness**: some proteins are probably missing.
- **High BUSCO duplication**: there may be duplicated or merged sequences.
- **Redundant** or **excluded** by UniProt: check why before using it.
- **Very large** (20,000 proteins or more): building features for all of it later would take a long time.

## Downloading {#download}
Press the button once. The download starts at once, whatever the size, and goes on if you leave the page.

| The button says | It means |
|---|---|
| Download | The library does not have it |
| Downloading… | Under way; wait for it |
| Up to date (release) | The library has UniProt's current release |
| Download new release X (have Y) | UniProt has a newer release |
| Download with isoforms / without isoforms | The library has the other version only |
| Download current release (have Y) | UniProt could not be asked which release is current |

- A new release is added next to the old one. Nothing is overwritten.
- All entries are downloaded; reviewed ones are also kept as a separate file when there are any.
- The **Downloads** section shows progress, for everyone's downloads.
- By default there is one sequence per gene. To add the alternative versions, open an ID card and tick **Include isoforms**. The tick stays on, also for the buttons in the lists, until you untick it.

## The ID card {#id-card}
**ID card** opens everything about one proteome: organism and lineage, genome assembly, numbers of proteins (reviewed, unreviewed, named "Uncharacterized"), BUSCO, how well the proteins are supported, and UniProt's annotation scores. **Hide card** closes it.

Once the proteome is in the library, the card also shows each release held, its size, its checksums, counts of locations and keywords, and under **For your methods** a text you can copy into a paper. Where counts say *curated* and *automatic*, they mean from reviewed and from unreviewed entries.

## In the library {#held}
The last table lists every release held, when it was added and how many feature sets were built from it. Features cannot be built from this version of the page yet.

## If something goes wrong {#problems}
- **The download failed: …** The reason is under the button. Press **Download** again.
- **Interrupted**: MFF was restarted during the download. Press **Start again**; it begins from the start.
- A warning that a folder is **not set**: tell facility staff. You can still search and read ID cards.
- **UniProt did not answer**: try again later.

<!-- staff -->
## For staff {#for-staff}
- **Remove this release** on the ID card deletes that release and its feature sets for everyone. It is greyed while a project uses its proteins. Only developers and administrators can do it; others get an error.
- A folder that is not set must be put into MFF's configuration by whoever runs the server, followed by a restart. The warning on the page names the setting.
<!-- /staff -->
