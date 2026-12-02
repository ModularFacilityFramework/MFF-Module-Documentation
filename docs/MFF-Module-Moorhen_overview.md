# Moorhen module (`moorhen`)

Module `moorhen`, v0.1.5. Moorhen (https://moorhen.org), the Coot-based molecular graphics program for the web, running in MFF **as the signed-in user**, inside a project.

## Where it is
- A **Moorhen** tab on the Dashboard and a **Moorhen** entry in the left sidebar (the same page).
- Two tabs:
  - **Moorhen**: the project tabs, and under them the full Moorhen app, opened at once in the chosen project.
  - **Settings**: your build (facility default, Stable or Dev); for administrators (page `admin`), the facility settings.

## Using it
- Everything in Moorhen's own menus works as on moorhen.org.
- **File → Open from server…** browses your home folder and the shared folders an administrator has set (see "Settings"). It opens models (`.pdb .ent .cif .mmcif`), maps (`.map .mrc .ccp4`, also `.gz`) and `.mtz` files.
- **File → Save to server…** saves a model (mmCIF or PDB) as a **new** file in the folder last opened. It never replaces a file.
- Files are opened and saved **as your own server account**. You see and change exactly what that account may; saved files belong to you. How MFF does this: see the internal notes.
- Saving needs write access to the current project. With read-only access you can open and view.
- The project lists Moorhen's work as items (Science project page, and the counts on the project tabs), from v0.1.5:
  - a **session**, once a Moorhen window has opened a server file or saved a model;
  - each **saved model**, with its path.

  Who sees them follows the project's sharing.
- Moorhen's own backups are kept on the server for you and that project, not in the browser.
- **Help → Moorhen documentation (copy on this server)** opens a dated copy of moorhen.org/docs.
- Browsers:
  - Chrome and Edge run Moorhen inside the MFF page.
  - Firefox and Safari show one line, "Open Moorhen in its own tab", where it runs fully.

## Settings (administrators, page `admin`)
- **Default build**: Stable (npm `moorhen` 1.1.6, the release moorhen.org serves) or Dev (npm `moorhen@1.2.0-beta.0`, the newest pre-release). Both are installed with the module and served by MFF; nothing is loaded from moorhen.org.
- **Server folders**: one per line; `~` is each user's own home. The default is `~` and two shared folders (which: see the internal notes).
- **CCP4 monomer library** (ligand restraints): the default is the `CLIBD_MON` setting if set, else the facility's CCP4 installation (the path: see the internal notes).
- The state of the file helper (below).

## Server setup
- **Apps origin**: Moorhen runs on core's second address (`APPS_ORIGIN`, `APPS_BACKEND_PORT`; see `MFF-Core_configuration.md`). Every viewer response carries:
  - `Cross-Origin-Opener-Policy: same-origin`;
  - `Cross-Origin-Embedder-Policy: require-corp`;
  - `Document-Isolation-Policy: isolate-and-require-corp`;
  - `Cross-Origin-Resource-Policy`.

  The web server must pass these through unchanged.
- **File helper**: a small program installed by root, once per helper version, so that files are opened and saved as the user. The install commands, the sudo rule it needs and the checks it makes: see the internal notes. The module README gives the checksum of each helper version.
- **Identity**: see the internal notes.

## Updating Moorhen
1. In the module repo: `npm install moorhen@<version>` (Stable) or `npm install moorhen-dev@npm:moorhen@<version>` (Dev).
2. Commit `package.json` and `package-lock.json`.
3. Update the module in MFF.

`npm run moorhen:check` lists what npm offers. `npm run moorhen:docs` refreshes the documentation copy.
