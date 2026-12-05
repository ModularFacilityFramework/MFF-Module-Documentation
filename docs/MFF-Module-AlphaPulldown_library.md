# MFF-Module-AlphaPulldown: shared proteome and feature library

One copy of every UniProt proteome and of the features built from it, shared by all MFF-core users, documented so a job's methods can be written from it. Module `alphapulldown` 0.1.37.

## Where the folders are set
Since 0.1.37 the library folder and the genetic database folder are **not** Setup settings. They come from core's `.env`: `MODULE_ALPHAPULLDOWN_LIBRARY_DIR` and `MODULE_ALPHAPULLDOWN_GENETIC_DB_DIR` (listed in the manifest's `"config"`; both required, no default). Restart core's backend after setting them. For example `/absolute/path/to/alphapulldown_library/` and `/absolute/path/to/databases`; the production values: see the internal notes. In Setup, developers and administrators set the feature set tag and the precompute service's Slurm settings; neither folder can be set there.

Optional keys `MODULE_ALPHAPULLDOWN_MAMBA_EXE` (the micromamba program) and `MODULE_ALPHAPULLDOWN_MAMBA_ROOT_PREFIX` (the folder holding the environments) say where jobs find micromamba. Job scripts do not run an interactive shell: they set micromamba up themselves. Without the keys a job uses what it inherits or finds on PATH, and failing that asks a throwaway shell for those two values; if micromamba is still not found it stops with exit code 7.

## Layout
```
<library>/README.txt
<library>/proteomes/<Genus_species>_<strain>_<UPID>/<UniProt release>/proteome_all.fasta, proteome_reviewed.fasta and metadata.json
<library>/proteomes/<Genus_species>_<strain>_<UPID>/<UniProt release>_isoforms/   (a download with isoforms is its own release folder)
<library>/features/<UPID>_<release>_<subset>_<tag>_<config hash>/set.json, environment.json, <name>_af3_input.json.xz per protein, index/<sha256 of sequence>.json, .locks/
<library>/precompute-runs/run-<id>-batch-<job>/: job folders of the precompute service, written by the backend only.
```

The old layout (`proteomes/<UPID>/<UniProt release>/<all|reviewed>/proteome.fasta`) is still read.

## Library tab (0.1.37)
- A suggested list of proteomes and a UniProt search.
- Downloads run in the background and show their progress. They carry on after you leave the page; a restart does not resume them.
- Each download is checked by entry count and SHA-256; warnings are shown.
- Each proteome has an ID card.

## Which protein set (0.1.38)
- The suggestions, the search results, the download choice and the ID card explain: all versus reviewed; what "unreviewed" means (a real sequence with automatic annotation); which set suits that proteome; canonical versus isoforms; reference proteome versus not.
- The ID card counts "Uncharacterized" proteins and splits the location, keyword and GO counts into curated and automatic.
- Wherever a protein set is shown, the module states "xx reviewed, yy unreviewed", and each protein row says which: in the Library, in the Bait tab (genome and chains) and for the Candidates starting proteome.
- The bait's methods text records the sets used: release, all or reviewed, canonical or isoforms.

## Downloading (0.1.41, 0.1.42)
- The download button, and the same on the ID card, says what it would do: "Download"; "Up to date (2026_04)" (disabled) when the library holds UniProt's current release; "Download new release 2026_05 (have 2026_04)" when UniProt is newer.
- There is a second suggested group, "EMBL model organisms": the 16 for which EMBL offers precomputed AlphaFold 2 features.
- Since 0.1.44 there is no confirmation for large proteomes: a download starts on the click (or automatically, for the Bait tab) at every size. The table still shows the estimated size and the "very large" warning.
- On the click the button says "Downloading…" and stays disabled until that download ends, also after leaving the page and coming back. On success it says "Up to date (release)"; on failure it says "Download" again and the error is shown.
- API: `POST /library/downloads` answers 409 "This download is already running." while the same proteome and variant (canonical or isoforms) is downloading.

