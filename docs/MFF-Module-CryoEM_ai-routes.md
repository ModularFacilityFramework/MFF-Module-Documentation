# CryoEM module: routes for the AI module

Module `cryoem`, v0.1.85. The CryoEM module serves the module `ai` (a call with `req.delegatedFrom === 'ai'`, made with `callModuleAsUser`) under `/external`. See `docs/MFF-Core_module-core-api.md` for delegated calls.

- The module's manifest has `actsAsUsers: true`. It is used only to read the person's GPU limit from the `slurm` module when an AI chat starts an export.
- Rights are checked by CryoEM itself, with `coreApi.hasPage`, for the person the AI acts for.
- Everything not listed here stays `direct_user_only`: a call from the AI is refused.

## Read only
- `GET /external/cryosparc/projects`
- `GET /external/cryosparc/projects/:uid/workspaces`
- `GET /external/cryosparc/projects/:uid/workspaces/:wuid/jobs`
- `GET /external/rawdata/datasets?search=&limit=`
- `GET /external/rawdata/datasets/:id/export-options`
- `GET /external/rawdata/datasets/:id/exports`

## Starting an export: two steps
1. `POST /external/rawdata/datasets/:id/export-plans` runs the checks and makes nothing. It answers `{ planId, summary, problems }`. A plan is kept for 15 minutes, in memory, for each person.
2. `POST /external/rawdata/export-plans/:planId/start` with `{ confirmed: true, confirmation: <the words the person clicked>, answerId }`. It runs the same code as the **Export** button (`MFF-Module-CryoEM_cryosparc-export.md`) and answers `202 { export }`.

The export is recorded with origin `ai` and shown as "Started from AI chat". It is logged.
