# CryoEM module: Export to cryoSPARC

Module `cryoem`, v0.1.78. Starting from a dataset on the Raw data tab (`MFF-Module-CryoEM_rawdata.md`), one click on **Export** checks an export and makes it in cryoSPARC.

**Status (v0.1.77): 0.1.76 and 0.1.77 are tested only against a simulated cryoSPARC and a simulated core (all module test suites pass). The To/Cc e-mail has not been seen on a real core, the link has not been opened on the real cryoSPARC, and no export with the Denoiser or Junk Detector has been run on the real cryoSPARC. Earlier, for 0.1.75: unit and database tests with a stand-in and lint pass, and the reader of `cremp_acquisition.json` was run on CREMP's example file. No browser walk-through was done, no real dataset's file was read, and 0.1.75 was not deployed when it was pushed. There has been no browser walk-through since 0.1.70, so the window closing on submit has not been seen in a browser. The writing steps have run on a real cryoSPARC: on 01/12/2026 production's database showed two exports with status "created", both made with a version before 0.1.74 (one made a new project with its first workspace, one added a workspace to an existing project). Whether their jobs finished, and their sharing and e-mails, have not been checked. 0.1.74 has not been tried against the live cryoSPARC, and it was not deployed when it was pushed.**

## Where
On the Raw data tab, the last column of each dataset row ("cryoSPARC") stays at the right edge. It has Edit, the **Export to cryoSPARC** button and a badge for the latest export. The button opens a pop-up with the details filled in beforehand. From v0.1.64 the whole form shows as soon as the pop-up opens, also when no movies are chosen yet (a dataset with several movie folders has none preselected): the choice of a new project or a workspace in an existing one, the jobs, the Export button and, for a new project only, Sharing. Until movies are chosen the pop-up says so, Export stays off with the reason, and the values read from the movies stay empty. A first choice of movies keeps what was already typed; changing to other movies resets the titles and Import Movies values.

Loose files get no button. The button is off, with the reason, for a dataset that may not be looked at or was not found, a disc that is away, a scan still open, or no recorded file.

The pop-up reopens as it was left: which dataset, the choices for the 10 most recent datasets, folded sections and its tables' sorting. Also kept (v0.1.62): a chosen gain folder, an open folder picker, the searches, and "Only those chosen" in sharing.

## Exporting
Choose what to export (below), then click **Export**. That one click does it all.
- The check (below) runs inside the export. It is recorded and logged; its warnings are not shown.
- A value that cannot be read leaves its field empty. Only real errors are shown.
- A failure before anything is made shows **Failed**, and Export works again.
- From v0.1.74 the export window closes as soon as the server accepts the export. Progress and results are in the dataset's export history and in the e-mails (see "E-mails"). If the request is refused, the window stays open with the error.

## Who can export
- The owner of an export is whoever clicks.
- Only the person who is the cryoSPARC account MFF signs in with can export, continue or share. Anyone else gets an error, and nothing is made. How MFF tells who that person is: see the internal notes.

