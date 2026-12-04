# MFF-Module-AlphaPulldown: Bait tab

Module `alphapulldown` 0.1.35. Step 1 of the new workflow (Bait -> Candidates -> pairing -> prediction -> ranked summary). The Bait tab defines the protein or complex the bait is. It is saved as a draft at any time (valid or not) and confirmed explicitly. The Candidates tab is locked until the selected bait is confirmed; picking candidates is built (0.1.60). Pairing and prediction are not built yet.

**Naming (from 03/12/2026, module 0.1.35).** In a pulldown the protein of interest is the **bait** and the list screened against it is the **candidates** (Yu et al. 2023; Molodenskiy et al. 2025). What was called "Target" is now **Bait** (the tab, the selector, the button texts, the "bait chains"). What was called "Baits" (the proteins picked from the bait's genome) is now **Candidates**. This file keeps its name, `MFF-Module-AlphaPulldown_target.md`. In code and storage the Bait is still called "target" and the Candidates tab "baits", because renaming them would need migrations and would lose saved selections. These stay as they are:
- the tab keys `target` and `baits` (also the page-access keys);
- the tables `alphapulldown_targets`, `alphapulldown_target_chains` and `alphapulldown_target_events`;
- the routes `/targets/...` and `/target/genomes`;
- the Science item type `target` (project items for baits are now titled "Bait: <name>");
- the workspace folder `P<n>/targets/T<id>/`.

Baits belong to a Science project, the open tab of core's ProjectTabs; a project holds one or many baits. A bait selector under the project tabs switches bait; "+ New bait" starts a blank draft; "Delete bait" removes the bait, its chains and events, its line on the project page and, if the caller loaded the model, its model file. Who may see a bait is who may see its project (core's `coreApi.projects`, asked on every request): read access reads; write access is needed to change anything; an archived project is read-only; no access answers `404`; Science unavailable answers `503`. Anyone with write access can change any bait of the project (the bait shows who made it). Model files are written to the workspace of whoever loads them.

Words: bait = the protein or complex of interest (one or more chains). Candidates = the proteins screened against the bait, picked from its genome in the Candidates tab. Genome = the UniProt proteome the bait comes from (the candidates are picked from it).

## Chains
- One chain or many (max 20), each with a copy number (1-24) and a name (letters, digits, . _ -; made unique).
- The chain search (v0.1.39) includes unreviewed UniProt entries; reviewed ones are listed first, each entry is labelled, and there is a "Reviewed only" toggle.
- A chain starts from a UniProt ID (the sequence is fetched into the edit box) or from the user's own sequence (pasted FASTA or plain text, or a file). The text in the box is what is used. UniProt's original sequence is kept beside it, so the edit is described in words ("26 residues removed from the start (1-26)"). If UniProt lists a signal peptide the box offers one-click removal. Isoform accessions (P04637-2) are supported. Retired (inactive) UniProt entries are refused.
- UniProt lookups record: entry name, protein, gene, organism and taxon, reviewed or not, entry and sequence version, proteomes the entry belongs to, and the UniProt release and release date from the X-UniProt-Release headers.

## Genome and the check of each chain
- Since v0.1.40 there is no separate genome step. The genome is taken automatically from the proteome cross-reference of the **first UniProt chain** (a reference proteome first, then the strain's, then the taxon's). If the entry has no proteome, the tab says so.
- Chains are checked before saving. A proteome missing from the library downloads automatically, with progress, at every size (no confirmation since 0.1.44).
- The user can still change the genome by hand, by typing an organism name, taxon id or proteome id (UP...). The change is recorded in the history and in the methods text.
- What was typed and how the genome was chosen are recorded, plus the proteome record as UniProt had it (organism, taxon, type, strain, genome assembly, BUSCO, modified date).
- Each chain is checked against the genome on every save (and on "Check again"):
  - UniProt chain: confirmed when the entry's proteome list contains the genome; otherwise confirmed when the entry's taxon equals the genome's taxon; otherwise not confirmed (the entry's organism is named).
  - Own sequence: checked against the shared library's copy of that proteome (newest release, "all" preferred over "reviewed"). Confirmed when a protein is identical, contains the sequence, is contained in it, or is >= 90% identical over >= 80% of the query (point mutants, strain variants). The accession, identity and the library release used are recorded. If the proteome is not in the library the chain is "not checked" and the tab offers to add it.
