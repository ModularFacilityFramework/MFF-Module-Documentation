# CryoEM module: Export to cryoSPARC

Module `cryoem`, v0.1.65. Starting from a dataset on the Raw data tab (`MFF-Module-CryoEM_rawdata.md`), it checks an export and, once creating is switched on, makes it in cryoSPARC.

**Status: the writing steps have been tested only against a stand-in, never against a real cryoSPARC.** Make the first real run on a small dataset. In module 0.1.58, which had only the check, the check had been tested on made-up files and a stand-in cryoSPARC only, never on a real cryoSPARC or real raw data. No check or export of 0.1.61 or 0.1.62 is known to have run on a real cryoSPARC. Version 0.1.65 has been tested only against a stand-in cryoSPARC.

## Where
On the Raw data tab, the last column of each dataset row ("cryoSPARC") stays at the right edge. It has Edit, the **Export to cryoSPARC** button and a badge for the latest export. The button opens a pop-up with the details filled in beforehand. From v0.1.64 the whole form shows as soon as the pop-up opens, also when no movies are chosen yet (a dataset with several movie folders has none preselected): the choice of a new project or a workspace in an existing one, the jobs, the Export button and, for a new project only, Sharing. Until movies are chosen the pop-up says so, Export stays off with the reason, and the values read from the movies stay empty. A first choice of movies keeps what was already typed; changing to other movies resets the titles and Import Movies values. The gain confirmation is not asked for while no gain is chosen.

Loose files get no button. The button is off, with the reason, for a dataset that may not be looked at or was not found, a disc that is away, a scan still open, or no recorded file.

The pop-up reopens as it was left: which dataset, the choices and last check for the 10 most recent datasets, folded sections and its tables' sorting. Also kept (v0.1.62): a chosen gain folder, an open folder picker, the searches, and "Only those chosen" in sharing. Ticks are never kept.

## Steps
1. Choose what to export (below).
2. Tick that you have checked the pixel size, the total dose, and either the gain reference (flips, rotation) or that the movies are already gain-corrected.
3. **Run the check**. It only reads.
4. Answer a last question.
5. **Create in cryoSPARC**.