## One table and the ID card window (0.1.49)
- The Library tab has one table, "Proteomes": the always-listed proteomes (the suggested ones and EMBL's 16, each once), every proteome the library holds and search results. The two suggested groups and the separate "In the library" table are gone.
- Columns: organism, proteome id, reviewed/unreviewed, size estimate, status (Not downloaded; Downloading…; Up to date (release); New release available) and the Download button. Warnings stay under the row; EMBL availability is a small mark.
- Typing narrows the table; "Search UniProt" adds what UniProt finds to it.
- Clicking a row opens the ID card in a window, closed with X or Escape.
- API: `GET /library/suggested` answers one list `{ results }` (no more `emblModels`); each release in `GET /library` has a `summary` (its table row).

## Proteome versions (immutable)
A UniProt reference proteome at one UniProt release, all entries or reviewed (Swiss-Prot) only. Downloaded from rest.uniprot.org (uniprotkb/stream) by anyone in the Library tab; if the library already holds that release nothing is downloaded. A newer release is added next to the old one, never over it. metadata.json and the DB row (alphapulldown_library_proteomes) record: organism, taxon id, UniProt proteome id and type, strain, genome assembly, BUSCO completeness, UniProt release and release date (from the X-UniProt-Release headers), content subset, entry count, file size, SHA-256 of proteome.fasta, source, download date, module version. Staff can remove a proteome only when no project protein points at it.

## Feature sets
The input features of ONE proteome version built under ONE configuration: format (af3_json), template cut-off date, database folder and the staff tag; the folder name carries a hash of these. A different Setup value therefore gives a different folder, so features built two ways never mix. Features can also be computed ahead for a whole proteome (all or reviewed entries only) from the Library tab, by staff and roles granted the right on Page Access. The proteins go into the same feature set that a project would use, so whatever is done is skipped later. The work is split into at most 200 Slurm jobs. It is a facility service: the jobs are the Slurm module's `precompute` kind (slurm 0.1.68+), run as the facility's service account from `<library>/precompute-runs/run-<id>-batch-<job>/` with site-wide settings (Setup, developers and administrators); the run records who started, stopped or resumed it. It can be stopped and resumed (only missing and failed proteins), and keeps a log and statistics. Since 0.1.74 these jobs always run in the low-priority queue `bulk`: the precompute service has no partition setting any more (the column `service_partition` left `schema.sql`). The jobs have `#SBATCH --requeue`. The table `alphapulldown_feature_jobs` has the new columns `requeues` and `preempted_since` (Update adds them). Following a requeued job exactly needs the Slurm module 0.1.69 or later.

Building when a project first needs a protein (lazy building) will apply to the rest once the project MSA stage is rebuilt; that stage has no screen at present. In it, the first project that needs a protein builds it into the set (under a per-protein lock) and later projects only link to it. In the project, `features/<name>_af3_input.json.xz` is a symlink into the set. "Search again" never rebuilds a shared feature.

`features/` is one data store shared with the ABCFold module. Each feature file is published whole and is never removed (removing a proteome release keeps its sets). Only Redo templates replaces one: the new file, with the same sequence searches and new templates, is renamed over the old one under the same name in the same set. A set has `index/<sha256 of the upper-case sequence>.json` and `environment.json` (copied into `set.json`). Both modules compute `msaFingerprint` alike (0.1.71, `msaFingerprintRule: 2`; ABCFold from 0.1.124): SHA-256 of compact JSON `{"search":"database","alphafold3":version,"databases":[[name,bytes]...] sorted}` over the four sequence databases only. A record without the rule number is judged from its `databases` list (those four names) plus software.alphafold3, not from the stored string. A feature file's templates are old when its mtime is before max(ctime of pdb_seqres/pdb_seqres.txt, mtime of pdb_mmcif/mmcif_files). This module does not yet read the ABCFold module's sets (`features/abcfold_*`).

## What a feature set records
set.json holds the configuration and, written by the first job that builds into it, the environment: AlphaPulldown, AlphaFold 3 and JAX versions, Python, host, and name/size/date of each database file the pipeline reads (uniref90_*.fa, mgy_clusters_*.fa, uniprot_all_*.fa, bfd-first_non_consensus_sequences.fasta, pdb_*_mmcif_files.tar, pdb_seqres, mmcif_files). Every later job (capture_env.py) compares its own AlphaPulldown and AlphaFold 3 versions and the names and sizes of the sequence databases (uniref90_*.fa, mgy_clusters_*.fa, uniprot_all_*.fa, bfd-first_non_consensus_sequences.fasta) with the recorded ones, and stops with exit 3 if they differ (differences printed in slurm.err). Then staff change the feature set tag in Setup: a new feature set starts, the old one is kept. Rule (0.1.71): a stored MSA stays valid as long as the sequence databases and the software are the same; template files (pdb_*_mmcif_files.tar, pdb_seqres, mmcif_files) are recorded and never compared, and after a PDB update only the templates are redone. The record is written once and keeps the files the set started with.

## Permissions
Folder permissions and which accounts need access to the library: see the internal notes.

## Genetic databases tab (0.1.70)
- Routes: `GET /genetic-databases`, `POST /genetic-databases/:id/update` and `/check`, `GET /genetic-database-jobs`, `POST /genetic-database-jobs/:id/stop` and `/resume`, `GET /genetic-database-jobs/:id/log` (also used by ABCFold through `callModule`).
- Redo templates: `GET /feature-runs/templates` and `POST /feature-runs/:id/redo-templates`.
- New table `alphapulldown_database_jobs`.
- The updater keeps its files in `.database-updates/` in the database folder, needs `rsync` and `zstd`, and runs as a systemd user unit (lingering), so it outlives a backend restart.
- Since 0.1.72 a call another module makes for its user (`req.delegatedFrom` set) reaches only `/genetic-databases*` and `/genetic-database-jobs*`; every other route answers 403. Since 0.1.73 a call from abcfold needs no AlphaPulldown access: ABCFold's own "databases" page decides who may use these routes (list, update, check, stop, resume, log). Direct use here still needs staff or the "databases" role on Page Access. This needs core v0.1.316 or later (it marks ABCFold's calls through ABCFold's optionalCalls); on an older core the caller also needs their own access to AlphaPulldown here.

## Operations
Add a proteome: Library tab, search UniProt, "Add to library". (Adding proteins to a project was done in the old Sequences tab, which is no longer in the interface; its routes remain.) Update after a database or software change: bump the tag in Setup. Remove: Library tab, staff, only when unused.