- Results: matched, not_matched, not_checked, each with a basis and a sentence.

## Chimera
A complex with two or more different chain sequences is chimeric when any chain is not confirmed in the genome. It can still be confirmed, but only after the user acknowledges a clear warning ("a huge grain of salt"). The warning text, the named chains, the user and the time are stored with the bait. A single chain or a homo-oligomer is never chimeric (it may still be unchecked).

## 3D model (optional)
- Sources: PDB entry (files.rcsb.org, mmCIF), AlphaFold DB (alphafold.ebi.ac.uk, by UniProt accession), a model predicted with ABCFold (uploaded; picking directly from ABCFold jobs waits for an ABCFold API), or any mmCIF/PDB upload.
- The file is read (mmCIF via the ciftools library, PDB via a small reader), its protein chains' sequences are extracted and matched to the bait's chains (identical / chain is part of the model chain / model chain shorter / similar / none, with identity and coverage). A fetched or uploaded model becomes the selected model; the user checks the match and accepts it, or removes it.
- Stored in the user's workspace at module-AlphaPulldown/P<n>/targets/T<id>/model.cif|pdb, with SHA-256, size, source, id, version (AlphaFold DB: v<n>; PDB: last revision date), and fetch date. It is not used for folding (bait and candidates are co-folded).

## Confirming
Needs: at least one chain, a genome, and acceptance of the model if one is loaded. All chains are re-checked first. Changing the chains or genome of a confirmed bait, or its model, reopens it as a draft and clears the chimera acknowledgement; a rename does not.

## Who sees it
Who may see a bait is who may see its Science project (core's `coreApi.projects`, asked on every request): read access reads; write access is needed to change anything; an archived project is read-only; no access answers `404`; Science unavailable answers `503`. Anyone with write access can change any bait of the project (the bait shows who made it).

## Record for the methods
The tab shows a methods paragraph built from what was recorded (UniProt accessions with release and date, sequence edits, genome and assembly, the protein sets used (release, all or reviewed, canonical or isoforms; 0.1.38), which chains were confirmed, chimera acknowledgement, model source/id/version/date, confirmation date) and a history. Unrecorded facts are left out, never guessed. Events table: saved, checked_against_genome, reopened, chimera_acknowledged, confirmed, model_loaded, model_accepted, model_removed.

## API (under /api/alphapulldown)
In `/projects/:id/...`, `:id` is the Science project id. The routes keep the name "targets"; they are the Bait's routes.

- `GET /projects/:id/targets` — list the project's baits, with `readOnly` and `chimeraWarning`
- `POST /projects/:id/targets` — create a bait (201)
- `GET`, `PUT`, `DELETE /targets/:tid`
- `POST /targets/:tid/validate`
- `POST /targets/:tid/confirm` (`{ acknowledgeChimera }`)
- `POST /targets/:tid/model/fetch` (`{ source: pdb|alphafold_db, id }`)
- `POST /targets/:tid/model/upload?filename=&source=upload|abcfold` (body = file text, `text/plain`)
- `POST /targets/:tid/model/accept`
- `DELETE /targets/:tid/model`
- `GET /uniprot/entry/:accession`
- `GET /target/genomes?q=`
- `GET /target/chain-genome` (v0.1.40)
- `POST /target/check` (v0.1.40)

Access follows the bait's Science project: see "Who sees it".

## Tables (schema.sql)
The tables keep the name "target" (see "Naming" above); each holds the Bait's data.
alphapulldown_targets (many rows per project: plain index `idx_target_project`, no longer UNIQUE), alphapulldown_target_chains, alphapulldown_target_events.

**Deployment caveat:** core only adds tables and columns, so a deployment that already created `alphapulldown_targets` keeps the old UNIQUE key on `project_id` (one target per project) until that table is dropped and recreated.
