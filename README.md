# MFF-Module-Documentation

This repository is **the single home of all MFF documentation** (Modular Facility Framework — React, Node.js/Express, MariaDB). Every document for MFF-core and for every MFF module lives in [`docs/`](docs/), and nowhere else.

It is **not an MFF module**. It has no `module.manifest.json` and no code. (It was once the module scaffold, renamed `documentation`; that was removed because the app has one help, documentation and knowledge base module, `help`.) The repository keeps the name `MFF-Module-Documentation` on GitHub.

## Layout

```
docs/        THE DOCUMENTATION - one Markdown file per topic, no subfolders
README.md    this file
```

## The documentation (`docs/`)

`docs/` is a real folder in this repository. Every other MFF repository has a `docs` link that points at it (`../MFF-docs/docs`), which is why code and READMEs elsewhere refer to documents as `docs/<file name>`. For those links to resolve, this repository must be checked out in a folder named `MFF-docs`, next to the other MFF repositories.

### File names

Every document is a Markdown file directly in `docs/`. The prefix of the file name says what it documents and who owns its content:

| File name | Documents | Content owned by |
|---|---|---|
| `MFF-Core_<topic>.md` | MFF-core | MFF-core |
| `MFF-Module-<Name>_<topic>.md` | the module `<Name>` | that module |

`MFF-Module_ABCFold_dev-setup.md` predates this pattern and keeps its name, because other repositories refer to it.

Do not rename or delete a document without checking who refers to it: other repositories and code comments point at these files by name.

### Index

**MFF-core — using and running it**

| File | Title |
|---|---|
| [`MFF-Core_user-guide.md`](docs/MFF-Core_user-guide.md) | User Guide |
| [`MFF-Core_admin-guide.md`](docs/MFF-Core_admin-guide.md) | Administrator Guide |
| [`MFF-Core_configuration.md`](docs/MFF-Core_configuration.md) | Configuration Management |
| [`MFF-Core_env-policy.md`](docs/MFF-Core_env-policy.md) | Environment variable policy — the one `.env` rule |
| [`MFF-Core_predetermined-mode.md`](docs/MFF-Core_predetermined-mode.md) | Predetermined deployment mode |
| [`MFF-Core_backup-recovery.md`](docs/MFF-Core_backup-recovery.md) | Backup and Recovery |
| [`MFF-Core_troubleshooting.md`](docs/MFF-Core_troubleshooting.md) | Troubleshooting Guide |

**MFF-core — developing it**

| File | Title |
|---|---|
| [`MFF-Core_dev-setup.md`](docs/MFF-Core_dev-setup.md) | Developer Setup Guide |
| [`MFF-Core_api.md`](docs/MFF-Core_api.md) | API Documentation |
| [`MFF-Core_db-schema.md`](docs/MFF-Core_db-schema.md) | Database Schema and Relationships |
| [`MFF-Core_release-process.md`](docs/MFF-Core_release-process.md) | Release Process and Versioning |
| [`MFF-Core_tasks.md`](docs/MFF-Core_tasks.md) | Tasks |

**MFF-core — the contract with modules**

| File | Title |
|---|---|
| [`MFF-Core_module-core-api.md`](docs/MFF-Core_module-core-api.md) | What core actually gives a module (`coreApi`) |
| [`MFF-Core_module-manifest.md`](docs/MFF-Core_module-manifest.md) | `module.manifest.json` schema |
| [`MFF-Core_module-database-provisioning.md`](docs/MFF-Core_module-database-provisioning.md) | Module Database Provisioning |
| [`MFF-Core_module-install-finalize.md`](docs/MFF-Core_module-install-finalize.md) | Module Install / Update / Remove — automatic rebuild and restart |
| [`MFF-Core_screens.md`](docs/MFF-Core_screens.md) | Generated screens (programs run through Nucleo) |
| [`MFF-Core_module-parts.md`](docs/MFF-Core_module-parts.md) | A module inside another module (`parent`, `hostsParts`) |
| [`help/README.md`](docs/help/README.md) | User help: format and how to write it (template: `docs/help/template.md`) |
| [`MFF-Core_module-access.md`](docs/MFF-Core_module-access.md) | Module access — who can see and use an installed module (and one page within it) |
| [`MFF-Core_module-ui-guide.md`](docs/MFF-Core_module-ui-guide.md) | Module UI Guide |
| [`MFF-Core_service-tokens.md`](docs/MFF-Core_service-tokens.md) | Service tokens: another program calling a module |

**Module template**

| File | Title |
|---|---|
| [`MFF-Module-template_dev-setup.md`](docs/MFF-Module-template_dev-setup.md) | Dev setup |
| [`MFF-Module-template_install.md`](docs/MFF-Module-template_install.md) | Why there's no install script in this repo |
| [`MFF-Module-template_module-manifest.md`](docs/MFF-Module-template_module-manifest.md) | Renaming this template into a real module |

**Individual modules**

