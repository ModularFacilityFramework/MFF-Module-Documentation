# MFF-Module-AlphaPulldown: overview

Module `alphapulldown` (mount `/alphapulldown`, table prefix `alphapulldown_`). `requires: ["slurm", "abcfold", "science"]`. It runs bait-vs-candidates protein screens: feature building (AlphaPulldown) on CPU through the Slurm module, structure prediction on GPU through the ABCFold module. Cite AlphaPulldown2: Molodenskiy et al. 2025, Bioinformatics, doi:10.1093/bioinformatics/btaf115.

## Tabs
**Naming (from 03/12/2026, module 0.1.35).** In a pulldown the protein of interest is the **bait** and the list screened against it is the **candidates** (Yu et al. 2023; Molodenskiy et al. 2025). The tab once called "Target" is now **Bait**, and the tab once called "Baits" (the proteins picked from the bait's genome) is now **Candidates**. In code and storage the Bait is still called "target" and the Candidates tab "baits": the tab keys `target` and `baits` (also the page-access keys), the tables `alphapulldown_targets`, `alphapulldown_target_chains` and `alphapulldown_target_events`, the routes `/targets/...` and `/target/genomes`, the Science item type `target` and the workspace folder `P<n>/targets/T<id>/` keep those names, because renaming them would need migrations and would lose saved selections. The old Sequences, MSA and Co-folding pipeline already used bait and candidate in the papers' sense; that is unchanged.

Tab list (since 0.1.70): Library, Genetic databases, Bait, Candidates, AlphaPulldown, Modelling (ABCFold), Summary, Setup; staff also get Speed statistics and Page Access. A user's saved tab still opens; with none saved, Library opens. A saved tab that is locked for the selected bait falls back to Bait. Of the workflow tabs Bait and Candidates work so far. Candidates opens once the selected bait is confirmed. AlphaPulldown, Modelling (ABCFold) and Summary are shown but locked ("not built yet").
- Bait: define the bait (one or more chains from UniProt IDs or own sequences), the genome is taken from the first UniProt chain (it can be changed by hand), optionally attach a 3D model, confirm. A project can hold several baits. See the Bait doc (`MFF-Module-AlphaPulldown_target.md`).
- Candidates (built, 0.1.60): locked until the selected bait is confirmed. Narrows the bait's genome to a list of proteins to screen, with filters on gene neighbourhood, predicted operon, function, location, name, ids and hand picks. Lists can be saved and exported as CSV or FASTA, with a methods text.
- Library: the shared proteomes and feature sets (see the library doc).
- Genetic databases (0.1.70): the databases in the genetic database folder with their dates and status; update, check, stop, resume and history; Redo templates. See the library doc.
- Setup: per-user environment (default env `alphafold3_alphapulldown`, micromamba), template cut-off date, Slurm resources; staff also set the feature set tag. Since 0.1.37 the genetic database folder (`--data_dir`) and the shared library folder come from core's `.env` (`MODULE_ALPHAPULLDOWN_GENETIC_DB_DIR`, `MODULE_ALPHAPULLDOWN_LIBRARY_DIR`; both required, no default; see the library doc). Since 0.1.38 there is no pdb_seqres path setting: `pdb_seqres.txt` is taken from `<GENETIC_DB_DIR>/pdb_seqres/` when present. Developers and administrators also set the precompute service's own Slurm settings (CPUs; memory; wall time; environment). Since 0.1.74 there is no partition setting for the service: its jobs always go to `bulk` (see the library doc).
- Staff only: Speed statistics, Page Access (page keys: target (the Bait tab), baits (the Candidates tab), alphapulldown, modelling, summary, library, precompute (a right, not a tab), databases (the Genetic databases tab), setup).

### Removed tabs
The old Sequences, MSA (CPU) and Co-folding (GPU) tabs were removed from the UI; their code and backend routes remain in the repo but are unreachable from the interface. The page-access list no longer has the keys sequences, msa and cofold. What they did:
- Sequences: UniProt search, FASTA paste/upload, picking proteins from a proteome in the shared library, bait/candidate selection, generated baits.txt / candidates.txt.
- Features (CPU): AlphaPulldown `create_individual_features.py --data_pipeline=alphafold3 --compress_features=True` per protein, against the cluster's genetic databases. One Slurm job per run, proteins searched in parallel with xargs -P inside it. The installed AlphaPulldown 2.9 builds features with AlphaFold 3's data pipeline, which searches local databases only (no MMseqs2 mode); pdb_seqres sits in a subfolder, so its path is passed explicitly (since 0.1.38 taken from `<GENETIC_DB_DIR>/pdb_seqres/`; it was a Setup field before).
- Co-folding (GPU): one ABCFold job per bait-candidate pair, created with the caller's own token through the ABCFold module. Unchanged by the library work.

## Projects
The module has no projects of its own. Baits and runs belong to a Science project. Manifest: `requires` `["slurm", "abcfold", "science"]`, `actsAsUsers` true.

- Baits and runs are registered as project items (`POST /external/projects/:id/items`; `item_type` `target` (the bait; its items are titled "Bait: <name>"), `msa_run`, `cofold_run`; link `/dashboard?tab=alphapulldown`), updated on state changes and removed on delete. If Science cannot be told, the work is still saved and a warning is shown.
- The routes that listed, created and deleted local projects are removed.
- `alphapulldown_projects` is now only the link between one user's rows in one Science project and that user's workspace folder `P<n>` (new columns `science_project_id`, `items_pending`; `alphapulldown_targets.model_user_id`).
- Old local projects are moved in the background after module start. Each becomes a Science project owned by its old owner (same name), made through Science's `POST /external/project-imports` (Science 0.1.17 or later; `old_id` = the old project's local id), which also takes an owner who may not create projects and answers a repeat with the same project; on an older Science (route `404`) `POST /external/projects` is used. Its baits and runs are listed on it. Runs whose old project no longer exists go to Science's Project template with `created_by` = their owner. A project that cannot be moved (its owner cannot sign in or may not use AlphaPulldown or, on an older Science, may not create a project) stays where it is, shown under the Project template tab to its owner and staff, unchangeable, and is retried for a few hours (9 tries, further apart each time) and again at every module start (the reason is in the backend log). The move is safe to repeat.
- Core's project tabs (`coreApi.ui.ProjectTabs`, core 0.1.227 or later) are at the top of the page; everything below shows only the open project's baits and runs. The new-bait form is inside core's `ProjectTask`.
- The server refuses any change in the Project template (even for administrators) and in archived projects. Adding a library proteome needs a writable project of one's own (`coreApi.projects.hasWritableProject`); developers and administrators are exempt.
- The Project template tab shows older work with no Science project (not moved yet, or its old project is gone), read-only: each user their own; developers and administrators everyone's.
- `GET /alphapulldown/projects/:id/runs` lists a project's feature and co-folding runs (all users'), as last seen; read access is enough. The Bait tab shows them in a sortable Runs table.
- The staff all-users bait list and its route `GET /alphapulldown/targets` are removed.

