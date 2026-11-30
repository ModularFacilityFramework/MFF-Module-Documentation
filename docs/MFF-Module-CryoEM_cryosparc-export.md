# CryoEM module: Export to cryoSPARC

Module `cryoem`, v0.1.61. Starting from a dataset on the Raw data tab (`MFF-Module-CryoEM_rawdata.md`), it checks an export and, once creating is switched on, makes it in cryoSPARC.

**Status: the writing steps have been tested only against a stand-in, never against a real cryoSPARC.** Make the first real run on a small dataset. In module 0.1.58, which had only the check, the check had been tested on made-up files and a stand-in cryoSPARC only, never on a real cryoSPARC or real raw data.

## Where
On the Raw data tab, the last column of each dataset row ("cryoSPARC") stays at the right edge. It has Edit, the **Export to cryoSPARC** button and a badge for the latest export. The button opens a pop-up with the details filled in beforehand.

The button is off, with the reason, for loose files, a dataset that may not be looked at or was not found, a disc that is away, a scan still open, or no recorded file.

The pop-up reopens as it was left: which dataset, the choices and last check for the 10 most recent datasets, folded sections and its tables' sorting.

## Steps
1. Choose what to export (below).
2. Tick that you have checked the pixel size, the total dose, and either the gain reference (flips, rotation) or that the movies are already gain-corrected.
3. **Run the check**. It only reads.
4. Answer a last question.
5. **Create in cryoSPARC**.

## Choices
- Which movies to import (patterns made from the scan's records, never typed) and a gain reference from the records.
- **Project:** a new one (optionally in an existing folder), or an existing project owned by the account MFF signs in with. Only those are offered.
- **Jobs:** Import Movies, Patch Motion Correction, Patch CTF Estimation and Curate Exposures.
- **Sharing** with cryoSPARC users, read-only or full.

## What the check does
- It reads cryoSPARC's version and signs in only to the accepted one. The account must be a cryoSPARC administrator (and the one named in `EXPORT_ACCOUNT`, if set). The cluster lane must start each job as its creator.
- It lists the pattern's matches itself, following links one by one. A match is refused if it leads outside the dataset or into a folder named "excluded" (movies set aside); those are not looked at. Only if nothing is refused does it ask cryoSPARC to list the same pattern, and compares the two. On large sets this takes minutes.
- It opens three files read-only (one EPU XML file, one movie header, the gain header) and shows the values an import would be given, each with its source. Some are marked to be confirmed or asked.
- It checks the chosen project folder (inside `/home`, not inside a raw data folder or a cryoSPARC project, reached through no link) and shows its free space. Whether it can be written to is not checked.

Signing in is the only request the check sends to cryoSPARC that is not a read. A person has one check running at a time (two in all). Check results are not kept over a restart of MFF.

## Accepted cryoSPARC version
Only exactly v5.1.2. The export refuses any other version.

## The account
MFF's backend signs in to cryoSPARC's API with the account in the module settings, which must be a cryoSPARC administrator. That account owns what is made. MFF never changes owners. It only adds access: it never removes access and never turns read-only access into full access.

The settings are the cryoSPARC page's `URL`, `EMAIL` and `PASSWORD_SHA256`, and the optional `EXPORT_ACCOUNT` (module key `CRYOSPARC_EXPORT_ACCOUNT`; see "Configuration" in `MFF-Module-CryoEM_cryosparc.md`). With it set, the check and the export stop if the sign-in is any other account.

## Switching creating on
Creating is **off by default**. It is switched on and off in the app, naming the account that was confirmed. The switch is read again before every write; off means stop.

## Permissions
- Using the export needs `rawdata` ("Raw data: see") and `cryosparc_export` ("Export to cryoSPARC"). Developers and administrators have `cryosparc_export` until it is granted. It gives none of the cryoSPARC page's powers.
- Switching creating on or off needs `cryosparc_export` and `cryosparc_manage` ("cryoSPARC: manage").
- Only a signed-in person acting directly as themselves: not under "view as", and not through background calls, other modules or AI.

## Safety
- Nothing is deleted, killed, cleared, restarted, detached or queued a second time.
- A write is never sent twice.
- Everything made carries a mark in its description. The mark is searched for before anything is created.

## When something goes wrong
- A refused write leaves the export **stopped**.
- A lost answer leaves it **unknown**: look in cryoSPARC. **Continue** is possible after 5 minutes.
- **Continue** makes only what is missing.
- **Mark as checked** closes an export and leaves cryoSPARC as it is.

A dataset can have one unfinished export. Its earlier exports must be acknowledged before another one. The history in the pop-up lists the exports and their job states. The person who asked for an export is notified of changes.

## Tables
`cryoem_cs_exports` and `cryoem_cs_export_switch`. **Apply Schema** is needed on deploy.