## Choices
- Which movies to import (patterns made from the scan's records, never typed).
- A gain reference, or "None (already gain-corrected)" (see "Gain").
- **Project:** a new one or an existing one (see "Projects and folders").
- **Jobs:** Import Movies, Patch Motion Correction, Patch CTF Estimation and Curate Exposures. From v0.1.77 the chain ends with Micrograph Denoiser and Micrograph Junk Detector after Curate Exposures, all queued with no interaction.
- **Curate Exposures** has one field, "CTF fit resolution cut-off (Å)" (from v0.1.73; before, four limit fields). Exposures whose CTF fit resolution is a larger number (worse) are left out; one exactly at the cut-off is kept. With a cut-off the job finishes by itself; with the field empty it waits for a person in cryoSPARC.
- **GPUs per GPU job:** the person's SLURM limit, never more than 4. This needs module `slurm` 0.1.56 or later, and module `finance`.
- **Sharing** with cryoSPARC users, for a new project only (see "Sharing").

## Pixel size, total dose, voltage and Cs
From v0.1.75.
- These four values come only from CREMP's `cremp_acquisition.json` in the movies' sample folder (`<dataset>/[SampleN/]collect/reports/`). They do not come from the EPU XML, the movie header or a table of Cs by voltage.
- A record in the file is used when its `sample_slot` is that sample folder's name; otherwise the records with no slot are used.
- A value is filled in only when all of those records have it and agree. Otherwise it is left empty, the form says which value is missing or differs, and the person types it.
- A dataset without the file (one copied by CREMP before 1.0.837) has all four empty.
- The module reads the file from disk, so this does not depend on a rescan.

## Gain
- A gain is filled in whenever the records hold one: the file the EPU XML names, otherwise MFF's pick. The user can change it.
- With none on record, nothing is chosen and the pop-up says so. MFF never chooses "None (already gain-corrected)".
- **Gain from another folder…** lists the gain-like files of one folder that the user picks (names, sizes and dates only; links are not followed).
- A gain saved beside a movie and a facility `.mrc` gain do not take the same Y flip. MFF sets no flip.

## Projects and folders
- **Titles:** project and workspace titles are the raw data folder's name. No date is added.
- **A new project needs an existing folder.** An export to a new project does not go ahead without a folder that passes the check. A new cryoSPARC project is never made without its chosen folder: with none chosen, Export refuses with "Choose the folder for the new project." A new workspace in an existing project sends no folder and makes no project.
- The folder is proposed (a folder named like the dataset, otherwise where the dataset's last export put its project), picked from a list of the group folders and those below them, or any folder. The group folders are worked out each time from the folders of the projects on the cryoSPARC tab, plus the folders added there; none is fixed. The pop-up names the MFF group that the folder belongs to (see "Groups" in `MFF-Module-CryoEM_cryosparc.md`).
- **Existing project:** only projects owned by the account MFF signs in with are offered. They are listed with their group. A project that is already the dataset's is offered for a new workspace, also right after an export made it.

## Sharing
- Sharing is set up only for a new project. A new workspace in an existing project has no sharing step (the project is already set up and shared): the form hides it, MFF changes no sharing, and the server refuses sharing sent with an existing project.
- Read-only or full. Sharing starts with nobody chosen: the person picks each user. Read-only sharing needs `CRYOSPARC_READONLY_NAME` (module 0.1.98; see "Configuration" in `MFF-Module-CryoEM_cryosparc.md`).
- Chosen users who are not in the group are named. A choice made for one group does not carry to another.
- The project is **not** shared when it is made. MFF stores the pending share in its database, so it survives a restart, and asks cryoSPARC about the jobs every minute. From v0.1.77 sharing and the "finished" e-mail wait for the last job of the chain: the Micrograph Junk Detector, or the last job that was ticked. It shares by itself once the export itself is finished and the last job is, with all earlier jobs completed.
- `SHARE_CURATION_AT` only decides when Curate Exposures is the last job, that is when the Denoiser and Junk Detector are both unticked. Then one setting in the module code (`SHARE_CURATION_AT`) decides the moment: "completed" (the present value: when the job has completed, which it does by itself with a cut-off, and without one after a person presses Done in cryoSPARC) or "waiting" (as soon as the job waits for a person). The choice is still with the user.
- While cryoSPARC cannot be asked, it waits. Jobs that were not queued leave it waiting too.
- If a job fails, is killed or is no longer in cryoSPARC, MFF does not share. The export's history says why and has **Share now**. It stays held even if the job is later run again and finishes. The same holds for an export closed while unfinished, and for a share that cryoSPARC refused or that no longer passes MFF's checks.
- If the answer to a sharing call is lost, or MFF restarts while sharing, whether it happened is unknown: MFF never sends it again by itself. Look at the project's sharing in cryoSPARC, then use **Share now** (possible after 5 minutes).
- **Share now** needs the same permission as the export, signed in directly, by the person who may export (see "Who can export"). It adds only what is missing. Access is only added, never removed, and only on a project that this export made and the signed-in account owns.

## What the check does
- It reads cryoSPARC's version and signs in only to the accepted one. The account must be a cryoSPARC administrator (and the one named in `EXPORT_ACCOUNT`, if set). The cluster lane must start each job as its creator.
- It lists the pattern's matches itself, following links one by one. A match is refused if it leads outside the dataset or into a folder named "excluded" (movies set aside); those are not looked at. Only if nothing is refused does it ask cryoSPARC to list the same pattern, and compares the two. On large sets this takes minutes.
- It opens three files read-only (one EPU XML file, one movie header, the gain header) and reads the values an import would be given; from v0.1.75 pixel size, total dose, voltage and Cs do not come from these (see "Pixel size, total dose, voltage and Cs"). The gain header may be that of a file outside the dataset.
- It checks the chosen project folder (inside `/home`, not inside a raw data folder or a cryoSPARC project, reached through no link) and reads its free space. A lack of free space can fail the folder step. Whether the folder can be written to is not checked.

Signing in is the only request the check sends to cryoSPARC that is not a read.

## Accepted cryoSPARC version
Only exactly v5.1.2. The export refuses any other version.

## The account
MFF's backend signs in to cryoSPARC's API with the account in the module settings, which must be a cryoSPARC administrator. That account owns what is made. MFF never changes owners. It only adds access: it never removes access and never turns read-only access into full access.

The settings are the cryoSPARC page's `URL`, `EMAIL` and `PASSWORD_SHA256`, and the optional `EXPORT_ACCOUNT` (module key `CRYOSPARC_EXPORT_ACCOUNT`; see "Configuration" in `MFF-Module-CryoEM_cryosparc.md`). Set: an export stops if MFF's sign-in is any other account. Empty: no account is insisted on.

Optional too (module 0.1.98): `EXPORT_MAIL_COPY` (module key `EXPORT_MAIL_COPY`), the MFF user name put in Cc on every export e-mail. Empty: nobody.

## Permissions
- Using the export needs `rawdata` ("Raw data: see") and `cryosparc_export` ("Export to cryoSPARC"). Developers and administrators have `cryosparc_export` until it is granted. It gives none of the cryoSPARC page's powers.
- The permission alone is not enough: see "Who can export".
- Only a signed-in person acting directly as themselves: not under "view as", and not through background calls, other modules or AI.
- The form tells holders of `cryosparc_export` which MFF groups each cryoSPARC user is in (shown as whether they are in the target group). No MFF user name or e-mail address of theirs is sent with it.

## Safety
- Nothing is deleted, killed, cleared, restarted, detached or queued a second time.
- A write is never sent twice.
- Everything made carries a mark in its description. The mark is searched for before anything is created.

## When something goes wrong
- A failure before anything is made shows **Failed**; Export works again.
- A refused write leaves the export **stopped**.
- A lost answer leaves it **unknown**: look in cryoSPARC. **Continue** is possible after 5 minutes.
- **Continue** makes only what is missing.
- An unfinished export has **Continue** and **Close export**. **Close export** leaves cryoSPARC as it is: it changes only MFF's record. No "finished" e-mail is then owed, and a waiting sharing is held, with **Share now**.

A dataset can have one unfinished export. The dataset's export history lists the exports and their job states.

## E-mails
From v0.1.72. These e-mails are the export's notices (core's `notify` sends them); there is no separate notification. All export e-mails are recorded (table `cryoem_cs_export_mails`) and logged.
- **Finished:** the person who clicked is e-mailed when the last job has finished and, for a new project, the project is shared.
- The finished-and-shared message also goes to everyone given access. It lists every access (name, full or read-only), never the owner account.
- **Cc and To** (from v0.1.77; before, one e-mail each): every export e-mail has the account named in `EXPORT_MAIL_COPY` (if set) in Cc. The "finished" e-mail is one message to the person who clicked and everyone given access (To); every other e-mail (waiting for a person, failed, stopped, project not shared) goes to the person who clicked alone (To). Everybody sees every address. This needs core v0.1.267 or later (`coreApi.notifyCc`); an older core sends one list with everybody in To.
- **"Open in cryoSPARC" line** (from v0.1.77): a link to cryoSPARC's own page address, ending in "*": the project's workspaces page for a new project, the workspace's jobs page for a new workspace. cryoSPARC has no form of the address without the "*", and some mail programs may not make the link clickable. Since v0.1.78 MFF works out the address from cryoSPARC's connection setting, and `CRYOSPARC_WEB_URL` is only an optional override; if the address cannot be worked out, the e-mails carry no link (see `MFF-Module-CryoEM_cryosparc.md`, "Configuration").
- **A new workspace:** only the person who clicked is e-mailed.
- **A failed job or export, a job waiting for a person, or a project not shared:** only the person who clicked is e-mailed.
- A person with no MFF account is not e-mailed; the export's history says so.
- An e-mail that could not be sent is retried, up to 8 tries over about two days. After that the history shows why.

## Tables
`cryoem_cs_exports`, `cryoem_cs_export_shares` (new in 0.1.65) and `cryoem_cs_export_mails` (new in 0.1.72). The table `cryoem_cs_export_switch` is no longer used. On deploy, the module's **Update** applies the schema.