## Background work
A run only advances while the user who started it has its page open (the tabs refresh Slurm/ABCFold state when loaded), and queued co-folding pairs are submitted only while that user has write access to the Science project. Submitted jobs keep running on the cluster when the page is closed. The module's only background task is the move of old local projects into Science after it starts (see Projects).

## Workspace layout (user workspace)
module-AlphaPulldown/P<n>/features/ (links to shared features for library proteins, real files for the user's own sequences); msa/run-<id>/ (submit.sh, run_one.sh, capture_env.py, msa_input.fasta, msa_names.txt, msa_lengths.txt, msa_targets.txt, sets.txt, timings.tsv, environment.json, provenance.json, logs/).

## Features format and the ABCFold hand-off
Features are AlphaPulldown/AlphaFold 3 input JSON files, `<name>_af3_input.json.xz`, one protein chain each with unpairedMsa and templates filled. ABCFold 0.1.115 (pushed, not deployed; not yet tried on a cluster) accepts a precomputed MSA per protein on its `POST /jobs`, available once it is deployed: `featuresPath` (`.json.xz`) or `unpairedMsaPath` (`.a3m`), inside the user's workspace or the shared library. The library also has `features/<set>/index/<sha256>.json` and ABCFold's own sets `features/abcfold_*`. AlphaPulldown does not yet send `featuresPath`, even once ABCFold is deployed (co-folding is not rebuilt): the Co-folding stage sends sequences only and the "hand over MSAs" option finds nothing to hand over.

## Provenance
Every feature run and every co-folding run stores a provenance record (DB column and, for feature runs, provenance.json in the run folder): module version, settings, each proteome version used (UPID, organism, taxon, UniProt release and date, content, entry count, SHA-256) with its feature set, and for feature runs the software and database versions the job itself recorded (environment.json). GET /alphapulldown/projects/:id/provenance (`:id` is the Science project id; read access to the project is enough, and it reads the caller's own runs in it) and the Methods panel under the Features and Co-folding tabs write a methods paragraph from the latest finished feature run and latest co-folding run; unrecorded facts are listed as missing, never guessed.

## Speed database
Each finished feature or co-folding job adds one anonymised row to alphapulldown_speed_samples (sizes, method and hardware labels, run and queue seconds, outcome, day; no user, project, protein name or sequence). Feature-run method label: `af3`. Estimates: under 5 finished samples none, 5-29 low, 30+ good. Staff see a read-only Speed statistics tab.

## Database
backend/db/schema.sql is the source of truth, no migrations. New in this release: alphapulldown_library_config, alphapulldown_library_proteomes, alphapulldown_library_feature_sets, columns proteome_id/accession on project_sequences and provenance_json on msa_runs and cofold_runs; the settings table lost msa_use_mmseqs2 and gained pdb_seqres_path (core only adds tables/columns, so an existing install keeps the old column harmlessly).

Bait tables (still named "target"): alphapulldown_targets, alphapulldown_target_chains, alphapulldown_target_events.

Added for Science projects (v0.1.23): columns science_project_id and items_pending on alphapulldown_projects, and model_user_id on alphapulldown_targets.

## Dependencies
ciftools 0.2.5 (mmCIF reading) was added to the module's package.json.