| File | Title |
|---|---|
| [`MFF-Module_ABCFold_dev-setup.md`](docs/MFF-Module_ABCFold_dev-setup.md) | ABCFold — Dev setup |
| [`MFF-Module-AI_user-guide.md`](docs/MFF-Module-AI_user-guide.md) | AI module (`ai`) — user guide |
| [`MFF-Module-AI_config.md`](docs/MFF-Module-AI_config.md) | AI module — installation and administration |
| [`MFF-Module-AI_skills.md`](docs/MFF-Module-AI_skills.md) | AI module — skills |
| [`MFF-Module-AI_safety.md`](docs/MFF-Module-AI_safety.md) | AI module — safety and scope |
| [`MFF-Module-AI_identity.md`](docs/MFF-Module-AI_identity.md) | AI module — who the AI is (Setup → Identity) |
| [`MFF-Module-AlphaPulldown_overview.md`](docs/MFF-Module-AlphaPulldown_overview.md) | AlphaPulldown module (`alphapulldown`) — overview |
| [`MFF-Module-AlphaPulldown_library.md`](docs/MFF-Module-AlphaPulldown_library.md) | AlphaPulldown module — shared proteome and feature library |
| [`MFF-Module-AlphaPulldown_target.md`](docs/MFF-Module-AlphaPulldown_target.md) | AlphaPulldown module — Bait tab (file name keeps "target") |
| [`MFF-Module-CryoEM_ai-routes.md`](docs/MFF-Module-CryoEM_ai-routes.md) | CryoEM module: routes for the AI module |
| [`MFF-Module-CryoEM_cryosparc.md`](docs/MFF-Module-CryoEM_cryosparc.md) | CryoEM module: the cryoSPARC page |
| [`MFF-Module-CryoEM_cryosparc-export.md`](docs/MFF-Module-CryoEM_cryosparc-export.md) | CryoEM module: Export to cryoSPARC |
| [`MFF-Module-CryoEM_epu.md`](docs/MFF-Module-CryoEM_epu.md) | CryoEM module: the EPU import tab |
| [`MFF-Module-CryoEM_projects.md`](docs/MFF-Module-CryoEM_projects.md) | CryoEM module: projects |
| [`MFF-Module-CryoEM_rawdata.md`](docs/MFF-Module-CryoEM_rawdata.md) | CryoEM module: the Raw data tab |
| [`MFF-Module-CryoEM_rawdata-contract.md`](docs/MFF-Module-CryoEM_rawdata-contract.md) | CryoEM "Raw data": table contract for an outside scanner |
| [`MFF-Module-CCP4i2_overview.md`](docs/MFF-Module-CCP4i2_overview.md) | CCP4i2 module (`ccp4i2`) — overview |
| [`MFF-Module-TEMControl_overview.md`](docs/MFF-Module-TEMControl_overview.md) | TemControl module (`temcontrol`) — overview |
| [`MFF-Module-Crystaleye_projects.md`](docs/MFF-Module-Crystaleye_projects.md) | CrystalEye module: projects |
| [`MFF-Module-Crystaleye_views.md`](docs/MFF-Module-Crystaleye_views.md) | CrystalEye module: the Plates tab and scoring setup |
| [`MFF-Module-Desk_remote-desktop.md`](docs/MFF-Module-Desk_remote-desktop.md) | Desk module — Remote Desktop |
| [`MFF-Module-Doppio_config.md`](docs/MFF-Module-Doppio_config.md) | doppio module configuration |
| [`MFF-Module-FLEET_overview.md`](docs/MFF-Module-FLEET_overview.md) | Fleet module: overview, access, configuration and machine setup |
| [`MFF-Module-Finance_overview.md`](docs/MFF-Module-Finance_overview.md) | Finance module (`finance`) |
| [`MFF-Module-Finance_api-and-config.md`](docs/MFF-Module-Finance_api-and-config.md) | Finance module — API, files and configuration |
| [`MFF-Module-Lab_configuration.md`](docs/MFF-Module-Lab_configuration.md) | Lab module: configuration |
| [`MFF-Module-MX_rawdata.md`](docs/MFF-Module-MX_rawdata.md) | MX module: the Raw data tab |
| [`MFF-Module-MX_registerplate.md`](docs/MFF-Module-MX_registerplate.md) | MX module: the Register plate for imaging tab |
| [`MFF-Module-Moorhen_overview.md`](docs/MFF-Module-Moorhen_overview.md) | Moorhen module (`moorhen`) |
| [`MFF-Module-Pandda2Inspect_config.md`](docs/MFF-Module-Pandda2Inspect_config.md) | pandda2inspect module configuration |
| [`MFF-Module-Science_projects.md`](docs/MFF-Module-Science_projects.md) | Science module — projects, sharing, materials (API for other modules) |
| [`MFF-Module-SLURM_slurm-config.md`](docs/MFF-Module-SLURM_slurm-config.md) | SLURM module configuration |
| [`MFF-Module-XCHEM_projects.md`](docs/MFF-Module-XCHEM_projects.md) | XCHEM: projects and campaigns |