## Choices
- Which movies to import (patterns made from the scan's records, never typed).
- A gain reference, or "None (already gain-corrected)" (see "Gain").
- **Project:** a new one or an existing one (see "Projects and folders").
- **Jobs:** Import Movies, Patch Motion Correction, Patch CTF Estimation and Curate Exposures.
- **Sharing** with cryoSPARC users, for a new project only (see "Sharing").

## Gain
- A gain is filled in whenever the records hold one: the file the EPU XML names, otherwise MFF's pick. The reason is shown, and the user can change it.
- With none on record, nothing is chosen and the pop-up says so. MFF never chooses "None (already gain-corrected)".
- **Gain from another folder…** lists the gain-like files of one folder that the user picks (names, sizes and dates only; links are not followed).
- A gain saved beside a movie and a facility `.mrc` gain do not take the same Y flip. MFF sets no flip.

## Projects and folders
- **New project:** it is titled as the raw data folder is named; the sample is not added. The workspace title is the sample and the day (dd/MM/yyyy).
- **A new project needs an existing folder.** Only the check can be run without one. An export to a new project cannot start without a folder that passed the check.
- The folder is proposed (a folder named like the dataset, otherwise where the dataset's last export put its project), picked from a list of the group folders and those below them, or any folder. The pop-up names the MFF group that the folder belongs to (see "Groups" in `MFF-Module-CryoEM_cryosparc.md`).
- **Existing project:** only projects owned by the account MFF signs in with are offered. They are listed with their group. A project that is already the dataset's is offered for a new workspace, also right after an export made it.

## Sharing
- Sharing is set up only for a new project. A new workspace in an existing project has no sharing step (the project is already set up and shared): the form hides it, MFF changes no sharing, and the server refuses sharing sent with an existing project.
- Read-only or full. Read-only is proposed for cryoSPARC users who are members in MFF of the target group. Full access is never proposed. Nobody is proposed if no group is known or read-only sharing is not there.
- Chosen users who are not in the group are named, also in the last question. A choice made for one group does not carry to another.
- The project is **not** shared when it is made. MFF stores the pending share in its database, so it survives a restart, and asks cryoSPARC about the jobs every minute. It shares by itself once the export itself is finished and the last job is, with all earlier jobs completed.
- When Curate Exposures is the last job, one setting in the module code (`SHARE_CURATION_AT`) decides the moment: "completed" (the present value: after a person presses Done in cryoSPARC) or "waiting" (as soon as the job waits for a person). The choice is still with the user.
- While creating is switched off, or cryoSPARC cannot be asked, it waits. Jobs that were not queued leave it waiting too.
- If a job fails, is killed or is no longer in cryoSPARC, MFF does not share. The export's history says why and has **Share now**, and the person who asked for the export is notified. It stays held even if the job is later run again and finishes. The same holds for an export marked as checked while unfinished, and for a share that cryoSPARC refused or that no longer passes MFF's checks.
- If the answer to a sharing call is lost, or MFF restarts while sharing, whether it happened is unknown: MFF never sends it again by itself. Look at the project's sharing in cryoSPARC, then use **Share now** (possible after 5 minutes).
- **Share now** needs the same permission as the export, signed in directly, and creating switched on. It adds only what is missing. Access is only added, never removed, and only on a project that this export made and the signed-in account owns.

## What the check does
- It reads cryoSPARC's version and signs in only to the accepted one. The account must be a cryoSPARC administrator (and the one named in `EXPORT_ACCOUNT`, if set). The cluster lane must start each job as its creator.
- It lists the pattern's matches itself, following links one by one. A match is refused if it leads outside the dataset or into a folder named "excluded" (movies set aside); those are not looked at. Only if nothing is refused does it ask cryoSPARC to list the same pattern, and compares the two. On large sets this takes minutes.
- It opens three files read-only (one EPU XML file, one movie header, the gain header) and shows the values an import would be given, each with its source. Some are marked to be confirmed or asked. The gain header may be that of a file outside the dataset.
- It checks the chosen project folder (inside `/home`, not inside a raw data folder or a cryoSPARC project, reached through no link) and shows its free space. A lack of free space can fail the folder step. Whether the folder can be written to is not checked.

Signing in is the only request the check sends to cryoSPARC that is not a read. A person has one check running at a time (two in all). Check results are not kept over a restart of MFF.

## Accepted cryoSPARC version
Only exactly v5.1.2. The export refuses any other version.

## The account
MFF's backend signs in to cryoSPARC's API with the account in the module settings, which must be a cryoSPARC administrator. That account owns what is made. MFF never changes owners. It only adds access: it never removes access and never turns read-only access into full access.

The settings are the cryoSPARC page's `URL`, `EMAIL` and `PASSWORD_SHA256`, and the optional `EXPORT_ACCOUNT` (module key `CRYOSPARC_EXPORT_ACCOUNT`; see "Configuration" in `MFF-Module-CryoEM_cryosparc.md`). With it set, the check and the export stop if the sign-in is any other account.

## Switching creating on
Creating is **off by default**. It is switched on and off in the app, naming the account that was confirmed. The switch is read again before every write; off means stop. It covers sharing too: it is read again before every sharing write.

## Permissions
- Using the export needs `rawdata` ("Raw data: see") and `cryosparc_export` ("Export to cryoSPARC"). Developers and administrators have `cryosparc_export` until it is granted. It gives none of the cryoSPARC page's powers.
- Switching creating on or off needs `cryosparc_export` and `cryosparc_manage` ("cryoSPARC: manage").
- Only a signed-in person acting directly as themselves: not under "view as", and not through background calls, other modules or AI.
- The form tells holders of `cryosparc_export` which MFF groups each cryoSPARC user is in (shown as whether they are in the target group). No MFF user name or e-mail address of theirs is sent with it.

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
`cryoem_cs_exports`, `cryoem_cs_export_shares` and `cryoem_cs_export_switch`. **Apply Schema** is needed on deploy (the shares table is new in 0.1.65). There is no schema change from 0.1.61 to 0.1.62.
